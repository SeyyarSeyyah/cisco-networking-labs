# Lab 03 — STP, Rapid-PVST+ & MSTP

**Status: Completed and Verified**

## Objective

Demonstrate Layer 2 loop prevention, root bridge election, redundancy, failover, and spanning-tree design concepts.

## Scenarios

### 01 — STP

Classic Spanning Tree Protocol was tested in a redundant Layer 2 topology.

Verified:

- Automatic Root Bridge election
- Root Port selection
- Designated Port selection
- Alternate / Blocking port behavior
- Layer 2 loop prevention

Directory:

```text
01-stp/
02 — Rapid-PVST+

Rapid-PVST+ was tested using the same redundant topology.

SW1 was manually configured as the Root Bridge for VLAN 10.

Verified:

Rapid-PVST+ operation
Root Bridge control
Alternate path selection
Link failure
Automatic failover
Topology reconvergence
Link recovery

Directory:

02-rapid-pvst/
03 — MSTP Reference

MSTP was planned as an additional spanning-tree scenario.

The switch models available in the current Packet Tracer environment did not support MSTP configuration.

For this reason, MSTP is included as a design and configuration reference rather than a simulated topology.

Reference design:

MST Instance 1 → VLAN 10,20
MST Instance 2 → VLAN 30,40
SW1 → Root for MST Instance 1
SW2 → Root for MST Instance 2

Directory:

03-mstp-reference/
Topology

The STP and Rapid-PVST+ scenarios use three switches connected in a triangle, creating redundant Layer 2 paths.

        SW1
       /   \
      /     \
    SW2-----SW3

Each switch also has one connected client PC in VLAN 10.

Technologies
IEEE 802.1D STP
Rapid-PVST+
Root Bridge election
Root Port
Designated Port
Alternate / Blocking Port
VLAN 10
802.1Q Trunking
Layer 2 redundancy
Failover and reconvergence
MSTP design concepts
Troubleshooting

A link failure was simulated on SW2.

The active Root Port was disabled and Rapid-PVST+ automatically activated the redundant path.

The troubleshooting process is documented in:

troubleshooting/issue-01-rstp-link-failure.md
Repository Structure
03-stp-rstp/
├── README.md
├── 01-stp/
│   ├── README.md
│   ├── configs/
│   ├── topology/
│   └── verification/
├── 02-rapid-pvst/
│   ├── README.md
│   ├── configs/
│   ├── topology/
│   └── verification/
├── 03-mstp-reference/
│   ├── README.md
│   └── example-config.txt
└── troubleshooting/
    └── issue-01-rstp-link-failure.md
Result

The lab successfully demonstrates the behavior of STP and Rapid-PVST+ in redundant Layer 2 networks, including root bridge selection, loop prevention, failover, and topology reconvergence.

MSTP is included as a documented design reference due to Packet Tracer platform limitations.