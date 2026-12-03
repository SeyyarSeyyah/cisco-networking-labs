# Cisco Networking Labs

A hands-on Cisco networking portfolio built with **Cisco Packet Tracer**.

This repository documents practical networking labs covering Layer 2 switching, Layer 3 routing, network security, routing protocols, troubleshooting, and enterprise network design.

The goal of this repository is to demonstrate practical understanding of Cisco networking concepts through **configuration, verification, troubleshooting, and technical documentation**.

---

## Lab Roadmap

| # | Lab | Main Topics | Status |
|---:|---|---|---|
| 01 | [VLAN & Inter-VLAN Routing](01-vlan-inter-vlan-routing/) | VLAN, 802.1Q, Trunking, Router-on-a-Stick | Completed |
| 02 | DHCP, SSH & Port Security | DHCP, SSH, Switch Security | Completed |
| 03 | STP / RSTP | Spanning Tree, Root Bridge, Port Roles | Completed |
| 04 | EtherChannel / LACP | Link Aggregation, LACP | Completed |
| 05 | OSPF Single Area | OSPF, Routing Tables, Adjacencies | Planned |
| 06 | Access Control Lists | Standard & Extended ACL | Planned |
| 07 | NAT / PAT | NAT, PAT, Overload | Planned |
| 08 | Network Troubleshooting | Layer 1/2/3 Troubleshooting | Planned |
| 09 | Multi-Site OSPF | Multi-Area / Multi-Site Routing | Planned |
| 10 | Enterprise Network Project | Integrated Network Design | Planned |

---

## Lab 01 — VLAN & Inter-VLAN Routing

**Status: Completed and Verified**

The first completed lab implements a Router-on-a-Stick architecture using multiple VLANs and 802.1Q trunking.

### Implemented Technologies

- VLAN segmentation
- 802.1Q trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- Access ports
- Native VLAN
- IP addressing
- Default gateways
- Cisco IOS verification commands
- Layer 2 / Layer 3 troubleshooting

### VLANs

| VLAN | Name | Network | Gateway |
|---:|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | USERS | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.1 |
| 999 | NATIVE_UNUSED | — | — |

### Lab Components

- Cisco 2911 Router
- Cisco 2960 Switch x2
- Packet Tracer PCs
- Router-on-a-Stick topology

### Verification

The final configuration was verified using:

```text
show ip interface brief
show vlan brief
show interfaces trunk
ping