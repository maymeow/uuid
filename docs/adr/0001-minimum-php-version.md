# ADR-0001: Minimum PHP version

**Status:** Proposed (2026-12-13)

## Context
`composer.json` declares no PHP version. On 2026-12-13 the supported releases are 8.2 (security until 2026-12-31), 8.3 (security until 2027-12-31), 8.4, 8.5 and 8.6. Of recent installs, about 98% report PHP 8.3 or newer, mostly 8.4; 7.x and older are near zero (AUDIT section 4).

## Alternatives
1. `>=5.5`: no user loses anything; no types, enums or `Random\Randomizer`; untestable with current tools.
2. `^8.2`: end of life before 3.0 can ship.
3. `^8.3`: all branches still supported at release.
4. `^8.4`: drops 8.3 (about 10% of installs) for no feature this design needs.

## Decision
2.x declares `>=5.5`. 3.x declares `"php-64bit": "^8.3"`.

## Rationale
8.3 covers almost all current installs, and older users keep 2.x. 64-bit integers keep the 48-bit v7 timestamp code simple.

## Consequences
32-bit and PHP 8.2 or older users stay on 2.x. The floor is revisited only at the next major.
