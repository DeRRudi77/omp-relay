# Select the working checkout

Shared by `relay-feature`, `relay-bug`, and `relay-implement`. Reuse a linked Git worktree or a checkout already selected for the change. Create an isolated worktree only when starting from the main checkout without such a selection.

## Select before creating

Run this probe from the launch directory. If Git cannot identify the checkout, stop rather than guessing a path. If the user or launch context explicitly assigned the current checkout to this change, pass its resolved Git checkout root as `SELECTED_CHECKOUT` for this probe; otherwise leave it unset. Do not search for or create a workspace through the launcher.

```bash
CHECKOUT="$(git rev-parse --show-toplevel)" || exit 1
GIT_DIR_PATH="$(git rev-parse --absolute-git-dir)" || exit 1
COMMON_DIR="$(git rev-parse --path-format=absolute --git-common-dir)" || exit 1
if [ "$GIT_DIR_PATH" != "$COMMON_DIR" ] || [ "$CHECKOUT" = "${SELECTED_CHECKOUT:-}" ]; then
    printf 'reuse %s\n' "$CHECKOUT"
else
    printf 'create\n'
fi
```

- **Reuse:** Record the printed absolute path as `WORKTREE_PATH` and mark it as reused. Keep the current topic branch and existing edits. If the checkout is on the delivery base or detached, use `git switch -c <topic>` in `WORKTREE_PATH`, using the repo's branch naming convention (default `worktrees/<slug>`). Branch from the current `HEAD`; if switching fails, stop. Skip worktree creation, post-create hooks, and worktree cleanup.
- **Create:** Use the recipe below and record that Relay created the worktree. A profile `## Worktree` section, or a worktree convention in `AGENTS.md` / `CLAUDE.md`, overrides this creation recipe, not the reuse decision.
- Resolve `BASE` for either path from the repo's delivery settings or the remote default below. Do not use the reused topic branch or its upstream as the review base.

## Create

```bash
SLUG=<slug>   # lowercase, hyphens, <=30 chars, derived from the task
ROOT="$(git worktree list --porcelain | awk '/^worktree /{print substr($0,10); exit}')"   # main checkout, works from inside another worktree
BASE="$(git -C "$ROOT" symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')"
BASE="${BASE:-$(git -C "$ROOT" branch --list main master --format '%(refname:short)' | head -1)}"
git -C "$ROOT" fetch --quiet origin "$BASE"      # branch off the remote tip, not a stale local copy

if [ -f "$ROOT/.wtp.yml" ] && command -v wtp >/dev/null 2>&1; then
    WORKTREE_PATH="$(cd "$ROOT" && wtp add -b "worktrees/$SLUG" --quiet)"      # applies the repo's post-create hooks
else
    WORKTREE_PATH="$ROOT/.worktrees/$SLUG"
    grep -qxF '.worktrees/' "$ROOT/.git/info/exclude" 2>/dev/null || echo '.worktrees/' >> "$ROOT/.git/info/exclude"
    git -C "$ROOT" worktree add -b "worktrees/$SLUG" "$WORKTREE_PATH" "origin/$BASE" >/dev/null
fi
echo "$WORKTREE_PATH"
```

- Branch is `worktrees/<slug>` unless the profile says otherwise; it branches off `origin/$BASE` (the default branch's remote tip). `wtp` picks its own start point; the [sync](#sync-with-the-base-branch-orchestrator-only) before review brings it current either way.
- If the branch already exists (resuming work): `git -C "$ROOT" worktree add "$WORKTREE_PATH" worktrees/$SLUG`, or `wtp add worktrees/$SLUG --quiet`.
- Capture the printed absolute path as `WORKTREE_PATH`. If creation fails, stop and report; do not fall back to the main checkout.
- The main checkout may hold uncommitted files (e.g. a fresh `.omp/relay.md`). They are **not** in the worktree. Pass what agents need through the delegation `context`, not by path.

## Work inside it

- Keep the same `WORKTREE_PATH` for every phase, including rework, the gate, review, and delivery. Dispatch specialist `task` agents with that path in their context; do not launch them in a new workspace.
- Start each repo shell command in `WORKTREE_PATH` (for example, `cd "$WORKTREE_PATH" && …` if the tool has no `cwd` option). Target repository reads and edits under that path.
- Repo wrappers (`bin/check`, `make`, `npm run`) resolve the repo root themselves; run them from inside the worktree.
- If the profile says the change may touch container/compose definitions, isolate the compose stack per the profile (usually `COMPOSE_PROJECT_NAME=<slug>`).

## Sync with the base branch (orchestrator only)

Before review, bring the branch up to date with the remote base, so the review sees the code that will actually merge, and CI or a merge bot (Atlantis, merge trains) does not hit a conflict the pipeline never saw. Work is usually uncommitted at this point; `--autostash` carries it across.

```bash
git -C "$WORKTREE_PATH" fetch --quiet origin "$BASE"
git -C "$WORKTREE_PATH" merge --autostash --no-edit "origin/$BASE"
git -C "$WORKTREE_PATH" diff --name-only --diff-filter=U    # conflicted files; must be empty
```

- Merge, not rebase, unless the profile's Delivery **Base sync** setting is `rebase` and the branch was never pushed.
- The merge exits 0 even when re-applying the autostash conflicts. The `--diff-filter=U` list is the check. Non-empty: dispatch `relay-implementer` to resolve exactly those files (keep both sides' intent; no other edits) and run the gate. Then `git -C "$WORKTREE_PATH" reset --quiet` (clears the unmerged index entries, keeps the files) and `git -C "$WORKTREE_PATH" stash drop` (the autostash entry git kept). Never `stash pop` it again.
- Branch already has commits and the merge itself conflicted (`git rev-parse -q --verify MERGE_HEAD` succeeds): after the resolution, `git add` the resolved files and `git commit --no-edit` to conclude the merge instead of `reset`; git re-applies the autostash then, and the `--diff-filter=U` check runs again.
- No new commits on the base: nothing happened, carry on.

## Snapshot (orchestrator only)

A tree object of the worktree as it is now, tracked and untracked files (ignored files excluded), without touching the index, `HEAD` or the stash. Two snapshots give the exact diff between them, which is how a re-review sees only the rework.

```bash
snap() { local idx; idx="$(mktemp -u)"; GIT_INDEX_FILE="$idx" git -C "$WORKTREE_PATH" add -A && GIT_INDEX_FILE="$idx" git -C "$WORKTREE_PATH" write-tree; rm -f "$idx"; }
snap    # prints a tree id; later: git -C "$WORKTREE_PATH" diff <earlier-id> <later-id>
```

Note each printed id in your own notes: shell variables and functions may not survive between `bash` calls, so redefine `snap` in each call that uses it.

## Cleanup (orchestrator only)

Only the orchestrator removes a worktree Relay created in this run, and only after the user says the work is merged or abandoned. Skip this section for reused checkouts; their owner handles cleanup. **Subagents never run any of this**; removal destroys uncommitted work.

```bash
# from the main checkout
wtp remove --force <slug>                       # or: git worktree remove --force "$WORKTREE_PATH"
git branch -D "worktrees/<slug>"                # only if dropping the branch; keep it if an MR/PR is open
```

Check `git -C "$WORKTREE_PATH" status --short` first. If it is dirty and the user has not said to discard, ask.
