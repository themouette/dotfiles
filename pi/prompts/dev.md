---
description: Orchestrate the full development workflow for a plan file — explore context, manage state, review the plan, assess PR scope, implement, and address code review findings.
argument-hint: "<plan-file>"
---

# /dev — Development Workflow

Plan file and arguments: `$ARGUMENTS`

If the arguments string above is empty, ask the user to provide a plan file path before doing anything else.

## Permitted File Scope

For this `/dev` workflow task in the current repository/worktree, the agent running `/dev` and its delegated subagents (**worker**, **delegate**) have direct user authorization to `read`, `write`, and `edit` (including creating new files and modifying or overwriting pre-existing plan and state files):
- files inside the active repository or git worktree;
- the target plan file specified above, the main plan (`main.md` / `PLAN.md`), and any sibling or follow-up subplan `.md` files in the plan directory;
- the state file (`STATE.md`) in the plan directory (once `STATE.md` exists on disk, always update it with targeted `edit` calls rather than full-file `write` overwrites).

This scope applies even when the plan files and `STATE.md` reside outside the repository working tree. Because each **worker** or **delegate** subagent runs in a fresh session with no parent transcript, every prompt passed to **worker** or **delegate** MUST include an explicit authorization block naming:
1. the task,
2. the active repository/worktree path,
3. the resolved absolute paths of the plan files and `STATE.md`, and
4. explicit permission to `read`, `write`, and `edit` those plan and state files alongside the repository/worktree.

## Execution Mode

Determine the execution mode before starting:
- **Detached mode (`pi -p`)**: `ps -p $PPID -o args=` contains `-p` or `--print`, the arguments string above contains `--detached` or `-p`, or `ask_user_question` is unavailable.
- **Interactive mode**: standard interactive Pi session (or supervised `dev-coordinator` session).

If the arguments string above includes flags such as `--detached`, `-p`, or `--force`, strip them when resolving the target plan file path (`<plan-file>`).

## Subagent Execution

- Always pass `async: false` when calling **scout**, **worker**, **code-review-reporter**, and Step 9's **delegate** so they run synchronously in-process and the parent `pi` session never ends its turn while a child is still running. (Do not pass `async: false` to **plan-reviewer** or **plan-splitter**, which declare the ambient `web_search` extension tool and require background execution.)
- In **Detached mode (`pi -p`)**, explicitly instruct every spawned subagent **never to call `contact_supervisor`** — if an action is blocked (e.g. by `pi-automode`) or requires a human decision, the subagent must stop and report the blocker in its normal final output so the parent session can record it in `STATE.md` and exit cleanly without leaving an orphaned background process waiting for a supervisor reply.

---

## Step 1 — Explore context

Use the **scout** subagent to scan the directory containing the plan file, and its parent directories up to 2 levels up. Collect:

- **Main plan**: a `.md` file whose name (case-insensitive, without extension) is exactly `plan`, `main-plan`, or `main plan`, or starts with `main`. Examples: `PLAN.md`, `main-plan.md`, `Main Plan.md`.
- **Subplans**: `.md` files whose name starts with a digit (e.g. `1-`, `2-`) or contains `pr1-`, `pr2-`, `pr3-`, etc. The provided plan file itself may be one of these.
- **Research files**: any other `.md` files in the same directory that are not STATE.md, not the main plan, and not a subplan.
- **State file**: a file named exactly `STATE.md` located either next to the main plan or next to the provided plan file.

Report all found files with their full paths before continuing.

---

## Step 2 — State file

Determine the correct location for `STATE.md`:
- If a main plan was found: `STATE.md` lives in the same directory as the main plan.
- Otherwise: `STATE.md` lives in the same directory as the provided plan file.

**If STATE.md does not exist**, create it with the following content, listing all discovered subplans (one row each):

