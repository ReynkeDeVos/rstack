# Notes for handoffs

Read the notes for the model and the kind of task you are handing off. The routes are in [AI workflow](../SKILL.md).

## By model

**Opus** checks thoroughly and runs slowly.

- Give long builds milestones with a check for each, a deadline and a finish line it can test. A matter of taste as the finish line keeps it running.
- Its reports bury important facts. Ask it to lead with what it did, what it found, what limited the run (missing tools, access or source code) and what it needs from the user.
- Keep the interface text it writes to what users need, and send longer copy to the Write for people row.
- Use Extra High for work requiring many checks, such as replaying a large log corpus or an optimization that has plateaued. Avoid Low and Max.
- It has no audio input. Have Astra check sound and narrated recordings.
- Tell it "If you think this is a good idea, do it. Otherwise, suggest something else."

**Astra** handles plans, visuals, media, computer use and sustained runs.

- For ambiguous plans, define the desired end state, surface decisions that would change the design and check that proposed limits and rollout stages serve the goal.
- For open-ended visuals, use a design skill if available, compare distinct directions (3–5 for a small exploration) and refine one. Inspect the render, including timing, motion and contact in animations. Audio and narrated recordings work as feedback when supported.
- When it builds code, have it delete its one-off scripts and report every behavior or performance change outside the request.

**Neon** needs the path to any required skill and an instruction to read it.

- Require measurements or `file:line` evidence for code claims.
- When it revises skills, have it remove obsolete workarounds and check that triggers and safeguards still hold.
- Recommend `/goal` for long runs. Keep unrelated work separate and apply the [review limits](cross-review.md).

**Fable** gives a fresh diagnosis or direction. Verify its claims, run checks on any edits it makes and return implementation to the original builder. Reserve Extra High for the hardest problems. Avoid Max, swarms and long audits.

## By task

- **Optimization and reduction.** Specify the exact benchmark or target, behavior to preserve and stopping point. For reductions, also require that comments explaining why and compiler-checked `match` arms stay. Compact code yields only a few percent, so accept an honest stop below the target.
- **Bulk analysis.** Reuse a query or script when possible, otherwise have Opus write and test one. Reserve model judgment for ambiguous cases. Specify the pattern, output format and check, then spot-check a sample before relying on it.
- **Computer use.** Check that the target has the tools the task needs. Screen control alone may require opening a terminal to run commands. On a shared screen, stay in the intended window and pause before switching if the next view could expose private data.
