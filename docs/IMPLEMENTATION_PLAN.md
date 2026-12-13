# Implementation backlog

Status: **Proposed**. Nothing here has been filed as a GitHub or Linear issue.

## 1. Rules for agents

- Read [ARCHITECTURE.md](ARCHITECTURE.md), [COMPATIBILITY.md](COMPATIBILITY.md) and the ADRs first. Do not reopen a decision; report a conflict instead.
- Branch from `master`. UUID-007 creates the `2.x` branch from the 2.2.0 tag before 3.x work starts. One task, one pull request.
- Edit only the files listed under Scope. Append to `CHANGELOG` under your own bullet.
- Never tag, publish, or change repository settings.
- Every task ends with the test command output in the pull request.

**Reviewers:** "Maintainer" is the repository owner. "Agent review" is a second agent with no part in the implementation, followed by maintainer merge.

## 2. Order and parallel work

| Wave | Tasks that can run at the same time | Gate |
| --- | --- | --- |
| A | 002, 005, 008 | |
| B | 001, 003 | 002 merged |
| C | 004, 006 | 001 merged (004); 002 merged (006) |
| D | 007 | A, B, C |
| E | 009, then 010 | 007 |
| F | 011, 014, 018 | 010 |
| G | 012, then 013, then 015 (one agent, same file) | 011, 014 |
| H | 016, 017, 021 | 015 |
| I | 019, 020, 024 | 016 |
| J | 022, then 023 | H, I |

File ownership inside a wave:

| File | Owners, in order |
| --- | --- |
| `composer.json` | 002, 006, 010 |
| `phpunit.xml.dist` | 002, 010 |
| `src/UuidFactory.php` | 004, 016 |
| `src/UuidValue.php` | 012, 013, 015 |
| `.github/workflows/` | 003, 010, 020 |
| `README.md` | 005, 019 |

UUID-008 and UUID-009 are maintainer actions. UUID-005 runs beside 004 because it touches documentation only.

## 3. Tasks: 2.x

### UUID-001: Contract tests for 2.x behaviour
- **Description:** Freeze current behaviour before any change.
- **Scope:** `tests/Legacy/*`; keep `tests/UuidTest.php`.
- **Out of scope:** `src/`, `old/`, asserting the F-01 behaviour as correct.
- **Acceptance:** Every item of AUDIT 2.2 has an assertion; suite passes on unchanged code on 7.4 to 8.6.
- **Tests:** TESTING section 2 "legacy" column and "Backward compatibility", without the newline and non-string rows.
- **Depends on:** 002. **Priority:** P0. **Complexity:** M. **Reviewer:** Agent review.

### UUID-002: Make the 2.x development setup installable
- **Description:** Fix F-12, F-10, F-14.
- **Scope:** `composer.json` (`"php": ">=5.5"`, `suggest: ext-openssl`, `require-dev` PHPUnit `^8.5.52 || ^9.6.33`, `type: library`, description naming RFC 9562); delete `composer.lock`, `.phpunit.result.cache` and add both to `.gitignore`; `phpunit.xml.dist` valid schema with `<directory>tests</directory>`.
- **Out of scope:** Source, autoload, CI.
- **Acceptance:** `composer validate --strict` passes; `composer update && composer test` passes on 7.4 and 8.5 with no configuration warning; `composer audit` clean.
- **Tests:** Existing suite.
- **Depends on:** none. **Priority:** P0. **Complexity:** S. **Reviewer:** Agent review.

### UUID-003: CI for 2.x
- **Description:** Fix F-13.
- **Scope:** `.github/workflows/tests.yml`, remove `php7.yml`, `php8.yml`, `composer.yml`, `.travis.yml`; `tests/smoke.php`.
- **Out of scope:** Static analysis, repository settings.
- **Acceptance:** Matrix of TESTING section 3 (2.x) green; actions pinned by SHA; read-only token.
- **Tests:** The workflow run.
- **Depends on:** 002. **Priority:** P0. **Complexity:** S. **Reviewer:** Agent review.

### UUID-004: Harden legacy validation
- **Description:** Fix F-01 and F-07.
- **Scope:** `src/UuidFactory.php`: add the `D` modifier to `VALID_PATTERN`; return `false` from `is_valid` for values that are neither string, scalar nor an object with `__toString`, and for `null`, without diagnostics; correct the `v3()` comment (it uses MD5). Tests. CHANGELOG with the warning from COMPATIBILITY section 3.
- **Out of scope:** Tightening braces or hyphens; `src/Uuid.php`; types. Must run on PHP 5.5 syntax.
- **Acceptance:** `v5(DNS . "\n", 'x') === false`; no diagnostic for `null`, array, `stdClass`; all contract tests pass.
- **Tests:** New regression cases in `tests/Legacy/`.
- **Depends on:** 001, ADR-0007. **Priority:** P0. **Complexity:** XS. **Reviewer:** Maintainer.