All paths in STATE.md are relative to the directory where STATE.md lives. For files in the same directory, use bare filenames (e.g. `PLAN.md`, `1-feature.md`). For files in subdirectories, use a relative path from STATE.md's location (e.g. `sub/1-feature.md`).

```markdown
# State

Main plan: [PLAN.md](PLAN.md)

| Subplan | Status | PR | PR Status | Notes |
|---------|--------|----|-----------|-------|
| [1-feature.md](1-feature.md) | Draft | — | — | |

## 1-feature.md

- [ ] Plan reviewed
- [ ] PR scope assessed
- [ ] Implemented
- [ ] Code reviewed
- [ ] Findings addressed
- [ ] PR created
```

Valid Status values: `Draft`, `In Review`, `Plan Reviewed`, `Assessed`, `Split`, `In Progress`, `Done`, `Blocked`

If no main plan was found, omit the "Main plan:" line.

**If STATE.md already exists**, read it silently to understand the current project state. Do not display its contents to the user unprompted.

**Product context & invariants.** Steps 6, 7, and 9 use the plan's above-the-fold contract sections:
- **Goal**: `## Goal` in the main plan (1–2 sentences stating the user or product outcome of the whole stack).
- **Product intent**: `## Product Intent` in the current subplan (or `## Goal` + `## User-Visible Changes` when running directly on a single-PR `main.md`), stating what changes and for whom, what stays hidden behind a flag / backwards-compatible, and what this PR unblocks.
- **Invariants**: `## Phase Invariants` in the current subplan (or `## Core Invariants` in `main.md`).

If any of these sections is missing as an explicit heading (for example on an older plan or subplan that uses `- **PR description**:` or prose under `## Goal` / `## Scope`), extract or infer them from the existing plan text and hold them in context for Steps 6, 7, and 9 **without editing the plan file on disk or treating the missing heading as an error**:
- Only if the product outcome or intent is genuinely missing and cannot be inferred from the plan prose without guessing:
  - **Interactive mode**: ask the user for it before Step 9 and add it to the plan.
  - **Detached mode (`pi -p`)**: set the plan's status in `STATE.md` to `Blocked`, record the missing product context in `Notes`, and stop so a human can provide it.

---

## Step 3 — Plan review

**Check STATE.md first**:
- If the current plan's row in `STATE.md` has status `Plan Reviewed`, `Assessed`, `In Progress`, or `Done` (or `- [x] Plan reviewed` is already checked), and `--force` was not passed: silently skip Steps 3 and 4 and proceed to the next unchecked step. Do not ask whether to force a re-review.
- If the current plan's row in `STATE.md` has status `Blocked`:
  - **Interactive mode**: report the blocker from `STATE.md` and ask the user how to proceed.
  - **Detached mode (`pi -p`)**: stop immediately and report why the plan is `Blocked`.

Use the **plan-reviewer** subagent to review the target plan file (`<plan-file>`).

In the prompt to plan-reviewer, include:
- The full path and content of the plan to review (`<plan-file>`)
- The full path and content of the main plan (if found and different from `<plan-file>`)
- The full path and content of `STATE.md`
- The full paths and content of any research files found

Ask plan-reviewer to:
1. Take into account how this plan fits within the broader context (main plan, sibling subplans listed in `STATE.md`) when assessing completeness and consistency.
2. Verify that every stated invariant (`## Phase Invariants` / `## Core Invariants`, or invariants inferred from prose on older plans) is upheld by the technical design and mapped to a concrete test in `## Tests` (never flag missing template headings on older plans as an issue).

---

## Step 4 — Triage and act on plan-reviewer findings

After receiving the plan-reviewer findings, classify their impact:

- **Low / tactical impact** (no architectural change, no cross-PR contract change affecting sibling subplans, and no product-scope ambiguity — e.g. missing edge cases, additional unit/integration tests, minor blind spots, local conventions, or small inconsistencies with an obvious resolution):
  1. **Do not modify the plan file** and **do not run sibling-plan checks**.
  2. Record a concise bullet list of actionable points under a `### Review notes for implementation` subsection inside the plan's section in `STATE.md`.
  3. Update the plan's row in `STATE.md` to status `Plan Reviewed`, check the `Plan reviewed` checkbox, and proceed directly to Step 5.

