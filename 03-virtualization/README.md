# Virtualization Infrastructure

**Status:** Implemented

## Objective
Operated multiple virtualization hosts and migrated workloads between them.

## Technologies
Proxmox VE, KVM, LXC, VirtIO

## Logical architecture
```text
Physical hosts → hypervisors → VMs and containers → application services
```

## Implementation approach
Allocate compute and storage; configure virtual networking; snapshot before migration; move workload; verify service availability.

## Validation and evidence
A container hosting services was migrated between hosts. A Windows P2V conversion was performed; remote desktop limitations were identified.

## Security considerations
Snapshots are not independent backups. Protect management interfaces and maintain recoverable copies.

## Next validation exercise
Record workload health before and after migration; verify storage, networking and application access.

## Evidence policy
This is a sanitized personal lab case study. Live configurations, credentials, customer data and screenshots containing sensitive information are excluded. Reported observations are based on project history, not an independent audit.


## Visual evidence

### Proxmox virtualization infrastructure

![Proxmox virtualization infrastructure](../virtualization.png)

Sanitized point-in-time homelab screenshot.
