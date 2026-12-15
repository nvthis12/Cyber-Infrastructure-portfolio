# Self-Hosted Services

**Status:** Implemented

## Objective
Hosted containerized applications and managed persistent data and service migration.

## Technologies
Docker, Vaultwarden, Nginx Proxy Manager, Portainer

## Logical architecture
```text
Clients → reverse proxy → application containers → persistent storage
```

## Implementation approach
Define services and volumes; restrict administration; back up persistent data; validate services after migration.

## Validation and evidence
Container migration and self-hosted services reported operational.

## Security considerations
Protect vault data, admin interfaces and secrets. Verify backup restoration separately.

## Next validation exercise
Check service health, TLS, access controls and restore a test copy of persistent data.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.
