# Games, long runs and parallel work

Models, levels and the rule for stuck runs come from [AI workflow](../SKILL.md).

- **Games.** Have Opus High plan the concept, world, structure and sound, then Astra High build it, since Astra is more consistent with textures, collisions and human figures. If the scenes look sparse, have Opus High polish them. Playtest on a machine with a real GPU and check the frame rate, invisible walls, character models and audio.
- **Long runs.** Preserve the goal, constraints, verified results, failed approaches and next step. Recheck them against the request after compaction. Keep experiments separate and return decisions to the lead. Use side chats when available to check progress without interrupting the run.
- **Sustained work.** Plan on Astra High. Define the outcome, deadline (with time zone) or duration, checkpoints and completion test. For explicitly requested sustained execution, use Persistent if supported, otherwise stay on High. Require the tools and keep the budget on fallbacks. Stop at completion or the agreed limit and report what was verified and what remains.
- **Plateaued optimization.** If an optimization plateaus, use a throwaway branch to test bolder approaches against the exact symptom. Have the optimizer rank gains and split the wins into small, independently verified changes. For an authorized batch of PRs, use one searchable tag in every title and description. Keep the exploratory diff as evidence. If the split still falls short, ask Fable for a cleaner approach.

## Parallel execution

- Reserve swarms for open-ended searches that uncover independent changes, such as finding bottlenecks across a repository. Keep one complex bug, unresolved design decisions and tightly coupled edits with one builder. Use the bulk analysis rule for repeatable work.
- Choose the swarm lead by the workload’s primary objective. Prefer builders from the lead’s model family. Use other families for independent review, specialist advice and getting unstuck.
- Before splitting work, check that each worker can run realistic tests, isolate edits and exchange updates with the lead. Let independent findings determine how many workers to use within available compute, quota and the user’s budget.
- Give each worker an outcome, scope, verification method and stopping condition. Skip fixed personas. The lead tracks progress, resolves overlaps and stalls, and checks the combined result against the original goal.
