# Disaster Recovery

**Status:** Recovery plans drafted; full drills pending

## Objective
Developed recovery scenarios for firewall storage failure, firewall hardware failure and core switch failure.

## Technologies
pfSense, Proxmox, configuration backups

## Logical architecture
```text
Configuration exports + backups → replacement hardware → restore → validation
```

## Implementation approach
Export encrypted configurations; retain compatible installers; document dependencies; prepare standby hardware; restore and test in isolation.

## Validation and evidence
Recovery scenarios are documented; no claim of completed full recovery drills.

## Security considerations
Keep credentials and backups offline and protected. Record actual recovery times only after testing.

## Next validation exercise
Conduct a spare-disk restore and document elapsed time, service checks and rollback results.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.
