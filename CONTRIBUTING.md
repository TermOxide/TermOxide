# Contributing

Everyone taking part in the project follows the [TermOxide code of
conduct](https://github.com/TermOxide/.github/blob/main/CODE_OF_CONDUCT.md).

## Workflow

Work lands on `dev/trunk`, the default branch, through pull requests: nobody
pushes to it directly. Members work on `dev/` branches in this repository;
external contributors fork it and open their PR from any branch of the fork.
Every PR is reviewed and passes CI before it's squash-merged.

A substantial change, such as one to what an app author writes, a new concept
in the framework or a format that crosses a boundary, needs an accepted ADR in
[TermOxide/ADRs](https://github.com/TermOxide/ADRs) before its implementation
is merged. That repository's ADR 001 defines what counts as substantial.

## Development environment

The toolchain comes from the Nix flake. Enter it with `nix develop`: it puts the
Rust toolchain and the nightly `rustfmt` in your `PATH` and points git at the
hooks in `.githooks/`. `nix develop .#with-coverage` adds `cargo-tarpaulin` and
`cargo-llvm-cov`.

Without Nix, install Rust from [rustup.rs](https://rustup.rs/), with the
nightly toolchain for `rustfmt`, and install the hooks with the setup script:

- Linux and macOS: [`.githooks/setup-hooks.sh`](.githooks/setup-hooks.sh)
- Windows: [`.githooks/setup-hooks.ps1`](.githooks/setup-hooks.ps1)

Then check that the workspace builds and its tests pass:

```sh
cargo build
cargo test
```

## Branches

| Branch      | Purpose                                                   |
| ----------- | --------------------------------------------------------- |
| `dev/trunk` | Default branch, protected. Every PR targets it.           |
| `dev/*`     | Members' work in progress, one branch per feature or fix. |

Name a branch after the feature or the fix, in kebab case: `dev/hot-reload`,
`dev/fix-layout-overflow`. A feature split into several PRs takes one branch
per slice, `dev/<feature>/<slice>`, each based on the one it builds on.

Branches in a fork can have any name, preferably a descriptive one.

## Commit messages

Commits follow the `<scope>: <subject>` convention:

- the scope is required, in lowercase letters, digits, `-` or `/`; it's the
  crate or the area the change touches, such as `react`, `style`, `ci` or
  `build`, never a generic type prefix such as `feat` or `fix`; a change that
  spans several crates takes the main one;
- the subject starts with a lowercase letter, in the imperative mood ("add",
  not "added" or "adds"), and ends with a letter or a digit;
- the header is at most 72 characters, with no double spaces.

For example:

- `react: fix the termoxide-react crate config files`
- `ci: install cargo-rev-deps from crates.io`
- `build: tweak config for faster compilation`

The body, when there is one, explains only what the diff doesn't show: why the
change is made. A breaking change to the public API adds a `BREAKING CHANGE:`
footer stating its impact.

The commit-msg hook rejects a header that breaks these rules, and CI checks
them again with commitlint. A PR is squash-merged, so its title becomes the
commit on `dev/trunk` and follows the same convention.

## Code

- Keep a PR to one change.
- Put tests alongside the code they cover, in a `#[cfg(test)]` module, for
  internal helpers and the public API alike. Some crates also keep tests that
  only use the public API in `crates/<crate>/tests/*.rs`.
- Return errors instead of calling `unwrap`, `expect` or `panic!` in library
  code.
- Doc comments explain what the signature doesn't already say.

## Checks

The pre-commit hook runs, in order:

1. `cargo fmt --all -- --check`
2. `cargo check --all-targets --all-features`
3. `cargo clippy --all-targets --all-features -- -D warnings`

A failing step rejects the commit. CI runs the same checks on every PR.

New components and reactive primitives come with tests: the core framework aims
for more than 70% coverage, which CI reports through Codecov.

## Issues

Open an issue to report a bug, request a feature, or discuss a change before
working on it. An issue isn't required before a PR: a PR that does fix one
links it with `Closes #<number>`.

Label the issue with its type, priority, size and, once it's sorted, its layer
and component:

- type, `1.type: *`: `bug`, `build`, `chore`, `ci`, `cleanup`, `dependencies`,
  `documentation`, `extra-deliverable`, `feature`, `refactor`, `regression`,
  `test`;
- priority, `03.priority: *`: `critical` blocks progress, `high` needs quick
  attention, `medium` is important but not urgent, `low` can wait, `bonus` is
  a nice-to-have;
- size, `04.size: *`: `XS`, `S`, `M`, `L`, `XL`;
- layer, `02.layer: *`: an `epic` groups stories, a `story` is a roadmap
  requirement, a `task` is a unit of work towards a story;
- component, `2.component: *`: the part of the framework it touches, or
  `uncategorized` until someone sorts it;
- status, `01.status: *`: `needs-triage`, `in-progress` or `blocked`.

## Pull requests

1. Branch from `dev/trunk`, or fork the repository.

2. Commit following the [commit message convention](#commit-messages).

3. Open the PR against `dev/trunk` and fill in its template. Work that builds
   on an open PR is stacked: it targets that PR's branch, and is retargeted
   once the lower one is merged. A PR that's part of a story should be
   linked with `Part of #<number>`.

4. Label it with its type and, when the change ships in a release, a release
   label:
   - `00.release: major` for a breaking change (x.0.0);
   - `00.release: minor` for a new feature (0.x.0);
   - `00.release: patch` for a fix or a small improvement (0.0.x).

   The release label goes on the PR only, never on an issue: it decides the
   version bump made when the PR is merged. A PR without one bumps nothing.

5. Pass CI.

6. Get approved by at least 20% of the maintainers.

7. A maintainer squash-merges the PR once it's approved and CI is green.

While it's open, the PR's state shows in its `01.status: *` label:
`waiting-for-review`, `changes-requested`, `merge-conflict`, `blocked` or
`ready-for-merge`.
