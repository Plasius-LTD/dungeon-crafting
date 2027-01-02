# TDR-0001: Dungeon Crafting Package Bootstrap Scope

## Summary

Bootstrap the dungeon-crafting package with dual-module outputs, baseline CI, access-state contracts, explicit authority and handoff metadata, docs, demo, and tests.

## Direction

The bootstrap should stop at authority-side access, prerequisite, handoff, and chaos-sealing boundary contracts.

## Eligibility validation

Access states and boundary responses validate the copied `eligible` field
before freezing the record. Only primitive booleans satisfy the contract.
The factories preserve the host's value without deriving it from the outcome.


## Prerequisite, guidance and minimization boundary

The DIS prerequisite is an explicit boolean, never a truthiness test. An
ineligible/false state and all declared seal clearances remain valid projections.
Guidance uses only the package's declared authority owner, current feature-flag
identifier, source and readiness vocabulary. The namespace migration remains a
separate tracked change. Project the three affected DTOs by selecting their own
declared fields, reading each once before validation and freezing the projection.
Do not forward undeclared upstream profile metadata, even when it is present on
a structurally typed object. These checks validate only the existing contract;
the authenticated host still determines DIS, clearance, eligibility, current
mandate, and all world effects. No new lore, entitlement, spending, stage or
seal decision is implied.
