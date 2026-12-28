---
name: ai-workflow
description: Routes tasks to models and thinking levels and sets the cross-model review before a merge. Use when delegating to a subagent or swarm, handing off a review, ranking or reviewing a batch of PRs, opening or merging a pull request, stuck on a hard problem or on work that keeps circling before it ships, or when asked what to prioritize in the time available or which model or thinking level to use.
---

# AI workflow

Use this table for recommendations and handoffs, and set the model and thinking level on each handoff. The user chooses the current session’s model and effort.

| Task | Covers | Model | Thinking |
| --- | --- | --- | --- |
| Investigate & debug | Root causes, regressions, repros and architecture | Opus 5.6 | High |
| Build & implement | Features, fixes, refactors, migrations, ports and pages built around scroll effects | Opus 5.6 | High |
| Write for people | Plans, product concepts, proposals, feature write-ups and user-facing copy | GPT-6.3 Astra | High |
| Review code | Independent cross-family review | Gemini 4 Neon (GPT and Claude work), Opus 5.6 (Gemini work) | Extra High for Neon, High for Opus |
| Explore visual design | Websites, UI, SVGs, visualizers, animation, 3D and games | GPT-6.3 Astra | High |
| Get unstuck | Stalled work, unresolved judgment calls and decisions that keep circling | Fable 5.2 | High |
| Bulk analysis | Classification or pattern matching across many files or records, even if edits follow | Opus 5.6 | High |
| Generate titles | Standalone thread titles from opening messages | Sonnet 5.6 | Low |
| Optimize performance | Performance tuning and benchmark targets | Opus 5.6 | High |
| Reduce code | Large code reductions | Gemini 4 Neon | Extra High |
| Write skills & docs | Skills, agent instructions, system prompts, technical documentation and how-tos | Gemini 4 Neon | High |
| Sustained work | Other explicitly requested sustained execution or monitoring with a deadline or time budget, including render queues | GPT-6.3 Astra | Persistent if supported, otherwise High |
| Search & gather | Locating files, bounded lookups and side tasks for a lead | Opus 5.6 | Medium |
| Use a computer | Browser and desktop tasks | GPT-6.3 Astra | High |

The [model and task notes](references/models.md) adjust these levels and say what a brief must include. Read them before you recommend a model, hand off any task (reviews and stuck runs included), or do optimization, code reduction, bulk analysis or computer use yourself.

When asked what to prioritize, recommend the most useful next action that fits the user’s time and explain why it comes first. A time limit on a planning question does not authorize a sustained run.

## Routing

1. Prefer Opus High to coordinate with the full context. Delegate for specialist expertise, parallel work or independent checks. Avoid passing a straightforward implementation through multiple agents. For a small, clear edit or a live incident the user is waiting on, recommend Astra High; a session already running on another model does it itself.
2. Route each phase by objective. A time budget adds a deadline and stop conditions to implementation, optimization or review; it never changes the route.
3. Give builders the user's exact words, scope and exclusions. When handing any model something to build, design, plan or write, include this sentence: "If you think this is a good idea, do it. Otherwise, suggest something else." Leave it out of reviews, lookups, bulk analysis and titles. Mark your design assumptions for verification and ask them to push back on requests or review comments that expand scope. If a small change grows a new service, abstraction or extensive test infrastructure, check whether the original request needs it. For a builder running its own review loop, include the stop-and-escalate rule and round limits from [cross-review](references/cross-review.md).
4. Before a game, a long or sustained run, a plateaued optimization, or splitting work across agents, read [long runs](references/long-runs.md).

## When stuck

A run is stuck when two attempts at the same problem have failed, it keeps circling one decision, or finished work keeps collecting more fixes instead of shipping. Switch the work to the Get unstuck row's model with the problem, the evidence, the diff and what was tried, and ask what blocks shipping, what can be dropped and what still needs proof. It answers with a fix, a plan for the original row's model, or "ship it".

## Cross-review before merge

Only medium and larger PRs require independent review. A change is **small** when a reader takes in its whole effect at a glance: copy, a typo, a comment, a config value or a few-line fix in one place. New or changed logic, a refactor, a change across several areas, any security, permissions, auth, data-loss or concurrency risk, and any change you are unsure about count as medium or larger. A small PR is ready once the author reports high confidence on its head commit, backed by evidence observed this session that covers the final diff, and its description says the cross-review was skipped as a small change.

Before opening, reviewing or merging a medium or larger PR, or handing off any code review, read [cross-review](references/cross-review.md) and follow it. It names the reviewer for each author family, the steps and the round limits. Before ranking or reviewing several PRs, read [its batch steps](references/cross-review.md#reviewing-a-batch-of-prs).

Merge, enable auto-merge or queue the PR only when it is ready and the user asked you to merge it. Otherwise leave it open and report it ready or blocked, with what blocks it.

## Settings

Low, Medium, High and Extra High map to `low`, `medium`, `high` and `xhigh`. Use `persistent` only for Astra on the **Sustained work** route when supported, and never with `ultra`. When Astra is a fallback on another route, keep `high` even with a deadline.

Inside T3 Code (the `t3-code` MCP tools are present), hand off every row through `delegate_task`, since it applies the thinking level for every model. The IDs come from `orchestrator_capabilities`; recheck there if a call is rejected. Outside T3 Code, or inside Antigravity or `agy`, read the [handoff commands](references/cli.md) before delegating.

| Model | `target.providerInstanceId` | `target.model` | `target.options` |
| --- | --- | --- | --- |
| Gemini 4 Neon | `antigravity` | `gemini-4-neon` | `{"thought_level":"xhigh"}`; `"high"` for High rows, `"medium"` for Medium fallback |
| Opus 5.6 | `claudeAgent` | `claude-opus-5-6` | `{"effort":"high"}`; `"medium"` for Medium rows, `"xhigh"` for Extra High |
| Fable 5.2 | `claudeAgent` | `claude-fable-5-2` | `{"effort":"high"}` |
| GPT-6.3 Astra | `codex` | `gpt-6.3-astra` | `{"reasoningEffort":"high","serviceTier":"default"}` |
| Sonnet 5.6 | `claudeAgent` | `claude-sonnet-5-6` | `{"effort":"low"}` |

## When a model is unavailable

When a model is missing, rejected or out of quota:

1. Try the newest eligible version of the same model not yet tried in this handoff. `orchestrator_capabilities` lists them in T3 Code. Elsewhere the Claude aliases already pick the newest one and `~/.codex/models_cache.json` lists the GPT versions. Every Astra task requires version 6.3 or later.
2. If none is left, use the row in [task fallbacks](references/fallbacks.md). A code review uses only the fallback in [cross-review](references/cross-review.md) and never goes to the opener's own family.
3. If that fails too, report the handoff as blocked.

Tell the user in chat about every switch.
