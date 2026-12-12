---
name: ai-workflow
description: Routes each task to its model and thinking level, and gates merging medium and larger pull requests on a cross-model review. Use when spawning or delegating a subagent, handing off a review, getting unstuck on a hard problem or on work that keeps circling before it ships, opening or merging a pull request, or when asked which model or thinking level to use.
---

# AI workflow

Use this table for recommendations and handoffs. Set the model and thinking level on each handoff. The user chooses the current session’s model and effort.

| Task | Covers | Model | Thinking |
| --- | --- | --- | --- |
| Investigate & debug | Root causes, regressions, repros and architecture | GPT-6.3 Astra | High |
| Build & implement | Features, fixes, refactors, migrations and ports | GPT-6.3 Astra | High |
| Write for people | Plans, proposals and feature write-ups | GPT-6.3 Astra | High |
| Review code | Independent cross-family review | Opus 5.5 (Gemini/GPT work); Gemini 4 Neon (Claude work) | High for Opus; Extra High for Neon |
| Explore visual design | Websites, UI, SVGs, visualizers, animation and 3D | GPT-6.3 Astra | High |
| Get unstuck | Stalled work, unresolved judgment calls and decisions that keep circling | Fable 5.2 | High |
| Bulk analysis | Classify or pattern-match across many files or a large data set | Haiku 5.5 | Medium |
| Optimize & reduce | Performance tuning, benchmark targets and large code reductions | Gemini 4 Neon | Extra High |
| Sustained work | Requested autonomous execution or monitoring with a time budget, including render queues | GPT-6.3 Astra | Persistent if supported, otherwise High |
| Search & gather | Bounded lookups and side tasks for a lead | Opus 5.5 | Medium |
| Use a computer | Routine browser and computer tasks | GPT-6.2 Sol | Medium; High for difficult dependencies |
| Heavy computer use | Especially demanding computer tasks | GPT-6.3 Astra | High |

- **Astra** handles everyday engineering from diagnosis through implementation and verification. For ambiguous plans, surface the decisions that would change the design. For open-ended visuals, explore distinct directions, refine the strongest using specific feedback and inspect the rendered result. Check timing, character motion and contact in animations. Use an applicable design skill when available.
- **Long Astra runs** can lose focus. For sustained autonomous work, use the requested time budget, goal and checkable milestones. Choose Persistent when the harness supports it. An ordinary port stays on High. Keep detailed experiments separate and bring decisions back to the main thread. Require the necessary tools and keep the budget on fallback models too. Stop at completion or the agreed limit and report what was verified and what remains.
- **Neon** pursues measurable improvements longer. Give it a stopping criterion, the behavior to preserve and, for optimization, the exact benchmark. Recommend `/goal` for long runs. Run unrelated work separately and feed findings back from a separate review thread. Give it the path to any required skill and tell it to read the file. Require measured or `file:line` evidence for claims about the code. It can accept speculative feedback too readily, so enforce the review limits below.
- **Opus** handles bounded searches and independent reviews of GPT and Gemini work. Use Extra High for investigations requiring many checks, such as replaying a large log corpus. Avoid Low and Max.
- **Fable** gives a fresh diagnosis or direction when the first approach stalls. Return implementation to the original builder. Verify its claims and run checks on any edits it makes. Reserve Extra High for the hardest problems. Avoid Max, swarms and long audits.
- **Sol** handles routine computer use. Raise it to Extra High only if High falls short. Both computer-use rows require a target with the necessary tools.
- **Haiku** labels data with reasoning enabled. It never writes code, decides or gives final review. Low is for simple, checked tasks and High for longer batches.

## When a model is unavailable

