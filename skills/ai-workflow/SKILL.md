---
name: ai-workflow
description: Routes each task to its model and thinking level, and gates merging medium and larger pull requests on a cross-model review. Use when spawning or delegating a subagent, handing off a review, getting unstuck on a hard problem or on work that keeps circling before it ships, opening or merging a pull request, or when asked which model or thinking level to use.
---

# AI workflow

The user's model routing. Following it is the user's explicit request, so set the model and thinking level on every handoff, even where a tool says to inherit the parent's.

| Task | Covers | Model | Thinking |
| --- | --- | --- | --- |
| Investigate & debug | Root causes, regressions, repros and architecture | Opus 5.5 | High |
| Build & implement | Features, refactors, migrations, long ports and performance work | Gemini 4 Neon | Extra High; High for small, clear edits |
| Write for people | Plans, proposals and feature write-ups a person will read | Gemini 4 Neon | High |
| Review code | Independent cross-family review | Opus 5.5 (Gemini/GPT work); Gemini 4 Neon (Claude work) | High for Opus; Extra High for Neon |
| Explore visual design | Fresh visual directions, graphics and unique visualizers | Fable 5.2 | High |
| Get unstuck | Stuck runs, calls no check can settle, and whether circling work is good enough to ship | Fable 5.2 | High |
| Bulk analysis | Classify or pattern-match across many files or a large data set | Haiku 5.5 | Medium |
| Search & gather | Bounded lookups and side tasks for a lead | Opus 5.5 | Medium |
| Use a computer | Routine browser and computer tasks | GPT-6.2 Sol | Medium; High for difficult dependencies |
| Heavy computer use | Especially demanding computer tasks | GPT-6.2 Astra | High |

- **Neon**: stays on task over long runs and reports clearly, though it tends to stop early on open-ended ones: give it an explicit benchmark and stopping criterion (and recommend `/goal` when the user starts a long run). It is overly agreeable to review feedback and will chase speculative edge cases into bloated code and copy-pasted tests unless told to push back and hold scope. It states claims about a codebase without checking them, though it checks when it implements, so investigation stays with Opus and its answers about code (including Claude-work reviews at Extra High) need a check with verified `file:line` evidence. It can miss a skill the brief names: give the skill's file path and tell it to read the file. It is weak at 3D visuals, which go to Fable. When the handoff cannot reach it (T3 Code's `antigravity` provider or `agy models` does not list it) or it is out of quota, use Opus 5.5 at High for its non-review rows (never chain a Claude review back into Claude; see Cross-review before merge) and tell the user in chat.
- **Opus**: builds when Neon is unavailable, and handles cross-family review for Gemini and GPT work at High. Extra High when investigating hairy work that needs many checks: Windows-specific code, replaying a large corpus of logs, exploratory work where every stone gets turned; no Low or Max. When Opus is unavailable or out of quota, fall back on non-review rows to **Gemini 4 Neon at Extra High** for Investigate & debug and **Gemini 4 Neon at High** for Search & gather (require Neon to read the files or run checks and cite file:line or measured evidence for every claim) and tell the user in chat.
- **Fable**: works best as the oracle: it finds the fix or the direction and directs, and the Build & implement model implements and grinds it out, including the large, check-heavy parts such as test environments and edge cases. It calls work done without running the checks, so when it makes a change itself, the checks must pass before anyone trusts the result. As a reviewer it is precise but misses important issues, so it never replaces the cross-family review. In Explore visual design it builds the visual itself with a design skill loaded, if one is installed, and the result must still show what it is meant to show. Extra High only for the hardest problems; no Max, which scores worse on code. It is lazy and spiky: it can miss details and state wrong claims with confidence, so check its claims against the sources. Use it sparingly: it drains usage limits far faster than Opus. When Fable is unavailable or out of quota, fall back to **Opus 5.5 at High** (with the design skill for visual design); if Opus is already the stuck model or is also unavailable, use **Gemini 4 Neon at Extra High** (High for visual design, except 3D visuals) and require verified claims, and tell the user in chat.
- **Astra**: heavy computer use only; computer use needs a target with computer-use tools. Do not use GPT-6.2 Astra for code review or review councils: it over-flags speculative edge cases, writes hard-to-read reports, and drives scope-bloat loops. When no Astra model is available, heavy computer use falls back to **Gemini 4 Neon at Extra High** (or **Opus 5.5 at High** if Neon is unavailable); tell the user in chat.
- **Sol**: routine computer use only; Extra High only when High falls short; no Max. Do not use GPT-6.2 Sol for code review or review councils: it over-flags speculative findings and drives review-loop bloat. When no Sol model is available, routine computer use falls back to **Gemini 4 Neon at High** (or **Opus 5.5 at High** if Neon is unavailable); tell the user in chat.
- **Haiku**: reasoning on; reads and labels, never writes code or decides; Low only for simple, checked tasks; High for longer ones; never the final reviewer. When Haiku is unavailable or out of quota, fall back to **Gemini 4 Neon at Medium** (citing file:line snippets; **Opus 5.5 at Medium** if Neon is unavailable) and tell the user in chat.

