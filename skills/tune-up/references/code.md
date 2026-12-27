# Codebase jobs

Covers `10x`, `cost`, `slop`, and `tests`.

## `10x`

Whether a 10x runtime speedup exists in a codebase is unknown in advance; state that honestly and ship verified wins of whatever size actually holds up.

1. Measure current runtime behavior across all relevant surfaces before proposing changes: startup, rendering, network, database, memory, and background work.
2. Assign each confident candidate its own dedicated agent and worktree to build the fix and capture before and after measurements.
3. Exercise candidates under adverse conditions appropriate to the project: large datasets or accounts, slow networks, constrained hardware, and dropped connections.
4. Prove that observable behavior and outputs stay identical (label any genuine bug fix explicitly).
5. Open PRs labeled `10WH (10x Win Hunt)` and keep a running ranking by win size and risk.
6. After the first wave of PRs, run one more hunting round for overlooked bottlenecks, and have each open PR's owner reduce its risk toward `low` where possible without losing the gain.
7. When standalone `cost` is skipped because the repo has no hosting or database, include user-facing latency improvements in this pass.

Done when all relevant runtime areas have baseline measurements, both hunting rounds have finished, surviving wins have behavior-verified PRs or follow-ups, and open PRs have gone through a risk-reduction pass.

## `cost`

1. Audit the codebase for recurring infrastructure spend and avoidable user waits: repeated database round trips, queries fetching unused fields, missing caches, oversized payloads, noisy logging, and unnecessary background jobs. Review available provider configs or billing exports, and ask the user promptly if key billing details are missing.
2. Before building any candidate, assign an independent agent to try to refute it (checking real load impact, cache validity, and side effects). Build only candidates that survive refutation.
3. Put each surviving win in its own small PR with dedicated before and after measurements.
4. Hold any change affecting billing, authentication, database migrations, or data deletion for explicit user approval instead of applying or merging it unattended.
5. Once current ideas are exhausted, ask a fresh agent for additional ways to cut query or infrastructure load and run another round. Stop after two consecutive rounds yield nothing worth shipping.

Done when every surviving safe win has a measured PR or follow-up, sensitive changes are queued for user approval, and two consecutive fresh rounds produce no further worthwhile wins.

## `slop`

Report only; do not modify code.

1. Research current real-world patterns of LLM-generated bloat on the web and compile a concise catalog (tests that cannot fail, no-op wrappers, comments restating code, unnecessary legacy shims, unreachable guards, duplicated logic).
2. Read every source and test file in the repository in full against that catalog, with no sampling.
3. Send every flagged piece to a second, independent agent tasked with proving the code is needed. Check beyond direct imports: config files, entry points, build scripts, dynamic loading, public exports, and downstream forks or packages. Drop anything proven necessary.
4. Deduplicate overlapping findings so each line is counted once.
5. Report slop categories, exact locations (`file:line`), removable line counts, risk per group, and any real bugs found while reading.

Done when every source and test file has been read completely, all surviving items have failed the necessity check, line counts are deduplicated, and the full breakdown is in the report.

## `tests`

1. Record a baseline first: total test runtime, CI test wall time, and unexplained CI failure rate. Run the full test suite 10 times to expose flaky tests, or 3 times if one run takes over 10 minutes.
2. Search the last 30 days of CI failures on real PRs and local agent runs to find tests that caught genuine mistakes or regressions; mark those as protected (`keep`).
3. Classify the remaining tests as `keep`, `trim`, or `delete` (fanning out across parallel worker agents if the suite is large). Flag tests that cannot fail, duplicate static type checks, exercise third-party frameworks instead of project code, or assert that removed features remain absent. Judge strictly on defect-catching value rather than aiming for a fixed deletion percentage.
4. Open one PR with the verified cleanup plus before and after runtime, CI wall time, and flake numbers. If CI wall time did not meaningfully drop, locate what still holds it up and fix or document it.

Done when the flake baseline and 30-day failure review are complete, every test has a classification, and either one measured cleanup PR is open or the report explains why no trim is worthwhile.
