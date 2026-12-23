# Lab 01 – ESXi Deployment

## Objective
Provision a small virtualization host and manage virtual machines remotely.

## Implementation
- Installed ESXi 8.0 Update 3 inside VMware Workstation (4 vCPUs, 8 GB RAM).
- Accessed the ESXi Host Client using the management IP.
- Created an ISO directory in datastore1 and uploaded the Alpine Linux virtual ISO.
- Provisioned two lightweight Linux VMs. Used EFI with Secure Boot disabled for the isolated lab after resolving a boot issue.

## Validation
The Host Client showed a healthy host, and Alpine booted successfully to its login prompt. The earlier red warning in the boot screenshot refers to a failed firmware-change attempt, not the successful boot shown in the console.

![ESXi host dashboard](evidence/host-dashboard.webp)

![Alpine boot console](evidence/alpine-boot.webp)

## Business relevance
Centralized provisioning and remote administration help IT teams manage multiple workloads on one host. This deployment was a nested home lab, not a production installation.
