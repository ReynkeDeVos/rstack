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
  - It checks thoroughly and runs slowly. For a small, clear edit or a live incident the user is waiting on, recommend Astra High. A session already running on another model does it itself.
  - Give long builds milestones with a check for each, a deadline and a finish line it can test. A matter of taste as the finish line keeps it running.
  - Its reports bury important facts. Ask it to lead with what it did, what it found, what limited the run (missing tools, access or source code) and what it needs from the user.
  - Keep the interface text it writes to what users need, and send longer copy to the Write for people row.
  - Use Extra High for work requiring many checks, such as replaying a large log corpus or an optimization that has plateaued. Avoid Low and Max.
  - It has no audio input. Have Astra check sound and narrated recordings.
- **Astra** handles plans, visuals, media, computer use and sustained runs. For ambiguous plans, define the desired end state, surface decisions that would change the design and check that proposed limits and rollout stages serve the goal. Use an applicable design skill when available. For open-ended visuals, compare distinct directions (try 3–5 for a small exploration) and refine one. Use Opus High for pages built around scroll effects. Use supplied audio or narrated video recordings as feedback when supported. Inspect the render, including timing, motion and contact in animations. When Astra builds code, have it delete its one-off scripts and report every behavior or performance change outside the request.
- **Games, long runs, sustained work and plateaued optimizations.** Read [long runs](references/long-runs.md) before starting or handing one off.
- **Optimization and reduction.** Specify the exact benchmark or target, behavior to preserve and stopping point. For reductions, also require that comments explaining why and compiler-checked `match` arms stay. Compact code yields only a few percent, so accept an honest stop below the target.
- **Neon** writes instructions for different models. When revising skills, remove obsolete workarounds and check that triggers and safeguards still hold. Give Neon the path to any required skill and tell it to read it. Recommend `/goal` for long runs. Separate unrelated work, bring back findings from an independent review thread and enforce the review limits below. Require measurements or `file:line` evidence for code claims.
- **Fable** gives a fresh diagnosis or direction when the first approach stalls. Return implementation to the original builder. Verify its claims and run checks on any edits it makes. Reserve Extra High for the hardest problems. Avoid Max, swarms and long audits.
- **Computer use.** Check that the target has the tools the task needs. Screen control alone may require opening a terminal to run commands. On a shared screen, stay in the intended window and pause before switching if the next view could expose private data.
- **Sonnet** is for standalone thread title generation only. Keep titles that are part of another deliverable with its author.

## When a model is unavailable

When a model is missing or out of quota, use the row in [task fallbacks](references/fallbacks.md) and tell the user in chat. For reviews, follow [Cross-review before merge](#cross-review-before-merge) exclusively. Every Astra task requires version 6.3 or later, including retries.

## Routing

1. Prefer Opus High to coordinate with the full context. Delegate for specialist expertise, parallel work or independent checks. Avoid passing a straightforward implementation through multiple agents.
2. Route each phase by objective. A time budget alone never overrides implementation, optimization or review. Apply the same deadline and stop conditions to those tasks. Use Search & gather to locate files, Investigate & debug to explain regressions and Optimize performance to lower measured latency. Classifying hundreds of candidates is bulk analysis even if code removal follows.
3. If a small change grows a new service, abstraction or extensive test infrastructure, check whether the original request needs it. Give builders the user's exact words, scope and exclusions. Mark your design assumptions for verification. Ask them to push back on requests or review comments that expand scope. For a builder running its own review loop, include the stop-and-escalate rule and round limits from [cross-review](references/cross-review.md). Also tell Opus "If you think this is a good idea, do it. Otherwise, suggest something else."
4. For bulk analysis, reuse a query or script when possible. Otherwise have Opus write and test one. Reserve model judgment for ambiguous cases. Specify the pattern, output format and check, then spot-check a sample before relying on it.
5. Take the row's thinking level, adjust it by the model's note above, and pass it with the model using the settings below.
6. A run is stuck when two attempts at the same problem have failed, it keeps circling one decision, or finished work keeps collecting more fixes instead of shipping. Switch the work to the Get unstuck row's model with the problem, the evidence, the diff and what was tried, and ask what blocks shipping, what can be dropped and what still needs proof. It answers with a fix, a plan for the original row's model, or "ship it".

## Parallel execution

Before splitting work across agents or starting a swarm, read [parallel execution](references/long-runs.md#parallel-execution).

## Cross-review before merge

Only medium and larger PRs require independent review. A change is **small** when a reader takes in its whole effect at a glance: copy, a typo, a comment, a config value or a few-line fix in one place. New or changed logic, a refactor, a change across several areas, any security, permissions, auth, data-loss or concurrency risk, and any change you are unsure about count as medium or larger. A small PR is ready once the author reports high confidence on its head commit, backed by evidence observed this session that covers the final diff, and its description says the cross-review was skipped as a small change.

Before opening, reviewing or merging a medium or larger PR, or handing off any code review, read [cross-review](references/cross-review.md) and follow it. It names the reviewer for each author family, the steps and the round limits.

Merge, enable auto-merge or queue the PR only when it is ready and the user asked you to merge it. Otherwise leave it open and report it ready or blocked, with what blocks it.

## Reviewing a batch of PRs

Before ranking or reviewing several PRs, read [the batch steps](references/cross-review.md#reviewing-a-batch-of-prs).

## Settings

Low, Medium, High and Extra High map to `low`, `medium`, `high` and `xhigh`. Apply the selected level to the examples. Use Standard service on Astra High. Use `persistent` only for Astra on the **Sustained work** route when supported. Keep `high` when Astra is a fallback on another route, even with a deadline. Never combine `persistent` with `ultra`. Ultracode is a separate toggle.

Inside T3 Code (the `t3-code` MCP tools are present), hand off every row through `delegate_task`, since it applies the thinking level for every model. The IDs come from `orchestrator_capabilities`; recheck there if a call is rejected. If a listed model is missing, rejected, or out of quota, switch to the newest eligible version of the same model not yet tried in this handoff (for example, Opus to Opus) that `orchestrator_capabilities` lists, and tell the user in chat. If none is left, use the task or [review](references/cross-review.md) fallback and tell the user in chat, or report the handoff as blocked; a cross-family review never chains into the opener's own family. Outside T3 Code, the Claude aliases in the [handoff commands](references/cli.md) already pick the newest eligible version, and `~/.codex/models_cache.json` lists the GPT versions.

| Model | `target.providerInstanceId` | `target.model` | `target.options` |
| --- | --- | --- | --- |
| Gemini 4 Neon | `antigravity` | `gemini-4-neon` | `{"thought_level":"xhigh"}`; `"high"` for High rows, `"medium"` for Medium fallback |
| Opus 5.6 | `claudeAgent` | `claude-opus-5-6` | `{"effort":"high"}`; `"medium"` for Medium rows, `"xhigh"` for Extra High |
| Fable 5.2 | `claudeAgent` | `claude-fable-5-2` | `{"effort":"high"}` |
| GPT-6.3 Astra | `codex` | `gpt-6.3-astra` | `{"reasoningEffort":"high","serviceTier":"default"}` |
| Sonnet 5.6 | `claudeAgent` | `claude-sonnet-5-6` | `{"effort":"low"}` |

Outside T3 Code, or inside Antigravity or `agy`, read the [handoff commands](references/cli.md) before delegating.
