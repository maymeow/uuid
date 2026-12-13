# ADR-0002: Runtime dependency policy

**Status:** Proposed (2026-12-13)

## Context
The library has no runtime dependencies. That is one of its few advantages over `ramsey/uuid`.

## Alternatives
1. Add PSR-20 for clock injection.
2. Use `ext-uuid` when present.
3. No packages, no required extensions.

## Decision
Alternative 3. `require` holds only the PHP constraint. 2.x adds `suggest: ext-openssl` for PHP below 7.

## Rationale
Clock injection is a test concern, solved with an internal closure. A second generation path doubles the test work.

## Consequences
No PSR-20 interoperability. Adding any runtime dependency needs a new ADR.
