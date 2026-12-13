# Architecture decision records

All records are `Proposed` until the maintainer accepts them (task UUID-009). ADR-0007 is needed earlier, for UUID-004.

| ADR | Decision |
| --- | --- |
| [0001](0001-minimum-php-version.md) | 3.x requires 64-bit PHP 8.3+; 2.x stays at 5.5+ |
| [0002](0002-runtime-dependencies.md) | No runtime dependencies or required extensions |
| [0003](0003-supported-uuid-versions.md) | v3, v4, v5, v7, nil, max |
| [0004](0004-public-api.md) | New `UuidValue`; `UuidFactory` kept |
| [0005](0005-backward-compatibility.md) | 2.2.0, then 3.0 with adapters |
| [0006](0006-uuidv7-generation.md) | Per-process monotonic random |
| [0007](0007-errors-and-validation.md) | Strict new API, lenient legacy API |
| [0008](0008-versioning-and-releases.md) | SemVer, maintainer-only releases |
