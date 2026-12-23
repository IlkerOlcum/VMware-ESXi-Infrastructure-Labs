# Lab 02 – Virtual Network Segmentation

## Objective
Verify that virtual machines on the same VLAN can communicate and that separate VLANs isolate traffic without routing.

## Implementation
Created an isolated standard switch, vSwitch-LAB (MTU 1500, no uplink), with two port groups.

| Port group | VLAN ID |
|---|---:|
| PG-LAB-VLAN10 | 10 |
| PG-LAB-VLAN20 | 20 |

LINUX-01: 192.168.10.11/24; LINUX-02: 192.168.10.12/24. Both initially used VLAN 10. Static IPs were configured with Linux ip commands; no gateway was needed.

![Isolated switch](evidence/isolated-vswitch.webp)

![Port groups](evidence/port-groups.webp)

## Validation
Sent ICMP echo requests from LINUX-02 to LINUX-01. Kept their IP addresses unchanged and moved only LINUX-02 between port groups, isolating the Layer 2 variable.

| Test | Replies | Packet loss |
|---|---:|---:|
| Both VMs in VLAN 10 | 4/4 | 0% |
| LINUX-02 moved to VLAN 20 | 0/4 | 100% |
| LINUX-02 returned to VLAN 10 | 4/4 | 0% |

### Baseline
![Successful baseline ping](evidence/ping-baseline.webp)

### Isolation
![Failed ping after VLAN change](evidence/vlan-isolation.webp)

### Restoration
![Successful ping after returning to VLAN 10](evidence/ping-restored.webp)

## Business relevance
Correct VLAN assignment separates workloads and helps diagnose unexpected connectivity loss. No inter-VLAN routing was configured.
