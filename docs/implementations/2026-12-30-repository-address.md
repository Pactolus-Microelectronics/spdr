# The repository address of the crates

Date: 2026-12-30

## Problem / Motivation

`Cargo.toml` named `The-Open-Memory-Initiative-OMI/spdr` as the repository. That one is a fork, kept so that old links work. The project is maintained at `Pactolus-Microelectronics/spdr`. crates.io takes its "Repository" link from this line, so its visitors land on the fork first.

## What Changed

| File | Change |
|---|---|
| `Cargo.toml` | `repository` names `Pactolus-Microelectronics/spdr`. Both crates inherit it. |
| `CHANGELOG.md` | A section "Unreleased" with this change. |
| `docs/implementations/2026-12-30-repository-address.md` | New. This record. |

## Implementation Approach

`spdr` and `spdr-cli` have `repository.workspace = true`, so one line in the workspace is enough.

## Design Decisions

- **No new release for this.** The fork points to the maintained repository, so nobody is lost. crates.io shows the new address with the next version.
- **The three version links at the end of `CHANGELOG.md` are not part of this change.** They also name the old address, and all three answer 404 today, because the fork has no tags. At the new address, v0.1.0 and v0.1.2 open. v0.1.1 has no tag, so it needs a decision of its own.

## Verification

1. `cargo metadata --no-deps` shows the new address for `spdr` and for `spdr-cli`.
2. The new address opens without signing in.
3. The tests of the pull request are green. No code changed.

## Related Docs

- [`CHANGELOG.md`](../../CHANGELOG.md)
- The version in the README: [`2026-12-30-readme-version.md`](2026-12-30-readme-version.md)
