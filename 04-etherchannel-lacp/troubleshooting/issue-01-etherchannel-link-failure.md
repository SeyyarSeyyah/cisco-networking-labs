# Issue 01 — EtherChannel Link Failure

## Problem

A physical link failure was simulated by shutting down
SW1 Fa0/1.

## Normal State

- Port-channel 1: SU
- Fa0/1: Bundled
- Fa0/2: Bundled
- Fa0/3: Bundled

## Failure Simulation

interface fastEthernet0/1
 shutdown

## Detection

show etherchannel summary

## Root Cause

One physical member link of the EtherChannel
was administratively disabled.

## Failover

Port-channel 1 remained operational using
Fa0/2 and Fa0/3.

Network connectivity was maintained.

## Recovery

interface fastEthernet0/1
 no shutdown

## Verification

show etherchannel summary

All three physical interfaces returned to
the bundled (P) state.

## Result

LACP successfully maintained redundancy
during a single physical link failure.

The failed link was successfully restored.