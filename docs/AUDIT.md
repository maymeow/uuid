# Audit of `maymeow/uuid`

Audit date: 2026-12-13. Audited revision: `ad8d060` (`master`). Production code was not changed.

Tags used below:

- **[V]** verified by running code, reading the repository, or querying the named source on the audit date.
- **[I]** inference or assumption. Treat it as unproven.

## 1. Summary

| Area | State |
| --- | --- |
| Generation of v3, v4, v5 | Correct for valid input **[V]** |
| Validation | Accepts a trailing newline, which produces a wrong v3/v5 UUID **[V]** |
| Tests | 4 tests, 4 assertions, happy path mostly **[V]** |
| CI | Does not cover supported PHP releases; last dependency PR fails **[V]** |
| Documentation | Several examples do not run **[V]** |
| Runtime dependencies | None **[V]** |
| Activity | Last commit 2023-02-03, last release 2020-07-03 **[V]** |
| Usage | 146,905 installs total, 5,466 in the last 30 days **[V]** |

## 2. Repository inventory

### 2.1 Files

| Path | Role |
| --- | --- |
| `src/Uuid.php` | `MayMeow\UUID\Uuid`: instance generator for v3, v4, v5 |
| `src/UuidFactory.php` | `MayMeow\UUID\UuidFactory`: static facade, constants, validation |
| `old/Uuid.php`, `old/UuidFactory.php` | Deprecated subclasses `MayMeow\Uuid`, `MayMeow\UuidFactory` |
| `tests/UuidTest.php` | Whole test suite |
| `config/Bootstrap.php` | Requires the Composer autoloader; unused by the package |
| `test.php` | Manual demo script; fails (see F-03) |
| `.travis.yml` | Obsolete (PHP 5.5 to 7.1, HHVM) |
| `.github/workflows/{composer,php7,php8}.yml` | CI |
| `.phpunit.result.cache` | Test cache committed by mistake |
| `composer.lock` | Locked dev dependencies |

### 2.2 Public API contract

Everything here is callable by consumers today and counts as contract. See [COMPATIBILITY.md](COMPATIBILITY.md).

`MayMeow\UUID\UuidFactory` (non-final):

- `static v3($namespace, $name)`: `string`, or `false` when the namespace fails `is_valid`
- `static v4()`: `string`
- `static v5($namespace, $name)`: `string` or `false`
- `static is_valid($uuid)`: `bool`
- Constants `NAMESPACE_DNS`, `NAMESPACE_URL`, `NAMESPACE_OID`, `NAMESPACE_X500`, `NIL`, `VALID_PATTERN`

`MayMeow\UUID\Uuid` (non-final):

- `uuidV3($namespace, $name)`, `uuidV4()`, `uuidV5($namespace, $name)`: `string`, no input validation
- `protected getFromNameAndNs($namespace, $name, $hash)`, `protected getFromHash($hash, $version)`: reachable by subclasses

`MayMeow\UuidFactory` and `MayMeow\Uuid` extend the two classes above and add nothing.

### 2.3 Composer configuration

