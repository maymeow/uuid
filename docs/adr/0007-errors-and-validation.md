# ADR-0007: Error handling and validation

**Status:** Proposed (2026-12-13)

## Context
`v3`/`v5` return `false` for a bad namespace. `is_valid` is lenient, and accepts a trailing newline, which yields a wrong UUID (AUDIT F-01).

## Alternatives for F-01
1. Keep it and document it.
2. Trim the namespace: silently changes output.
3. Reject it: `v3`/`v5` return `false`.

## Decision
Alternative 3, shipped in 2.2.0. New API (`UuidValue`) accepts only the canonical format and throws `InvalidUuidException`; failures of the system random source surface as PHP's own exception or `GenerationException`. Legacy API keeps `false` returns and keeps accepting braces and missing hyphens.

## Rationale
Failing is better than returning a non-standard identifier. Tightening braces or hyphens in legacy code would break users for no correctness gain.

## Consequences
An application that depended on the wrong values sees `false` after upgrading. The release notes warn about it.
