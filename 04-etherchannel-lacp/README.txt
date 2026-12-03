# Lab 04 — EtherChannel / LACP

## Objective

Configure and verify Layer 2 EtherChannel using LACP
to provide link aggregation and network redundancy.

## Technologies

- EtherChannel
- LACP (IEEE 802.1AX)
- Active / Passive negotiation
- VLAN 10
- 802.1Q Trunking
- Link Aggregation
- Network Redundancy
- Automatic Failover

## Devices

- 2 x Cisco 2960-24TT
- 2 x PC

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.10.11 | 255.255.255.0 |
| PC2 | 192.168.10.12 | 255.255.255.0 |

## EtherChannel Configuration

- Port-channel: 1
- Protocol: LACP
- SW1 Mode: Active
- SW2 Mode: Passive
- Member Interfaces: Fa0/1, Fa0/2, Fa0/3
- Interface Mode: Trunk

## Verification Commands

show etherchannel summary
show interfaces trunk
show interfaces status
show vlan brief

## Failover Test

SW1 Fa0/1 was manually disabled to test
EtherChannel redundancy.

## Recovery Test

The disabled interface was restored.

All three physical interfaces returned to
the bundled (P) state on both switches.

## Repository Structure

04-etherchannel-lacp/
├── configs/
├── packet-tracer/
├── topology/
├── troubleshooting/
├── verification/
└── README.txt

## Result

LACP negotiation and EtherChannel aggregation
were successfully verified on both switches.

All three physical interfaces were successfully
bundled into Port-channel 1.