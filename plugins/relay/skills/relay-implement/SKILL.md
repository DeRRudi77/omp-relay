---
name: relay-implement
description: "Execute an already-approved plan in the selected checkout via the relay-implementer agent: the implement-only slice of /relay-feature (no test/review/docs pipeline). Use for /relay-implement, build this plan, or when handed a plan to code up."
argument-hint: "<the plan, or a plan file/area to implement>"
---

Coordinate execution of the plan in the `User:` text. You orchestrate; the **relay-implementer** agent writes the code in the selected checkout.

## Steps

1. **Guidance.** Resolve `PROFILE` as in `skill://relay-feature/SKILL.md` ("Project guidance"): `.omp/relay.md` if present, else `AGENTS.md` and/or `CLAUDE.md` of the main checkout, else infer the gate from `Makefile` / `package.json` / `bin/` / CI config and say so.
2. **Select the working checkout.** Follow the reuse-first procedure in `skill://relay-feature/references/worktree.md`. Slug the task if a branch or worktree is needed. Record `WORKTREE_PATH` and whether Relay created the worktree.
3. **Implement each plan step** with `task` (`agent: relay-implementer`). Shared `context` = `PROFILE` verbatim + the plan + this line verbatim: **"Use `<WORKTREE_PATH>` as the only checkout for this change. Run commands from that directory and resolve all repository paths under it."** Give each item a `solutionSpace`. Verify each result (`git -C <WORKTREE_PATH> diff --stat`) before the next step.
4. **Finalize.** Run the profile's gate yourself from `WORKTREE_PATH`. If the change touched anything the profile says must be regenerated, confirm the implementer did it. Report the result.
5. Ask whether to merge back or keep the branch for a PR/MR.
6. **Cleanup** per the worktree reference, only for a worktree Relay created in this run and only when the user says the work is merged or abandoned.

Need tests, review, and docs sync too? Use `/skill:relay-feature` instead.
