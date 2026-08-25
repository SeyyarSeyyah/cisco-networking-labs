# Lab 02 — DHCP, SSH & Port Security

**Status: Completed and Verified**

## Objective

Configure and verify DHCP, SSH remote management, and switch port security.

## Technologies

- DHCP
- SSH v2
- Local authentication
- Port Security
- Sticky MAC
- Security violation shutdown
- VLAN 10

## Topology

![Lab 02 Topology](topology/lab-02-topology.png)

## Devices

- Cisco 2911 Router
- Cisco 2960 Switch
- 2 PCs

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | Gi0/0 | 192.168.10.1/24 |
| SW1 | VLAN 10 | 192.168.10.2/24 |
| PC1 | DHCP | 192.168.10.100 |
| PC2 | DHCP | 192.168.10.101 |

## DHCP

R1 provides DHCP service for VLAN 10.

Verification:

```text
show ip dhcp pool
show ip dhcp binding