# Quality assurance strategy

Status: **Proposed**.

## 1. Tools

| Need | 2.x | 3.x | Notes |
| --- | --- | --- | --- |
| Unit and contract tests | PHPUnit `^8.5.52 \|\| ^9.6.33` | PHPUnit `^12.5.8` | 8.5.57 was verified on 7.4 to 8.5. Lower bounds exclude CVE-2026-24765 |
| Smoke test for PHP 5.6 to 7.3 | plain PHP script | n/a | No PHPUnit needed |
| Integration | install the built archive in an empty project | same | Catches autoload and `export-ignore` mistakes |
| Property tests | none | PHPUnit data providers with a seeded `Randomizer` | No extra library |
| Static analysis | none | PHPStan, level max | No baseline: the code is small |
| Coding standard | none | PHP-CS-Fixer, PER-CS | Check in CI, fix locally |
| Mutation testing | none | Infection, weekly and before release | Not on every push |
| Coverage | none | PHPUnit with PCOV | |
| Benchmarks | none | `bench/bench.php` script | Manual, never a CI gate |
| Dependency audit | `composer audit` | `composer audit` | Weekly schedule and on pull requests |

Not adopted: Psalm (one analyser is enough), PHPBench, Behat, code-quality SaaS.

## 2. Test scenarios

### Generation
- v3, v4, v5, v7 return 36 lower-case characters.
- Version nibble and variant bits are correct for 10,000 samples of v4 and v7.
- No duplicates in 100,000 v4 and 100,000 v7 values.

### RFC 9562 Appendix A vectors
| Version | Input | Expected |
| --- | --- | --- |
| v3 | DNS, `www.example.com` | `5df41881-3aed-3515-88a7-2f4a814cf09e` |
| v5 | DNS, `www.example.com` | `2ed6657d-e927-568b-95e1-2665a8aea6a2` |
| v7 | ms `1645557742000`, rand_a `0xCC3`, rand_b `0x18C4DC0C0C07398F` | `017f22e2-79b0-7cc3-98c4-dc0c0c07398f` |
| v4 | bytes `919108f752d133205bacf847db4148a8` through `Layout` | `919108f7-52d1-4320-9bac-f847db4148a8` |
| v1, v6 (parse only) | `C232AB00-9414-11EC-B3C8-9F6BDECED846`, `1EC9414C-232A-6B00-B3C8-9F6BDECED846` | versions 1 and 6 |

### Existing project vectors
`v3(DNS, 'test.maymeow.click')` = `14543655-8766-3363-8ca4-a0b5b4c64124`; `v5` = `e3cd3b2a-d28a-50d7-820e-42907646f6d8`.

### Parsing and validation
Run every row against both `UuidValue::isValid` and `UuidFactory::is_valid`.

| Input | strict | legacy |
| --- | --- | --- |
| canonical, upper case, mixed case | true | true |
| nil, max, version 0, foreign variant | true | true |
| no hyphens, one hyphen, `{uuid}`, `{uuid`, `uuid}` | false | true |
| trailing `\n`, trailing `\r\n`, leading or trailing space, NUL byte | false | false |
| `urn:uuid:` prefix, 35 and 37 characters, non-hex, empty | false | false |
| `null`, array, `stdClass` | `TypeError` (typed) | false |
| `Stringable` holding a valid UUID | true (coercive caller) | true |

### Round trips
- `fromString(s)->toString() === strtolower(s)`.
- `fromBytes(b)->toBytes() === b` for random 16-byte strings.
- `fromBytes` rejects 0, 15, 17 and 32 bytes.
- `json_encode` yields the quoted canonical string.

### Name-based determinism
- Same input gives same output; different namespace or name gives different output.
- Empty name, multibyte UTF-8, NUL bytes and a 1 MB name.
- `UuidFactory::v5` and `UuidValue::v5` agree.

### v7 timestamps and order (injected clock and randomizer)
- Milliseconds `0` and `2^48 - 1` encode and decode; negative and `2^48` throw.
- 10,000 values in one millisecond are strictly increasing.
- Clock moving backwards: values keep increasing.
- Counter overflow (seed near maximum): timestamp advances by 1 ms, order holds.
- Explicit `$time` does not change the monotonic state.
- A changed process id reseeds (inject the pid provider).
- String order equals byte order.
- `timestamp()` is `null` for non-v7.

### Backward compatibility
`tests/Legacy/` records every row of AUDIT section 2.2: return types, `false` cases, constants, both alias classes, subclass access to the protected methods, braced and hyphen-less namespaces.

## 3. CI (GitHub Actions)

`tests.yml`, 3.x, on push and pull request:

| Job | PHP | Steps |
| --- | --- | --- |
| test | 8.3, 8.4, 8.5, 8.6 on `ubuntu-latest` | `composer update`, PHPUnit |
| lowest | 8.3 | `composer update --prefer-lowest`, PHPUnit |
| os | 8.4 on `windows-latest` | PHPUnit |
| static | 8.4 | `composer validate --strict`, PHPStan, CS check |
| package | 8.4 | `git archive`, install into an empty project, run a smoke script |
| audit | 8.4 | `composer audit` (also weekly `schedule`) |

`tests.yml`, 2.x branch: PHPUnit on 7.4, 8.0 to 8.6; smoke script on 5.6, 7.0 to 7.3 in `php:<v>-cli` containers.

Rules: use `shivammathur/setup-php`; pin third-party actions to a commit SHA; `permissions: contents: read`; no committed `composer.lock`.

## 4. Release validation

1. CI green on the release commit.
2. `composer validate --strict`, `composer audit`.
3. Inspect `git archive` content: only `src/`, `old/`, `composer.json`, `LICENSE`, `README.md`, `CHANGELOG`.
4. 3.x: Legacy suite passes; output comparison with 2.2 passes; Infection score at or above 85% MSI; line coverage 100% of `src/` except unreachable failure branches.
5. CHANGELOG entry with date; README examples executed by a test or script.
6. The maintainer creates the signed tag. Agents never tag or publish.

## 5. Running locally without PHP installed

```sh
docker run --rm -v "$PWD:/app" -w /app composer:2 composer update
docker run --rm -v "$PWD:/app" -w /app php:8.4-cli vendor/bin/phpunit
```

The official `php:8.6-cli` image lacked `mbstring` at audit time; build it with `docker-php-ext-install mbstring` (needs `libonig-dev`).
