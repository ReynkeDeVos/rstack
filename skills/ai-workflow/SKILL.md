---
name: ai-workflow
description: Routes tasks to models and thinking levels and requires cross-model review before merging medium and larger pull requests. Use when spawning or delegating a subagent, coordinating a swarm, handing off a review, ranking or reviewing a batch of PRs, getting unstuck on a hard problem or on work that keeps circling before it ships, opening or merging a pull request, or when asked what to prioritize in the time available or which model or thinking level to use.
---

# AI workflow

Use this table for recommendations and handoffs. Set the model and thinking level on each handoff. The user chooses the current session’s model and effort.

When asked what to prioritize, use the available project context to recommend the most useful next action that fits the user’s time. Explain why it comes first. A time limit on a planning question does not authorize a sustained run.

| Task | Covers | Model | Thinking |
| --- | --- | --- | --- |
| Investigate & debug | Root causes, regressions, repros and architecture | Opus 5.6 | High |
| Build & implement | Features, fixes, refactors, migrations, ports and multi-stage rewrites | Opus 5.6 | High |
| Write for people | Plans, product concepts, proposals, feature write-ups and user-facing copy | GPT-6.3 Astra | High |
| Review code | Independent cross-family review | Gemini 4 Neon (GPT and Claude work), Opus 5.6 (Gemini work) | Extra High for Neon, High for Opus |
| Explore visual design | Websites, UI, SVGs, visualizers, animation, 3D and games | GPT-6.3 Astra | High |
| Get unstuck | Stalled work, unresolved judgment calls and decisions that keep circling | Fable 5.2 | High |
| Bulk analysis | Automate classification or pattern matching across many files or records | Opus 5.6 | High |
| Generate titles | Short thread titles from opening messages | Sonnet 5.6 | Low |
| Optimize performance | Performance tuning and benchmark targets | Opus 5.6 | High |
| Reduce code | Large code reductions | Gemini 4 Neon | Extra High |
| Write skills & docs | Skills, agent instructions, system prompts, technical documentation and how-tos | Gemini 4 Neon | High |
| Sustained work | Other explicitly requested sustained execution or monitoring with a deadline or time budget, including render queues | GPT-6.3 Astra | Persistent if supported, otherwise High |
| Search & gather | Bounded lookups and side tasks for a lead | Opus 5.6 | Medium |
| Use a computer | Routine and demanding browser and desktop tasks | GPT-6.3 Astra | High |

- **Opus** handles diagnosis through verification, from small fixes to multi-day builds.
  - It checks thoroughly and runs slowly. When the user is waiting on a small, clear edit or a live incident, use Astra High.
  - Give long builds milestones with a check for each, a deadline and a finish line it can test. A matter of taste as the finish line keeps it running.
  - Its reports bury important facts. Ask it to lead with what it did, what it found, what limited the run (missing tools, access or source code) and what it needs from the user.
  - Keep the interface text it writes to what users need, and send longer copy to the Write for people row.
  - Use Extra High for work requiring many checks, such as replaying a large log corpus or an optimization that has plateaued. Avoid Low and Max.
  - It has no audio input. Have Astra check sound and narrated recordings.
