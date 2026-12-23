# Lab 07 – MAC Spoofing Prevention

## Objective
Test the ESXi virtual switch's Layer 2 security policy by changing a guest's MAC address in an isolated lab.

## Configuration
PG-LAB-VLAN10 uses the vSwitch-LAB security policy, with MAC address changes and forged transmits set to Reject. [Port group security policy evidence](../02-Virtual-Network-Segmentation/evidence/isolated-vswitch.webp).

## Test
1. Confirmed normal ICMP connectivity from LINUX-02 to LINUX-01.
2. Changed the eth0 MAC address from 00:0c:29:42:17:9b to 02:11:22:33:44:55 inside the guest.
3. Brought eth0 back up and repeated the ping test.

## Results

| Test | Replies | Packet loss |
|---|---:|---:|
| Original MAC address | 2/2 | 0% |
| Modified MAC address | 0/4 | 100% |

The interface remained UP, but connectivity failed after the MAC change. This is consistent with the configured MAC security policies blocking unauthorized MAC changes and/or transmissions. The individual controls were not isolated from each other.

![Original and modified MAC address connectivity tests](evidence/mac-spoofing-test.webp)

## Business relevance
Hypervisor-level MAC security helps prevent unauthorized Layer 2 identities from communicating on virtual networks. The experiment demonstrates the blocking effect in this lab; it does not establish protection against every type of MAC spoofing attack.
