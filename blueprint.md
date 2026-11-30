# Layered Defense Blueprint for Hybrid Cloud Networks

**Version:** 1.0  
**Scenario:** Simulated enterprise with an on-premises site and a cloud VPC  
**Status:** Reference design; CIDRs and policies are examples, not deployment values.

## 1. Security objectives and assumptions

Protect public services, employee endpoints, sensitive data, and cloud workloads while making traffic between trust zones explicit and observable. Reduce the impact of a compromised endpoint or workload through segmentation, inspection, least privilege, and coordinated response.

Example addressing (RFC 1918):

| Zone | Example CIDR | Contents |
|---|---|---|
| On-prem DMZ | `10.10.10.0/24` | Reverse proxy/WAF, public web tier, mail gateway |
| On-prem application | `10.10.20.0/24` | Internal application services |
| On-prem data | `10.10.30.0/24` | Databases and sensitive data stores |
| User network | `10.10.40.0/23` | Managed employee endpoints |
| Management | `10.10.50.0/24` | Bastion, administration, monitoring collectors |
| Cloud VPC public/edge | `10.20.10.0/24` | Load balancer/WAF endpoints; no direct workload administration |
| Cloud VPC private app | `10.20.20.0/24` | Application workloads |
| Cloud VPC private data | `10.20.30.0/24` | Managed database/data services |

Connectivity between sites uses a site-to-site VPN or private circuit with encryption in transit, route filtering, and narrowly scoped prefixes. The cloud edge subnet is public-facing only where required; application and data subnets have no public IPs. DNS, identity, logging, and time services are treated as critical shared dependencies and restricted to approved resolvers/providers.

## 2. Topology

The editable diagram is in [`topology.drawio`](topology.drawio).

```mermaid
flowchart LR
  Internet((Internet)) -->|HTTPS 443| Edge[On-prem edge firewall<br/>stateful + IPS]
  Edge --> DMZ[DMZ: WAF / reverse proxy<br/>public web tier]
  Edge <-->|Encrypted, routed<br/>site-to-site VPN/private link| CloudFW[Cloud network firewall<br/>stateful + L7 policy]
  Edge --> User[User subnet<br/>managed endpoints]
  Edge --> App[Internal app subnet]
  App --> Data[Restricted data subnet]
  DMZ -->|Only required app API ports| App
  CloudFW --> CEdge[Cloud edge subnet<br/>load balancer / WAF]
  CEdge --> CApp[Cloud private app subnet]
  CApp --> CData[Cloud private data subnet]
  CloudFW -->|Restricted admin via bastion| Mgmt[Management subnet<br/>bastion + collectors]
  NIDS[(Network IDS sensors)] -. mirrored traffic .-> Edge
  NIDS -. mirrored traffic .-> CloudFW
  HIDS[(EDR / host sensors)] -. telemetry .-> User
  HIDS -. telemetry .-> CApp
  SIEM[(Central SIEM / SOC)] <-->|Alerts + telemetry| NIDS
  SIEM <-->|Alerts + telemetry| HIDS
```

### Trust boundaries

1. **Internet to on-prem edge:** only published services; unsolicited inbound traffic denied.
2. **DMZ to internal network:** DMZ hosts are treated as exposed. Permit only documented application flows to specific internal services.
3. **On-prem to cloud:** VPN/private link is transport, not a trust grant. Inspect and filter traffic at both ends; prevent broad transitive routing.
4. **Cloud edge to private tiers:** load balancers/WAF may reach only named application targets; workloads reach only declared dependencies.
5. **Management plane:** separate identity, subnet, and access path. Administrator access through MFA-protected bastion or zero-trust access proxy; no direct SSH/RDP from user or internet zones.

## 3. Firewall policy

### Baseline on every firewall/security group

- Default deny inbound and inter-zone traffic; permit explicit source, destination, protocol, port, and purpose only.
- Use stateful inspection: allow return packets only for established permitted sessions; reject unsolicited inbound packets.
- Apply ingress and egress controls. Restrict outbound DNS to approved resolvers, web egress to an authenticated proxy or controlled egress gateway, and deny direct-to-internet access from server/data tiers unless justified.
- Use application-layer filtering at the internet edge and cloud edge: WAF/reverse proxy with TLS policy, HTTP method and path controls, request size limits, managed OWASP protections, bot/rate controls, and file-upload inspection appropriate to the service. Do not treat a WAF as a replacement for secure application code.
- Log allowed and denied boundary decisions with zone, rule ID, source/destination, service, and timestamp. Send logs to centralized storage; alert on policy denies, rule changes, unusual egress, and VPN route changes.
- Review rule ownership and business need quarterly and after application changes. Use time-bounded exceptions with an owner and expiry.

### Example boundary rules

