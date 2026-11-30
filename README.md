# Hybrid Cloud Layered Defense Blueprint

A practical, vendor-neutral reference design for a simulated enterprise spanning an on-premises network and a cloud VPC. The CIDRs, ports, and risk ratings are illustrative; replace them with approved values before deployment.

## Files

- `blueprint.md` — architecture, firewall policy, IDS/IPS, malware controls, response flow, and risk assessment.
- `topology.drawio` — editable network diagram. Open or import it at [app.diagrams.net](https://app.diagrams.net/).

## GitHub use

Upload the contents of this folder to a new GitHub repository, or upload the ZIP archive as a repository starter. GitHub will render `blueprint.md` automatically.

## Scope and assumptions

The design assumes a small enterprise with internet-facing web services, corporate users, a site-to-site VPN or private link to a cloud VPC, and centralized security monitoring. It describes target controls rather than executable vendor-specific configuration. Enforce deny-by-default rules, document approved exceptions, and validate rules against the actual application dependency map.
