\# STP Scenario



\## Objective



Verify classic Spanning Tree Protocol behavior in a redundant Layer 2 topology.



\## Topology



Three switches were connected in a triangle to create a redundant Layer 2 path.



\## Result



\- SW3 was automatically elected as the Root Bridge.

\- SW1 Gi0/1 entered the Alternate/Blocking state.

\- Redundant Layer 2 paths were successfully controlled by STP.

\- Loop prevention was verified.



\## Verification



The following command was used:



show spanning-tree vlan 10