| Boundary | Allow (illustrative) | Deny / additional control |
|---|---|---|
| Internet → on-prem DMZ | TCP 443 to public WAF/reverse proxy VIP; TCP 25 only to designated mail gateway if inbound mail is hosted | Deny all other inbound and all direct Internet → internal/cloud routes. No public admin ports. WAF terminates TLS using managed certificates and forwards only approved routes. |
| Internet → cloud edge | TCP 443 to public cloud load balancer/WAF; any other published service requires a documented exception | Deny direct internet ingress to private app/data subnets and workload public IPs. Apply cloud network firewall/security groups plus WAF. |
| DMZ → on-prem app | Specific proxy/web hosts to named app targets on required service port (example TCP 8443); allow response statefully | Deny DMZ → user, management, database, and cloud subnets by default. Do not allow broad subnet-to-subnet access. |
| User → internal services | User VLAN to approved identity/DNS, endpoint management, and named business applications (e.g. HTTPS 443); proxy-mediated internet access | Deny user → data subnet and management interfaces by default. Endpoint-to-endpoint inbound blocked where practical. |
| App → data | Named application identities/hosts to database service only (example TCP 5432 for PostgreSQL); require TLS and database authentication | Deny all other app-to-data and data-initiated sessions. Never use a port example without verifying actual service. |
| On-prem ↔ cloud over VPN/private link | Exact prefixes and workload flows required by the application, such as on-prem app → cloud API over TCP 443; both ends enforce corresponding rules | No full-mesh or `any/any` rules. Filter routes, prohibit user and DMZ networks from reaching cloud data/admin paths, and alert on tunnel/route changes. Encrypt in transit. |
| Cloud edge → private app | Load balancer security identity to target group on application listener port (example TCP 8443) | No public IPs on private workloads; block direct edge-to-data access. Apply cloud L7 policy and stateful network firewall. |
| Cloud app → cloud data | App security group/identity to database endpoint/port only; private service endpoint and TLS | Deny public data ingress and unrelated east-west traffic. Separate data subnet and apply service-level authorization. |
| Admin → management/workloads | MFA-protected bastion/zero-trust access proxy to management endpoints on approved SSH 22/RDP 3389 only as needed; privileged session recording | No admin access from internet, DMZ, or ordinary user subnets. Just-in-time access, dedicated admin identities, source allowlists, and alerts. |
| Workload egress → services | Approved DNS, NTP, update repositories, telemetry and business APIs through controlled egress; TLS inspection only where lawful and technically appropriate | Default deny other egress; block known malicious destinations and direct DNS/DoH bypass where policy requires. Alert on rare destinations and data transfer spikes. |

Stateful rule tracking must be configured on the actual firewall platform. Cloud security groups are stateful in many providers, but network ACLs may not be; verify provider semantics and ensure return traffic is handled correctly. Application-layer controls should terminate or inspect traffic at a capable proxy/WAF/firewall, not be inferred from a layer-3/4 rule.

## 4. IDS/IPS deployment

Use a **hybrid sensor model**: network-based detection at choke points plus host-based endpoint/workload telemetry.

### Network-based sensors

- Place an inline IPS or firewall-integrated IPS on the internet edge for high-confidence signatures and protocol abuse. Use alert-only or carefully tuned prevention for low-confidence detections to limit false-positive outages.
- Place passive network IDS sensors on a TAP/SPAN feed behind the edge firewall, between DMZ and internal zones, and on the on-prem/cloud transit path. In the VPC, mirror traffic from edge-to-private and sensitive east-west segments to a sensor service where supported.
- Sensors inspect traffic after decryption only at approved TLS termination/inspection points. Encrypted transit still needs endpoint telemetry, flow logs, DNS/proxy logs, and metadata analytics.
- Feed alerts plus firewall, VPN, DNS, WAF, cloud flow, and identity logs into the SIEM. Synchronize time and retain evidence under the organization's retention policy.

### Host-based sensors

- Deploy EDR/HIDS to all managed endpoints, servers, and cloud workloads. Collect process execution, command-line, file/registry changes, exploit behavior, persistence, and security-control tampering signals.
- Protect sensor policy against local disablement; use central health monitoring and alert on missing/stale agents.
- Use host sensors especially on encrypted or east-west paths where network inspection has limited visibility.

### Placement rationale and response

Network sensors reveal scanning, exploit attempts, command-and-control patterns, and cross-zone movement at boundaries. Host sensors detect behavior inside TLS sessions and after an attacker reaches a system. Neither gives complete coverage alone. Correlate both in the SIEM; automate containment only for validated high-confidence cases (e.g. isolate endpoint, revoke session/token, block indicator, quarantine workload) with a documented rollback path.

## 5. Malware defense strategy

### Endpoint and server protection

- Use centrally managed EDR/next-generation anti-malware with real-time file and behavior monitoring, exploit mitigation, tamper protection, and automatic signature/engine updates.
- Enforce least privilege, application control for high-risk server/admin tiers, host firewall, disk encryption on endpoints, and timely OS/application patching. Remove unsupported software and disable unnecessary scripting/macros where business-compatible.
- Run scheduled vulnerability and configuration checks; prioritize internet-facing and identity systems. Back up critical data using isolated/immutable copies and test restoration.

