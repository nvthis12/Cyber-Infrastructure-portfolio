# Application Development

**Status:** Implemented; security review ongoing

## Objective
Built a lightweight gift-exchange application with participant exclusions and organizer controls.

## Technologies
Flask, SQLite, Waitress, Docker

## Logical architecture
```text
Browser → web application → SQLite database
```

## Implementation approach
Implement exchange and participant records; enforce exclusions; protect organizer actions; persist data; back up database.

## Validation and evidence
Application deployed and HTTP health checks performed; organizer authentication troubleshooting resolved.

## Security considerations
Use synthetic participant data in examples. Temporary public access is not a substitute for a production security review.

## Next validation exercise
Test valid draws, impossible exclusions, unauthorized organizer requests and backup restoration.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.
