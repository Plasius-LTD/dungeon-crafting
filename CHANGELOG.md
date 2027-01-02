# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.4.0] - 2027-01-02

- **Added**
  - (placeholder)

- **Changed**
  - Tighten existing dungeon prerequisite and guidance handoff runtime validation for primitive DIS verification, declared seal clearance, authority owner, feature flag, guidance source and readiness; preserve valid states. Return only declared prerequisite, handoff and seal-directive fields to prevent accidental forwarding of private upstream metadata (#54).

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.3.0] - 2026-12-27

- **Added**
  - (placeholder)

- **Changed**
  - The next pre-1.0 minor release tightens runtime validation of `eligible` in access states and authority boundary responses. Missing and non-boolean values now throw. Both primitive booleans and public type declarations are unchanged.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.9] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.8] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.7] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.6] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.5] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.4] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.3] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.2.2] - 2026-09-28

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-28).

- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - Enabled exact-head manual CI dispatch for reviewed release validation.

- **Fixed**
  - Disabled package-manager caching on self-hosted CI to prevent cache-save
    cleanup stalls from blocking the validation queue.
  - (placeholder)

- **Security**
  - Removed the npm write-token path, added a fail-closed Node 24/npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to self-hosted CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - (placeholder)

## [0.2.1] - 2026-08-01

- **Added**
  - (placeholder)

- **Changed**
  - Updated the esbuild resolution and other transitive dependencies to clear the current npm audit findings.

- **Fixed**
  - (placeholder)

- **Security**
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [0.2.0] - 2026-06-29

- **Added**
  - export explicit dungeon authority boundary, divine/domain prerequisite, and Player System guidance handoff contracts for `@plasius/dungeon-crafting`

- **Changed**
  - document how Player System guidance yields to dungeon-crafting authority and how the same handoff surface supports future arena, event, and regional intervention flows

- **Fixed**
  - Reject malformed authority-host, failure-policy, and boundary-response payloads before freezing dungeon-crafting contracts.

- **Security**
  - (placeholder)

## [0.1.4] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.3] - 2026-06-22
- bootstrap `@plasius/dungeon-crafting` from the schema package baseline with package governance, docs, tests, and demo scaffolding
- add privacy-safe seal-directive contracts, rollout metadata for `isekai.training-progression.privacy-scale.enabled`, and validated hotspot throughput assumptions
- add portable authority-host and recoverable failure-policy contracts for dungeon-crafting boundaries


[0.1.3]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.1.3
[0.1.4]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.1.4
[0.2.0]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.0
[0.2.1]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.1
[0.2.2]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.2
[0.2.3]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.3
[0.2.4]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.4
[0.2.5]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.5
[0.2.6]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.6
[0.2.7]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.7
[0.2.8]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.8
[0.2.9]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.2.9
[0.3.0]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.3.0
[0.4.0]: https://github.com/Plasius-LTD/dungeon-crafting/releases/tag/v0.4.0
