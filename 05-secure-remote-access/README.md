# Secure Remote Access

**Status:** Implemented and connectivity tested

## Objective
Configured remote access and diagnosed a tunnel that established a handshake without LAN reachability.

## Technologies
WireGuard, pfSense, routing

## Logical architecture
```text
Remote peer → encrypted tunnel → firewall policy → authorized lab networks
```

## Implementation approach
Configure peer keys and tunnel addressing; define AllowedIPs; assign firewall rules; test routes and destination access.

## Validation and evidence
Handshake and LAN connectivity were reported working after addressing correction.

## Security considerations
Never publish private keys, endpoint addresses or actual peer configurations.

## Next validation exercise
Verify handshake, route selection, allowed destinations and denied access from an external network.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.
