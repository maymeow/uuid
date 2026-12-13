# Target architecture (3.0)

Status: **Proposed**. Decisions and their alternatives are in [adr/](adr/README.md). Findings referenced as F-nn are in [AUDIT.md](AUDIT.md).

## 1. Goals and non-goals

**Goals:** correct RFC 9562 output, unchanged behaviour for existing 2.x call sites, zero runtime dependencies, a codebase one person can maintain.

**The library is:** a generator, parser and inspector of UUIDs.

**The library is not**, and will not become:

| Excluded | Reason |
| --- | --- |
| ULID, Snowflake, NanoID, custom ID formats | Different standards; each adds API surface |
| Database types, ORM or framework plugins | Separate packages can depend on this one |
| Distributed ID services, node coordination | Not a library concern |
| CLI application | No demonstrated need; `php -r` suffices |
| v1 and v2 generation | See AUDIT section 5 |
| Own random number generator or hash | PHP provides both |

## 2. Layout

```
src/
  UuidValue.php                 immutable value object (new public API)
  UuidFactory.php               static string facade (existing public API, kept)
  Uuid.php                      legacy instance generator (kept, deprecated)
  Variant.php                   enum
  Exception/
    UuidException.php           marker interface
    InvalidUuidException.php    extends \InvalidArgumentException
    GenerationException.php     extends \RuntimeException
  Internal/
    Layout.php                  stamps version and variant bits on 16 bytes
    V7Generator.php             monotonic v7 state
old/
  Uuid.php                      MayMeow\Uuid (deprecated alias, autoloaded by classmap)
  UuidFactory.php               MayMeow\UuidFactory (deprecated alias)
tests/
  Legacy/                       behaviour contract of 2.x
  Unit/
  Rfc9562/                      published test vectors
```

Namespace: `MayMeow\UUID`, unchanged. There are no interfaces, containers or service providers. Add a generator interface only when a second implementation exists.

The value object is called `UuidValue` because `MayMeow\UUID\Uuid` is already taken by the legacy generator, which consumers can instantiate and extend.

## 3. Public API

### 3.1 `UuidValue`

```php
namespace MayMeow\UUID;

final readonly class UuidValue implements \Stringable, \JsonSerializable
{
    public static function fromString(string $uuid): self;      // strict, throws InvalidUuidException
    public static function tryFromString(string $uuid): ?self;
    public static function fromBytes(string $bytes): self;      // exactly 16 bytes, else throws
    public static function isValid(string $uuid): bool;         // same rules as fromString

    public static function v3(self|string $namespace, string $name): self;
    public static function v4(): self;
    public static function v5(self|string $namespace, string $name): self;
    public static function v7(?\DateTimeInterface $time = null): self;
    public static function nil(): self;
    public static function max(): self;

    public function toString(): string;       // lower case, 8-4-4-4-12
    public function __toString(): string;
    public function toBytes(): string;        // 16 bytes, big-endian
    public function jsonSerialize(): string;

    public function version(): ?int;          // null unless the variant is RFC 9562
    public function variant(): Variant;
    public function isNil(): bool;
    public function isMax(): bool;
    public function equals(self $other): bool;
    public function compare(self $other): int;                   // byte order, -1, 0, 1
    public function timestamp(): ?\DateTimeImmutable;            // v7 only, else null
}

enum Variant { case Ncs; case Rfc9562; case Microsoft; case Future; }
```

Rules:

- The only state is the 16-byte string.
- `fromString` accepts the RFC 9562 text format in any letter case and nothing else: no braces, no `urn:` prefix, no surrounding white space.
- `fromString` accepts any version and variant, including nil, max and foreign variants. Format validity and version are separate questions.
- A `string` namespace passed to `v3`/`v5` follows `fromString` rules.
- `v7($time)` with an explicit time does not use or change monotonic state.

### 3.2 `UuidFactory` (kept)

```php
class UuidFactory
{
    public const NAMESPACE_DNS = '6ba7b810-9dad-11d1-80b4-00c04fd430c8';  // and URL, OID, X500
    public const NIL = '00000000-0000-0000-0000-000000000000';
    public const MAX = 'ffffffff-ffff-ffff-ffff-ffffffffffff';            // new
    public const VALID_PATTERN = '…';                                      // value as fixed in 2.2

    public static function v3(string $namespace, string $name): string|false;
    public static function v4(): string;
    public static function v5(string $namespace, string $name): string|false;
    public static function v7(): string;                                   // new
    public static function is_valid(mixed $uuid): bool;                    // lenient rules kept
}
```

`v3`/`v5` keep returning `false` for an invalid namespace and keep accepting braced and hyphen-less namespaces. The class stays non-final.

### 3.3 Examples

```php
use MayMeow\UUID\UuidFactory;
use MayMeow\UUID\UuidValue;

$id = UuidFactory::v4();                              // unchanged from 2.x
$id = UuidFactory::v7();                              // string

$key  = UuidValue::v7();
$row  = ['id' => $key->toBytes()];                    // BINARY(16)
$when = $key->timestamp();

$page = UuidValue::v5(UuidFactory::NAMESPACE_URL, 'https://example.com/a');

$input = UuidValue::tryFromString($request['id'] ?? '');
if ($input === null || $input->version() !== 4) {
    // reject
}
```

## 4. Internals

**Layout.** One function takes 16 bytes and a version, sets the high nibble of octet 6 and the two top bits of octet 8 with byte operations. v3, v4, v5 and v7 all use it. v3 and v5 take the namespace's 16 bytes with `toBytes()` or `hex2bin()`, replacing the current per-byte loop.

**v7.** See [ADR-0006](adr/0006-uuidv7-generation.md). `Internal\V7Generator` takes two optional constructor arguments, a clock closure returning Unix milliseconds and a `\Random\Randomizer`, so tests can control both. They are not part of the public API.

**Errors.** New API throws; legacy API keeps `false`. All exceptions implement `UuidException`. See [ADR-0007](adr/0007-errors-and-validation.md).

**Strict typing.** `declare(strict_types=1)` in every file. This does not change how arguments from non-strict callers are coerced, because PHP applies the caller's mode. Adding `string` types does turn `null` into a `TypeError`; see COMPATIBILITY.

**Native functionality.** `random_bytes`, `Random\Randomizer`, `md5`, `sha1`, `bin2hex`, `hex2bin`. No extension is required. `ext-uuid` is not used: two code paths would need two sets of tests.
