# TDR-0001: Dungeon Crafting Package Bootstrap Scope

## Summary

Bootstrap the dungeon-crafting package with dual-module outputs, baseline CI, access-state contracts, explicit authority and handoff metadata, docs, demo, and tests.

## Direction

The bootstrap should stop at authority-side access, prerequisite, handoff, and chaos-sealing boundary contracts.

## Eligibility validation

Access states and boundary responses validate the copied `eligible` field
before freezing the record. Only primitive booleans satisfy the contract.
The factories preserve the host's value without deriving it from the outcome.
