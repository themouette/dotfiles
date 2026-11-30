---
description: Review a coworker's PR with the code-review-reporter agent
argument-hint: "<PR-number-or-URL>"
---

# /review-pr — Review a coworker's PR

PR: `$ARGUMENTS`

If `$ARGUMENTS` is empty, ask the user for a PR number or URL before doing anything else.

---

## Step 1 — Resolve the PR

Run:

```bash
gh pr view $ARGUMENTS --json number,title,body,baseRefName,headRefName,author,additions,deletions,changedFiles
```

Collect the PR number, title, description, base and head refs, author, and size.

If the command fails (not in a git repo, no `gh` authentication, unknown PR), stop and tell the user immediately.

---

## Step 2 — Fetch the PR read-only

Fetch the PR head into a local ref **without touching the working tree or switching branches**:

```bash
git fetch origin pull/<N>/head:refs/remotes/pr/<N>
```

where `<N>` is the PR number from Step 1. Do NOT checkout the PR branch.

If the fetch fails, stop and tell the user.

---

## Step 3 — Delegate to code-review-reporter

Launch the **code-review-reporter** subagent. In the prompt, include:

- The PR title, description, author, and size (additions/deletions/changed files)
- The repo cwd (the current repository)
- The diff command to scope the review:
  ```bash
  git diff <baseRefName>...refs/remotes/pr/<N>
  ```
- Instruction to review **only this PR's changes** — use the diff command above instead of `git diff HEAD~1`, and read surrounding code as needed for context
- Instruction to produce its standard structured report (untested code paths, security vulnerabilities, code structure improvements, unused code, actionable conclusions)

Expect the full report back in a single call.

---

## Step 4 — Clean up the fetched ref

As soon as `code-review-reporter` returns its report (before presenting the report or asking the user anything), delete the temporary ref so non-interactive runs (`pi -p`) never leave dangling refs behind:

```bash
git update-ref -d refs/remotes/pr/<N>
```

If a follow-up discussion later needs to inspect the PR commits or diff again, re-fetch `refs/remotes/pr/<N>` on demand and clean it up again when done.

---

## Step 5 — Present and optionally post

Present the subagent's findings in two blocks, in this exact order (so the user sees the summary at the bottom and can scroll up for the full report):

1. **`## Full Report`** — include the complete structured report returned by `code-review-reporter`.
2. **`## Summary`** — a concise summary of the key findings and overall conclusion.

Then ask: **"Do you want me to post this report as a comment on the PR?"**

- **If yes**: draft the comment in Markdown (full report, friendly framing), show it to the user for approval, then post it with:
  ```bash
  gh pr comment <N> --body-file <draft-file>
  ```
- **If no**: stop. The report stays in the conversation.

Never post to GitHub without showing the user the exact comment and getting explicit approval.

---

## Rules

- Report-only until the user explicitly approves posting — the review never mutates the PR, the branch, or the working tree.
- Do not checkout the PR branch; work from the fetched `refs/remotes/pr/<N>` ref.
- Always clean up `refs/remotes/pr/<N>` immediately after the subagent finishes (Step 4), before presenting the report. Re-fetch on demand if needed in follow-up turns.
- If the PR is enormous (hundreds of changed files), tell the user before launching the review and ask whether to proceed or scope it to a subset of files.
