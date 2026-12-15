# Infrastructure Monitoring

**Status:** Implemented; coverage evolving

## Objective
Integrated network monitoring and centralized operational logs.

## Technologies
LibreNMS, SNMP, Grafana, syslog

## Logical architecture
```text
Network devices → SNMP / syslog collectors → dashboards
```

## Implementation approach
Configure restricted monitoring access; add devices; check time synchronization; build dashboards and health checks.

## Validation and evidence
Switch logs and dashboard data were observed; monitoring coverage and alert delivery require continued verification.

## Security considerations
Restrict SNMP access; prefer authenticated encrypted SNMP where supported.

## Next validation exercise
Test polling, log timestamps and a controlled monitoring outage.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.


## Visual evidence

### LibreNMS firewall monitoring

![LibreNMS firewall monitoring](../infrastructure-monitoring.png)

Sanitized point-in-time homelab screenshot.