- **High / structural impact** (critical/high security design flaws, broken assumptions against the codebase, interface/contract changes that affect sibling subplans, or genuine product ambiguity):
  - **In Detached mode (`pi -p`)**:
    1. Use the **delegate** subagent to update the plan at `<plan-file>` (preserving structure, intent, and the plain-language rule for above-the-fold sections `Goal`, `Core Invariants`, `User-Visible Changes`, `Product Intent`, and `Phase Invariants` while addressing the structural findings).
    2. Check whether sibling plans (with status `Draft`, `In Review`, `Plan Reviewed`, or `Assessed`) are affected by spawning one **delegate** subagent per sibling plan **in parallel** with the updated plan and the sibling plan. Record any affected sibling plans in `STATE.md` (`Notes`).
    3. Set the current plan's status in `STATE.md` to `Blocked` (and note the reason in `Notes`) so a human can review the updated plan before implementation starts.
    4. Output a concise summary of the high-impact findings, what was updated in the plan (highlighting any changed invariant or user-visible behavior first), and any affected sibling plans, then **stop**.
  - **In Interactive mode**:
    1. Present a concise summary of the high-impact findings grouped by severity (highlighting any impact on invariants or user-visible behavior first) and ask: **"Do you want me to call the delegate agent to update the plan based on these findings?"**
    2. **If yes**: Use the **delegate** subagent to produce an updated version of the plan at `<plan-file>` (keeping above-the-fold sections strictly in plain language without file paths or symbol names), show the user what changed, and write the updated plan to disk. Then check sibling plans (`Draft`, `In Review`, `Plan Reviewed`, or `Assessed`) in parallel via **delegate**; if any need updates, present the summary and ask: **"Do you want me to update the affected sibling plans now?"** before updating them.
    3. **If no**: Ask whether to proceed as-is (forwarding the notes to implementation) or stop here. If stopping, leave status as `In Review` or `Blocked` and exit.
    4. When continuing, update the plan's row in `STATE.md` to status `Plan Reviewed` and check the `Plan reviewed` checkbox.

---

## Step 5 — PR size assessment

**Check STATE.md first**: if the current plan's row in `STATE.md` has status `Assessed`, `Split`, `In Progress`, or `Done` (or `- [x] PR scope assessed` is checked), and `--force` was not passed: silently skip this step and proceed to Step 6. Do not ask whether to force a re-assessment.

Use the **plan-splitter** subagent to assess whether the plan at `<plan-file>` can be implemented in a single PR or should be split into smaller ones. In a **single call**, provide it with:
- The full path and content of the plan to assess (`<plan-file>`)
- The full path and content of the main plan (if found and different from `<plan-file>`)
- The full path and content of `STATE.md`
- The full paths and content of any research files found

Expect a complete assessment back in that single call — do not prompt plan-splitter for follow-up output.

