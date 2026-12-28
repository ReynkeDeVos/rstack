---
name: full-stop
description: Takes a coding task to a pull request that is ready for the user to merge, then stops. Use when the user says "full stop" as a command, including as a closing sentence ("Fix the login bug. Full stop."). Skip emphasis inside a sentence ("never do that, full stop") and talk about punctuation.
---

# Full stop

Finish the task and bring it to a PR that is ready to merge. The user merges it.

"Full stop" authorizes commits, pushes, the PR, review subagents, `--force-with-lease` on this task's branch, and any test or app run the proof needs. Decide ordinary questions yourself and list those decisions in the handoff. Merging, auto-merge, merge queues, pushes to the default branch, releases, deploys and data deletion each need a separate request. Ask before pushing to or opening a PR in a repository that belongs to someone else, including the upstream of a fork.

1. **Finish the change.** Work on a task branch cut from the latest default branch, or rebase the existing one onto its latest base. If the branch already has a PR, turn off auto-merge and take it out of any merge queue before pushing. If the checkout holds unrelated edits, leave them there and use a worktree. Make the smallest change that meets the request.
2. **Prove it.** Show the behavior before and after, run the repo's checks, and run the app for anything visible. Keep a new test only when it guards a realistic regression that existing tests miss. Done when every change in the diff has evidence.
3. **Review it.** Load `ai-workflow` and follow its cross-review rules for a change of this size.
4. **Open the PR.** If the base moved since the review, rebase, rerun the affected checks and apply the cross-review rule for new commits. Write the title and body with the `pr` skill and the user's PR rules. Update the branch's PR if one exists, otherwise open a real one, not a draft.
5. **Watch it.** Handle the current checks and comments first. Then call `watch_pull_request` in T3 Code and end the turn, or run `gh pr checks --watch` elsewhere. Verify each review comment against the code. Fix and prove real problems before pushing, and list declined comments with a reason in the handoff.
6. **Hand off.** On the latest commit, confirm on GitHub that the PR is open, up to date with its base, free of conflicts, green on required checks and has auto-merge off, and that `ai-workflow` counts it as ready. Stop watching. Report the PR link, what changed, the proof, your decisions and any risk.

When you cannot prove the change, the goal is ambiguous, the review ends without approval or the work outgrows the request, stop watching and ask one question with your recommendation first. Without a GitHub remote, stop at the reviewed and committed branch and say so.
