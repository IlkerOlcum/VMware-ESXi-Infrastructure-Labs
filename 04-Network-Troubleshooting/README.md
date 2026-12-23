# Lab 04 – Virtual NIC Troubleshooting

## Incident
Simulated loss of network connectivity by disconnecting the virtual NIC of LINUX-02.

## Diagnosis
The Linux command ip link showed eth0 administratively UP, but NO-CARRIER and operational state DOWN. The fault was at the virtual link rather than the IP configuration.

![Disconnected interface](evidence/no-carrier.webp)

## Resolution
Reconnected Network Adapter 1 in the ESXi Host Client without changing the IP address or VLAN.

## Validation
The interface returned to LOWER_UP and operational state UP. The subsequent ping test was stopped after three packets; all three received replies (0% packet loss).

![Link and connectivity restored](evidence/link-recovered.webp)

## Business relevance
Checking the guest link state and hypervisor NIC connection helps isolate connectivity incidents and avoid unnecessary configuration changes.
