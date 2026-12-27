# Agent history jobs

Covers `history`, `compute`, `tool-calls`, and `evals`. Global agent configs and global skills are proposals only (except `history` when explicitly requested); apply repository-local fixes through PRs.

## `history`

Machine-wide check, not scoped to a single repository.

1. Find every coding agent installed on this machine (such as Claude Code, Codex, and Antigravity).
2. Check each agent's current official documentation for its session history retention setting and target at least 6 months of retention. For Claude Code, check `cleanupPeriodDays` in `~/.claude/settings.json` (default 30 days, minimum 1).
3. If the user explicitly named `history` or `all`, back up each config file before raising its retention setting. On a default run with no job names, leave config files untouched and list the exact proposed edits in the report.
4. Treat other machines the same way if they are already reachable from this environment; otherwise list the exact settings to apply on those machines.

Done when every installed coding agent on this machine has been checked against current docs, requested local updates are backed up and applied (or proposed on default runs), and any unreachable machines have concrete instructions in the report.

## Shared transcript pass

When any of `compute`, `tool-calls`, or `evals` runs, perform one shared analysis pass over the project's agent transcripts. Write and test a small script to parse the transcripts and extract resource stalls, slow tool invocations, and recurring failure modes in one sweep rather than skimming raw logs by hand.

## `compute`

1. From the shared transcript pass, identify where agent sessions hit CPU, RAM, or concurrency bottlenecks in this repository (excessive build parallelism, memory spikes, redundant compilation, heavy background watchers).
2. Implement codebase or repository workflow fixes that lower compute overhead so parallel work runs reliably.
3. Benchmark resource use or runtime before and after, open PRs labeled `COMPUTE WINS`, and list remaining ideas or global config proposals in the report.

Done when each confirmed compute bottleneck has a measured PR (within the run's PR budget), a follow-up entry, or an explicit no-win verdict.

## `tool-calls`

1. From the shared transcript pass, rank the slowest and most frequent tool waits in this repository (tests, linters, typecheckers, searches, builds, helper scripts) and total the time spent waiting.
2. Focus on fixes that can cut latency dramatically (aiming for 10x where practical) via scoped commands, caching, faster repo scripts, or tooling adjustments.
3. Measure latency before and after, open PRs labeled `TOOL CALL WINS`, and note global tooling proposals in the report.

Done when top tool-call waits are quantified and every worthwhile repo fix has a measured PR or a documented follow-up.

## `evals`

1. From the shared transcript pass, pick 5 to 10 recurring failure patterns tied to this repository's instructions, skills, or local tools.
2. Build a compact, easy-to-edit eval harness that reproduces each failure with the same system prompt, `AGENTS.md`/`CLAUDE.md`, skills, and tools as in real use, grades outcomes automatically, and runs the real coding agent CLI headlessly.
   - **Sandbox:** run in separate throwaway clones with their Git remotes removed (a worktree shares its remotes with the user's checkout, so removing them there breaks the user's repo), no GitHub or cloud credentials, and stubs for external writes, because replayed failures may push, close, or deploy.
   - **Cost:** use the subscription login. Unset API key variables such as `ANTHROPIC_API_KEY`, which headless runs would bill instead.
3. Hold out a subset of cases from tuning so improvements are checked for generalization.
4. Run every case at least 3 times at baseline and confirm the cases actually fail as observed in real usage; drop or refine any case that already passes reliably. Fewer than 5 remaining cases is fine.
5. Run at most 3 improvement rounds on repository-local instructions, skills, or tooling (keep global config and skill edits as proposals). Re-run both tuned and held-out cases at least 3 times after each round.
6. Record baseline and final scores alongside run-to-run variance. Open a PR with the harness whenever its cases reproduce, and include the fixes only when they show a clear gain above the noise.

Done when every verified-failing case has completed baseline measurement and up to 3 tuning rounds (at least 3 repeats each, including held-out cases), and before/after scores with variance are reported. If no case reproduces, report that and end this job.
