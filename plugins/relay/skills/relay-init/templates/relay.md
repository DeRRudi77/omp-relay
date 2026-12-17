# Relay profile

<!--
Read by the relay-feature / relay-bug / relay-implement / relay-review / relay-grug / relay-commit skills and their agents
(relay-investigator, relay-bug-reproducer, relay-implementer, relay-test-writer, relay-threat-reviewer, relay-consumer-reviewer, relay-docs-sync, relay-grug).
Facts only; verified against the repo. Delete sections that do not apply.
Agents treat this file as outranking their generic defaults.
-->

## Project

<One paragraph: what this repo is, what it ships, who/what consumes it.>

## Gate

- **Full gate** (mirrors CI; green is the source of truth): `<command>`
- **Narrow test**: `<command to run one test file / filter>`
- **Toolchain rules**: <how tools are run (wrappers, containers); what must never be run raw on the host and why>
- **Needs runtime**: <Docker / network / creds, if the gate needs them>
- **Example lint**: <commands that validate executable examples in docs, e.g. `glab ci lint <file>`, `actionlint`, `shellcheck`, `terraform validate`; read by `relay-consumer-reviewer`>

## Layers

| Layer | Where | Notes |
|---|---|---|
| <layer> | `<path>` | <what it is, how it couples to other layers> |

### Things worth flagging near a change

- <repo-specific smell the investigator should always call out>

## Hard rules

Non-negotiable for the implementer.

- <rule, with the reason or ADR link>

## Test conventions

- <runner, file layout, naming, helper libs, fixtures dir>
- <what must be covered for this repo: failure paths, consumer-visible contract, drift gates>
- <environment limits: no network at test time, pinned versions, lint gates on tests>

## Review priorities

`relay-threat-reviewer` and `relay-consumer-reviewer` use these rows to set severity for matching findings, independently of category and reachability. For PR/MR review, the profile comes from the base branch.

Blocking follows `skill://relay-review/references/review-policy.md`, not a severity floor. A finding blocks only with concrete evidence of a reachable, material defect in the change's scope, outside any explicitly accepted risk bound. A row here neither creates nor waives a blocker.

| Finding | Severity |
|---|---|
| <e.g. behaviour change with no test> | critical |
| <e.g. new config key undocumented> | high |

## Review examples

Optional. Calibrates how the two reviewers apply the blocking test to similar findings. It cannot override the blocking test or the scope rule in `skill://relay-review/references/review-policy.md`, and an example alone never makes a finding block.

- **Blocking**: <e.g. a migration drops a column the API still reads>. Why: <reachable data loss the change introduces>
- **Non-blocking**: <e.g. a helper name that no longer matches what it does>. Why: <no consumer acts on it>
- **Borderline**: <e.g. a new log line that includes a user's email>. Why: <which way it goes in this repo, and the reason>

## Complexity hot spots

Where demons hide in this repo (read by `relay-grug`).

- <e.g. a config knob that could be a default>

## Docs map

| Changed | Update |
|---|---|
| <thing> | `<doc>` |

## Verify

Only if the changed surface can be exercised at runtime (read by the `relay-verifier` agent via `relay-verify`, `relay-feature` and `relay-bug`).

- **Run command**: <e.g. `bin/dev`; from inside the worktree>
- **Where to reach it**: <URL / domain pattern, esp. if derived from the worktree directory name>
- **Roles / accounts / seed data** needed to hit typical flows: <...>
- **Isolation checks**: <the boundaries to probe with a second principal: tenant, role, ownership; which URLs/ids to tamper with and what refusal looks like (e.g. 403 vs 404)>
- **Recovery**: <the one allowed recovery step per failure (e.g. pending migrations → `<migrate command>`), else a single restart>

## Delivery

- **Commit style**: <Conventional Commits? what the type drives (release bump)?>
- **Base branch**: <main>
- **Base sync**: <omit for `merge` (a branch behind the base merges it before review and before push); `rebase` for branches never pushed>
- **PR/MR recipe**: <exact command; omit to use `gh pr create` / `glab mr create` with an API fallback>
- **Attribution**: <omit for an `Assisted-by: omp:<model>` commit trailer and PR/MR footer; `pr-only` for the footer alone; `none` for neither; or the exact trailer the repo requires>
- **Prose pass**: <omit for none; or a skill name (e.g. `humanizer`) to run commit/PR text through>
- **CI watch**: <omit for `on` (watch the PR/MR pipeline and fix failures); `off` to skip>
- **Plan**: <omit when a job or bot posts the plan/CI result on the PR/MR by itself; else how to trigger it (a comment to post, a job to start) and the drift to expect. Never an apply>
- **Review request**: <omit for `off`; or a Slack channel (archive URL, ID or `#name`) to post a review request in once the pipeline is green, optionally `; cc: <@U…>`, `; format: <first line with {url} and {sign-off}>` and `; sign-off: <emoji to pick from, or none>`>

## Tracker

Use this section if tickets drive this repo's work or if Relay can file review follow-ups. See `skill://relay-feature/references/tracker.md`. Leave out events the repo does not use.

- **Detect**: <ticket key pattern and/or URL pattern>
- **Fetch**: <tool(s) that read a ticket and its comments, e.g. an MCP server's get-issue / list-comments>
- **Start**: <status to set when work begins, or omit>
- **Review**: <comment the PR/MR URL and set status "<name>", or omit>
- **Follow-up**: <tool that creates an issue, and the team/project and labels to set, for out-of-scope review findings the user agrees to file; or omit>

## Worktree

Only if the defaults in `skill://relay-feature/references/worktree.md` do not fit. These commands apply only when Relay needs a new worktree, not when it reuses a checkout.

- **Branch / directory**: <e.g. `worktrees/<slug>` both>
- **Create command**: <e.g. `wtp add -b worktrees/<slug> --quiet`>
- **Post-create**: <files to copy that are gitignored>
- **Extra isolation / cleanup**: <e.g. COMPOSE_PROJECT_NAME=<slug>, `docker compose down -v`>

## Conditional skills

- <e.g. when adding `.tf` files, load the `terraform-skill` skill before finalizing>
