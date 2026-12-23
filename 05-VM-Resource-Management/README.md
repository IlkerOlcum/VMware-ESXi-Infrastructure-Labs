# Lab 05 – VM Resource Management

## Objective
Increase virtual machine memory and verify the allocation inside the guest OS.

## Implementation
- Recorded the memory visible to Alpine Linux on LINUX-02 with `free -m`.
- Powered off the VM and increased its configured memory from 512 MB to 1024 MB in ESXi.
- Started the VM and verified the new allocation using `free -m` and `nproc`.

## Validation

| Metric | Before | After |
|---|---:|---:|
| Configured VM memory | 512 MB | 1024 MB |
| Guest-visible memory | 466 MiB | 970 MiB |
| Logical CPUs | — | 1 |

The guest-visible memory increased by 504 MiB. The amount is below the configured allocation because the kernel and virtual hardware reserve memory. CPU scaling was not demonstrated.

### Before
![Guest memory before resizing](evidence/memory-before.webp)

### After
![Guest memory after resizing](evidence/memory-after.webp)

## Business relevance
Resource right-sizing helps administrators respond to changing workload requirements. This lab verified capacity allocation, not an application performance improvement.
