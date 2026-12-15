# Infrastructure Automation

**Status:** Selected workflows operational

## Objective
Implemented event enrichment and notification workflows and used scripts to maintain lab services.

## Technologies
n8n, Python, Ansible

## Logical architecture
```text
Event → workflow → enrichment → decision → notification
```

## Implementation approach
Normalize event fields; enrich indicators; apply risk criteria; deduplicate notifications; retain diagnostic logs.

## Validation and evidence
Geographic enrichment and action-required workflows were active; high-priority notification observed.

## Security considerations
Protect tokens and treat external enrichment data as untrusted. Use bounded retries and rate limits.

## Next validation exercise
Replay synthetic events, including duplicates and missing fields; confirm expected outcomes.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.


## Visual evidence

### Actionable notification delivery workflow

![Actionable notification delivery workflow](../notification-workflow.png)

Sanitized point-in-time homelab screenshot.
