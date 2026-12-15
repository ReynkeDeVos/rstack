---
name: ai-workflow
description: Routes each task to its model and thinking level, and gates merging medium and larger pull requests on a cross-model review. Use when spawning or delegating a subagent, handing off a review, getting unstuck on a hard problem or on work that keeps circling before it ships, opening or merging a pull request, or when asked what to prioritize in the time available or which model or thinking level to use.
---

# AI workflow

Use this table for recommendations and handoffs. Set the model and thinking level on each handoff. The user chooses the current session’s model and effort.

When asked what to prioritize, use the available project context to recommend the most useful next action that fits the user’s time. Explain why it comes first. A time limit on a planning question does not authorize a sustained run.

| Task | Covers | Model | Thinking |
| --- | --- | --- | --- |
| Investigate & debug | Root causes, regressions, repros and architecture | GPT-6.3 Astra | High |
| Build & implement | Features, fixes, refactors, migrations and ports | GPT-6.3 Astra | High |
| Write for people | Plans, product concepts, proposals and feature write-ups | GPT-6.3 Astra | High |
| Review code | Independent cross-family review | Opus 5.5 (Gemini/GPT work); Gemini 4 Neon (Claude work) | High for Opus; Extra High for Neon |
| Explore visual design | Websites, UI, SVGs, visualizers, animation and 3D | GPT-6.3 Astra | High |
| Get unstuck | Stalled work, unresolved judgment calls and decisions that keep circling | Fable 5.2 | High |
| Bulk analysis | Classify or pattern-match across many files or a large data set | Haiku 5.5 | Medium |
| Optimize & reduce | Performance tuning, benchmark targets and large code reductions | Gemini 4 Neon | Extra High |
| Write skills & docs | Skills, agent instructions, system prompts, technical documentation and how-tos | Gemini 4 Neon | High |
| Sustained work | Explicitly requested sustained execution or monitoring with a concrete deadline or time budget, including render queues | GPT-6.3 Astra | Persistent if supported, otherwise High |
| Search & gather | Bounded lookups and side tasks for a lead | Opus 5.5 | Medium |
| Use a computer | Routine browser and computer tasks | GPT-6.2 Sol | Medium; High for difficult dependencies |
| Heavy computer use | Especially demanding computer tasks | GPT-6.3 Astra | High |

- **Astra** handles diagnosis through verification. For ambiguous plans, surface decisions that would change the design. Use an applicable design skill when available. For open-ended visuals, compare distinct directions (try 3–5 for a small exploration) and refine one. Use narrated recordings as feedback when supplied and supported. Inspect the render, including timing, motion and contact in animations.
- **Long runs.** Preserve the goal, constraints, verified results, failed approaches and next step. Recheck them against the request after compaction. Keep experiments separate and return decisions to the lead. For sustained work, specify the deadline with time zone or the duration, checkpoints and stop condition. Require the tools and keep the budget on fallbacks. Stop at completion or the agreed limit and report what was verified and what remains.
- **Neon** writes instructions for different models. When revising skills, remove obsolete workarounds and check that triggers and safeguards still hold. Give Neon the path to any required skill and tell it to read it. For optimization, specify the exact benchmark, behavior to preserve and stopping point. Recommend `/goal` for long runs. Separate unrelated work, bring back findings from an independent review thread and enforce the review limits below. Require measurements or `file:line` evidence for code claims.
- **Opus** handles bounded searches and independent reviews of GPT and Gemini work. Use Extra High for investigations requiring many checks, such as replaying a large log corpus. Avoid Low and Max.
- **Fable** gives a fresh diagnosis or direction when the first approach stalls. Return implementation to the original builder. Verify its claims and run checks on any edits it makes. Reserve Extra High for the hardest problems. Avoid Max, swarms and long audits.
- **Sol** handles routine computer use. Raise it to Extra High only if High falls short.
- **Computer use.** Check that the target has the tools the task needs. Screen control alone may require opening a terminal to run commands. On a shared screen, stay in the intended window and pause before switching if the next view could expose private data.
- **Haiku** labels data with reasoning enabled. It never writes code, decides or gives final review. Low is for simple, checked tasks and High for longer batches.

## When a model is unavailable

