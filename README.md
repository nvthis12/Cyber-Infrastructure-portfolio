# Cybersecurity & Infrastructure Engineering Portfolio

A professional portfolio of hands-on cybersecurity, infrastructure engineering, network security, virtualization, automation and disaster recovery projects in a personal lab environment.

## Featured project

[Security Operations Center](01-security-operations-center/README.md) — passive network intrusion detection, centralized logging, event enrichment, investigation dashboards and risk-based notifications.

## Project index

| Project | Technologies | Status |
| --- | --- | --- |
| [Security Operations Center](01-security-operations-center/README.md) | Suricata, Grafana, Loki, Alloy, n8n, Python | Operational lab; alert delivery observed |
| [Network Security](02-network-security/README.md) | pfSense, Cisco SG350, VLANs, pfBlockerNG | Implemented; failover pending |
| [Virtualization Infrastructure](03-virtualization/README.md) | Proxmox VE, KVM, LXC, VirtIO | Implemented |
| [Disaster Recovery](04-disaster-recovery/README.md) | pfSense, Proxmox, configuration backups | Recovery plans drafted; full drills pending |
| [Secure Remote Access](05-secure-remote-access/README.md) | WireGuard, pfSense, routing | Implemented and connectivity tested |
| [Infrastructure Monitoring](06-infrastructure-monitoring/README.md) | LibreNMS, SNMP, Grafana, syslog | Implemented; coverage evolving |
| [Infrastructure Automation](07-automation/README.md) | n8n, Python, Ansible | Selected workflows operational |
| [DNS Security](08-dns-security/README.md) | Pi-hole, DNS, rsyslog | Implemented; failover testing pending |
| [Self-Hosted Services](09-self-hosted-services/README.md) | Docker, Vaultwarden, Nginx Proxy Manager, Portainer | Implemented |
| [Application Development](10-application-development/README.md) | Flask, SQLite, Waitress, Docker | Implemented; security review ongoing |

## Engineering approach

- Design around security, availability and recoverability.
- Document implementation decisions and troubleshooting outcomes.
- Validate changes and retain rollback options.
- Distinguish observed results from planned improvements.

## Scope and privacy

All projects describe personal lab work. No employer or customer configurations, credentials, live network addresses or private data are included. Diagrams are logical representations, not exact production topology. Project documentation is continuously refined as evidence and testing become available.
