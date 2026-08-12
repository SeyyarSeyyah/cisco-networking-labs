\# Troubleshooting Case 01 — Inter-VLAN Connectivity



\## Problem



PC-MGMT was initially unable to reach its default gateway:



```text

192.168.10.1

```



The PC was configured with:



```text

IP Address:      192.168.10.10

Subnet Mask:     255.255.255.0

Default Gateway: 192.168.10.1

```



The expected behavior was successful connectivity between VLAN 10, VLAN 20 and VLAN 30.



\## Initial Symptoms



The initial ping from PC-MGMT to the VLAN 10 gateway failed:



```text

PC-MGMT → 192.168.10.1

Request timed out.

```



At the same time, R1 reported the following interface states:



```text

GigabitEthernet0/0       up/up

GigabitEthernet0/0.10    192.168.10.1    up/up

GigabitEthernet0/0.20    192.168.20.1    up/up

GigabitEthernet0/0.30    192.168.30.1    up/up

```



This indicated that the Layer 3 subinterfaces were operational.



\## Investigation



The following verification commands were used:



```text

show ip interface brief

show vlan brief

show interfaces trunk

```



The investigation focused on the Layer 2 path between R1 and SW1.



The R1-to-SW1 link must operate as an 802.1Q trunk because multiple VLANs are transported through the same physical interface.



The relevant trunk configuration was verified and corrected on SW1.



\## Root Cause



The issue was related to the Layer 2 trunk configuration between R1 and SW1.



The router subinterfaces were correctly configured, but the switch-side trunk configuration was not initially providing the required VLAN tagging/transport behavior.



\## Resolution



SW1's interface toward R1 was configured as an 802.1Q trunk:



```text

interface GigabitEthernet0/1

&#x20;description TRUNK\_TO\_R1

&#x20;switchport mode trunk

&#x20;switchport trunk native vlan 999

&#x20;switchport trunk allowed vlan 10,20,30

&#x20;no shutdown

```



The native VLAN was configured consistently on the trunk:



```text

Native VLAN: 999

```



The required VLANs were explicitly allowed:



```text

10,20,30

```



\## Verification After Fix



After correcting the trunk configuration, connectivity was re-tested.



\### VLAN 10 Gateway



```text

PC-MGMT → 192.168.10.1

PASS

```



\### VLAN 20 Gateway



```text

PC-MGMT → 192.168.20.1

PASS

```



\### VLAN 30 Gateway



```text

PC-MGMT → 192.168.30.1

PASS

```



\### VLAN 20 Host



```text

PC-MGMT → 192.168.20.10

PASS

```



\### VLAN 30 Server



```text

PC-MGMT → 192.168.30.10

PASS

```



\## Final Result



Inter-VLAN routing was successfully restored and verified.



The final topology provides connectivity between:



```text

VLAN 10 — MANAGEMENT

&#x20;       ↕

VLAN 20 — USERS

&#x20;       ↕

VLAN 30 — SERVERS

```



\## Troubleshooting Methodology



The issue was approached using a layered troubleshooting methodology:



1\. Verify the host IP configuration.

2\. Test connectivity to the local default gateway.

3\. Verify router interface states.

4\. Verify VLAN existence and port assignments.

5\. Verify trunk configuration.

6\. Check VLANs allowed across the trunk.

7\. Correct the Layer 2 configuration.

8\. Re-test Layer 3 connectivity.



\## Commands Used



```text

show ip interface brief

show vlan brief

show interfaces trunk

ping

```



\## Lessons Learned



A functional Router-on-a-Stick configuration depends on both Layer 3 subinterfaces and the Layer 2 trunk carrying the corresponding VLANs.



An `up/up` router subinterface alone does not guarantee end-to-end connectivity. The complete Layer 2 path must also be verified.



