---
description: Rewrite branch commit history (<base>..HEAD) with hindsight into a clean, reviewer-friendly sequence while guaranteeing an identical final git tree.
argument-hint: "[base-ref] [--yes]"
---

# /curate — Rewrite Commit History with Hindsight

Arguments: `$ARGUMENTS`

Goal: With everything now known about the finished implementation on the current branch, reorganize the commits in `<base>..HEAD` so a human reviewer reading commit-by-commit can follow a clean, logical story — while mathematically guaranteeing that the final file tree (`HEAD^{tree}`) is byte-for-byte identical.

---

## Step 1 — Inspect current branch state & resolve `<base>`

1. Verify the working tree and index are clean (`git status --porcelain`). If there are uncommitted changes, stop and ask the user whether to commit or stash them first.
2. Determine `<base>`:
   - If `$ARGUMENTS` provides a base ref (ignoring flags like `--yes` or `--detached`), use it.
   - Otherwise, check `$SAISONNIER_BASE` if set, or detect the parent branch from open PR metadata (`gh pr view --json baseRefName -q .baseRefName 2>/dev/null`), or fall back to the repository's default branch (`origin/main` or `main`).
3. Record the safety checkpoints before touching history:
   ```bash
   ORIG_HEAD=$(git rev-parse HEAD)
   ORIG_TREE=$(git rev-parse "HEAD^{tree}")
   MERGE_BASE=$(git merge-base "$BASE" HEAD)
   ```
4. Inspect the existing commits and diff:
   - `git log --reverse --stat "$MERGE_BASE..HEAD"`
   - `git diff --stat "$MERGE_BASE..HEAD"`

If `$MERGE_BASE..HEAD` has 0 commits, stop and tell the user there are no commits to curate.

---

## Step 2 — Propose the hindsight commit narrative

With full hindsight of the finished diff, design a sequence of **1–5 atomic commits** that makes the change easiest for a human reviewer to read in order:
- **Typical ordering:**
  1. Foundational types, store/schema changes, or pure helper extractions
  2. Core domain / state-transition logic (paired with its unit tests)
  3. CLI / UI / config wiring and documentation/changelog updates
  4. End-to-end integration or regression tests (when they span multiple layers)
- **Rules for the commit plan:**
  - Never leave chronological artifacts (`fix review`, `lint`, `fmt`, `wip`, `address findings`, `oops`) as standalone commits.
  - Every commit must have a clear conventional title (`feat(...)`, `fix(...)`, `refactor(...)`, `test(...)`, `docs(...)`) and a brief body stating **why** that slice exists and the contract it establishes.
  - Choose the rewrite strategy that fits the diff:
    - **Strategy A (`--fixup` + `rebase -i --autosquash`)**: Prefer when earlier commits already have the right boundaries (especially when multiple commits touch different parts of the *same* file) and only trailing fix/lint commits need to be folded into earlier commits.
    - **Strategy B (`git reset "$MERGE_BASE"` + re-stage from scratch)**: Prefer when commit boundaries themselves are tangled, chronological, or monolithic and need to be re-sliced cleanly across files or hunks (using `git add` and the `git-partial-commit` skill when a file spans multiple commits).

**Confirmation:**
- Unless `--yes`, `--detached`, or `-p` was passed, present the proposed commit list (1–2 lines per commit + chosen strategy) and ask the user to confirm before rewriting history.

---

## Step 3 — Execute the rewrite & verify GPG signing

1. Check GPG signing before committing (if `git config get user.signingkey` is set):
   ```bash
   echo "test" | gpg --armor --clearsign --pinentry-mode cancel
   ```
   If locked, ask the user to unlock GPG rather than passing `--no-gpg-sign`.

2. Execute the chosen strategy:
   - **If Strategy A (`--fixup` / `rebase -i --autosquash`):**
     Fold fixup commits into their target SHAs and run `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash "$MERGE_BASE"`. If a rebase conflict occurs, abort (`git rebase --abort`) and fall back to Strategy B.
   - **If Strategy B (`git reset "$MERGE_BASE"` + re-stage):**
     1. Run `git reset "$MERGE_BASE"` (mixed reset — never `--hard`).
     2. Stage and commit each planned slice in order. Load the `git-partial-commit` skill whenever a single file's changes belong to more than one commit.
     3. Ensure the final commit stages all remaining changes (`git status --porcelain` must be empty).

---

## Step 4 — Verify the Tree-SHA Invariant (Mandatory)

Immediately verify that the rewritten history produces the **exact same git tree** as before:

```bash
NEW_TREE=$(git rev-parse "HEAD^{tree}")
test "$NEW_TREE" = "$ORIG_TREE" && test -z "$(git status --porcelain)"
```

- **If `NEW_TREE != ORIG_TREE` or `git status --porcelain` is non-empty:**
  Immediately restore the original branch state with:
  ```bash
  git reset --hard "$ORIG_HEAD"
  ```
  and report the mismatch to the user. Never leave a mutated tree after `/curate`.
- **If `NEW_TREE == ORIG_TREE`:**
  Print the before (`$ORIG_HEAD`) and after (`HEAD`) commit log (`git log --oneline "$MERGE_BASE..HEAD"`) and confirm that `HEAD^{tree}` is verified identical (`$NEW_TREE`). Do not push automatically unless requested.
