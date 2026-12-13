# ADR-0008: Versioning and release policy

**Status:** Proposed (2026-12-13)

## Context
Three tags in ten years, a short undated changelog, no written policy.

## Alternatives
1. Release on every merge.
2. Scheduled releases.
3. SemVer, released by the maintainer when there is something to ship.

## Decision
Alternative 3. Tags are `vX.Y.Z`, never moved. Each release has a dated CHANGELOG entry. Major releases get a release candidate of at least 30 days. 2.x receives security and correctness fixes for 12 months after 3.0.0. Automation and agents do not tag.

## Rationale
Lowest upkeep that is still predictable.

## Consequences
A security fix may need two releases (2.x and 3.x) during the overlap year.