- **If `plan-splitter` returns `Single PR`**: update `STATE.md` status to `Assessed`, check the `PR scope assessed` checkbox in the plan's section, then proceed to Step 6.
- **If `plan-splitter` recommends `Split into N PRs`**:
  - **In Interactive mode**: **Never split automatically.** Present the proposed split to the user — for each proposed PR, show its title, **Product Intent**, **Phase Invariants**, and LoC estimate. Ask: **"The plan-splitter recommends splitting this into N PRs. Do you want to split it before implementing, or proceed as a single PR?"**
    - If the user chooses to split: create the subplan files as proposed — each file must begin with the `branch:` and `base:` frontmatter from the phase's File block, followed by the Above-the-Fold contract (`# Phase N: <PR Title>`, `## Product Intent`, `## Phase Invariants`), `---`, and the Below-the-Fold spec (`## Safety Checks`, `## Expected Commits`, `## Files Changed`, `## Tests`). Add them to `STATE.md` (each with its own step-tracking section). Update the original plan's status to `Split` and check its `PR scope assessed` checkbox. Then stop. The user should run `/dev` on each subplan individually.
    - If the user chooses to proceed as a single PR: update `STATE.md` status to `Assessed`, check the `PR scope assessed` checkbox in the plan's section, then continue to Step 6.
  - **In Detached mode (`pi -p`)**:
    - If the split is borderline (e.g. ~150–250 production LoC, single cohesive concern, and leaves `main` shippable): proceed as a single PR — update `STATE.md` status to `Assessed`, check `PR scope assessed`, and continue to Step 6.
    - If the plan is clearly oversized or multi-concern and genuinely requires multiple PRs: create the subplan files with their `branch:` and `base:` frontmatter, Above-the-Fold (`## Product Intent`, `## Phase Invariants`), `---`, and Below-the-Fold spec, add them to `STATE.md`, update the original plan's status to `Split` with `PR scope assessed` checked, print the created subplan paths, and **stop** so a human (or separate runs) can execute each subplan.

---

## Step 6 — Implementation

**Check STATE.md first**: if `- [x] Implemented` is already checked in the plan's section of `STATE.md` (or the plan's status is `Done`), and `--force` was not passed: silently skip this step and proceed to Step 7.

Update `STATE.md` on disk (using `edit`): set the plan's status to `In Progress`.

Use the **worker** subagent (`async: false`) to implement the plan at `<plan-file>`. In the prompt, include:
- The full plan content
- The resolved paths of the plan files and `STATE.md`, with explicit permission that the worker is allowed to `read`, `write`, and `edit` the plan files and state files (`STATE.md`) in addition to files in the repository/worktree
- Any `### Review notes for implementation` recorded under this plan's section in `STATE.md` (from Step 4), with instruction to address them alongside the plan steps
- Instruction to treat every invariant in `## Phase Invariants` / `## Core Invariants` (or inferred from the plan) as a hard contract that must hold in the implementation and be pinned by a test
- Instruction to **extend existing test functions or use table-driven tests** whenever fixture/repo setup is shared, rather than adding new standalone test functions with duplicated setup, and to **delete superseded tests and obsolete compatibility wrappers** when migrating their last production caller
- Instruction to follow the plan step by step and commit logical units of work as they are completed
- Instruction to **not** create a PR — commits only
- Instruction to load the `asd-ste100` skill before writing or revising a source-code comment, and apply it with the project's comment policy
- Instruction to run the project's linter and formatter (if any) after all commits and fix any violations before finishing

Immediately after the **worker** subagent completes, update `STATE.md` on disk using `edit` to check `- [x] Implemented` in the plan's section **before** starting Step 7.

---

## Step 7 — Code review

**Check STATE.md first**: if `- [x] Code reviewed` is already checked in the plan's section of `STATE.md` (or the plan's status is `Done`), and `--force` was not passed: silently skip this step and proceed to Step 8.

Use the **code-review-reporter** subagent (`async: false`) on the current branch to review all changes made during implementation. In the prompt to **code-review-reporter**, include:
- The base ref (`<base>`, from the plan frontmatter or repository default branch) so it diffs `git diff <base>...HEAD`
- The plan's **Product Intent** / **User-Visible Changes** and **Phase Invariants** / **Core Invariants** (from Step 2), instructing it to verify each invariant and behavioral claim against the diff and confirm each invariant is pinned by a non-vacuous test

Immediately after the **code-review-reporter** subagent completes, update `STATE.md` on disk using `edit` to check `- [x] Code reviewed` in the plan's section **before** starting Step 8.

---

## Step 8 — Address findings

**Check STATE.md first**: if `- [x] Findings addressed` is already checked in the plan's section of `STATE.md` (or the plan's status is `Done`), and `--force` was not passed: silently skip this step and proceed to Step 9.