Use these alternatives for missing models or exhausted quota and tell the user in chat. For reviews, follow [Cross-review before merge](#cross-review-before-merge) exclusively. Astra versions before 6.3 qualify only for heavy computer use.

| Task | First fallback | If unavailable |
| --- | --- | --- |
| Sustained work | Gemini 4 Neon Extra High | Opus 5.5 High |
| Investigate & debug | Opus 5.5 High | Gemini 4 Neon Extra High with verified claims |
| Build & implement | Gemini 4 Neon Extra High (High for small edits) | Opus 5.5 High |
| Write for people | Gemini 4 Neon High | Opus 5.5 High |
| Explore visual design | Fable 5.2 High with a design skill if available | Opus 5.5 High |
| Optimize & reduce | GPT-6.3 Astra High | Opus 5.5 High |
| Get unstuck | Opus 5.5 High unless already stuck on Opus | Gemini 4 Neon Extra High with verified claims |
| Bulk analysis | Gemini 4 Neon Medium, read-only with file and line snippets | Opus 5.5 Medium |
| Search & gather | Gemini 4 Neon High with verified claims | GPT-6.3 Astra High |
| Routine / heavy computer use | Gemini 4 Neon High / Extra High respectively | Opus 5.5 High |

## Routing

1. Route each phase by objective. A time budget alone does not override the optimization or review rows. Locating files is Search & gather, diagnosing a regression is Investigate & debug, and driving latency down is Optimize & reduce. An ordinary refactor stays with Build & implement. Classifying hundreds of candidates is Bulk analysis, even if a later step removes code.
2. Start with the task’s model. When the result depends on judgment and the options keep converging on the same unsatisfactory answer, ask Fable for a different direction.
3. Brief the builder with the user's original request in their words (not your summary), your own design assumptions marked as assumptions to check rather than facts, the scope, the out-of-scope list, and explicit instructions to push back when a request or review comment would expand scope beyond the intent. When a builder runs its own review loop, put the round cap (3 rounds; 5 for security, permissions, auth, data-loss or concurrency) and the stop-and-escalate rule directly in its brief. Opus also gets: "If you think this is a good idea, do it. Otherwise, suggest something else."
4. A bulk analysis task names the pattern, the output format and a check; the lead spot-checks a sample before relying on it.
5. Take the row's thinking level, adjust it by the model's note above, and pass it with the model using the settings below.
6. A run is stuck when two attempts at the same problem have failed, it keeps circling one decision, or finished work keeps collecting more fixes instead of shipping. Switch the work to the Get unstuck row's model with the problem, the evidence, the diff and what was tried, and ask what actually remains. It answers with a fix, a plan for the original row's model, or "ship it".
7. If an optimization plateaus, use a throwaway branch to test bolder approaches against the exact symptom. Have the optimizer rank gains and split the wins into small, independently verified changes. For an authorized batch of PRs, use one searchable tag in every title and description. Keep the exploratory diff as evidence. If the split still falls short, ask Fable for a cleaner approach.

Astra’s evidence-backed assessment of its own work is useful for deciding when to stop. As an independent reviewer it can send other builders after speculative issues. Keep Astra and Sol out of code reviews and review councils.

## Cross-review before merge

A PR a Gemini or GPT model opens, or is about to open, gets an independent review from Opus 5.5 at High before it merges; one a Claude model opens gets one from Gemini 4 Neon at Extra High (require Neon to verify every claim against the code with `file:line` evidence). If Opus is unavailable or out of quota, a GPT PR falls back to Gemini 4 Neon at Extra High (requiring verified `file:line` evidence), while a Gemini PR is blocked; if Neon is unavailable or out of quota, a Claude PR is blocked (never chain a cross-family review into the opener's own family). The opener's family sets the reviewer, whoever edits the PR later. This overrides the Review code row.

Only medium and larger changes need it. A change is **small** when a reader takes in its whole effect at a glance: copy, a typo, a comment, a config value or a few-line fix in one place. New or changed logic, a refactor, a change across several areas, any security, permissions, auth, data-loss or concurrency risk, and any change you are unsure about count as medium or larger. A small PR is ready once the author reports high confidence on its head commit, backed by the evidence step 3 asks for, and its description says the cross-review was skipped as a small change.

1. Review the branch against its base before opening the PR, or the open PR if one exists. Hand the reviewer the diff range, the user's original request in their words (not your summary), your own design assumptions marked as assumptions to check rather than facts, what is out of scope and the checks to run; the reviewer works read-only and starts no subagents. Ask it to hold the change to its smallest form and to flag code, tests or guards the intent does not need. Ask for each finding in plain English, with its location, concrete trigger, impact, verified evidence and severity: **blocker** (the intended case is wrong), **should** (a real bug callers will hit on a realistic path, within the intent) or **nit** (everything else, including theoretical or speculative edge cases, rare paths, small costs and extra compatibility). Ask for a confidence that the change is ready to merge: high, medium or low.
2. Judge each finding and its severity yourself; a rare case, speculative edge case, or small cost is a nit whatever its label, except that a concrete, reachable security, permissions, auth, data-loss or concurrency bug (with a realistic trigger path, not a speculative or theoretical race) is at least a should on any path. Fix agreed findings with the smallest change, preferring a deletion or a narrower check over a new lock, cache, helper or option. Answer disagreements with evidence. Decline nits and out-of-scope findings in one line each and list them as follow-ups. If review grew the diff, cut it back before the next round. Push back rather than chasing speculative edge cases or appending copy-pasted test harnesses; if review rounds substantially grow the diff or keep flagging new machinery added only to satisfy earlier review rounds, stop the loop and escalate to the Get unstuck row's model or the user instead of running another round. Stop when both confidences are high or only nits remain; otherwise send a fresh round with the prior findings, your answers and what changed, and later rounds check the changed code and open findings. Count three rounds in total across all pushes (including autonomous runs), five for security, permissions, auth, data-loss or concurrency changes. A finding still disputed after two answers goes to the Get unstuck row's model for a read on whether it matters, then to the user with both sides and that read.
3. The PR is ready to merge only when both the author (from the opener's family) and the independent reviewer report high confidence on the current head commit. The author's confidence rests on evidence it observed this session that covers the final diff; missing proof blocks readiness. A new head commit needs a fresh round unless the commits since the reviewed head are small; then the author's evidence on the new head is enough. Running out of rounds is not approval.
4. Record the reviewer model that ran, the rounds and both confidences in the PR description: name only the models used; mention fallbacks in chat, never in a PR.
5. Merge, enable auto-merge or queue the PR only when it is ready and the user asked you to merge it. Otherwise leave it open and report it ready or blocked, with what blocks it.

## Settings

Low maps to `low`, Medium to `medium`, High to `high` and Extra High to `xhigh`. Use the selected level in the examples below. For an agreed Persistent run on Astra, replace `high` with `persistent` where supported. Ultracode is a separate mode toggle.

Inside T3 Code (the `t3-code` MCP tools are present), hand off every row through `delegate_task`, since it applies the thinking level for every model. The IDs come from `orchestrator_capabilities`; recheck there if a call is rejected. If a listed model is missing, rejected, or out of quota, switch to the newest eligible version of the same model not yet tried in this handoff (Sol to Sol, Opus to Opus, never Sol to Astra or Luna) that `orchestrator_capabilities` lists, and tell the user in chat. If none is left, use the task fallback or Cross-review above and tell the user in chat, or report the handoff as blocked; a cross-family review never chains into the opener's own family. Outside T3 Code, the Claude aliases below already pick the newest eligible version, and `~/.codex/models_cache.json` lists the GPT versions.

When running in Antigravity or `agy`, route Claude models through Claude (`claudeAgent` via `delegate_task` in T3 Code; `claude -p` outside it) in preference to the Anthropic models exposed via Antigravity/`agy` (including native subagents or swarms). Fall back to an Anthropic model via Antigravity/`agy` only when `claudeAgent` or `claude` is unavailable, missing that model, or out of quota (check `agy models` outside T3 Code; on T3 Code's `antigravity`, pass `thought_level`, capped at `"high"` for Claude models only), tell the user in chat, and fall back to another model family only if that is unavailable too.

| Model | `target.providerInstanceId` | `target.model` | `target.options` |
| --- | --- | --- | --- |
| Gemini 4 Neon | `antigravity` | `gemini-4-neon` | `{"thought_level":"xhigh"}`; `"high"` for High rows, `"medium"` for Medium fallback |
| Opus 5.5 | `claudeAgent` | `claude-opus-5-5` | `{"effort":"high"}` |
| Fable 5.2 | `claudeAgent` | `claude-fable-5-2` | `{"effort":"high"}` |
| GPT-6.3 Astra | `codex` | `gpt-6.3-astra` | `{"reasoningEffort":"high"}` |
| GPT-6.2 Sol | `codex` | `gpt-6.2-sol` | `{"reasoningEffort":"medium"}` |
| Haiku 5.5 | `claudeAgent` | `claude-haiku-5-5` | `{"effort":"medium"}` |

Elsewhere:

| Model | From Claude Code | From Codex | From Antigravity (`agy`) |
| --- | --- | --- | --- |
| Gemini 4 Neon | `agy --model gemini-4-neon-xhigh -p "<prompt>"` (`--model` before `-p`); `gemini-4-neon-high` for High rows, `gemini-4-neon-medium` for Medium fallback | the same `agy` command | the same `agy` command |
| Opus 5.5 | Agent tool, `model: "opus"`, `effort: "high"`, not a `fork` (forks ignore the model) | `claude -p --model opus --effort high "<prompt>"` | the same `claude -p` command |
| Fable 5.2 | Agent tool, `model: "fable"`, `effort: "high"`, not a `fork` | `claude -p --model fable --effort high "<prompt>"` | the same `claude -p` command |
| GPT-6.3 Astra | `codex exec -m gpt-6.3-astra -c model_reasoning_effort=high "<prompt>"` | `spawn_agent` with `model: "gpt-6.3-astra"`, `reasoning_effort: "high"` and `fork_turns: "none"` (full-history forks take no overrides); without those fields, the `codex exec` command | the same `codex exec` command |
| GPT-6.2 Sol | `codex exec -m gpt-6.2-sol -c model_reasoning_effort=medium "<prompt>"` | as GPT-6.3 Astra, with `model: "gpt-6.2-sol"` and `reasoning_effort: "medium"` | the same `codex exec` command |
| Haiku 5.5 | Agent tool, `model: "haiku"`, `effort: "medium"`, not a `fork` | `claude -p --model haiku --effort medium "<prompt>"` | the same `claude -p` command |