- No `php` requirement, so Composer installs the package on any PHP version **[V]**.
- `"type": "class"` is not a standard Composer type; `library` is the default **[V]**.
- PSR-4 maps the whole vendor root `MayMeow\` to `old/`. Any other `MayMeow\*` package shares that prefix **[V]**.
- `require-dev`: `phpunit/phpunit ^8`.
- No `export-ignore` rules, so the dist archive ships tests, `composer.lock`, CI files and `test.php`: 17 files, 67,645 bytes for about 2 classes of code **[V]**.

### 2.4 History and releases

| Tag | Date | Change |
| --- | --- | --- |
| `v1.0` | 2017-02-14 | `MayMeow\Uuid` is the static facade, `MayMeow\UuidFactory` the generator |
| `v2.0` | 2018-09-13 | The two class names were swapped (breaking) |
| `v2.1` | 2020-07-03 | Code moved to `MayMeow\UUID\`, old names kept as deprecated subclasses |

`src/` and `old/` are identical between `v2.1` and `HEAD`. Changes since then: CI, license name, README, `composer.json` metadata, PHPUnit 7 to 8 **[V]**.

`CHANGELOG` covers 2.0 and 2.1 only and has no dates.

### 2.5 Issues and pull requests

- No issues have been filed **[V]** (`gh issue list --state all`).
- PR #2 (open, Dependabot): PHPUnit 8.5.27 to 12.5.22. Both test workflows fail on it **[V]**. The likely cause is that PHPUnit 12 needs PHP 8.3 and the CI containers are older **[I]** (the run logs were not read).
- PR #1 (closed): superseded by PR #2.

## 3. Findings

Severity: **High** can produce wrong data or blocks maintenance; **Medium** causes user-visible failure or real risk; **Low** is hygiene.

### Correctness

**F-01 (High) [V]** `is_valid()` accepts a trailing `\n`, because the pattern ends in `$` without the `D` modifier. `v3()` and `v5()` then accept the namespace and return a **different, non-standard UUID**:

| Input | `v5(ns, 'www.example.com')` |
| --- | --- |
| `6ba7b810-…c8` | `2ed6657d-e927-568b-95e1-2665a8aea6a2` (RFC 9562 vector) |
| `6ba7b810-…c8\n` | `9a4a02a1-14d6-5b89-9d76-e59e754f22b5` |

Only an "Uninitialized string offset" diagnostic (`src/Uuid.php:78`) signals it. A namespace read from a file or environment can carry this newline.

**F-02 (Low) [V]** Validation is lenient and undocumented. All of these return `true`: no hyphens, one hyphen, `{uuid}`, `{uuid`, `uuid}`, nil, max, and any version or variant nibble. `urn:uuid:` forms return `false`.

**F-07 (Medium) [V]** Non-string input to `is_valid()`:

| Input | PHP 5.6 to 7.4 | PHP 8.x |
| --- | --- | --- |
| `null` | `false` | `false`, deprecation notice from 8.1 |
| array, plain object | `false` with warning | `TypeError` |

**F-08 (Low) [V]** `$name` is untyped. `null` and `''` give the same UUID; integers are converted to strings.

**Verified correct [V]:** v3 and v5 match the RFC 9562 Appendix A vectors on PHP 5.6, 7.0, 7.4, 8.1, 8.4, 8.5 and 8.6. v4 produced correct version and variant bits in 200,000 samples per version (7.0 and later, where the sample loop ran). Namespaces in upper case, braced or without hyphens give the correct result.

### Security

**F-09 (Low) [V]** v4 uses `random_bytes()`. The fallback `openssl_random_pseudo_bytes()` runs only below PHP 7, needs `ext-openssl` (not declared), and its result is not checked.

**F-10 (Medium) [V]** `phpunit/phpunit` 8.5.27 in `composer.lock` is affected by CVE-2026-24765 (high). This is a development dependency only; consumers do not install it. `composer audit` also reports `phpunit/php-token-stream` as abandoned.

**F-11 (Medium) [V]** `SECURITY.md` asks for vulnerability reports in public issues. GitHub private vulnerability reporting is disabled. `master` has no branch protection.

No published security advisory exists for this package **[V]** (repository advisories are empty).

### Engineering

**F-12 (High) [V]** `composer install` fails on PHP 8.2 and later: the lock pins `phpspec/prophecy` v1.15.0 (`<8.2`). After `composer update` (PHPUnit 8.5.57) all 4 tests pass on 7.4, 8.1, 8.2, 8.3, 8.4, 8.5 and 8.6 (8.6 needs `mbstring` built into the official image).

**F-13 (Medium) [V]** CI uses `MayMeowHQ/composer-run-action` `@v3` (PHP 7.4.16 image) and `@v7` (PHP 8.1.6 image). No supported PHP release is tested. The third-party-style container action is pinned by tag, not by commit.

**F-14 (Low) [V]** `phpunit.xml.dist` fails schema validation (`colors="never"`, `<blacklist>`). It lists a single test file, so new test files are not run.

**F-15 (Low) [V]** No static analysis, coding standard, coverage report or `.editorconfig`. `v3`/`v5` convert the namespace byte by byte in a PHP loop (see the benchmark in section 6).

**Test coverage** was not measured (no coverage driver was set up). By reading the tests: v3, v4, v5 and one invalid string are covered; braces, casing, `false` returns, `NIL`, the instance class and the protected methods are not. The tests import only the deprecated `MayMeow\UuidFactory`.

### Documentation

**F-03 (Medium) [V]** `README.md` shows `Uuid::v3()`, `Uuid::v4()`, `Uuid::is_valid()` and `Uuid::NAMESPACE_DNS`. These stopped existing on `MayMeow\Uuid` in v2.0 and throw `Error`. `test.php` uses `MayMeow\UUID` as a class; with Composer autoloading on Linux it throws `Class "MayMeow\UUID" not found`.

**F-04 (Low) [V]** The README imports the deprecated `MayMeow\UuidFactory`, so users who copy it depend on a class marked for removal. It does not mention `MayMeow\UUID\UuidFactory`.

**F-05 (Low) [V]** README says "PHP 5.5 and up"; `composer.json` declares nothing. PHP 5.5 itself was **not** verified (the Docker image did not unpack).

**F-06 (Low) [V]** Code comments, `composer.json` and README refer to RFC 4122, obsoleted by RFC 9562. A comment in `v3()` says SHA-1; it uses MD5.

## 4. Distribution statistics

Source: Packagist JSON endpoints, fetched 2026-12-13.

| Metric | Value |
| --- | --- |
| Total installs | 146,905 |
| Last 30 days | 5,466 |
| Published versions | `v1.0`, `v2.0`, `v2.1`, `dev-master` |
| Dependent packages | 1: `maymeow/may-db` (abandoned, requires `^1.0`) |
| Suggesters | 0 |
| GitHub stars / forks | 0 / 0 |

Average installs per day, December 2026 (partial month): `2.1` about 212, `2.0` 0, `1.0` 0. The daily average was 35 to 70 from January to May 2026, then rose: 83, 114, 110, 99, 158, 169, 212 from June to December.

Average installs per day by PHP version, December 2026:

| 8.5 | 8.4 | 8.3 | 8.2 | 8.1 | 7.x and older |
| --- | --- | --- | --- | --- | --- |
| 3 | 161 | 18 | 1 | 2 | 0 |

So about 98% of recent installs that report a PHP version run 8.3 or newer **[V]**. PHP 5.5 showed 0 to 2 per day in the six months before.

Limits **[I]**: installs are not users. CI jobs can inflate the numbers, and the abrupt movement from 8.3 to 8.4 suggests a small number of heavy installers. Who they are is unknown. A GitHub code search for the class names found no public consumers, but that search is incomplete.

## 5. Standards: RFC 9562

Reference: <https://www.rfc-editor.org/rfc/rfc9562.html>.

| Capability | RFC section | Today | Class | Justification |
| --- | --- | --- | --- | --- |
| v3 (MD5 name-based) | 5.3 | Yes | **Required** | Existing contract |
| v4 (random) | 5.4 | Yes | **Required** | Existing contract, most common use |
| v5 (SHA-1 name-based) | 5.5 | Yes | **Required** | Existing contract |
| Variant and version bits | 4.1, 4.2 | Set on generation | **Required** | Conformance |
| Canonical string, case-insensitive input | 4 | Yes | **Required** | Interoperability |
| Strict parsing and validation | 4 | No | **Required** | F-01, F-02 |
| CSPRNG randomness | 6.9 | Yes | **Required** | Keep `random_bytes` / `Random\Randomizer` |
| Nil UUID | 5.9 | Constant only | **Required** | Cheap, existing |
| v7 (Unix time) | 5.7 | No | **Recommended** | Sortable database keys; the RFC says to prefer it over v1/v6 |
| v7 monotonicity | 6.2 | No | **Recommended** | Without it, order within one millisecond is random |
| Binary (16 bytes, big-endian) | 4, 6.13 | No | **Recommended** | The RFC recommends binary storage |
| Version and variant inspection | 4.1, 4.2 | No | **Recommended** | Needed by validation and tests |
| Max UUID | 5.10 | No | **Recommended** | One constant |
| v7 timestamp extraction | 6.12 | No | **Optional** | The RFC advises treating UUIDs as opaque; cheap and useful for debugging |
| `urn:uuid:` input or output | 4 | No | **Optional** | No known demand |
| v8 (custom) | 5.8 | No | **Optional** | Callers must define the layout; add on request |
| v6 (reordered time) | 5.6 | No | **Optional** | Only for migrating existing v1 data |
| v1 (Gregorian time) generation | 5.1 | No | **Out of scope** | Needs node and clock-sequence state; v7 replaces it |
| v2 (DCE security) | 5.2 | No | **Out of scope** | Not defined by the RFC |
| Microsoft mixed-endian GUID bytes | 4 | No | **Out of scope** | Outside the RFC |
| Distributed node coordination | 6.4 | No | **Out of scope** | Library cannot coordinate hosts |

Parsing a v1 or v6 string (without generating one) works under strict parsing at no extra cost.

## 6. Competitive analysis

Packagist data and measurements from 2026-12-13.

| | `maymeow/uuid` 2.1 | `ramsey/uuid` 4.10.0 | `symfony/uid` 8.2.1 / 7.4.26 | `oittaa/uuid` 1.10 | `webpatser/uuid` 4.0.0 |
| --- | --- | --- | --- | --- | --- |
| PHP | undeclared | `^8.0` | `>=8.4.1` / 8.2+ | `^8.1` | `^8.6` |
| Runtime dependencies | none | `brick/math`, `ramsey/collection` | none / `polyfill-uuid` | none | not measured |
| UUID versions | 3, 4, 5 | 1 to 8 | 1, 3 to 8, plus ULID | 3 to 8 | 1, 3 to 8 |
| API | static, strings | value objects, factories | value objects | static, strings | not reviewed |
| Total installs | 146,905 | 880 million | 436 million | 374,478 | 242,522 |
| Installed size | 68 KB | 754 KB (3 packages) | 149 KB / 79 KB + polyfill | 40 KB | not measured |
| Last release | 2020-07 | 2026-11 | 2026-12 | 2024-07 | 2026-11 |
| Documentation | README with errors | large docs site **[I]** | Symfony docs **[I]** | README **[I]** | not reviewed |

Version lists for `ramsey/uuid`, `symfony/uid` and `webpatser/uuid` come from their documentation or package descriptions and were not re-tested **[I]**.

### Native PHP and extensions

- The official `php:8.6-cli` image exposes no UUID class or function **[V]**.
- The PECL `uuid` extension and Symfony's polyfill provide procedural `uuid_*` functions **[I]** (not tested here).
- `bin2hex(random_bytes(16))` plus two bit operations gives a v4 UUID in about five lines.

### Micro-benchmark

PHP 8.5.13 in Docker on one Windows workstation, JIT off, 200,000 iterations, median of 5 runs, nanoseconds per operation. These are indicative only.

| Operation | maymeow | ramsey 4.10.0 | symfony 8.2.1 |
| --- | --- | --- | --- |
| v4 to string | 462 | 455 | 308 |
| v5 to string | 1134 | 477 | 484 |
| validate | 45 | 128 | 130 |
| v7 to string | n/a | 849 | 422 |

The validation numbers are not equivalent work: the three libraries apply different rules.

### Does the library have a reason to exist?

"Lightweight, framework-agnostic, dependency-free UUID library for modern PHP" is **not** a differentiator on its own. `symfony/uid` 8.x has no dependencies, and `oittaa/uuid` already is exactly that description, with more versions.

It is still worth maintaining, for a narrower reason: it has a real install base (about 5,500 installs a month, rising) that currently gets a package with a correctness bug, no PHP constraint and broken examples. The fix and a modern release are small.

Recommended positioning:

> A small, dependency-free RFC 9562 library that upgrades existing `maymeow/uuid` users without code changes.

Do not expect it to win users from `ramsey/uuid` or `symfony/uid`. If the maintainer does not want to carry even this, the alternative is to ship 2.2.0 and then mark the package abandoned with a suggested replacement.

## 7. Unverified items and missing information

- Behaviour on PHP 5.5 and on 32-bit builds.
- Coverage percentage and mutation score.
- Who installs the package and which classes and methods they call.
- Root cause of the PR #2 CI failure.
- Whether anyone stored v3/v5 UUIDs produced through F-01.
- Features of competitors marked **[I]**.

## 8. Sources

- RFC 9562: <https://www.rfc-editor.org/rfc/rfc9562.html>
- PHP supported versions: <https://www.php.net/supported-versions.php>
- Packagist: <https://packagist.org/packages/maymeow/uuid>, <https://packagist.org/packages/maymeow/uuid/stats>, <https://packagist.org/packages/maymeow/uuid/php-stats>
- Repository: <https://github.com/maymeow/uuid>
- Competitors: <https://packagist.org/packages/ramsey/uuid>, <https://packagist.org/packages/symfony/uid>, <https://packagist.org/packages/oittaa/uuid>, <https://packagist.org/packages/webpatser/uuid>
- PHPUnit advisory: <https://github.com/sebastianbergmann/phpunit/security/advisories/GHSA-vvj3-c3rp-c85p>

## 9. How to reproduce

The audit used disposable Docker containers on a copy of the repository:

```sh
git archive HEAD | tar -x -C /some/empty/dir
docker run --rm -v /some/empty/dir:/app -w /app composer:2 composer audit --locked
docker run --rm -v /some/empty/dir:/app -w /app composer:2 composer update
docker run --rm -v /some/empty/dir:/app -w /app php:8.5-cli vendor/bin/phpunit
```
