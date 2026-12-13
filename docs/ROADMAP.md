# Development roadmap

Status: **Proposed**. Tasks: [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md).

Complexity: XS, S, M, L, XL. Priority: P0 (must, first) to P3 (nice to have). No calendar estimates: maintainer capacity is unknown. PHP 8.2 leaves security support on 2026-12-31.

## Releases

```
2.1 (today) ──► 2.2.0 fixes ──► 3.0.0-RC1 ──(30 days)──► 3.0.0 ──► 3.x
                    │
                    └── branch 2.x, fixes for 12 months after 3.0.0
```

## Phase 0: Stabilization

| | |
| --- | --- |
| Objective | Record current behaviour and remove the known correctness bug |
| Tasks | UUID-001, 002, 004 |
| Deliverables | Contract tests, installable dev setup, fixed validation |
| Depends on | ADR-0007 approval for the `false` result |
| Acceptance | `composer update && composer test` passes on 7.4 to 8.6; F-01 has a regression test |
| Complexity / Priority | S / P0 |
| Risks | An application relies on the wrong UUIDs from F-01. Mitigation: explicit release note, major warning in CHANGELOG |

## Phase 1: Engineering foundations

| | |
| --- | --- |
| Objective | Trustworthy CI, clean package, honest documentation, 2.2.0 out |
| Tasks | UUID-003, 005, 006, 007, 008 |
| Deliverables | CI matrix, corrected README and SECURITY, tag `v2.2.0`, branch `2.x` |
| Depends on | Phase 0 |
| Acceptance | CI green on all listed versions; archive holds runtime files only; Packagist shows 2.2.0 |
| Complexity / Priority | S / P0 |
| Risks | CI for very old PHP is brittle. Mitigation: plain smoke script in containers, no PHPUnit |

## Phase 2: Core modernization

| | |
| --- | --- |
| Objective | 3.x foundations and the value object |
| Tasks | UUID-009, 010, 011, 012, 013 |
| Deliverables | PHP 8.3 baseline, PHPStan, `UuidValue`, v3/v4/v5 on it |
| Depends on | ADR approval; 2.2.0 released |
| Acceptance | RFC vectors pass; PHPStan max clean |
| Complexity / Priority | M / P1 |
| Risks | Over-design. Mitigation: ARCHITECTURE section 3 is the full API; additions need an ADR |

## Phase 3: RFC 9562 support

| | |
| --- | --- |
| Objective | UUIDv7 with per-process monotonicity |
| Tasks | UUID-014, 015, 017 |
| Deliverables | `V7Generator`, `UuidValue::v7`, `timestamp()`, vector and property tests |
| Depends on | Phase 2 (014 can start after 010) |
| Acceptance | All v7 rows of TESTING section 2 pass |
| Complexity / Priority | M / P1 |
| Risks | Subtle ordering or fork bugs. Mitigation: injected clock, randomness and pid; second reviewer |

v6 and v8 are not scheduled. Add them only on a concrete user request.

## Phase 4: Compatibility and migration

| | |
| --- | --- |
| Objective | 2.x call sites work on 3.x |
| Tasks | UUID-016, 019, 020 |
| Deliverables | Adapters, `UPGRADE-3.0.md`, comparison job |
| Depends on | Phase 3 |
| Acceptance | Legacy suite passes; v3/v5 output identical to 2.2 |
| Complexity / Priority | M / P0 for 3.0 |
| Risks | Unknown consumers use something untested. Mitigation: keep aliases, RC period |

## Phase 5: Release preparation

| | |
| --- | --- |
| Objective | Stable 3.0.0 |
| Tasks | UUID-018, 021, 022, 023 |
| Deliverables | Benchmarks, mutation report, RC1, 3.0.0 |
| Depends on | Phase 4 |
| Acceptance | TESTING section 4 complete; RC public for 30 days with no open correctness or security report |
| Complexity / Priority | S / P1 |
| Risks | No one tries the RC. Mitigation: accept it; the contract tests are the real gate |

## Phase 6: Long-term maintenance

| | |
| --- | --- |
| Objective | A few hours of upkeep a year |
| Tasks | UUID-024 |
| Deliverables | Support policy, Dependabot grouping, release checklist |
| Acceptance | A new contributor can release by following the checklist |
| Complexity / Priority | S / P2 |
| Risks | Abandonment. Mitigation: if unmaintained, mark the package abandoned and name a replacement |

### Policy

- SemVer. Behaviour in `tests/Legacy/` and ARCHITECTURE section 3 is the contract; `Internal\` is not.
- PHP: raise the floor only in a major release. CI adds each new PHP release within a month and may drop nothing until the next major.
- Triage: security reports answered within 7 days, other issues monthly, best effort.
- Releases: patch as needed; no schedule.
