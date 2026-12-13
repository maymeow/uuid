# ADR-0004: Public API design

**Status:** Proposed (2026-12-13)

## Context
Today: static `UuidFactory` returning strings, plus an instance class `Uuid`. There is no parsing, binary form or inspection. The name `MayMeow\UUID\Uuid` is taken.

## Alternatives
1. Add more static string methods only (binary, version, timestamp helpers).
2. Turn `Uuid` into the value object: breaks `new Uuid` and subclasses.
3. Add a final readonly `UuidValue`; keep `UuidFactory` as the string facade.
4. Interfaces, factories and injectable generators.

## Decision
Alternative 3, as specified in ARCHITECTURE section 3.

## Rationale
A value object makes "this string was validated" visible in types, and costs one class. Existing calls keep working. Alternative 4 has no second implementation to justify it.

## Consequences
Two entry points to document. The README leads with strings for generation and `UuidValue` for parsing and storage. The name `UuidValue` is less elegant than `Uuid`; 4.0 may revisit it after the legacy class is gone.
