# ADR-0005: Backward compatibility strategy

**Status:** Proposed (2026-12-13)

## Context
About 5,500 installs a month, almost all on 2.1. Consumers are unknown. v2.0 once swapped class names without adapters.

## Alternatives
1. Modernize inside 2.x.
2. New major with adapters.
3. Clean redesign with a migration guide.

## Decision
Alternative 2, after a 2.2.0 bug-fix release. Deprecated `MayMeow\Uuid` and `MayMeow\UuidFactory` stay until 4.0, against the note in their source files.

## Rationale
See COMPATIBILITY section 2. The README still tells users to import a deprecated class, and keeping the aliases costs a few lines.

## Consequences
Legacy behaviour (including lenient validation) is carried through 3.x. 2.x gets fixes for 12 months after 3.0.0.
