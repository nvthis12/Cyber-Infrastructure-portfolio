# Infrastructure recovery runbook

**Maturity:** Designed; recovery exercises planned.

| Scenario | Recovery approach | Validation |
| --- | --- | --- |
| Firewall storage failure | Install compatible software on replacement storage and restore encrypted configuration | Routing, DNS, DHCP, segmentation and remote access |
| Firewall hardware failure | Activate standby gateway using documented cabling and configuration | Critical service connectivity and policy checks |
| Core switch failure | Restore compatible configuration or translate settings to replacement hardware | Trunks, access ports, PoE and monitoring |

## Procedure

Preserve available evidence and configuration backups. Confirm compatible replacement hardware and software. Restore in a controlled window. Validate critical dependencies before returning services to normal. Retain original hardware or configuration where safe as rollback. Record actual recovery time and data loss during exercises rather than assuming targets were met.
