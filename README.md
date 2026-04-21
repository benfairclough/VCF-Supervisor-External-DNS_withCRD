# External-DNS on VMware Supervisor with Active Directory DNS

This repository deploys [external-dns](https://github.com/kubernetes-sigs/external-dns) as a VMware Supervisor service using Carvel packages. It supports three record sources — Kubernetes Services, Ingresses, and custom `DNSEndpoint` CRDs — and syncs them to a Windows Active Directory DNS server over RFC2136 (dynamic DNS update).

---

## Architecture overview

```
VMware Supervisor
│
├── Carvel Package (supervisorapply.yaml)
│   ├── Fetches external-dns OCI bundle from Broadcom registry
│   ├── Injects DNSEndpoint CRD via second ytt pipeline step
│   └── Injects RBAC for controller + editor subjects
│
├── Package values (supervisorvalue.yaml)
│   └── RFC2136 provider config, sources, domain filter
│
└── svc-external-dns-domain-<id> namespace
    └── external-dns pod
        ├── Watches Services / Ingresses / DNSEndpoint CRDs
        ├── AXFR zone transfer → reads current DNS state
        └── RFC2136 UPDATE → adds / removes records
```

External-DNS traffic leaves the Supervisor through NSX-T SNAT before reaching the AD DNS server. The SNAT IP must be permitted for both **dynamic updates** and **zone transfers** on the DNS server.

---

## Prerequisites

- VMware vSphere with Supervisor enabled
- Access to the vSphere Web UI to load Carvel packages
- Windows Server with Active Directory DNS
- NSX-T networking (or equivalent) — note your SNAT IP for the Supervisor workload network
- `kubectl` configured against the Supervisor control plane

---

## Part 1 — Active Directory DNS configuration

### 1.1 Create a dedicated DNS zone

Create a new forward lookup zone for Kubernetes records. Using a dedicated subdomain (e.g. `k8s.example.internal`) keeps Kubernetes-managed records isolated from your main AD zone.

1. Open **DNS Manager** on your domain controller
2. Right-click **Forward Lookup Zones** → **New Zone**
3. Select **Primary zone** — store in Active Directory if replication is required
4. Enter your zone name: `<YOUR_ZONE>` (e.g. `k8s.example.internal`)
5. Complete the wizard

### 1.2 Enable non-secure dynamic updates

External-DNS uses RFC2136 without TSIG authentication (`--rfc2136-insecure`). The zone must accept unauthenticated updates.

> **Security note:** Restrict network-level access to port 53/UDP and 53/TCP on the domain controller to your Supervisor SNAT IP range to compensate for the lack of TSIG.

1. In DNS Manager, right-click your zone → **Properties**
2. On the **General** tab, set **Dynamic updates** to **Nonsecure and secure**
3. Click **OK**

### 1.3 Enable zone transfers to the Supervisor SNAT IP

External-DNS uses AXFR (zone transfer) on every sync cycle to read the current zone state. Without this, it cannot compute record deletions.

To find your Supervisor SNAT IP:
- Check NSX-T Manager → **Networking** → **NAT** → T1 Gateway for the Supervisor namespace
- Look for a SNAT rule matching the Supervisor pod CIDR — the **translated IP** is what you need
- Alternatively, make a test HTTP request from a pod to any server you control and check the server's access log for the source IP

To configure zone transfers:

1. In DNS Manager, right-click your zone → **Properties**
2. Select the **Zone Transfers** tab
3. Check **Allow zone transfers**
4. Select **Only to the following servers**
5. Add your Supervisor SNAT IP: `<YOUR_SNAT_IP>`
6. Click **OK**

### 1.4 Firewall rules

Ensure the following is permitted from `<YOUR_SNAT_IP>` to the domain controller:

| Protocol | Port | Purpose |
|----------|------|---------|
| UDP | 53 | DNS queries and dynamic updates |
| TCP | 53 | Zone transfers (AXFR) |

> **Important:** Zone transfers always use TCP/53. Dynamic updates typically use UDP/53 but fall back to TCP for large payloads. Both must be permitted.

### 1.5 Verify zone transfer

From inside a pod in the Supervisor namespace (requires `dig` — use `nicolaka/netshoot`):

```bash
kubectl run axfr-test --image=nicolaka/netshoot --restart=Never \
  -n <YOUR_EXTERNALDNS_NAMESPACE> \
  --command -- dig AXFR <YOUR_ZONE> @<YOUR_DNS_SERVER_IP>
sleep 10
kubectl logs axfr-test -n <YOUR_EXTERNALDNS_NAMESPACE>
kubectl delete pod axfr-test -n <YOUR_EXTERNALDNS_NAMESPACE>
```

Expected output ends with `XFR size: N records`. If it shows `Transfer failed`, the SNAT IP is not in the allow list or TCP/53 is blocked.

---

## Part 2 — Supervisor Package configuration

### 2.1 supervisorapply.yaml — Package definition

Load this file into the vSphere Web UI under **Workload Management** → **Supervisor Services** → **Add Service**.

Key sections:

```yaml
fetch:
- imgpkgBundle:
    image: projects.packages.broadcom.com/vsphere/supervisor/external-dns/...
```
Pulls the official Broadcom external-dns bundle.

```yaml
template:
- ytt:
    paths:
    - config/          # bundle's built-in templates
- ytt:
    inline:
      paths:
        crd.yaml: ...  # injects DNSEndpoint CRD
        rbac.yaml: ... # injects RBAC for controller + editor subjects
```

The second `ytt` step injects the `DNSEndpoint` CRD and two ClusterRoles:
- `external-dns-crd-source` — grants the external-dns ServiceAccount read access to `dnsendpoints`
- `externaldns-dnsendpoint-editor` — grants named SSO users/groups the ability to create and manage `DNSEndpoint` objects

**To change which SSO users/groups can create DNSEndpoint records**, edit the `subjects` list in `rbac.yaml` within the inline section and reload the Package in vSphere:

```yaml
subjects:
  - kind: User
    name: sso:<USERNAME>@<YOUR_VSPHERE_DOMAIN>
    apiGroup: rbac.authorization.k8s.io
  - kind: Group
    name: sso:<GROUPNAME>@<YOUR_VSPHERE_DOMAIN>
    apiGroup: rbac.authorization.k8s.io
```

**Note:** The ServiceAccount namespace in the ClusterRoleBinding is hardcoded to the Supervisor service namespace (format: `svc-external-dns-domain-<id>`). If you redeploy into a different Supervisor domain, update this value before loading the Package.

### 2.2 supervisorvalue.yaml — Package values

Apply this via the vSphere Web UI when installing or updating the service.

```yaml
tlsConfig:
  tls_enable: false

deployment:
  args:
    - --registry=txt
    - --policy=sync
    - --txt-prefix=external-dns-
    - --txt-owner-id=<UNIQUE_OWNER_ID>        # unique identifier for this instance
    - --provider=rfc2136
    - --rfc2136-host=<YOUR_DNS_SERVER_IP>      # use IPv4 address, not hostname
    - --rfc2136-port=53
    - --rfc2136-zone=<YOUR_ZONE>
    - --rfc2136-insecure                       # no TSIG — rely on network-level ACL
    - --rfc2136-tsig-axfr                      # enables AXFR (required for sync/delete)
    - --source=service
    - --source=ingress
    - --source=crd
    - --crd-source-apiversion=externaldns.k8s.io/v1alpha1
    - --crd-source-kind=DNSEndpoint
    - --domain-filter=<YOUR_ZONE>
    - --log-level=info
```

#### Important flags explained

| Flag | Why it is required |
|------|--------------------|
| `--rfc2136-host=<IP>` | Must be the IPv4 address, not hostname. If the hostname has an AAAA record, Go will prefer IPv6, which routes through a different SNAT IP not in the zone transfer ACL |
| `--rfc2136-insecure` | Disables TSIG authentication — matches the DNS zone's "Nonsecure and secure" dynamic update setting |
| `--rfc2136-tsig-axfr` | Despite the name, this flag **enables** AXFR zone transfers in the RFC2136 provider. Without it, external-dns logs `axfr is disabled` and can never compute record deletions |
| `--policy=sync` | Enables both creation and deletion. With AXFR working, external-dns will delete DNS records when the corresponding source (Service/Ingress/DNSEndpoint) is removed |
| `--txt-owner-id` | Unique string identifying this external-dns instance. Records created by this instance are tagged with this ID in TXT ownership records |

---

## Part 3 — Creating DNS records via DNSEndpoint CRD

Once deployed, any user or service account with the `externaldns-dnsendpoint-editor` ClusterRole can create DNS records by applying a `DNSEndpoint` object:

```yaml
apiVersion: externaldns.k8s.io/v1alpha1
kind: DNSEndpoint
metadata:
  name: myapp-dns
  namespace: <YOUR_NAMESPACE>
spec:
  endpoints:
    - dnsName: myapp.<YOUR_ZONE>
      recordType: A
      targets:
        - 192.0.2.10             # the IP to publish
      recordTTL: 300
```

```bash
kubectl apply -f myapp-dns.yaml
```

External-DNS picks up the record within one sync interval (default: 1 minute).

### Supported record types

| `recordType` | Use case |
|-------------|----------|
| `A` | IPv4 address |
| `AAAA` | IPv6 address |
| `CNAME` | Alias to another hostname |
| `TXT` | Text record |
| `SRV` | Service discovery |

### Updating a record

Edit the `targets` field and re-apply. External-DNS will remove the old record and add the new one on the next sync cycle (requires AXFR to be working — see above).

### Deleting a record

```bash
kubectl delete dnsendpoint myapp-dns -n <YOUR_NAMESPACE>
```

External-DNS removes the DNS record on the next sync cycle.

---

## Part 4 — Troubleshooting

### Check external-dns logs

```bash
kubectl logs -n <YOUR_EXTERNALDNS_NAMESPACE> \
  $(kubectl get pod -n <YOUR_EXTERNALDNS_NAMESPACE> -o name | grep external-dns)
```

### Diagnose with debug logging

Temporarily enable debug logging by changing `--log-level=info` to `--log-level=debug` in `supervisorvalue.yaml` and re-applying via vSphere. Look for:

| Log message | Meaning |
|-------------|---------|
| `axfr is disabled` | `--rfc2136-tsig-axfr` flag is missing — add it |
| `Transfer failed` | AXFR blocked — check zone transfer ACL and TCP/53 firewall |
| `Removing RR: ...` | Working correctly — record deleted from DNS |
| `Adding RR: ...` (every cycle, same record) | AXFR not returning current state — check flag and connectivity |

Revert to `--log-level=info` after diagnosing.

### Find your Supervisor SNAT IP

```bash
# Run from inside a Supervisor pod — check IIS/nginx/any web server access log
kubectl run snat-test --image=nicolaka/netshoot --restart=Never \
  -n <YOUR_EXTERNALDNS_NAMESPACE> \
  --command -- curl -s http://<ANY_WEB_SERVER_YOU_CONTROL>
kubectl delete pod snat-test -n <YOUR_EXTERNALDNS_NAMESPACE>
```

The web server's access log will show the SNAT IP as the client address.

### Verify RBAC for DNSEndpoint creation

```bash
kubectl auth can-i create dnsendpoints.externaldns.k8s.io \
  --as=sso:<USERNAME>@<YOUR_VSPHERE_DOMAIN>
```

### Verify external-dns can list DNSEndpoints

```bash
kubectl auth can-i list dnsendpoints.externaldns.k8s.io \
  --as=system:serviceaccount:<YOUR_EXTERNALDNS_NAMESPACE>:external-dns
```

---

## Part 5 — Known limitations

- **No TSIG authentication:** Records are updated without cryptographic authentication. Mitigate by restricting port 53 access to the Supervisor SNAT IP at the firewall/NSX-T level.
- **SNAT IP can change:** If the NSX-T SNAT rule is modified, the zone transfer ACL on the DNS server must be updated to match.
- **ServiceAccount namespace is hardcoded:** The `external-dns-crd-source` ClusterRoleBinding in `supervisorapply.yaml` references the Supervisor service namespace explicitly. Update it if redeploying to a different Supervisor domain.
- **IPv6 must be disabled at host level OR use IP address:** The RFC2136 provider in external-dns v0.16.x uses Go's default DNS resolution, which prefers IPv6 when a hostname has an AAAA record. Always use the IPv4 address in `--rfc2136-host` to avoid SNAT path mismatches.
