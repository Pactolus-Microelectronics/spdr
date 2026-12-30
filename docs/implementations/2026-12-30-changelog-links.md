# The version links of the changelog

Date: 2026-12-30

## Problem / Motivation

The three version links at the end of `CHANGELOG.md` named `The-Open-Memory-Initiative-OMI/spdr`. That fork has no tags, so all three answered 404.

## What Changed

| File | Change |
|---|---|
| `CHANGELOG.md` | Three links repaired, and one entry under "Unreleased". |
| `docs/implementations/2026-12-30-changelog-links.md` | New. This record. |

## Implementation Approach

0.1.0 and 0.1.2 now go to their tags at `Pactolus-Microelectronics/spdr`. 0.1.1 goes to its page on crates.io.

## Design Decisions

- **No new tag for 0.1.1.** The version was published on crates.io on 16 September 2026 and never tagged. A tag made three months later would look like a record from that day.
- **The older records stay as they are.** They describe their own changes.

## Verification

1. Open the three links without signing in. Each one answers 200 and shows its version.
2. `git grep "The-Open-Memory-Initiative-OMI" CHANGELOG.md` finds nothing.
3. The tests of the pull request are green. No code changed.

## Related Docs

- [`CHANGELOG.md`](../../CHANGELOG.md)
- The address in `Cargo.toml`: [`2026-12-30-repository-address.md`](2026-12-30-repository-address.md)
