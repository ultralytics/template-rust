# AGENTS.md

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
cargo fmt --all -- --check                                               # format check (CI and format.yml)
cargo clippy --all-targets --all-features -- -D warnings                 # lint; CI fails on any warning
cargo test --all --all-features                                          # unit, integration, and doc tests
cargo test example_output_matches_cli                                    # one test by name
cargo bench                                                              # criterion benchmarks
cargo llvm-cov --all-features --workspace --lcov --output-path lcov.info # coverage (CI)
cargo deny check                                                         # deny.toml; local only, not run in CI
```

CI (`ci.yml`) runs fmt, clippy, and tests on stable Rust across ubuntu/macos/windows, plus coverage on ubuntu. `rust-version = "1.91"` (MSRV) is declared in `Cargo.toml` but not tested in CI, so avoid language/std features newer than 1.91.

## Where to look

- Library API (`add_numbers()`, `run_example()`) with doc tests and unit tests → `src/lib.rs`; thin CLI printing `run_example()` → `src/main.rs`.
- Integration tests, including the spawned CLI's stdout → `tests/basic.rs`; criterion benchmark → `benches/example_bench.rs`.
- Release → `.github/workflows/publish.yml`; PR formatting, labels, summaries, link checks → `.github/workflows/format.yml`.

## Conventions

- Edition 2024; `rustfmt.toml` and `clippy.toml` use stable options only, and there is no `rust-toolchain.toml`.
- Public APIs get `///` doc comments; examples in them run as doc tests in CI.
- License headers (`// Ultralytics 🚀 AGPL-3.0 License - https://ultralytics.com/license` in Rust files) are added automatically by Ultralytics Actions — don't add or revert them manually.

## Pitfalls

- A push to `main` publishes to crates.io (tag, GitHub release, `cargo publish`, SBOM) whenever the `Cargo.toml` version is not yet on crates.io. Bump `version` only when a release is intended, and update the `ultralytics-template-rust = "<version>"` snippet in `README.md` with it.
- `Cargo.toml` `include` decides what ships in the crate; new top-level files that the build or package needs must be added there.
- The `run_example()` string `"Added 1 + 2 = 3"` is asserted in `src/lib.rs`, `tests/basic.rs` (library and CLI stdout with trailing newline), so change them together.
