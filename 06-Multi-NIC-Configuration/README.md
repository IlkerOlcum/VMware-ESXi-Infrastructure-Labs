# Lab 06 – Multi-NIC Configuration

## Objective
Connect a virtual machine to two separate networks using independent virtual network adapters.

## Implementation
Added a second vNIC to LINUX-02 and assigned it to PG-LAB-VLAN20. The original vNIC remained on PG-LAB-VLAN10.

| Interface | Port group | IP address |
|---|---|---|
| eth0 | PG-LAB-VLAN10 | 192.168.10.12/24 |
| eth1 | PG-LAB-VLAN20 | 192.168.20.12/24 |

Configured the guest interfaces:

```bash
ip link set eth0 up
ip link set eth1 up
ip addr add 192.168.10.12/24 dev eth0
ip addr add 192.168.20.12/24 dev eth1
```

## Validation
Both adapters were detected by `ip link`. The output of `ip addr` confirmed distinct MAC addresses, the assigned IPv4 addresses and operational state UP with LOWER_UP for both interfaces.

![Two adapters detected](evidence/adapter-detection.webp)

![Both interfaces configured and up](evidence/interface-addresses.webp)

## Business relevance
Multi-NIC configurations can separate application, management or other workload traffic. This lab verified adapter provisioning and guest link/IP configuration, not inter-VLAN routing or end-to-end connectivity on VLAN 20.
