# VMware ESXi Infrastructure Labs

Hands-on virtualization and network administration in an isolated home lab. Seven practical labs demonstrate ESXi deployment, virtual networking, recovery, troubleshooting, resource management, multi-NIC configuration and Layer 2 security.

## Environment

- Windows host running VMware Workstation; nested VMware ESXi 8.0 Update 3
- ESXi: 4 vCPUs, 8 GB RAM, local VMFS datastore
- Two Alpine Linux live VMs: initially 1 vCPU, 512 MB RAM and a 4 GB virtual disk each; LINUX-02 memory later increased to 1024 MB
- Management on vSwitch0; isolated lab traffic on vSwitch-LAB with no physical uplink

## Labs

| Lab | Focus | Observed outcome |
|---|---|---|
| [01 – ESXi Deployment](01-ESXi-Deployment/) | Host Client, datastore, VM provisioning | Host reachable; guests booted |
| [02 – Virtual Network Segmentation](02-Virtual-Network-Segmentation/) | vSwitch, port groups, VLANs | 0% → 100% → 0% packet loss |
| [03 – Snapshot Recovery](03-Snapshot-Recovery/) | Memory snapshot and rollback | Deleted test file restored |
| [04 – Network Troubleshooting](04-Network-Troubleshooting/) | Virtual NIC fault isolation | Link restored; 3/3 replies |
| [05 – VM Resource Management](05-VM-Resource-Management/) | Memory resizing | Guest memory 466 → 970 MiB |
| [06 – Multi-NIC Configuration](06-Multi-NIC-Configuration/) | Dual vNICs on separate VLANs | Both interfaces UP with distinct IPs |
| [07 – MAC Spoofing Prevention](07-MAC-Spoofing-Prevention/) | vSwitch Layer 2 security | 0% → 100% packet loss after MAC change |

## Lab topology

```text
Windows host
  └── VMware Workstation
      └── ESXi 8 host
          ├── vSwitch0 ── vmnic0 ── Workstation NAT
          │   └── Management Network
          └── vSwitch-LAB (no uplink)
              ├── PG-LAB-VLAN10 ── LINUX-01 (.11), LINUX-02 (.12)
              └── PG-LAB-VLAN20 ── isolation test; LINUX-02 eth1 (Lab 06)
                  Lab subnets: 192.168.10.0/24 and 192.168.20.0/24
```

All results are from a personal lab, not a production environment. The Linux guests ran from live ISOs; their in-memory configuration is not persistent across a normal reboot. Screenshots are included in each lab.
