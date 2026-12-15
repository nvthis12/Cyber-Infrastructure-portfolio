# AI-Augmented Security Operations & Threat Intelligence Platform

## Logical architecture

```mermaid
flowchart LR
 A[Mirrored network traffic] --> B[Suricata IDS]
 C[Network and DNS logs] --> D[Alloy]
 D --> E[Loki]
 B --> F[Event processing]
 F --> G[Geographic enrichment]
 F --> H[Local Qwen3 inference]
 G --> I[Investigation dashboard]
 H --> I
 E --> J[Grafana]
 F --> K[Actionable notification queue]
 K --> L[n8n]
 L --> M[Telegram]
 M --> N[Delivery verification]
 N --> O[Acknowledge delivery]
```

Logical representation; no live topology or addresses.

## Observed dashboard evidence

A captured geographic dashboard showed 246 observed events across 23 countries in a 24-hour window. The AI investigation dashboard displayed 500 assessments, zero pending and zero last-run errors at capture time. These are point-in-time interface observations, not accuracy or availability benchmarks.

## Investigation workflow

Review the original detection, correlate independent telemetry, inspect relevant flows and host evidence, and determine whether escalation is warranted. AI output is advisory; a signature match or model assessment does not establish compromise.

## Automation design

The notification workflow runs every minute, claims queued notifications, filters actionable events, sends a message, verifies delivery and acknowledges the notification. Test duplicate events and delivery failures before asserting reliability guarantees.

## Evidence boundary

Screenshots are withheld from this release until safe binary publication is available.
