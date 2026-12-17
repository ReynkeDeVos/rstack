---
name: catch-up
description: Checks whether earlier work still matters and recommends the next step. Use when the user says "catch up" or "catch me up" about a coding thread, branch or pull request. Skip unrelated recaps and requests to sync branches.
---

# Catch up

Give the user a 15-second briefing. “Catch up” alone authorizes inspection only. Carry out additional actions only when the user explicitly requests them.

## Check what changed

1. Recover the original problem, success criteria, last decision and any reason the work was put on hold. Use the thread and linked artifacts. If the thread is unavailable, state what you inferred. Ask only if the target is still ambiguous.
2. Match the task to its checkout, branch and PR. Check local commits, staged, unstaged and untracked work before attributing changes to the task. For work outside Git, use the relevant artifacts and skip Git steps.
3. Check the latest default branch and the PR's actual base if different. Use live repository tools or fetch the relevant refs without switching branches. Check the linked issue, PR state, checks, reviews and overlapping work. If access fails, label stale or missing evidence.
4. Compare the original success criteria with today's behavior. Look for partial fixes, changed APIs and remaining work unique to this branch. Verify the fix beyond the PR title or status. Claim deployment only with release evidence.

## Brief the user

Aim for 60 words total. Skip commit logs, code excerpts and repeated context. Keep prior holds in place.

- Lead with **Drop** only when evidence shows the goal is satisfied, obsolete or fully covered elsewhere. Otherwise recommend **Continue**.
- Explain what changed and why it matters. Link the strongest evidence. Mention only blockers, checks or unknowns that affect the decision.
- End with one concrete next step or decision.

## When the user asks for action

- **Continue.** Before rebasing, verify the task branch, current base and whether the implementation still fits. Stop for dirty work or a needed redesign. On conflict, abort only the rebase you started. Check `git range-diff` for lost changes and require focused checks to pass before any requested push. For an explicitly authorized remote rewrite, use `--force-with-lease` pinned to the verified pre-rebase remote head. Stop if it contains unaccounted changes or the lease fails.
- **Drop.** Close only the task's own obsolete PRs or issues. Keep shared issues open while a replacement is pending. Get explicit permission for any handoff comment. Clean up only resources started by this task, verified by recorded ID and current ownership. Preserve user edits and shared resources. Settle the thread only if requested, supported and all requested cleanup succeeded.

Report what actually changed, which checks ran and anything left unresolved.