Use these alternatives for missing models or exhausted quota and tell the user in chat. For reviews, follow [Cross-review before merge](#cross-review-before-merge) exclusively. Astra versions before 6.3 qualify only for heavy computer use.

| Task | First fallback | If unavailable |
| --- | --- | --- |
| Investigate & debug | Opus 5.5 High | Gemini 4 Neon Extra High with verified claims |
| Build & implement | Gemini 4 Neon Extra High (High for small edits) | Opus 5.5 High |
| Write for people | Gemini 4 Neon High | Opus 5.5 High |
| Explore visual design | Fable 5.2 High with a design skill if available | Opus 5.5 High |
| Get unstuck | Opus 5.5 High unless already stuck on Opus | Gemini 4 Neon Extra High with verified claims |
| Bulk analysis | Gemini 4 Neon Medium, read-only with file and line snippets | Opus 5.5 Medium |
| Optimize & reduce | GPT-6.3 Astra High | Opus 5.5 High |
| Write skills & docs | GPT-6.3 Astra High | Opus 5.5 High |
| Sustained work | Gemini 4 Neon Extra High | Opus 5.5 High |
| Search & gather | Gemini 4 Neon High with verified claims | GPT-6.3 Astra High |
| Routine / heavy computer use | Gemini 4 Neon High / Extra High respectively | Opus 5.5 High |

## Routing

1. Prefer Astra High to coordinate with the full context. Delegate for specialist expertise, parallel work or independent checks. Avoid passing a straightforward implementation through multiple agents.
2. Route each phase by objective. A time budget alone never overrides optimization or review. Use Search & gather to locate files, Investigate & debug to explain regressions and Optimize & reduce to lower measured latency. Ordinary refactors and ports stay on Astra High. Classifying hundreds of candidates is bulk analysis even if code removal follows. Ask Fable for a different direction if judgment calls keep yielding the same unsatisfactory answer.
3. If a small change grows a new service, abstraction or extensive test infrastructure, check whether the original request needs it. Give builders the user's exact words, scope and exclusions. Mark your design assumptions for verification. Ask them to push back on requests or review comments that expand scope. For a builder running its own review loop, include the stop-and-escalate rule and the cap of three rounds (five for security, permissions, auth, data loss or concurrency). Also tell Opus "If you think this is a good idea, do it. Otherwise, suggest something else."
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

Low, Medium, High and Extra High map to `low`, `medium`, `high` and `xhigh`. Apply the selected level to the examples. Use Standard service on Astra High. For eligible sustained runs, replace `high` with `persistent` where supported. It cannot be combined with `ultra`. Ultracode is a separate toggle.

Inside T3 Code (the `t3-code` MCP tools are present), hand off every row through `delegate_task`, since it applies the thinking level for every model. The IDs come from `orchestrator_capabilities`; recheck there if a call is rejected. If a listed model is missing, rejected, or out of quota, switch to the newest eligible version of the same model not yet tried in this handoff (Sol to Sol, Opus to Opus, never Sol to Astra or Luna) that `orchestrator_capabilities` lists, and tell the user in chat. If none is left, use the task fallback or Cross-review above and tell the user in chat, or report the handoff as blocked; a cross-family review never chains into the opener's own family. Outside T3 Code, the Claude aliases in the [handoff commands](references/cli.md) already pick the newest eligible version, and `~/.codex/models_cache.json` lists the GPT versions.

When running in Antigravity or `agy`, route Claude models through Claude (`claudeAgent` via `delegate_task` in T3 Code; `claude -p` outside it) in preference to the Anthropic models exposed via Antigravity/`agy` (including native subagents or swarms). Fall back to an Anthropic model via Antigravity/`agy` only when `claudeAgent` or `claude` is unavailable, missing that model, or out of quota (check `agy models` outside T3 Code; on T3 Code's `antigravity`, pass `thought_level`, capped at `"high"` for Claude models only), tell the user in chat, and fall back to another model family only if that is unavailable too.

| Model | `target.providerInstanceId` | `target.model` | `target.options` |
| --- | --- | --- | --- |
| Gemini 4 Neon | `antigravity` | `gemini-4-neon` | `{"thought_level":"xhigh"}`; `"high"` for High rows, `"medium"` for Medium fallback |
| Opus 5.5 | `claudeAgent` | `claude-opus-5-5` | `{"effort":"high"}` |
| Fable 5.2 | `claudeAgent` | `claude-fable-5-2` | `{"effort":"high"}` |
| GPT-6.3 Astra | `codex` | `gpt-6.3-astra` | `{"reasoningEffort":"high","serviceTier":"default"}` |
| GPT-6.2 Sol | `codex` | `gpt-6.2-sol` | `{"reasoningEffort":"medium"}` |
| Haiku 5.5 | `claudeAgent` | `claude-haiku-5-5` | `{"effort":"medium"}` |

Outside T3 Code, read the [handoff commands](references/cli.md) for your harness before delegating.
