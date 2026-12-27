# Repository jobs

Covers `ci` and `backlog`.

## `ci`

1. Baseline current CI pipeline wall times, job breakdowns, and 30-day runner usage from workflow runs.
2. Split serial bottlenecks, parallelize independent checks, and add or fix dependency and build caching first. Target a 2x to 4x speedup where the workflow allows it.
3. Evaluate faster runner providers (such as Blacksmith or Depot) as a comparison in the report only; keep PRs on the existing provider.
4. Validate workflow changes on non-release triggers only; never trigger a real release, tag, or package publish.
5. Open ranked PRs labeled `CI Win`. Near the top of each PR description, include:
   - Before and after wall time and percentage reduction.
   - Estimated 30-day compute time and cost savings.
   - Merge risk (`high`, `medium`, or `low`).

Done when CI runtimes are baselined, viable parallelization and caching wins have measured PRs (or follow-ups) with all three metrics, and any runner provider comparison is recorded in the report.

## `backlog`

1. Inspect every open PR and open issue in the repository without sampling. Read each item in full and check it against the current codebase, recent commits, and closed items.
2. Leave untouched any PR or issue with maintainer activity in the last 7 days.
3. Classify remaining items to close or keep. Recommend closing items that are already fixed, duplicated, stale, out of scope, or too minor to keep open; lean toward closing borderline cases since closed items can be reopened.
4. Conserve GitHub API quota throughout by batching reads (such as GraphQL queries or bulk pagination), caching fetched metadata, and pacing writes.
5. Before closing anything, show the user:
   - Totals by verdict, split by PRs and issues.
   - 20 concrete examples, including the least certain close candidates.
   - 3 sample closing comments.
   Wait for explicit user approval before closing any item.
6. After approval, recheck each approved item for new activity immediately before closing it and skip any item touched since review. Post a short reason noting that the pass was automated and inviting a reopen if the call was wrong.
7. Finish with a prioritized list of remaining open items for the maintainer to look at first.

Done when every open PR and issue has been reviewed, no item is closed without user approval and a last-minute activity check, approved closures carry clear comments, and the remaining priority list is in the report.
