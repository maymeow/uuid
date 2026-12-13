# ADR-0006: UUIDv7 generation strategy

**Status:** Proposed (2026-12-13)

## Context
A v7 UUID holds a 48-bit millisecond timestamp and 74 further bits. RFC 9562 section 6.2 offers ways to keep order within one millisecond.

## Alternatives
1. Pure random: simplest; no order within a millisecond.
2. Fixed counter in `rand_a` (Method 1): small counter, predictable steps.
3. Monotonic random (Method 2): random seed, random increment.
4. Sub-millisecond clock fraction (Method 3): depends on clock quality, still needs a tie breaker.

## Decision
Alternative 3, state held per PHP process.

- Time comes from `microtime()` (string form, no float rounding).
- New millisecond: draw `rand_a` as 11 random bits (top bit 0 guards against overflow) and `rand_b` as 62 random bits.
- Same or earlier millisecond: keep the stored timestamp and add a random step in `[1, 2^32]` to `rand_b`; carry into `rand_a`.
- `rand_a` overflow: advance the stored timestamp by 1 ms and draw new values.
- A changed process id (fork) resets the state.
- Randomness comes from `Random\Randomizer` with the default secure engine.
- An explicit time argument gives a pure random value and leaves the state alone.

## Rationale
Strict order per process without guessable `+1` sequences.

## Consequences
No ordering guarantee across processes or hosts. After a clock step backwards, the embedded time runs ahead of the clock until it catches up. Consecutive values from one process are related more closely than independent random values; v7 must not be used as a secret (RFC 9562 section 8), and the README says so.
