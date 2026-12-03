Claude Code
===========

Claude Code commands and agents are stored in the `claude` directory.

Run `./install claude` to link them into `~/.claude`.

## Commands

- `/brief <brief-file>` — turn a brief into `main.md` plus `subplan/` files ready for `/dev`.
- `/dev <plan-file>` — orchestrate the full development workflow from plan review through implementation, code review, and draft PR.
- `/curate [base-ref] [--yes]` — rewrite `<base>..HEAD` commit history with hindsight into a clean sequence while verifying `HEAD^{tree}` stays identical.
- `/prune <path-or-module> [--yes]` — remove dead helpers/wrappers and merge redundant tests into table/scenario tests (verified net-negative LoC).

