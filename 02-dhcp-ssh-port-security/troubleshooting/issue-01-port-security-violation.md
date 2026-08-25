# Issue 01 — Port Security Violation

## Problem

A different device was connected to SW1 Fa0/2.

## Detection

Port security detected a different MAC address and shut down the port.

## Verification

Command:

show port-security interface fa0/2

Result:

Port Status: Secure-shutdown
Security Violation Count: 1

Command:

show interfaces fa0/2 status

Result:

Status: err-disabled

## Root Cause

A different MAC address was detected on a port configured with sticky MAC and maximum 1 MAC address.

## Resolution

The interface was recovered with:

interface fa0/2
shutdown
no shutdown

## Final Result

Fa0/2 returned to connected state and port security remained enabled.