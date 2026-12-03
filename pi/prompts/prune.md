---
description: Consolidate redundant tests and remove dead code, obsolete wrappers, and test-only shims in a target path while preserving all behavioral contracts.
argument-hint: "<path-or-module> [--yes]"
---

# /prune — Consolidate Redundant Tests & Remove Dead Code

Target and arguments: `$ARGUMENTS`

If no target path or module is provided in `$ARGUMENTS`, ask the user which file, directory, or crate/package to prune before proceeding.

## Core Invariants

- **Net-negative lines of code:** `git diff --shortstat` across the pruning pass must delete more lines than it adds.
- **Zero lost behavioral contracts:** Every observable invariant and edge-case assertion previously pinned by the test suite must remain pinned (either in a consolidated table/scenario test or an existing test).
- **No public API breakage:** Public CLI flags, wire formats, configuration schemas, and cross-crate public APIs that have external callers must remain intact.

---

## Step 1 — Audit `<target>` for Dead Code & Test Redundancy

Inspect the production and test files under `<target>`:

1. **Dead & Transitional Production Code:**
   - Find functions, methods, structs, or constants that have **zero callers** or are **only called by their own unit test**.
   - Find transitional pass-through wrappers (e.g. `foo(...)` that only forwards to `foo_with_context(...)` or `foo_with_program(...)`) where all production callers can call the primary function directly (or vice versa).
   - Find `#[allow(dead_code)]` annotations, unreachable match arms, or duplicate helper functions across sibling modules.

2. **Redundant & Overlapping Tests:**
   - Group test functions in `<target>` by the fixture/setup they build (e.g. multiple `#[test]` functions that each create a `TempDir`, initialize a git repo, write the same config, and test one small variation).
   - Identify lower-level unit tests whose assertions are 100% covered by a table-driven test or scenario test in the same module.
   - Identify copy-pasted test setup helpers that can be replaced by a single shared test helper or table loop.

Present a concise pruning plan (listing the dead symbols/wrappers to remove and the test groups to merge, with estimated lines removed). Unless `--yes`, `--detached`, or `-p` was passed, ask the user to confirm before applying edits.

---

## Step 2 — Execute Pruning & Test Consolidation

Apply the changes in two logical commits:

1. **Commit 1 — `refactor(<scope>): remove dead helpers and inline transitional wrappers`:**
   - Delete unused functions, `#[allow(dead_code)]` items, and test-only compatibility wrappers (updating any remaining callers directly).
2. **Commit 2 — `test(<scope>): consolidate overlapping tests into table/scenario tests`:**
   - Merge repetitive `#[test]` functions that share fixture setup into parameterized/table-driven tests or cohesive scenario tests.
   - Preserve every distinct input case and assertion from the merged tests — never drop an edge-case assertion just to make the table uniform.
   - Load the `asd-ste100` skill when writing or updating scenario comments on consolidated tests.

---

## Step 3 — Verify Contracts & Net-Negative LoC

1. Run the project's formatter, linter, and test suite (e.g. `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, or the repo's equivalent `yarn test` / `yarn format`).
2. Run the **test-strength-reviewer** subagent (`async: false`) on the diff (`git diff <base>...HEAD`) to verify that consolidating or deleting tests did not open any regression hole in the previously pinned contracts. If `test-strength-reviewer` finds a lost assertion or weakened contract, restore that assertion inside the consolidated test.
3. Verify `git diff --shortstat` is net-negative LoC and report the before/after test count and line delta.
