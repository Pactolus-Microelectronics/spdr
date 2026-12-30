# README: the version is 0.1.2

Date: 2026-12-30

## Problem / Motivation

The README still said "This is the v0.1.0 release", and that a severity-threshold flag is "deferred past v0.1.0". Version 0.1.2 has been on crates.io since November 2026, so a visitor read the wrong version.

## What Changed

| File | Change |
|---|---|
| `README.md` | Two version numbers, from v0.1.0 to v0.1.2. |
| `docs/implementations/2026-12-30-readme-version.md` | New. This record. |

## Implementation Approach

Both sentences keep their words. Only the number changes.

## Design Decisions

- **The second sentence gets the new number too.** `spdr-cli` 0.1.2 has no option for a severity threshold, so the flag is still deferred.
- **Older records keep v0.1.0.** They describe that release.
- **No new release.** The READMEs of the two crates, which crates.io shows, name no version.

## Verification

1. `version` in `Cargo.toml` is 0.1.2, and crates.io lists 0.1.2 as the newest version of `spdr` and `spdr-cli`.
2. `git diff --stat v0.1.2 origin/main`, before this change: only two files under `docs/implementations/`. So the code on `main` is the code of the release.
3. A search for "threshold" and "severity" options in `spdr-cli/src` finds none.
4. `git grep "0\.1\.0" README.md` finds nothing after this change.

## Related Docs

- [`CHANGELOG.md`](../../CHANGELOG.md)
- The release of 0.1.0: [`2026-06-06-phase-12-release.md`](2026-06-06-phase-12-release.md)
