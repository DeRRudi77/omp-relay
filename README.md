# omp-relay

Repo-agnostic change pipelines for omp. Feature, bug, and implement runs reuse the current Git worktree or a checkout already selected for the change. Otherwise, a run from the main checkout creates an isolated worktree. Relay does not remove a checkout it reused.

| Skill | What it does |
|---|---|
| `/relay-feature` | investigate → implement → complexity check → test → browser verify (when runnable) → docs-sync → merge the base branch → two-lens review (threat; consumer/docs) → resolve blockers and offer non-blocking fixes or follow-up filing → commit and PR/MR |
| `/relay-bug` | like `/relay-feature`, but a failing repro test must exist (red) before any fix is written |
| `/relay-implement` | implement an approved plan in a worktree, no test/review/docs pipeline |
| `/relay-review` | review a diff, branch, worktree, file, or PR/MR with two parallel reviewers (threat; consumer/docs), without editing code; post Conventional Comments or file configured follow-ups only with your approval |
| `/relay-grug` | complexity review |
| `/relay-verify` | drive a change in a real browser (omp's own isolated one) to confirm it renders, behaves, has no new console errors, and respects isolation boundaries |
| `/relay-init` | create or refresh a repo's `.omp/relay.md` profile |
| `/relay-commit` | commit (short Conventional Commits), push, open a PR (GitHub) or MR (GitLab, others) with a CLI-to-API fallback; then watches the pipeline and fixes failures itself; adds the plan's apply side effects and unrelated drift to the description when a plan is posted; optionally posts a review request to Slack; also what `/relay-feature` and `/relay-bug` end with |

Agents: `relay-investigator`, `relay-bug-reproducer`, `relay-implementer`, `relay-test-writer`, `relay-verifier`, `relay-threat-reviewer`, `relay-consumer-reviewer`, `relay-docs-sync`, `relay-grug`.

Both lenses use the same [review policy](plugins/relay/skills/relay-review/references/review-policy.md) instead of blanket blocking floors. Category, severity and reachability are assessed separately. The profile's `Review priorities` sets severity for matching findings, not whether they block. A finding blocks only with concrete evidence of a reachable, material defect in the change's scope, outside any explicitly accepted risk bound.

Each finding is a Conventional Comment marked `(blocking)` or `(non-blocking)`. Out-of-scope findings, as the policy's Scope section defines them, are non-blocking follow-ups; security ones stay in chat for your security channel. A complete review with no pending blocker decision ends with `ship` or `needs work`. See the policy's [Scope](plugins/relay/skills/relay-review/references/review-policy.md#scope), [Comment format](plugins/relay/skills/relay-review/references/review-policy.md#comment-format) and [Verdict](plugins/relay/skills/relay-review/references/review-policy.md#verdict) sections.

Non-blocking findings do not require rework. Once no blockers or blocker decisions remain open, `/relay-feature` and `/relay-bug` ask once which in-scope non-blocking findings to fix and, if the tracker configures the **Follow-up** event, which out-of-scope findings to file as issues. Relay asks only when there is something to choose and defaults to none. Relay batches blocker fixes and checks them against the evidence each reviewer said would close the finding. Substantive rework gets a delta review; meaning-preserving wording edits get a focused check. If reviewers still disagree after one targeted recheck, the maintainer decides whether to fix, reject with evidence, or accept a bounded risk. An unresolved blocker never clears because the review reached its round limit.

Posting a PR/MR review requires the complete diff pinned to the merge base and head, read from local Git objects, and the complete review history. A forge-rendered diff does not establish coverage. Incomplete reviews, including when the policy cannot be loaded, are chat-only: any findings are shown without a verdict, and nothing is posted.

`/relay-review` never submits a forge request for changes. It approves on the forge only if you ask and the verdict is `ship`. It lists out-of-scope findings as follow-ups and files them only if you choose them and the repo configures the **Follow-up** event.

Posted review comments and summaries end with a robot emoji and the AI model’s name, for example `:robot: Claude Opus`.

On a PR/MR, standalone `/relay-review` runs a full review unless you give or confirm a baseline: the reviewed head, the target branch and merge base it was reviewed on, the guidance, linked criteria and other authoritative inputs that review used, and that review's findings still open with their dispositions (or that there were none). With a baseline whose merge base and governing inputs still match and whose head is an ancestor of the current head, it reviews only the delta, or only the earlier findings when the head is unchanged; otherwise it runs a full review and says why. It never takes a baseline from the PR/MR history. Existing threads, review comments and PR Conversation comments are evidence, not a baseline: a finding with the same root cause is reassessed rather than posted again, and a resolved thread or an author's reply never closes or accepts one. Posting is capped at five new findings across inline comments and the summary, blockers first. Chat still shows all findings. The summary lists unposted blockers and the state of every earlier finding, and the verdict counts every blocker. Before each write it checks the revision again and any accepted risk bound the verdict relies on, and asks again if either changed.

Every skill and agent is prefixed `relay-`. omp does not namespace agents, and it gives a clashing skill name to whichever source ranks higher, which would break the skills' links to each other (`skill://relay-feature/references/...`). Invoke a skill as `/skill:relay-bug`.

## Install

```
omp plugin marketplace add derrudi77/omp-relay
omp plugin install relay@omp-relay
```

Run `/reload-plugins` in a running session.

## Requirements

- **Models (optional).** Every agent resolves its model from its own role, `relay_<agent>` (dashes become underscores), then from the shared `relay_default` role. If neither is set, the agent uses omp's normal task-agent model. Configure nothing, one default, or any subset of agents:

  ```yaml
  modelRoles:
    relay_default: <provider/model[:thinking]>       # used by every relay agent not listed below
    relay_investigator: <provider/model[:thinking]>
    relay_grug: <provider/model[:thinking]>
    relay_implementer: <provider/model[:thinking]>
    relay_test_writer: <provider/model[:thinking]>
    relay_verifier: <provider/model[:thinking]>
    relay_diff_reviewer: <provider/model[:thinking]>      # shared by both reviewers below
    relay_threat_reviewer: <provider/model[:thinking]>
    relay_consumer_reviewer: <provider/model[:thinking]>
    relay_bug_reproducer: <provider/model[:thinking]>
    relay_docs_sync: <provider/model[:thinking]>
  ```

  Resolution order per agent: `task.agentModelOverrides.<agent-name>` → `relay_<agent>` → `relay_default` → omp's task-agent fallback. The two reviewers check `relay_diff_reviewer` between their own role and `relay_default`, so one entry covers both lenses and a per-lens entry splits them. Leave a role out to inherit the default.

  Mixing model families tends to catch more: when a Claude model implements, put the reviewers (and the test-writer, grug and bug-reproducer, which check its work) on an OpenAI model, or the other way round.

  Upgrading from 0.6: the tier roles `relay_light`, `relay_fast`, `relay_build` and `relay_deep` are no longer read. Rename them to per-agent roles or collapse them into `relay_default`.

  Upgrading from 0.10: `relay-diff-reviewer` is split into `relay-threat-reviewer` and `relay-consumer-reviewer`. An existing `relay_diff_reviewer` role still applies to both; a `task.agentModelOverrides.relay-diff-reviewer` entry must be renamed.

- `git`. `wtp` is used for worktrees when the repo has a `.wtp.yml`; otherwise plain `git worktree`.
- `gh` or `glab` for opening the PR/MR, unless the repo's profile gives its own recipe. If the CLI is missing or fails, `/relay-commit` falls back to the forge's API through the same tool.

## Configuration: `.omp/relay.md`

The plugin has no settings of its own. omp's plugin settings (`omp plugin config`) are for extension modules; skills are plain markdown and cannot read them, and the things that vary here (gate command, PR recipe, tracker) differ per repo anyway. Everything lives in `<repo>/.omp/relay.md`, which the skills and agents read first. Without it they fall back to the repo's `AGENTS.md` / `CLAUDE.md`. Run `/relay-init` to draft one from the repo, or start from [the template](plugins/relay/skills/relay-init/templates/relay.md).

Sections: Project, Gate, Layers, Hard rules, Test conventions, Review priorities, Review examples, Complexity hot spots, Docs map, Verify, Delivery, Tracker, Worktree, Conditional skills. All optional.

Ticket trackers are not built in. A `## Tracker` section tells the skills how to detect, fetch and update tickets with whatever MCP tools you have mounted. Its optional **Follow-up** event tells Relay how to file out-of-scope findings you choose, even when the work has no source ticket. See [tracker.md](plugins/relay/skills/relay-feature/references/tracker.md).

Delivery settings (`## Delivery`): commit style, base branch, base sync (`merge` by default, or `rebase`), an exact PR/MR recipe, attribution (`Assisted-by: omp:<model>` commit trailer and PR/MR footer by default; `pr-only` or `none` to cut back), an optional prose-pass skill, CI watch (on by default), how a posted plan is triggered (if it needs a trigger), and a Slack review request (off by default; name a channel to post the PR/MR link with a short description once the pipeline is green, through a mounted Slack MCP). `/relay-commit` reads them; see its `Settings` table for defaults.

When `/relay-feature` or `/relay-bug` opens a PR/MR, its description lists deferred or accepted findings under **Open review findings** and out-of-scope findings under **Follow-ups**, with links to any issues filed. Out-of-scope security findings are never listed there.

## Updating

```
omp plugin marketplace update omp-relay
omp plugin upgrade relay@omp-relay
```

Upgrades are detected by the `version` in `.omp-plugin/marketplace.json`; bump it with every change.

## License

MIT
