# Lab 01 — VLAN & Inter-VLAN Routing

## Overview

This lab demonstrates the implementation and verification of VLAN segmentation and Inter-VLAN Routing using Cisco IOS in Cisco Packet Tracer.

The topology uses a Router-on-a-Stick architecture to provide Layer 3 communication between multiple VLANs over a single physical router interface.

The lab also includes Layer 2 trunking, access port configuration, native VLAN configuration, connectivity verification, and troubleshooting documentation.

---

## Objectives

* Create and configure multiple VLANs.
* Configure access ports for endpoint devices.
* Configure 802.1Q trunk links.
* Implement Router-on-a-Stick Inter-VLAN Routing.
* Configure router subinterfaces for multiple VLANs.
* Configure a dedicated native VLAN.
* Verify Layer 2 and Layer 3 connectivity.
* Troubleshoot VLAN and trunk-related connectivity issues.
* Document the complete network configuration and verification process.

---

## Topology

![Lab 01 Topology](topology/lab-01-topology.png)

---

## Network Topology

```text
                         R1
                    Cisco 2911
                 Router-on-a-Stick
                         |
                    G0/0 ↕ G0/1
                         |
                        SW1
                   Cisco 2960
                    /      \
                 F0/1       G0/2
                  |           |
               PC-MGMT       |
              VLAN 10        |
                              |
                             SW2
                        Cisco 2960
                       /     |     \
                    F0/1   F0/2   F0/3
                     |       |       |
                   USER1   USER2   SERVER
                  VLAN 20  VLAN 20  VLAN 30
```

---

## Devices

| Device    | Model            | Role                         |
| --------- | ---------------- | ---------------------------- |
| R1        | Cisco 2911       | Router / Inter-VLAN Routing  |
| SW1       | Cisco 2960-24TT  | Distribution / Access Switch |
| SW2       | Cisco 2960-24TT  | Access Switch                |
| PC-MGMT   | Packet Tracer PC | Management Host              |
| PC-USER1  | Packet Tracer PC | User Host                    |
| PC-USER2  | Packet Tracer PC | User Host                    |
| PC-SERVER | Packet Tracer PC | Server Host                  |

---

## VLAN and IP Addressing

| VLAN | Name          | Network         | Gateway      |
| ---: | ------------- | --------------- | ------------ |
|   10 | MANAGEMENT    | 192.168.10.0/24 | 192.168.10.1 |
|   20 | USERS         | 192.168.20.0/24 | 192.168.20.1 |
|   30 | SERVERS       | 192.168.30.0/24 | 192.168.30.1 |
|  999 | NATIVE_UNUSED | N/A             | N/A          |

### Endpoint Addressing

| Device    | VLAN | IP Address       | Default Gateway |
| --------- | ---: | ---------------- | --------------- |
| PC-MGMT   |   10 | 192.168.10.10/24 | 192.168.10.1    |
| PC-USER1  |   20 | 192.168.20.10/24 | 192.168.20.1    |
| PC-USER2  |   20 | 192.168.20.11/24 | 192.168.20.1    |
| PC-SERVER |   30 | 192.168.30.10/24 | 192.168.30.1    |

---

## Router-on-a-Stick Configuration

R1 uses a single physical interface:

```text
GigabitEthernet0/0
```

with multiple 802.1Q subinterfaces:

```text
GigabitEthernet0/0.10 → VLAN 10 → 192.168.10.1/24
GigabitEthernet0/0.20 → VLAN 20 → 192.168.20.1/24
GigabitEthernet0/0.30 → VLAN 30 → 192.168.30.1/24
```

Each subinterface acts as the default gateway for its corresponding VLAN.

---

## Trunk Configuration

The following links operate as 802.1Q trunks:

```text
R1 G0/0 ↔ SW1 G0/1
SW1 G0/2 ↔ SW2 G0/2
```

The trunks carry:

```text
VLAN 10
VLAN 20
VLAN 30
```

Native VLAN:

```text
VLAN 999
```

---

## Access Port Configuration

### SW1

```text
Fa0/1 → VLAN 10 → PC-MGMT
```

### SW2

```text
Fa0/1 → VLAN 20 → PC-USER1
Fa0/2 → VLAN 20 → PC-USER2
Fa0/3 → VLAN 30 → PC-SERVER
```

---

## Verification

The configuration was verified using Cisco IOS operational commands.

### Router Verification

```text
show ip interface brief
```

Purpose:

* Verify router interface status.
* Verify subinterface IP addresses.
* Verify Layer 3 interface state.

### Switch VLAN Verification

```text
show vlan brief
```

Purpose:

* Verify VLAN existence.
* Verify access port assignments.

### Switch Trunk Verification

```text
show interfaces trunk
```

Purpose:

* Verify trunk status.
* Verify native VLAN.
* Verify allowed VLANs.

### Connectivity Verification

Connectivity was tested from PC-MGMT to:

```text
192.168.10.1
192.168.20.1
192.168.30.1
192.168.20.10
192.168.30.10
```

All final connectivity tests completed successfully.

Detailed command output is available in the `verification/` directory.

---

## Troubleshooting

During the initial implementation, PC-MGMT was unable to reach the network gateway.

The troubleshooting process included:

1. Verifying host IP configuration.
2. Checking R1 interface status.
3. Checking VLAN assignments.
4. Checking trunk configuration.
5. Verifying VLANs allowed across trunk links.
6. Correcting the Layer 2 configuration.
7. Re-testing end-to-end connectivity.

The complete troubleshooting case is documented here:

[Issue 01 — Inter-VLAN Connectivity](troubleshooting/issue-01-inter-vlan-connectivity.md)

---

## Repository Contents

### Packet Tracer

[Lab 01 Packet Tracer File](packet-tracer/lab-01-router-on-a-stick.pkt)

### Topology

[Lab 01 Topology](topology/lab-01-topology.png)

### Configurations

* [R1 Configuration](configs/R1.txt)
* [SW1 Configuration](configs/SW1.txt)
* [SW2 Configuration](configs/SW2.txt)

### Verification

* [R1 Interface Verification](verification/show-ip-interface-brief-R1.txt)
* [SW1 Trunk Verification](verification/show-interfaces-trunk-SW1.txt)
* [SW2 Trunk Verification](verification/show-interfaces-trunk-SW2.txt)
* [SW1 VLAN Verification](verification/show-vlan-brief-SW1.txt)
* [SW2 VLAN Verification](verification/show-vlan-brief-SW2.txt)
* [Connectivity Tests](verification/ping-tests.txt)

### Troubleshooting

* [Inter-VLAN Connectivity Troubleshooting](troubleshooting/issue-01-inter-vlan-connectivity.md)

---

## Skills Demonstrated

This lab demonstrates practical experience with:

* Cisco IOS
* VLAN configuration
* VLAN segmentation
* 802.1Q trunking
* Router-on-a-Stick
* Inter-VLAN Routing
* Access port configuration
* Native VLAN configuration
* IP addressing
* Default gateway configuration
* Layer 2 troubleshooting
* Layer 3 troubleshooting
* Connectivity verification
* Cisco IOS show commands
* Network documentation
* Packet Tracer-based network simulation

---

## Lab Status

**Status: Completed and Verified**

The final topology was tested after configuration changes and confirmed to provide connectivity between the configured VLANs.

---

## Environment

**Simulation Platform:** Cisco Packet Tracer

**Cisco IOS:** Packet Tracer device IOS

**Lab Type:** Network Engineering / Switching & Routing Practice