Analyze the code-review-reporter report. Categorize each finding:

- **Clear, actionable issues** (bugs, security vulnerabilities, unpinned phase invariants, redundant/overlapping tests that should be consolidated into an existing or table-driven test, and dead code / superseded helpers / test-only compatibility wrappers flagged in `🗑️ Unused Code`): implement the fix or deletion directly without asking.
- **Ambiguous findings or decisions required** (design trade-offs, scope questions, unclear intent):
  - **In Interactive mode**: collect these and present them to the user in a single batch. Wait for the user's input before acting on any of them.
  - **In Detached mode (`pi -p`)**:
    - If the trade-off is localized and low-impact, pick the safest conservative option that matches existing codebase conventions, apply the fix, and note the decision in the final report.
    - If the issue has high architectural or product impact and cannot be safely resolved without a human, set the plan's status in `STATE.md` to `Blocked`, record the open question in `Notes`, and **stop** before creating the PR.
- **Out-of-scope work or refactoring opportunities** (improvements that don't strictly belong in this PR and would make the review harder — e.g. pre-existing tech debt in touched areas, structural refactors, tangential cleanups):
  - **In Detached mode (`pi -p`)**: do not create follow-up subplans mid-run. Record worthwhile items briefly in `STATE.md` (`Notes`) and in the final report, then proceed to Step 9.
  - **In Interactive mode**: collect these separately, present them to the user, and ask: **"These items are out of scope for this PR. Do you want to create a follow-up subplan for them?"**
    If yes, create an intermediary plan file placed after the current plan in the sequence (e.g. if the current plan is `2-feature.md` and the next is `3-other.md`, create `2b-refactor.md`). The file should describe the deferred work clearly. Then:
    - Add the new subplan to STATE.md (inserted between the current plan and the next one)
    - Delegate the following updates **in parallel** using the **delegate** subagent:
      - Update the main plan to reference the new subplan
      - Update the next plan in sequence to note that the new subplan is a prerequisite or predecessor

**Committing review fixes:** Fold each review fix (and any resulting linter/formatter fixes) into the original branch commit that introduced the code whenever possible, so the PR commit history stays clean and free of "fix review" commits:
- If the target commit is `HEAD`, use `git commit --amend --no-edit` (or update the message if the commit's contract changed).
- If the target commit is earlier in the branch (`<base>..HEAD`), create a fixup commit (`git commit --fixup=<sha>`) and autosquash once all fixes are staged (`GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>`).
- Only create a standalone atomic commit when a fix does not belong to any existing commit on the branch.

After addressing all findings, run the project's linter and formatter again if any files were modified, and fold any formatting fixes into their corresponding commits before continuing.

Report:
- What was fixed automatically
- What was left for the user (if anything)
- Whether any fixes need a follow-up review pass

Immediately update `STATE.md` on disk using `edit`: check `- [x] Findings addressed` in the plan's section **before** starting Step 9.

---

## Step 9 — Create draft PR

**Check STATE.md first**: if `- [x] PR created` is already checked in the plan's section of `STATE.md` (or the plan's status is `Done`), and `--force` was not passed: skip creating a new PR and only run **Refresh siblings** if needed.

Once all findings from Step 8 are resolved, create a **draft** PR for the branch.

1. **PR instructions.** Follow the PR instructions from the loaded context files. If they name a PR skill, load it and follow it for the title, the template, the links, and the flag overrides. If no PR instructions exist, follow the default PR rules from the context files.

2. **Clean context.** Use a fresh **delegate** subagent (`async: false`) to write and create the PR. Give it only:
   - the branch, the base branch, and the output of `git diff <base>...HEAD`;
   - the main plan **Goal** and the current plan **Product intent** (see Step 2);
   - the stack from STATE.md: order, PR numbers, PR status, one-line scope, and planned PRs that have no PR yet;
   - the feature flags that the diff reads.

   Do not give it implementation notes, review findings, or session history. The PR body describes product changes and intent. The diff shows the files.

3. **Stack sections.** Add these sections only when STATE.md lists more than one plan in the group:
   - `## Context` as the first section: the stack goal in 1–2 sentences, then `This PR: <role in one sentence>`. The goal text comes from the main plan and is identical in all PRs of the stack.
   - `## Related PRs` as the last section, before any tool footer: an ordered list in stack order. For already-opened sibling PRs use `#<number> — <scope> (<status>)`, put the current PR in bold, and list planned PRs as `_<scope> — not opened yet_`.
   - **Never pass a literal `#PRNUMBER` placeholder to `gh pr create`** (`pi-automode` blocks unresolved placeholders in external PR bodies). In the initial `gh pr create --draft` call, write the current PR entry without a number (`**This PR — <scope>**`), then once the PR is created and its `#<number>` is known, run `gh pr edit <number> --body ...` to update that line to `**#<number> — <scope> (this PR)**`.
   - If `gh pr create` fails with an Enterprise Managed User (`EMU`) authorization error on a personal repository (e.g. `themouette/*`), run `gh` with the matching account token: `GH_TOKEN="$(gh auth token --user <repo-owner>)" gh pr ...`.

   Example (final body after `gh pr edit`):
   ```
   ## Context

   Part of a stack: bring the rich-text editor to parity with the textarea prompt, so it can replace it.
   This PR: adds `@` and `/` autocomplete to the rich-text editor.

   ## Related PRs

   1. #42 — Editor document model (merged)
   2. **#43 — Autocomplete in the rich-text editor (this PR)**
   3. _Skill pills — not opened yet_
   ```

4. **Flags.** Blast Radius names each flag and its default value. QA gives one link with the flag on (new behavior) and one link with the flag off (unchanged behavior). Use the override mechanism from the PR instructions.

5. **Draft.** Create the PR as a draft.

Then immediately update `STATE.md` on disk using `edit`:
- Set the `Status` column to `Done`
- Set the `PR` column to the PR URL
- Set `PR Status` to `Draft`
- Check the `- [x] PR created` checkbox in the plan's section

**Refresh siblings.** For each sibling PR in STATE.md, read its state on GitHub. If it is open (draft or ready for review), replace only its `## Context` and `## Related PRs` sections, or add them if they are missing. Keep all other content of the body unchanged, byte for byte. Do not run a full rewrite, and do not change the draft state. Skip merged and closed PRs.

---

## Rules

- Complete each step fully before starting the next.
- PR descriptions describe product changes and intent, not files or functions.
- Never skip Step 1 — the context it provides is required by all subsequent steps.
- If the target plan file (`<plan-file>`) does not exist, stop and tell the user immediately.
- Do not rewrite the plan file for low-impact review findings — record them under `### Review notes for implementation` in `STATE.md` and pass them to the **worker** in Step 6. Only modify the plan file when findings have high structural impact (asking first in Interactive mode, or updating and stopping with `Blocked` status in Detached mode).
- In Interactive mode, never split a plan automatically in Step 5 — always ask the user when `plan-splitter` recommends a split.
- Do not start implementation (Step 6) if the plan status in `STATE.md` is `Blocked` or not yet reviewed (`Plan Reviewed` / `Assessed`).
- **Context check (Interactive mode only)**: after Step 5 completes, estimate how much of the context window has been consumed. In Interactive mode, if it is above 50%, do not proceed — instead, tell the user:

  > Context is above 50% used. To avoid the workflow stalling mid-run, I recommend clearing context and resuming from this step.
  > Run: `/dev <plan-file>`
  > STATE.md is up to date, so the workflow will resume from the correct point.

  Then ask: **"Clear context and resume, or continue anyway?"** Only proceed if the user chooses to continue. (In Detached mode, skip this prompt and continue.)
