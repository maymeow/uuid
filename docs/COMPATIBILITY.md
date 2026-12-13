# Backward compatibility and migration

Status: **Proposed**. Contract definition: [AUDIT.md](AUDIT.md) section 2.2. Decision record: [ADR-0005](adr/0005-backward-compatibility.md).

## 1. Release lines

| Line | Branch | PHP | Content | Support |
| --- | --- | --- | --- | --- |
| 2.x | `2.x` (created from tag `v2.2.0`) | `>=5.5` (tested 5.6 and later) | 2.2.0: fixes only | Security and correctness fixes for 12 months after 3.0.0 |
| 3.x | `master` | 64-bit `^8.3` | New API, v7 | Active |
| 1.x | none | n/a | frozen | None |

Published tags are never moved or removed. Composer keeps 2.x users on 2.x until they change their constraint.

## 2. Strategies considered

| | 1. Modernize inside 2.x | 2. New major with adapters | 3. Clean redesign |
| --- | --- | --- | --- |
| User effort | None | None for most | Rewrite call sites |
| Can raise PHP floor cleanly | No: a minor release would strand users | Yes | Yes |
| Can add types and strict parsing | Barely | Yes, on the new API | Yes |
| Maintenance cost | Low, but old PHP forever | Small: adapters are a few lines | Low later, high now |
| Risk to install base | Low | Low | High |

**Recommendation: strategy 2**, preceded by one 2.2.0 release so that everyone, on any PHP version, gets the F-01 fix. Strategy 3 offers nothing that users of `ramsey/uuid` or `symfony/uid` do not already have, and would discard the only asset: existing call sites.

## 3. Behaviour changes

### 2.2.0 (bug fixes)

| Change | Before | After | Who is affected |
| --- | --- | --- | --- |
| `is_valid("<uuid>\n")` | `true` | `false` | Callers validating untrimmed input |
| `v3`/`v5` with that namespace | wrong UUID | `false` | See warning below |
| `is_valid(null / array / object without __toString)` | warning, notice or `TypeError` | `false` | Nobody relying on success |
| `php >=5.5` declared | any | 5.5+ | Nobody known: no recorded installs below 5.5 |
| `old/` autoloaded by classmap | PSR-4 on `MayMeow\` | same classes | Anyone who added their own files under that prefix through this package (not supported) |

**Warning for the release notes.** If an application passed a namespace with a trailing newline, the UUIDs it stored are not standard and 2.2.0 will not reproduce them: `v3`/`v5` return `false`. Keep the stored values. Trim the namespace for new ones, and expect them to differ from the old ones.

### 3.0.0 (major)

| Change | Impact | Migration |
| --- | --- | --- |
| Requires 64-bit PHP 8.3+ | Older installs stay on 2.x | Upgrade PHP or keep `^2.2` |
| `string` parameter types on `v3`, `v5`, `uuidV3`, `uuidV5` | `null` name now throws `TypeError` (was treated as `''`) | Pass `''` |
| Subclasses of `UuidFactory` or `Uuid` overriding methods | Signatures must be compatible | Add the types |
| Deprecated classes keep working | None | Move to `MayMeow\UUID\*` before 4.0 |

Kept without change: all namespace constants, `NIL`, `false` returns, lenient `is_valid`, lower-case output, v3/v5 results for every input that 2.2.0 accepts.

`is_valid` must still return `true` for a `Stringable` object holding a valid UUID, which 2.x does through coercion.

## 4. Deprecations

| Symbol | Deprecated | Removed | Replacement |
| --- | --- | --- | --- |
| `MayMeow\Uuid` | 2.1 | 4.0 | `MayMeow\UUID\Uuid`, better `UuidValue` |
| `MayMeow\UuidFactory` | 2.1 | 4.0 | `MayMeow\UUID\UuidFactory` |
| `MayMeow\UUID\Uuid` (and its protected methods) | 3.0 | 4.0 | `UuidValue` |
| `UuidFactory::is_valid` | 3.0 | 4.0 | `UuidValue::isValid` (stricter) |

The source files of 2.1 say the old aliases go "on release 3". This plan postpones that to 4.0 because the README still tells users to import `MayMeow\UuidFactory`. **Needs maintainer approval.**

Deprecations are `@deprecated` docblocks only. No runtime `E_USER_DEPRECATED`: it can break applications with strict error handlers.

## 5. Upgrade guide (to publish as `UPGRADE-3.0.md`)

```bash
composer require maymeow/uuid:^3.0
```

```php
// Keeps working
use MayMeow\UuidFactory;              // deprecated, removed in 4.0
// Preferred
use MayMeow\UUID\UuidFactory;
```

Moving to stricter validation:

```php
// before: accepts {braces}, missing hyphens
UuidFactory::is_valid($input);
// after: canonical form only
UuidValue::isValid($input);
```

Strip braces or add hyphens yourself if your stored data uses other forms.

## 6. Verifying compatibility

1. The `tests/Legacy/` suite is written against 2.2.0 and must pass **unmodified** on 3.x, except cases listed in section 3 as 3.0 changes, which are edited in the same pull request with a comment naming the row.
2. CI installs `maymeow/uuid:^2.2` and the 3.x candidate and compares v3/v5 output for a fixed list of 1,000 generated names.
3. `maymeow/may-db` requires `^1.0` and is unaffected by 2.x and 3.x releases.
4. Unknown consumers cannot be tested. Publish a release candidate for at least 30 days.