### Email and web filtering

- Route inbound mail through a secure email gateway. Scan attachments and URLs, detonate suspicious content in a sandbox, rewrite/check links at click time, and quarantine high-risk types or password-protected archives for review.
- Enforce SPF, DKIM, and DMARC for owned domains; use impersonation and display-name protection, user reporting, and rapid message search/purge.
- Apply DNS/web filtering and controlled egress. Block known malicious domains and newly observed high-risk indicators with a review process for false positives.

### Sandboxing and zero-day handling

- Detonate suspicious attachments, downloads, and unknown binaries in an isolated, disposable sandbox with no production credentials, restricted egress, and monitored network behavior. Include document macros/scripts and common archive formats.
- Send sandbox verdicts and extracted indicators to EDR, mail/web controls, DNS/proxy, firewalls, and SIEM through an approval/validation workflow. Expire temporary blocks and record provenance.
- A sandbox cannot guarantee detection of evasive or environment-aware malware. Combine reputation, static and behavioral analysis, EDR controls, least privilege, patching, segmentation, and offline/immutable recovery.

## 6. Monitoring and incident response

Centralize WAF, firewall, IDS/IPS, EDR, VPN, DNS, email gateway, identity, cloud audit, and flow logs. Alert on repeated denies/scans, suspicious authentication or privilege changes, lateral movement, EDR tampering, unexpected public exposure, unusual egress, and disabled logging/sensors. For a suspected compromise: validate the alert; isolate the affected endpoint/workload; block confirmed indicators at egress and email/web layers; revoke credentials/tokens and rotate secrets; preserve logs and images; determine scope across both sites; eradicate and patch; restore from known-good backups; and document lessons and rule changes.

## 7. Risk assessment

Ratings are qualitative for the simulated environment: **Low / Medium / High**. Likelihood is residual expected likelihood after baseline protections; reassess against actual exposure, threat intelligence, and incident history.

| Threat | Likelihood | Impact | Mitigation in this blueprint |
|---|---|---|---|
| Exploitation of public web application leading to DMZ compromise | Medium | High | Edge WAF/L7 filtering, stateful edge firewall, IPS, EDR on DMZ hosts, strict DMZ-to-app allowlist, patching and application testing |
| Phishing attachment or malicious link compromises employee endpoint | High | High | Email gateway scanning and sandbox detonation, URL checks, EDR, least privilege, user reporting, SIEM correlation and rapid message purge |
| Ransomware spreads from endpoint/server into application and data tiers | Medium | Very High | Segmentation, host isolation by EDR, restricted east-west rules, application control, immutable backups and tested restoration |
| Stolen administrator credentials used to access cloud workloads | Medium | Very High | MFA, dedicated admin accounts, bastion/zero-trust path, just-in-time access, session monitoring, restricted management subnet and identity alerts |
| Compromised on-prem host pivots over the hybrid link into cloud VPC | Medium | High | Route filtering, inspection at both VPN endpoints, exact flow allowlists, no transitive broad trust, NIDS on transit, EDR and cloud flow logging |
| Zero-day malware evades signature-based detection | Medium | High | Behavioral EDR, isolated sandbox, application control, constrained egress, segmentation, rapid containment and recoverable immutable backups |
| Data exfiltration through compromised application or unusual outbound channel | Medium | High | Default-deny server egress, controlled proxy/DNS, data-tier isolation, flow/log analytics, DLP where appropriate, and incident response containment |
| Cloud firewall/security group misconfiguration exposes private service | Medium | High | No public IPs on private tiers, deny-by-default policies, configuration monitoring, change alerts, periodic access review, and cloud flow-log monitoring |

## 8. Implementation and validation checklist

1. Confirm asset inventory, data classification, application dependencies, required ports, and cloud-provider firewall semantics.
2. Allocate approved CIDRs and route only required prefixes; remove overlapping networks and unused routes.
3. Build zones and deny-by-default rules; peer review each exception and record owner, purpose, and expiry.
4. Enable WAF, IPS, EDR, email security, sandboxing, centralized logs, time synchronization, and sensor health alerts.
5. Validate permitted business flows and verify denied cross-zone flows, admin path restrictions, and absence of direct public access to private tiers.
6. Run safe vulnerability/configuration checks and approved detection simulations; confirm SIEM alerting and containment runbooks.
7. Review access/rules, sensor coverage, backups, and incident lessons at least quarterly and after material architecture changes.

## 9. Design limitations

This is a vendor-neutral design and does not replace provider-specific configuration review, threat modeling, privacy/legal review of inspection, or formal security testing. Actual rule syntax, TLS inspection, IPS prevention mode, data residency, and retention requirements depend on the chosen platforms and organization policy.
