# DNS Security

**Status:** Implemented; failover testing pending

## Objective
Deployed two DNS filtering instances for redundancy and visibility.

## Technologies
Pi-hole, DNS, rsyslog

## Logical architecture
```text
Clients → DNS filtering instances → upstream resolvers
```

## Implementation approach
Configure filtering and upstream resolution; distribute resolver addresses; forward logs; monitor availability.

## Validation and evidence
Two instances deployed; log forwarding observed. Automatic client failover behavior not formally documented.

## Security considerations
Avoid claiming strict primary/secondary behavior because clients may select either resolver.

## Next validation exercise
Test resolution and filtering with each resolver unavailable in turn.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.
