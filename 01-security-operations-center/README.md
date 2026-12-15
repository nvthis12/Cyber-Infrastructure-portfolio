# Security Operations Center

**Status:** Operational lab; alert delivery observed

## Objective
Built a monitoring pipeline combining mirrored network traffic, IDS alerts, centralized syslog, geographic enrichment and risk-based notifications.

## Technologies
Suricata, Grafana, Loki, Alloy, n8n, Python

## Logical architecture
```text
Mirrored traffic → IDS → event processing → enrichment → investigation dashboard / notifications
```

## Implementation approach
Configure passive traffic capture; collect IDS events and syslog; correlate events; enrich external indicators; route high-priority alerts to notification workflow.

## Validation and evidence
Observed IDS events, rejected SSH logs and a high-priority Telegram notification. End-to-end log ingestion failure notification testing remains pending.

## Security considerations
Passive IDS alerts do not prove compromise or blocking. Treat AI output as advisory; verify against packet and host evidence.

## Next validation exercise
Generate a controlled benign test event and trace it through collection, enrichment and notification. Record timestamps and screenshots.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.


## Visual evidence

### Geographic event enrichment

![Geographic event enrichment](../geographic-events.png)

Sanitized point-in-time homelab screenshot.

### Security event feed

![Security event feed](../event-feed.png)

Sanitized point-in-time homelab screenshot.

### SOC monitoring dashboard

![SOC monitoring dashboard](../soc-monitoring.png)

Sanitized point-in-time homelab screenshot.

### Local AI investigation center

![Local AI investigation center](../ai-investigation.png)

Sanitized point-in-time homelab screenshot.