## Routing

1. Match each handoff to the row for its purpose. Collecting facts in a bounded area is Search & gather; diagnosing why is Investigate & debug; labelling hundreds of items is Bulk analysis.
2. When choosing between the row's model and Fable, start on the row's model. Work a check can settle (tests, a repro, a spec to hill-climb) stays there. Move to Fable when no check settles the work and the result falls short or its options all look alike, or start on Fable when taste plainly decides it, as with fresh visuals.
3. Brief Opus or Neon with the scope, the out-of-scope list, and explicit instructions to push back when a request or review comment would expand scope beyond the intent. When a builder runs its own review loop, put the round cap (3 rounds; 5 for security, permissions, auth, data-loss or concurrency) and the stop-and-escalate rule directly in its brief. Opus also gets: "If you think this is a good idea, do it. Otherwise, suggest something else."
4. A Haiku task names the pattern, the output format and a check; the lead spot-checks a sample before relying on it.
5. Take the row's thinking level, adjust it by the model's note above, and pass it with the model using the settings below.
6. A run is stuck when two attempts at the same problem have failed, it keeps circling one decision, or finished work keeps collecting more fixes instead of shipping. Switch the work to the Get unstuck row's model with the problem, the evidence, the diff and what was tried, and ask what actually remains. It answers with a fix, a plan for the original row's model, or "ship it".
7. For ambitious performance or architecture goals where conservative edits plateau, first build a benchmark that measures the exact symptom (not a proxy). Run **Gemini 4 Neon at Extra High** in an explicitly throwaway exploratory branch with an objective stopping criterion to prove the ceiling, then have **Fable 5.2 at High** (or its fallback in Fable's note) distill the core wins into small, mergeable PRs rather than merging the exploratory diff.

The session's own model and thinking level stay the user's choice: route the work you hand off.

## Cross-review before merge

A PR a Gemini or GPT model opens, or is about to open, gets an independent review from Opus 5.5 at High before it merges; one a Claude model opens gets one from Gemini 4 Neon at Extra High (require Neon to verify every claim against the code with `file:line` evidence). Do not route reviews to GPT-6.2 Astra or Sol. If Opus is unavailable or out of quota, a GPT PR falls back to Gemini 4 Neon at Extra High (requiring verified `file:line` evidence), while a Gemini PR is blocked; if Neon is unavailable or out of quota, a Claude PR is blocked (never chain a cross-family review into the opener's own family). The opener's family sets the reviewer, whoever edits the PR later. This overrides the Review code row.

Only medium and larger changes need it. A change is **small** when a reader takes in its whole effect at a glance: copy, a typo, a comment, a config value or a few-line fix in one place. New or changed logic, a refactor, a change across several areas, any security, permissions, auth, data-loss or concurrency risk, and any change you are unsure about count as medium or larger. A small PR is ready once the author reports high confidence on its head commit, backed by the evidence step 3 asks for, and its description says the cross-review was skipped as a small change.

1. Review the branch against its base before opening the PR, or the open PR if one exists. Hand the reviewer the diff range, its intent, what is out of scope and the checks to run; the reviewer works read-only and starts no subagents. Ask it to hold the change to its smallest form and to flag code, tests or guards the intent does not need. Ask for each finding in plain English, with its location, concrete trigger, impact, verified evidence and severity: **blocker** (the intended case is wrong), **should** (a real bug callers will hit on a realistic path, within the intent) or **nit** (everything else, including theoretical or speculative edge cases, rare paths, small costs and extra compatibility). Ask for a confidence that the change is ready to merge: high, medium or low.
2. Judge each finding and its severity yourself; a rare case, speculative edge case, or small cost is a nit whatever its label, except that a concrete, reachable security, permissions, auth, data-loss or concurrency bug (with a realistic trigger path, not a speculative or theoretical race) is at least a should on any path. Fix agreed findings with the smallest change, preferring a deletion or a narrower check over a new lock, cache, helper or option. Answer disagreements with evidence. Decline nits and out-of-scope findings in one line each and list them as follow-ups. If review grew the diff, cut it back before the next round. Push back rather than chasing speculative edge cases or appending copy-pasted test harnesses; if review rounds substantially grow the diff or keep flagging new machinery added only to satisfy earlier review rounds, stop the loop and escalate to the Get unstuck row's model or the user instead of running another round. Stop when both confidences are high or only nits remain; otherwise send a fresh round with the prior findings, your answers and what changed, and later rounds check the changed code and open findings. Count three rounds in total across all pushes (including autonomous runs), five for security, permissions, auth, data-loss or concurrency changes. A finding still disputed after two answers goes to the Get unstuck row's model for a read on whether it matters, then to the user with both sides and that read.
3. The PR is ready to merge only when the author, a model from the opener's family, and the reviewer each report high confidence on the current head commit. The author's confidence rests on evidence it observed this session that covers the final diff; missing proof blocks readiness. A new head commit needs a fresh round unless the commits since the reviewed head are small; then the author's evidence on the new head is enough. Running out of rounds is not approval.
4. Record the reviewer model that ran, the rounds and both confidences in the PR description: name only the models used; mention fallbacks in chat, never in a PR.
5. Merge, enable auto-merge or queue the PR only when it is ready and the user asked you to merge it. Otherwise leave it open and report it ready or blocked, with what blocks it.

## Settings

Thinking levels map to effort values: Low `low`, Medium `medium`, High `high`, Extra High `xhigh`. Ultracode is a separate mode toggle, not an effort level.

Inside T3 Code (the `t3-code` MCP tools are present), hand off every row through `delegate_task`, since it applies the thinking level for every model. The IDs come from `orchestrator_capabilities`; recheck there if a call is rejected. If a listed model is missing, rejected, or out of quota, switch to the newest version of the same model not yet tried in this handoff (Sol to Sol, Opus to Opus, never Sol to Astra or Luna) that `orchestrator_capabilities` lists, and tell the user in chat. If none is left, use the fallback in that model's note or Cross-review above and tell the user in chat, or report the handoff as blocked; a cross-family review never chains into the opener's own family. Outside T3 Code, the Claude aliases below already pick the newest version, and `~/.codex/models_cache.json` lists the GPT versions.

When running in Antigravity or `agy`, route Claude models through Claude (`claudeAgent` via `delegate_task` in T3 Code; `claude -p` outside it) in preference to the Anthropic models exposed via Antigravity/`agy` (including native subagents or swarms). Fall back to an Anthropic model via Antigravity/`agy` only when `claudeAgent` or `claude` is unavailable, missing that model, or out of quota (check `agy models` outside T3 Code; on T3 Code's `antigravity`, pass `thought_level`, capped at `"high"`), tell the user in chat, and fall back to another model family only if that is unavailable too.

| Model | `target.providerInstanceId` | `target.model` | `target.options` |
| --- | --- | --- | --- |
| Gemini 4 Neon | `antigravity` | `gemini-4-neon` | `{"thought_level":"xhigh"}`; `"high"` for High rows, `"medium"` for Medium fallback |
| Opus 5.5 | `claudeAgent` | `claude-opus-5-5` | `{"effort":"high"}` |
| Fable 5.2 | `claudeAgent` | `claude-fable-5-2` | `{"effort":"high"}` |
| GPT-6.2 Astra | `codex` | `gpt-6.2-astra` | `{"reasoningEffort":"high"}` |
| GPT-6.2 Sol | `codex` | `gpt-6.2-sol` | `{"reasoningEffort":"high"}` |
| Haiku 5.5 | `claudeAgent` | `claude-haiku-5-5` | `{"effort":"medium"}` |

Elsewhere:

| Model | From Claude Code | From Codex | From Antigravity (`agy`) |
| --- | --- | --- | --- |
| Gemini 4 Neon | `agy --model gemini-4-neon-xhigh -p "<prompt>"` (`--model` before `-p`); `gemini-4-neon-high` for High rows, `gemini-4-neon-medium` for Medium fallback | the same `agy` command | the same `agy` command |
| Opus 5.5 | Agent tool, `model: "opus"`, `effort: "high"`, not a `fork` (forks ignore the model) | `claude -p --model opus --effort high "<prompt>"` | the same `claude -p` command |
| Fable 5.2 | Agent tool, `model: "fable"`, `effort: "high"`, not a `fork` | `claude -p --model fable --effort high "<prompt>"` | the same `claude -p` command |
| GPT-6.2 Astra | `codex exec -m gpt-6.2-astra -c model_reasoning_effort=high "<prompt>"` | `spawn_agent` with `model: "gpt-6.2-astra"`, `reasoning_effort: "high"` and `fork_turns: "none"` (full-history forks take no overrides); without those fields, the `codex exec` command | the same `codex exec` command |
| GPT-6.2 Sol | `codex exec -m gpt-6.2-sol -c model_reasoning_effort=high "<prompt>"` | as GPT-6.2 Astra, with `model: "gpt-6.2-sol"` | the same `codex exec` command |
| Haiku 5.5 | Agent tool, `model: "haiku"`, `effort: "medium"`, not a `fork` | `claude -p --model haiku --effort medium "<prompt>"` | the same `claude -p` command |
