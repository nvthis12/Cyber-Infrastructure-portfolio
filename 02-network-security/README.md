# Network Security

**Status:** Implemented; failover pending

## Objective
Migrated the lab gateway to pfSense and maintained segmented network access.

## Technologies
pfSense, Cisco SG350, VLANs, pfBlockerNG

## Logical architecture
```text
Internet → firewall → managed switch → segmented networks
```

## Implementation approach
Document interface assignments; configure VLAN trunks and access ports; define firewall policy; validate DHCP and DNS per segment.

## Validation and evidence
Gateway migration and WireGuard connectivity reported working. Automatic cellular failover remains unresolved.

## Security considerations
Use least-privilege rules and restrict management access. Do not expose live rules or addressing in public documentation.

## Next validation exercise
Test allowed and denied inter-VLAN flows, internet access and management reachability. Export a sanitized test matrix.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.
