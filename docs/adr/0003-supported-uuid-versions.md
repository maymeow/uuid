# ADR-0003: Supported UUID versions

**Status:** Proposed (2026-12-13)

## Context
The library generates v3, v4 and v5. RFC 9562 adds v6, v7, v8, nil and max, and recommends v7 over v1 and v6.

## Alternatives
1. Keep v3, v4, v5 only.
2. Add v7 and max.
3. Implement every version.

## Decision
Alternative 2. Parsing and inspection accept any version. v6 and v8 wait for a concrete request. v1 and v2 generation are out of scope.

## Rationale
v7 is the one missing version with a common use (sortable keys). Every other addition costs tests and documentation without demonstrated demand.

## Consequences
Users needing v1, v6 or v8 generation use `ramsey/uuid` or `symfony/uid`, and the README says so.