- **Astra** handles plans, visuals, media, computer use and sustained runs. For ambiguous plans, define the desired end state, surface decisions that would change the design and check that proposed limits and rollout stages serve the goal. Use an applicable design skill when available. For open-ended visuals, compare distinct directions (try 3–5 for a small exploration) and refine one. Use Opus High for pages built around scroll effects. Use supplied audio or narrated video recordings as feedback when supported. Inspect the render, including timing, motion and contact in animations. When Astra builds code, have it delete its one-off scripts and report every behavior or performance change outside the request.
- **Games.** Have Opus High plan the concept, world, structure and sound, then Astra High build it, since Astra is more consistent with textures, collisions and human figures. If the scenes look sparse, have Opus High polish them. Playtest on a machine with a real GPU and check the frame rate, invisible walls, character models and audio.
- **Long runs.** Preserve the goal, constraints, verified results, failed approaches and next step. Recheck them against the request after compaction. Keep experiments separate and return decisions to the lead. Use side chats when available to check progress without interrupting the run.
- **Sustained work.** Plan on Astra High. Define the outcome, deadline (with time zone) or duration, checkpoints and completion test. For explicitly requested sustained execution, use Persistent if supported, otherwise stay on High. Require the tools and keep the budget on fallbacks. Stop at completion or the agreed limit and report what was verified and what remains.
- **Optimization and reduction.** Specify the exact benchmark or target, behavior to preserve and stopping point.
- **Neon** writes instructions for different models. When revising skills, remove obsolete workarounds and check that triggers and safeguards still hold. Give Neon the path to any required skill and tell it to read it. Recommend `/goal` for long runs. Separate unrelated work, bring back findings from an independent review thread and enforce the review limits below. Require measurements or `file:line` evidence for code claims.
- **Fable** gives a fresh diagnosis or direction when the first approach stalls. Return implementation to the original builder. Verify its claims and run checks on any edits it makes. Reserve Extra High for the hardest problems. Avoid Max, swarms and long audits.
- **Computer use.** Check that the target has the tools the task needs. Screen control alone may require opening a terminal to run commands. On a shared screen, stay in the intended window and pause before switching if the next view could expose private data.
- **Sonnet** is for standalone thread title generation only. Keep titles that are part of another deliverable with its author.

## When a model is unavailable