### UUID-005: Correct the documentation
- **Description:** Fix F-03 to F-06, F-11 (text).
- **Scope:** `README.md`, `SECURITY.md` (private reporting link), delete `test.php` and `config/Bootstrap.php`, date the `CHANGELOG` entries.
- **Out of scope:** Source behaviour.
- **Acceptance:** Every README example runs against 2.x and uses `MayMeow\UUID\`.
- **Tests:** Script that executes the README PHP blocks (output pasted in the PR).
- **Depends on:** none. **Priority:** P1. **Complexity:** S. **Reviewer:** Maintainer.

### UUID-006: Clean package and autoload
- **Description:** Ship runtime files only; stop claiming `MayMeow\`.
- **Scope:** `.gitattributes` `export-ignore`; `composer.json` `autoload.classmap: ["old/"]`.
- **Out of scope:** Removing alias classes.
- **Acceptance:** `git archive` holds only the list in TESTING section 4; both alias classes resolve after `composer dump-autoload` and with `-o`.
- **Tests:** Package smoke script on Linux.
- **Depends on:** 002. **Priority:** P2. **Complexity:** XS. **Reviewer:** Agent review.

### UUID-007: Release 2.2.0
- **Description:** Tag, release notes, then create branch `2.x` from the tag.
- **Scope:** `CHANGELOG`, tag, GitHub release, close PR #2 with a note.
- **Out of scope:** Any code.
- **Acceptance:** Packagist lists 2.2.0; fresh install works on 8.5.
- **Tests:** TESTING section 4.
- **Depends on:** 001 to 006. **Priority:** P0. **Complexity:** XS. **Reviewer:** Maintainer (performs it).

### UUID-008: Repository security settings
- **Scope:** Enable private vulnerability reporting; protect `master` and `2.x` (require CI and pull request).
- **Out of scope:** Code.
- **Acceptance:** Settings visible in GitHub.
- **Tests:** none.
- **Depends on:** none (required checks after 003). **Priority:** P1. **Complexity:** XS. **Reviewer:** Maintainer (performs it).

## 4. Tasks: 3.x

### UUID-009: Decide the ADRs
- **Scope:** `docs/adr/*`: set Accepted or amend.
- **Out of scope:** Implementation.
- **Acceptance:** No ADR left `Proposed`.
- **Tests:** none.
- **Depends on:** none. **Priority:** P0. **Complexity:** XS. **Reviewer:** Maintainer.

### UUID-010: 3.x foundations
- **Scope:** `composer.json` (`"php-64bit": "^8.3"`, PHPUnit `^12.5.8`, PHPStan, PHP-CS-Fixer, scripts `test`, `analyse`, `cs`), `phpunit.xml.dist`, tool configs, `.github/workflows/`, `declare(strict_types=1)` not yet added to legacy files.
- **Out of scope:** New classes, behaviour changes.
- **Acceptance:** CI matrix of TESTING section 3 (3.x, without package and comparison jobs) green on unchanged behaviour.
- **Tests:** Existing suite.
- **Depends on:** 007, 009. **Priority:** P0. **Complexity:** M. **Reviewer:** Agent review.

### UUID-011: Exceptions, `Variant`, `Internal\Layout`
- **Scope:** `src/Exception/*`, `src/Variant.php`, `src/Internal/Layout.php`, their tests.
- **Out of scope:** `UuidValue`.
- **Acceptance:** `Layout` reproduces the v4 vector; signature `Layout::stamp(string $bytes, int $version): string`.
- **Tests:** Vector, all variant ranges.
- **Depends on:** 010. **Priority:** P1. **Complexity:** XS. **Reviewer:** Agent review.

### UUID-012: `UuidValue` core
- **Scope:** `src/UuidValue.php`: construction, parsing, formatting, bytes, inspection, comparison, nil, max, JSON.
- **Out of scope:** v3, v4, v5, v7, `timestamp()`.
- **Acceptance:** ARCHITECTURE 3.1 signatures exactly; strict column of TESTING.
- **Tests:** Parsing table, round trips, v1/v6 parse vectors.
- **Depends on:** 011. **Priority:** P1. **Complexity:** M. **Reviewer:** Agent review.

### UUID-013: v3, v4, v5 on `UuidValue`
- **Scope:** `src/UuidValue.php`, tests.
- **Out of scope:** Legacy classes.
- **Acceptance:** RFC and project vectors pass.
- **Tests:** Determinism section.
- **Depends on:** 012. **Priority:** P1. **Complexity:** S. **Reviewer:** Agent review.

### UUID-014: v7 generator
- **Scope:** `src/Internal/V7Generator.php` returning 16 bytes, per ADR-0006; tests.
- **Out of scope:** Public API.
- **Acceptance:** Clock, randomizer and pid are injectable; all "v7 timestamps and order" rows pass.
- **Tests:** As listed, plus the RFC v7 vector.
- **Depends on:** 011. **Priority:** P1. **Complexity:** M. **Reviewer:** Maintainer and agent review.

### UUID-015: Expose v7
- **Scope:** `UuidValue::v7()`, `timestamp()`.
- **Out of scope:** `UuidFactory`.
- **Acceptance:** `timestamp()` returns UTC with millisecond precision.
- **Tests:** Round trip time to UUID to time.
- **Depends on:** 013, 014. **Priority:** P1. **Complexity:** S. **Reviewer:** Agent review.

### UUID-016: Legacy adapters
- **Scope:** `src/UuidFactory.php`, `src/Uuid.php`, `old/*`: delegate to shared internals, add types, `v7()`, `MAX`, `@deprecated`.
- **Out of scope:** Editing `tests/Legacy/` except rows of COMPATIBILITY 3.0.
- **Acceptance:** Legacy suite passes; protected methods still callable from a subclass; `v3`/`v5` still accept braced and hyphen-less namespaces.
- **Tests:** Legacy suite.
- **Depends on:** 015. **Priority:** P0 (for 3.0). **Complexity:** M. **Reviewer:** Maintainer.

### UUID-017: Vector and property tests
- **Scope:** `tests/Rfc9562/*`, property tests in `tests/Unit/PropertyTest.php`.
- **Out of scope:** `src/`.
- **Acceptance:** Every TESTING vector present; seeded and reproducible.
- **Tests:** itself.
- **Depends on:** 015. **Priority:** P1. **Complexity:** S. **Reviewer:** Agent review.

### UUID-018: Benchmark script
- **Scope:** `bench/bench.php`, `export-ignore` entry.
- **Out of scope:** CI gate, README claims.
- **Acceptance:** Prints median ns/op for generate, parse, validate, with PHP version.
- **Tests:** Runs.
- **Depends on:** 010. **Priority:** P3. **Complexity:** XS. **Reviewer:** Agent review.

### UUID-019: 3.0 documentation
- **Scope:** `README.md`, `UPGRADE-3.0.md`, `CHANGELOG`, `SECURITY.md` support table.
- **Out of scope:** Code.
- **Acceptance:** All examples run; upgrade guide covers COMPATIBILITY 3.0 rows; README states when to prefer `symfony/uid` or `ramsey/uuid`.
- **Tests:** README execution script.
- **Depends on:** 016. **Priority:** P1. **Complexity:** S. **Reviewer:** Maintainer.

### UUID-020: Compatibility and package verification
- **Scope:** CI `package` job and 2.2 comparison script.
- **Out of scope:** `src/`.
- **Acceptance:** 1,000-name v3/v5 comparison identical; archive install works.
- **Tests:** The job.
- **Depends on:** 016. **Priority:** P0 (for 3.0). **Complexity:** S. **Reviewer:** Agent review.

### UUID-021: Mutation testing
- **Scope:** `infection.json5`, weekly workflow, tests that kill survivors.
- **Out of scope:** `src/` changes.
- **Acceptance:** MSI at or above 85%.
- **Tests:** Infection run.
- **Depends on:** 015. **Priority:** P2. **Complexity:** S. **Reviewer:** Agent review.

### UUID-022: Release 3.0.0-RC1
- **Scope:** Tag and release notes.
- **Out of scope:** Code.
- **Acceptance:** TESTING section 4.
- **Tests:** Release checklist.
- **Depends on:** 016 to 021 (018 optional). **Priority:** P1. **Complexity:** XS. **Reviewer:** Maintainer (performs it).

### UUID-023: Release 3.0.0
- **Scope:** Tag.
- **Out of scope:** Code.
- **Acceptance:** 30 days after RC1 with no open correctness or security report.
- **Tests:** Release checklist.
- **Depends on:** 022. **Priority:** P1. **Complexity:** XS. **Reviewer:** Maintainer (performs it).

### UUID-024: Maintenance setup
- **Scope:** `.github/dependabot.yml` (monthly, grouped, per branch), `docs/RELEASING.md`, issue template.
- **Out of scope:** Code.
- **Acceptance:** Checklist matches TESTING section 4.
- **Tests:** none.
- **Depends on:** 016. **Priority:** P2. **Complexity:** S. **Reviewer:** Maintainer.
