\# Rapid-PVST+ Scenario



\## Objective



Verify Rapid-PVST+ operation and topology reconvergence after a link failure.



\## Configuration



SW1 was manually configured as the Root Bridge for VLAN 10.



Rapid-PVST+ was enabled on all switches.



\## Normal State



\- SW1: Root Bridge

\- SW2 Gi0/1: Root Forwarding

\- SW2 Gi0/2: Alternate Blocking



\## Failover Test



SW2 Gi0/1 was manually shut down.



Rapid-PVST+ recalculated the topology and SW2 Gi0/2 became the new Root Forwarding port.



\## Recovery Test



After Gi0/1 was restored:



\- Gi0/1 returned to Root Forwarding

\- Gi0/2 returned to Alternate Blocking



The failover and recovery process was successfully verified.