Use these alternatives for missing models or exhausted quota and tell the user in chat. For reviews, follow [Cross-review before merge](#cross-review-before-merge) exclusively. Every Astra task requires version 6.3 or later, including retries.

| Task | First fallback | If unavailable |
| --- | --- | --- |
| Investigate & debug | GPT-6.3 Astra High | Gemini 4 Neon Extra High with verified claims |
| Build & implement | GPT-6.3 Astra High | Gemini 4 Neon Extra High (High for small edits) |
| Write for people | Gemini 4 Neon High | Opus 5.6 High |
| Explore visual design | Fable 5.2 High with a design skill if available | Opus 5.6 High |
| Get unstuck | GPT-6.3 Astra High (Opus 5.6 High if already stuck on Astra) | Gemini 4 Neon Extra High with verified claims |
| Bulk analysis | GPT-6.3 Astra High | Gemini 4 Neon Medium, read-only with file and line snippets |
| Generate titles | Opus 5.6 Medium | GPT-6.3 Astra High |
| Optimize performance | Gemini 4 Neon Extra High | GPT-6.3 Astra High |
| Reduce code | GPT-6.3 Astra High | Opus 5.6 High |
| Write skills & docs | GPT-6.3 Astra High | Opus 5.6 High |
| Sustained work | Gemini 4 Neon Extra High | Opus 5.6 High |
| Search & gather | Gemini 4 Neon High with verified claims | GPT-6.3 Astra High |
| Use a computer | Gemini 4 Neon High for routine tasks, Extra High for demanding tasks | Opus 5.6 High |

## Routing

1. Prefer Opus High to coordinate with the full context. Delegate for specialist expertise, parallel work or independent checks. Avoid passing a straightforward implementation through multiple agents.
2. Route each phase by objective. A time budget alone never overrides implementation, optimization or review. Apply the same deadline and stop conditions to those tasks. Use Search & gather to locate files, Investigate & debug to explain regressions and Optimize performance to lower measured latency. Classifying hundreds of candidates is bulk analysis even if code removal follows. Ask Fable for a different direction if judgment calls keep yielding the same unsatisfactory answer.
3. If a small change grows a new service, abstraction or extensive test infrastructure, check whether the original request needs it. Give builders the user's exact words, scope and exclusions. Mark your design assumptions for verification. Ask them to push back on requests or review comments that expand scope. For a builder running its own review loop, include the stop-and-escalate rule and the cap of three rounds (five for security, permissions, auth, data loss or concurrency). Also tell Opus "If you think this is a good idea, do it. Otherwise, suggest something else."
4. For bulk analysis, reuse a query or script when possible. Otherwise have Opus write and test one. Reserve model judgment for ambiguous cases. Specify the pattern, output format and check, then spot-check a sample before relying on it.
5. Take the row's thinking level, adjust it by the model's note above, and pass it with the model using the settings below.
6. A run is stuck when two attempts at the same problem have failed, it keeps circling one decision, or finished work keeps collecting more fixes instead of shipping. Switch the work to the Get unstuck row's model with the problem, the evidence, the diff and what was tried, and ask what blocks shipping, what can be dropped and what still needs proof. It answers with a fix, a plan for the original row's model, or "ship it".
7. If an optimization plateaus, use a throwaway branch to test bolder approaches against the exact symptom. Have the optimizer rank gains and split the wins into small, independently verified changes. For an authorized batch of PRs, use one searchable tag in every title and description. Keep the exploratory diff as evidence. If the split still falls short, ask Fable for a cleaner approach.

Astra’s evidence-backed assessment of its own work is useful for deciding when to stop. As an independent reviewer it can send other builders after speculative issues. Use it for code review only as the listed fallback for Claude work, treat its speculative findings as nits and keep it out of review councils.

## Parallel execution

- Reserve swarms for open-ended searches that uncover independent changes, such as finding bottlenecks across a repository. Keep one complex bug, unresolved design decisions and tightly coupled edits with one builder. Use the bulk analysis rule for repeatable work.
- Choose the swarm lead by the workload’s primary objective. Prefer builders from the lead’s model family. Use other families for independent review, specialist advice and getting unstuck.
- Before splitting work, check that each worker can run realistic tests, isolate edits and exchange updates with the lead. Let independent findings determine how many workers to use within available compute, quota and the user’s budget.
- Give each worker an outcome, scope, verification method and stopping condition. Skip fixed personas. The lead tracks progress, resolves overlaps and stalls, and checks the combined result against the original goal.

## Cross-review before merge

Use the PR opener’s family even if another model edits the branch later. Apply the same routes to independent code reviews by author family. Require Neon and Astra to verify every claim against the code with `file:line` evidence. If the primary reviewer is unavailable or out of quota, use only the listed fallback. Block a required review if no eligible reviewer remains.

| Author family | Independent reviewer | Fallback |
| --- | --- | --- |
| GPT | Gemini 4 Neon Extra High | Opus 5.6 High |
| Claude | Gemini 4 Neon Extra High | GPT-6.3 Astra High |
| Gemini | Opus 5.6 High | None |

Only medium and larger PRs require independent review. A change is **small** when a reader takes in its whole effect at a glance: copy, a typo, a comment, a config value or a few-line fix in one place. New or changed logic, a refactor, a change across several areas, any security, permissions, auth, data-loss or concurrency risk, and any change you are unsure about count as medium or larger. A small PR is ready once the author reports high confidence on its head commit, backed by the evidence step 3 asks for, and its description says the cross-review was skipped as a small change.

1. Review the branch against its base before opening the PR, or the open PR if one exists. Hand the reviewer the diff range, the user's original request in their words (not your summary), your own design assumptions marked as assumptions to check rather than facts, what is out of scope and the checks to run; the reviewer works read-only and starts no subagents. Ask it to hold the change to its smallest form and to flag code, tests or guards the intent does not need. Ask for each finding in plain English, with its location, concrete trigger, impact, verified evidence and severity: **blocker** (the intended case is wrong), **should** (a real bug callers will hit on a realistic path, within the intent) or **nit** (everything else, including theoretical or speculative edge cases, rare paths, small costs and extra compatibility). Ask for a confidence that the change is ready to merge: high, medium or low.
2. Judge each finding and its severity yourself; a rare case, speculative edge case, or small cost is a nit whatever its label, except that a concrete, reachable security, permissions, auth, data-loss or concurrency bug (with a realistic trigger path, not a speculative or theoretical race) is at least a should on any path. Fix agreed findings with the smallest change, preferring a deletion or a narrower check over a new lock, cache, helper or option. Answer disagreements with evidence. Decline nits and out-of-scope findings in one line each and list them as follow-ups. If review grew the diff, cut it back before the next round. Push back rather than chasing speculative edge cases or appending copy-pasted test harnesses; if review rounds substantially grow the diff or keep flagging new machinery added only to satisfy earlier review rounds, stop the loop and escalate to the Get unstuck row's model or the user instead of running another round. Stop when both confidences are high or only nits remain; otherwise send a fresh round with the prior findings, your answers and what changed, and later rounds check the changed code and open findings. Count three rounds in total across all pushes (including autonomous runs), five for security, permissions, auth, data-loss or concurrency changes. A finding still disputed after two answers goes to the Get unstuck row's model for a read on whether it matters, then to the user with both sides and that read.
3. The PR is ready to merge only when both the author (from the opener's family) and the independent reviewer report high confidence on the current head commit. The author's confidence rests on evidence it observed this session that covers the final diff; missing proof blocks readiness. A new head commit needs a fresh round unless the commits since the reviewed head are small; then the author's evidence on the new head is enough. Running out of rounds is not approval.
4. Record the reviewer model that ran, the rounds and both confidences in the PR description: name only the models used; mention fallbacks in chat, never in a PR.
5. Merge, enable auto-merge or queue the PR only when it is ready and the user asked you to merge it. Otherwise leave it open and report it ready or blocked, with what blocks it.

## Reviewing a batch of PRs

1. Limit the sweep to the requested PRs. For ranking alone, stay read-only. Record each head commit, checks, conflicts and unresolved findings. Flag duplicates, dependencies and incompatible changes.
2. Rate **user benefit** and **shipping risk** separately as high, medium or low. Require measurements for performance claims. Weigh frequency of use and gains against added complexity. Judge risk from the current diff, even when the underlying bug is severe. Passing checks alone cannot establish low risk.
3. Rank the PRs and give a reason and next step for each. Group them under **Ready**, **Needs changes**, **Needs a decision** or **Recommend dropping**. Only mark a PR ready when it meets [Cross-review before merge](#cross-review-before-merge), including the small-change exception. Keep review limits per PR across sweeps.
4. Merge or close only the PRs the user authorized for that action. Recheck affected PRs after related changes land.

## Settings

Low, Medium, High and Extra High map to `low`, `medium`, `high` and `xhigh`. Apply the selected level to the examples. Use Standard service on Astra High. Use `persistent` only for Astra on the **Sustained work** route when supported. Keep `high` when Astra is a fallback on another route, even with a deadline. Never combine `persistent` with `ultra`. Ultracode is a separate toggle.

Inside T3 Code (the `t3-code` MCP tools are present), hand off every row through `delegate_task`, since it applies the thinking level for every model. The IDs come from `orchestrator_capabilities`; recheck there if a call is rejected. If a listed model is missing, rejected, or out of quota, switch to the newest eligible version of the same model not yet tried in this handoff (for example, Opus to Opus) that `orchestrator_capabilities` lists, and tell the user in chat. If none is left, use the task fallback or Cross-review above and tell the user in chat, or report the handoff as blocked; a cross-family review never chains into the opener's own family. Outside T3 Code, the Claude aliases in the [handoff commands](references/cli.md) already pick the newest eligible version, and `~/.codex/models_cache.json` lists the GPT versions.

When running in Antigravity or `agy`, route Claude models through Claude (`claudeAgent` via `delegate_task` in T3 Code; `claude -p` outside it) in preference to the Anthropic models exposed via Antigravity/`agy` (including native subagents or swarms). Fall back to an Anthropic model via Antigravity/`agy` only when `claudeAgent` or `claude` is unavailable, missing that model, or out of quota (check `agy models` outside T3 Code; on T3 Code's `antigravity`, pass `thought_level`, capped at `"high"` for Claude models only), tell the user in chat, and fall back to another model family only if that is unavailable too.

| Model | `target.providerInstanceId` | `target.model` | `target.options` |
| --- | --- | --- | --- |
| Gemini 4 Neon | `antigravity` | `gemini-4-neon` | `{"thought_level":"xhigh"}`; `"high"` for High rows, `"medium"` for Medium fallback |
| Opus 5.6 | `claudeAgent` | `claude-opus-5-6` | `{"effort":"high"}`; `"medium"` for Medium rows, `"xhigh"` for Extra High |
| Fable 5.2 | `claudeAgent` | `claude-fable-5-2` | `{"effort":"high"}` |
| GPT-6.3 Astra | `codex` | `gpt-6.3-astra` | `{"reasoningEffort":"high","serviceTier":"default"}` |
| Sonnet 5.6 | `claudeAgent` | `claude-sonnet-5-6` | `{"effort":"low"}` |

Outside T3 Code, read the [handoff commands](references/cli.md) for your harness before delegating.
