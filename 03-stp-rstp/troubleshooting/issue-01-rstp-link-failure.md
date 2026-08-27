\# Issue 01 — Rapid-PVST+ Link Failure



\## Problem



The active root path on SW2 was manually disabled to simulate a link failure.



\## Detection



Before failure:



Gi0/1 = Root Forwarding  

Gi0/2 = Alternate Blocking



After Gi0/1 shutdown:



Gi0/2 = Root Forwarding



Root Path Cost changed from 4 to 8.



\## Root Cause



The direct link between SW2 and the Root Bridge became unavailable.



\## Resolution



Rapid-PVST+ automatically selected the redundant path through Gi0/2.



\## Recovery



Gi0/1 was restored with:



interface gigabitEthernet0/1

no shutdown



After reconvergence:



Gi0/1 = Root Forwarding  

Gi0/2 = Alternate Blocking



\## Result



Rapid-PVST+ successfully provided Layer 2 redundancy and automatic failover.

