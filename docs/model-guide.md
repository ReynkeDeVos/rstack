# AI model and thinking-level guide

Updated **23 December 2026** with [Theo and Ben’s joint Opus 5.6 episode][v22-theo] and [Ben’s own review][v23-favorite]. The main routes stand. Choose **Opus 5.6 / High** to lead, investigate, build and tune performance. Choose **GPT-6.3 Astra / High** with Standard service for product plans, user-facing copy, visual design, computer use and small edits you are waiting on. Choose **Gemini 4 Neon / High** to write skills, agent instructions and technical documentation, and **Neon / Extra High** for independent review and large code reductions. [V21, 40:34][v21-default] [V21, 37:08][v21-copy] [V21, 16:32][v21-perf] [V16, 17:28][v16-skills] [V14, 20:45][v14-cut] [V22, 09:41][v22-quick]

**How to read Theo’s default.** He calls Opus 5.6 the general best model and moves his own default to it on High. The switch is conditional. He says he would probably have stayed with Astra, which is faster and communicates better, without T3 Code to make slow runs less painful and Claude’s temporarily doubled limits, which end on 3 January. You also work in T3 Code and chose Opus as your default on 22 December. A day later he picks Opus again when allowed only one model, for its performance and real project work. Ben calls Opus the best model but would keep Astra, which he enjoys more. Theo’s choice governs. Revisit this if limits or slow runs become a problem. [V21, 38:34][v21-best] [V21, 40:12][v21-astra-faster] [V21, 40:32][v21-condition] [V21, 05:49][v21-limits] [V22, 1:07:16][v22-theo] [V22, 1:07:14][v22-ben] [V23, 29:45][v23-favorite]

**Independent review.** Use Neon Extra High for GPT and Claude work and Opus High for Gemini work. Theo has Astra review almost all of his Opus code and finds it solid and more thorough than Opus, so Astra High is now the fallback for Claude work. It can still raise speculative issues, so keep it out of other reviews and require verified findings. The [workflow skill](../skills/ai-workflow/SKILL.md#cross-review-before-merge) defines the evidence, review limits and fallback order. [V18, 23:19][v18-review] [V21, 12:37][v21-astra-review] [V14, 05:36][v14-noise]

**Previous coding workflow (V14–V20).** Astra High led, investigated and built. Opus 5.5 took long builds and Neon tuned performance. [V14, 07:09][v14-default] [V18, 25:19][v18-opus] [V16, 43:44][v16-perf]

**Previous coding workflow (V9–V13).** Theo built and wrote plans with Neon through Antigravity in T3 Code. Opus investigated and Fable advised on difficult decisions. Ben’s criticism of Astra 6.2 in V10 applied to the earlier generation. V14 replaces the daily routes while retaining Neon’s performance role and V12’s review safeguards. [V9, 10:18][v9-t3] [V10, 18:36][v10-not-opus] [V7, 14:25][v7-opus-checks] [V6, 06:52][v6-when-to-use]

**Previous coding workflow (V8, building superseded 20 November): Opus 5.5 / High investigates, leads and builds; Fable 5.2 takes the work no check can settle (taste, a fresh direction, novel options, whether stuck work is good enough to ship) and advises when Opus is stuck, directing Opus to implement rather than shipping its own unchecked changes; GPT-6.2 Astra supplies the independent cross-family review; Haiku 5.5 only does bulk analysis.** V8 adds Ben’s “Opus most of the time, Fable as the atomic bomb”, Theo’s finding that Fable calls work done without running the checks, and Theo’s evals placing GPT-6.2 Astra above Sol 6.1 as a reviewer; Astra 6.2 High is a suggested level, since neither V8 nor V10 prescribes one. [V8, 42:51][v8-atomic] [V8, 34:14][v8-unverified] [V8, 34:55][v8-oracle] [V8, 50:49][v8-astra-bench] V7 states only Opus High as Theo’s own level; Fable High and Haiku Medium carry over from V6/V5 as suggested settings. Theo’s rule of thumb: provable, checkable work goes to Opus; unprovable work goes to Fable; use Opus until you want more from it. Bounded lookups for a lead run on Opus 5.5 / Medium (suggested). V7 supersedes Ben’s Extra High as the Opus default, V5/V6’s Sol-led investigation, and V5’s Haiku side-task role. Computer use moved to GPT-6.2 Sol (routine) and GPT-6.2 Astra (heavy) by your decision on 18 November; V10 now adds Ben’s hands-on Sol 6.2 report and his statement that Astra’s computer use is exceptional. [V7, 01:09][v7-only-two] [V7, 07:48][v7-high] [V7, 11:18][v7-haiku] [V7, 35:27][v7-provable] [V7, 37:00][v7-opus-first] [V7, 38:55][v7-merge] [V10, 14:04][v10-cu] [V10, 19:04][v10-sol-cu]

**Previous workflow (V5/V6, superseded 14 November):** Opus 5.5 / Extra High leads implementation; GPT-6.1 Sol / High supplies independent audit and difficult investigation; Haiku 5.5 / Medium handles bounded supporting work. V5 restores Theo’s Opus-builder/Sol-auditor pairing and adds Haiku for collecting evidence, categorizing, and trying candidates with an objective check. It supersedes V4’s Sol-first coding default under your recency rule. Opus Extra High carries forward Ben’s compatible explicit setting; Sol and Haiku levels are suggested. Sol Medium remains a useful existing setup for bounded work and the practical starting point for general questions. V6 leaves this trio in place and adds **Fable 5.2 / High** as a read-only advisor when a run is stuck or a problem is hard and open-ended; Fable does not replace Opus as the builder. [V6, 07:43][v6-daily-driver] [V6, 36:43][v6-mcp] [V6, 46:42][v6-verdict] [V5, 31:31][v5-coding] [V5, 38:28][v5-audit] [V5, 39:07][v5-final-pairing] [V4, 17:27][v4-effort]

I checked V14–V23 against full English auto-captions and YouTube publication metadata. I inspected Theo’s model picker in V14 and selected frames in V16, including the game and UI variants. I checked the V18 title experiment and final tier list on screen. I did not inspect frames in V21–V23. Earlier sources retain their original versions and recording context below. V3 remains excluded.

## What determines the recommendations

**Theo takes precedence over Ben on the same task and model generation.** Use Ben’s hands-on results for complementary techniques and gaps. Within a creator’s reports use the newest applicable evidence. A different model version or an untested task needs its own assessment.

- **Supplied videos are the main sources.** Prioritize concrete examples of successful or failed work, demonstrated output, and the creators' stated workflow preferences.
- **Keep the full non-sponsored recommendations.** Give your interests more prominence, while retaining non-sponsored advice about other tasks, models, tools, and workflows. Superseded advice stays in the source notes with its status clear; current choices follow the priority above.
- **Apply priority to the substance.** Ben published later on 11 December and used Astra for essentially everything. Theo specifically compared the two models on reduction targets, so Neon keeps that work. [V14, 20:45][v14-cut] [V15, 00:15][v15-use]
- **Benchmarks are supporting evidence.** A high score alone does not establish intelligence, coding quality, design taste, good judgment, or reliability on your tasks. Where scores and hands-on experience disagree, the practical recommendation follows the experience.
- **Price per completed task can still be useful benchmark evidence.** It does not prove that the output meets your quality bar. Price comparisons remain outside this guide.
- **Official documentation verifies controls and capabilities:** model names, supported thinking levels, defaults, and source/tool access. Provider rankings do not determine the preferred coding or design model here.
- **Sponsor segments are excluded.** Their endorsements, demonstrations, and product claims do not inform the chooser, tool recommendations, research workflow, or skill handoffs. This applies to earlier videos too.
- **Inferences stay visible.** When the videos do not establish a winner or a task-specific thinking level, identify the recommendation as a starting hypothesis rather than attributing it to Theo or Ben.

Theo supplied V1, V2, V5, V6, V7, V9, V11, V12, V13, V14, V17, V18, V20 and V21. Ben Davis supplied V4, V10, V15, V19 and V23. V8, V16 and V22 are joint episodes. The [source table](#source-order-and-what-changed) records publication order.

## Choose by task

**Start with Opus High.** Use it to diagnose why reopening got slower and to drive the measured time down to a target. Give it the warm-reopen benchmark, constraints and stopping rule. [V21, 40:34][v21-default] [V21, 18:11][v21-audit] [V11, 15:58][v11-fable-bench]

**Specialists still matter.** Astra writes for people, designs and handles media. Neon writes instructions, reviews and cuts code. Fable identifies what still blocks shipping. [V21, 37:08][v21-copy] [V18, 23:19][v18-review] [V18, 28:55][v18-fable] For missing models or quota, use the [task fallbacks](../skills/ai-workflow/SKILL.md#when-a-model-is-unavailable). By user preference, Astra 6.3 is the minimum for all tasks, including demanding computer use. The new engineering and design recommendations depend on the improvement in 6.3. [V14, 21:31][v14-older]

| Your task | Model to choose | Thinking level | Why / video evidence |
| --- | --- | --- | --- |
| Daily coding, small fixes or an ordinary refactor | **Opus 5.6** | **High** | Theo’s new default. He mostly runs it on High. Astra is faster and is the first fallback. [V21, 40:34][v21-default] [V21, 37:04][v21-high] [V14, 12:52][v14-time] |
| Small edit, quick back-and-forth or live incident while you wait | **GPT-6.3 Astra** | **High**, suggested | Opus took 12 minutes over a slight layout change on Theo’s site. Both hosts lean towards Astra when they are sitting there waiting. Neither names an effort level. [V22, 08:29][v22-slow] [V22, 09:41][v22-quick] |
| Multi-stage rewrite, port or migration requiring sustained focus | **Opus 5.6** | **High** | Theo finds it goes further than Astra on hard work. It ported TS Rust and V8 to a new language, by his account. Opus 5.5 had already finished a multi-day port after Astra stalled. [V21, 38:34][v21-best] [V21, 16:48][v21-port] [V21, 17:31][v21-v8] [V18, 25:19][v18-opus] |
| Performance tuning or benchmark targets | **Opus 5.6** | **High**, suggested. **Extra High** if it plateaus | Theo says Opus surpassed Neon. On TS Rust Neon got about 2x faster and Opus 4.5x with a 4x smaller result. It also found T3 Code wins he had missed. He gave each finding its own thread to prove, fix and have Neon review, which led to 40 PRs with about 28 landed. Measure the actual symptom and preserve behavior. [V21, 16:11][v21-neon-perf] [V21, 16:32][v21-perf] [V21, 18:43][v21-landed] [V22, 40:08][v22-threads] [V22, 40:56][v22-landed] |
| Substantial code reduction | **Gemini 4 Neon** | **Extra High** | Against a 50% reduction goal Astra stopped around 9.5% and Neon reached 35%. Neither reached the goal. V21 does not test source reduction. Our [own test](#local-test-code-reduction) with Opus 5.6 kept Neon ahead by a small margin. [V14, 20:39][v14-neon] [V14, 20:45][v14-cut] [V13, 06:20][v13-scoreboard] |
| Check-heavy investigation, including platform issues or log replay | **Opus 5.6** | **Extra High** | Theo uses Extra High when he wants to go deeper and used it for check-heavy work on 5.5. [V21, 37:04][v21-high] [V7, 13:10][v7-xhigh] |
| Bounded lookups for a lead: locate relevant files, read logs, collect facts | **Opus 5.6** subagent; **Gemini 4 Neon** when Opus is unavailable or out of quota | **Medium** for Opus, **High** for Neon fallback, suggested | V7: Theo would “never ever” use Haiku for a side task, rejecting Anthropic’s Haiku/Sonnet subagent framing. The Medium level is this guide’s inference; raise it if the subagent stops early. Use deterministic search directly when it answers the question. When falling back to Neon, require file:line citations for every claim (V9). Supersedes V5’s Haiku search role. [V7, 11:18][v7-haiku] [V7, 14:48][v7-addy-table] [V9, 24:12][v9-verify] [Claude model guide][claude-dev-models] |
| Bulk classification, extraction or pattern matching | **Opus 5.6** for automation | **High**, suggested | Reuse existing tools first. Have Opus script repeatable work and check a sample. This replaces the Haiku worker default. [V18, 17:05][v18-bulk] |
| Compare independently checkable hypotheses or variants | **Opus 5.6** | **Medium** for bounded lookups, **High** for automation | Score candidates in code when the criteria are explicit. [V18, 17:05][v18-bulk] [V5, 32:58][v5-candidates] |
| Generate short thread titles | **Sonnet 5.6** | **Low**, suggested | Your choice on 22 December. The evidence is Theo’s 5.5 test of usefulness and latency. V21 barely covers Sonnet 5.6 and he was unimpressed. [V18, 14:04][v18-low] [V18, 15:06][v18-titles] [V21, 09:35][v21-sonnet] |
| Text categorization without reasoning or image input | **Jev**, as a specialized decision model | No chat-style thinking level assigned | Theo suggests Jev for text categorization without reasoning; if vision is required with reasoning off, he tentatively prefers GPT-6 Luna. Ben also plans to use Jev as a fast decision model to drive his custom robot between destinations picked by a slower model (V10). This does not promote either to coding lead or everyday Q&A. [V5, 11:09][v5-classification] [V10, 08:15][v10-jev] [Jev identity][jev-docs] |
| Write or revise skills, agent instructions, system prompts, technical docs or how-tos | **Gemini 4 Neon** | **High**, suggested | Theo prefers Neon for instructions that different models can follow. Ben favors it for technical writing. Fall back to Astra High, then Opus High. Ben warns against Opus here after it tied a general CLI instruction to one machine. [V16, 17:28][v16-skills] [V16, 18:02][v16-technical] [V22, 44:18][v22-skills] [V23, 07:21][v23-skills] |
| Write a product plan, proposal, announcement, feature explanation or user-facing copy | **GPT-6.3 Astra** | **High** | Ben values Astra’s questions during creative planning. Theo lets Opus 5.6 write no copy. Neon High remains the fallback. [V16, 18:02][v16-technical] [V14, 09:28][v14-plan] [V21, 37:08][v21-copy] |
| Coordinate work across agents | **Opus 5.6** by default | **High** | Follows the default. Theo ran a T3 Code swarm with it but found it poor at sharing results while orchestrating, so ask for them explicitly. Ben finds it excellent at juggling unrelated tasks and subagents. For a swarm, use the primary task’s model and effort for the lead and builders. [V21, 18:11][v21-audit] [V21, 22:51][v21-url] [V23, 15:27][v23-swarm] [V20, 11:08][v20-family] |
| Turn ambiguous requirements into an implementation plan | **GPT-6.3 Astra** | **High** | Agree on the end state. Check which constraints are real and whether the work needs a staged rollout. [V15, 21:25][v15-plan] [V19, 07:01][v19-end-state] [V19, 09:17][v19-limits] [V19, 16:51][v19-high-to-persistent] |
| Diagnose regressions or investigate architecture | **Opus 5.6** | **High** | Ask for a causal explanation, evidence and a check. Astra High is the first fallback. [V21, 38:47][v21-hard-perf] [V14, 22:18][v14-investigate] |
| A run is stuck: two attempts at the same problem failed, it keeps circling one decision, or work keeps circling before it ships | **Fable 5.2** takes the work over; when Fable is unavailable or out of quota, **GPT-6.3 Astra** (or **Opus 5.6** if Astra is the stuck model), then **Gemini 4 Neon** | **High** (**Extra High** for the hardest Fable problems or Neon fallback), suggested | V6: Fable cut through hours of MCP back-and-forth. V7: Fable verified Opus’s test environment and found the problem Opus had missed, cutting data over the wire about 150x; and when Opus kept finding more to do, Fable audited the work, said it was fine, and everything it called good to merge was. V8: Theo uses it to push work stuck at the last 10% over the line, and Ben brings it out as the atomic bomb when every model keeps producing nonsense. V11 also shows Fable missing a symptom because it benchmarked cold launch instead of warm reopen, and then distilling Neon’s +36k LOC exploratory spike into a ~300 LOC mergeable PR. Fable lets nitpicks slide, makes some wrong claims and calls work done without running checks, so check its answer and run the checks on any fix it makes. Without Fable, switching families provides fresh eyes. [V11, 15:58][v11-fable-bench] [V11, 17:01][v11-distill] [V8, 43:12][v8-last-ten] [V8, 42:51][v8-atomic] [V8, 34:14][v8-unverified] [V6, 36:43][v6-mcp] [V7, 29:37][v7-fable-verify] [V7, 30:19][v7-fable-env] [V7, 39:35][v7-merge-audit] [V7, 40:41][v7-good-to-merge] [V6, 38:46][v6-autonomy] |
| Novel ideas or judgment calls where options converge | **Fable 5.2** as an advisor | **High** | Bring a stuck decision and evidence, then have the builder verify the proposed approach. [V7, 38:11][v7-variety] [V8, 34:55][v8-oracle] |
| Ambitious open-ended work | **Opus 5.6** | **High** | Give the run a deadline and a finish line it can test. Asked for a game good enough for Steam, it ran unnoticed for four days. Theo sets deadlines to shorten Opus runs. Ben’s stopped after 1 hour 40 minutes of an allowed 12, so check the result against the finish line either way. Separate exploratory changes from what ships. [V21, 08:31][v21-deadline] [V21, 21:08][v21-four-days] [V22, 42:10][v22-shorten] [V22, 42:29][v22-early] [V13, 12:36][v13-proof] |
| LLM pretraining research | **Gemini 4 Neon** | **High**, suggested | Anthropic blocks this work on Opus 5.6 and says it can continue on an earlier Claude model. Ben names Neon but says he knows little about AI research. Machine learning on other kinds of models is not targeted, though Anthropic expects some false blocks. [V23, 21:30][v23-block] [V23, 27:49][v23-pretrain] [Anthropic safeguards][anthropic-pretraining] |
| Physical hardware design, 3D-printed parts, CAD, and parts sourcing | **GPT-6.3 Astra**, with **Fable 5.2** checking and polishing; **Fable 5.2** (or **Opus 5.6**, then **Gemini 4 Neon** if Anthropic is unavailable) when Astra is unavailable | **High** (or **Extra High** for Neon fallback), suggested (Ben gives no effort level) | The 6.3 choice follows the version policy. The direct evidence concerns 6.2. V10: Ben’s strongest Astra demonstrations — a custom 3D-printed apartment robot (exploded views, clearances, parts sourcing, interactive Lego-style assembly steps) and a pocket audio recorder, with Fable doing light checking and polish. Direct hands-on evidence, superseding Anthropic’s untested V6 CAD claim for Fable. Without OpenAI access (23 November), Fable 5.2 / High is the suggested fallback (V6 provider CAD claim plus V10 polishing role), falling back to Opus 5.6 / High (or Neon / Extra High) when Fable is unavailable. [V10, 04:23][v10-robot] [V10, 06:59][v10-robot-astra] [V10, 08:58][v10-lego] [V10, 14:57][v10-recorder] [V6, 13:06][v6-cad] |
| Independent PR review | **Gemini 4 Neon** for GPT and Claude PRs, **Opus 5.6** for Gemini PRs | **Extra High** for Neon, **High** for Opus | Require verified findings. Opus backs up Neon on GPT PRs and Astra High on Claude PRs. Gemini PRs have no fallback. [V18, 23:19][v18-review] [V21, 12:37][v21-astra-review] [V12, 10:03][v12-stop-reviews] |
| Research an API, library, or technical question on the web | **Opus 5.6**; **Fable 5.2** for deep or qualitative analysis | **Medium** for bounded collection; **High** for synthesis | V7 retires Haiku side tasks and Sol for coding work; Anthropic suggests Fable for deep research. The lead checks sources and resolves conflicts; all models need source tools. Supersedes V5’s Haiku/Sol research split. [V7, 11:18][v7-haiku] [V7, 15:33][v7-orchestration] [Claude model guide][claude-dev-models] |
| Explore and implement websites, UI, SVGs or visualizers | **GPT-6.3 Astra** | **High** | Compare distinct directions, refine one and inspect the real output. For an existing design, implement it directly. Opus 5.6 designs well too, and Theo gets good results having the two refine each other’s work. Choose **Opus High** for pages built around scroll effects. Theo finds it uniquely good at them, while Astra makes the better first screen. Ask for three variations and refine the parts you like. [V22, 1:02:55][v22-scroll] [V22, 1:03:36][v22-three] [V21, 12:00][v21-pair] [V14, 08:11][v14-svg] [V15, 17:03][v15-variants] |
| Interaction, animation, 3D scenes, games or video editing | **GPT-6.3 Astra** | **High** | Check motion, timing, audio and contact on playback. When the harness supports video, use narrated recordings to show what needs fixing. Opus 5.6 is stronger on sound and varied styles but models people badly, places some textures wrong and cannot hear audio. For games Theo suggests Opus plans and Astra implements, which he has not fully tested. The skill follows that split. Ben got much better scenes when Opus polished Astra’s first pass, though he had asked Astra only for a rough one. On video editing the hosts disagree: Ben prefers Astra, while Theo prefers Opus’s decisions with Astra checking the sound. [V23, 17:08][v23-polish] [V23, 17:50][v23-firstpass] [V22, 04:48][v22-video] [V22, 05:45][v22-listen] [V21, 34:38][v21-3d] [V21, 35:12][v21-humans] [V21, 35:21][v21-commander] [V21, 09:11][v21-audio] [V14, 16:15][v14-motion] [V15, 02:52][v15-motion] [V15, 18:18][v15-media] [V19, 18:30][v19-animation] [V19, 21:58][v19-verify] |
| Other sustained production or monitoring with a requested deadline or time budget | **GPT-6.3 Astra** | **High** to plan, then **Persistent** when supported (otherwise **High**) | Set checkpoints and a completion test. Stop on completion or at the limit. A time budget grants no merge permission. [V15, 09:11][v15-monitor] [V16, 23:28][v16-deadline] [V19, 11:00][v19-budget] [V19, 11:50][v19-monitor] [V19, 16:51][v19-high-to-persistent] |
| Routine and demanding browser or desktop tasks | **GPT-6.3 Astra** with the required computer tools | **High**. If unavailable, use **Gemini 4 Neon** at **High** for routine or **Extra High** for demanding tasks, then **Opus 5.6 / High**. | The 15 December preference extends Astra to routine work. Ben tested quick tasks with Sol 6.2 and praised Astra 6.2 for computer use. V17 offers no head-to-head comparison. Monitor permission prompts on heavy runs given Theo’s earlier freeze. [V10, 19:04][v10-sol-cu] [V10, 14:04][v10-cu] [V17, 15:45][v17-model] [V8, 50:29][v8-freeze] [V9, 06:36][v9-cua] |
| Create a specific Blender/3D asset from a reference | **GPT-6.3 Astra** | **High** | This extends the current 3D route to Blender. The earlier Blender-specific example used Sol. V14–V16 do not compare the two in Blender. [V2, 24:59][v2-blender] [V14, 08:11][v14-svg] [V15, 10:28][v15-rig] |
| Produce an interactive graph or explanatory visualization in chat | **GPT-6.3 Astra**, then **Gemini 4 Neon** or **Fable 5.2** for distinctive visualizers | **High** | Ask for a visualization explicitly and check that the harness can render it. Ben used Codex desktop. T3 Code can render inline HTML. [V4, 13:01][v4-visualize] [V9, 12:52][v9-viz] [V7, 36:15][v7-unprovable] |
| Explain code, results and verification | **GPT-6.3 Astra** | **High** | Give the outcome, relevant links, what changed and what was checked. [V15, 20:39][v15-report] |

**Gemini 4 Neon** writes skills and technical guides on High. It reduces large codebases and reviews GPT and Claude PRs on Extra High, and backs up Opus on performance. Preserve a clean context, specify a measurable goal and use `/goal` for long runs. Put scope and review limits directly in its brief. Check claims against measurements or source lines. [V9, 24:12][v9-verify] [V11, 12:15][v11-goal] [V12, 04:24][v12-neon-agreeable] [V13, 07:13][v13-clean-context]

**Opus 5.6** leads, investigates, builds, tunes performance and reviews Gemini work. Its weak spot is communication. It buries limits and results, so ask for what it did, what it found, what limited it and what it needs from you. It is slower than Astra. Give it clear scope and invite pushback. Feedback lowered Opus 5.5’s average score in Theo’s V14 task set, so judge each proposed change independently. [V21, 14:50][v21-report] [V21, 36:11][v21-shell] [V21, 36:36][v21-slow] [V7, 07:48][v7-high] [V14, 11:34][v14-feedback]

**Haiku 5.5** has no active route. The V11 test audit remains a successful example. In V18 Theo prefers having a stronger model automate repeated work. [V11, 04:40][v11-haiku-swarm] [V18, 17:05][v18-bulk]

**Sonnet 5.6** gets standalone thread titles only. Higher effort led to excessive output on Theo’s tests of 5.5. Keep normal writing and coding with the lead. [V18, 13:20][v18-output] [V18, 16:26][v18-sonnet]

**Fable 5.1:** superseded by Fable 5.2; V7 says Opus 5.5 was more capable than 5.1 [V7, 20:30][v7-fable51]. Historical note: Theo’s earlier frontend-design strength, then Opus as general design collaborator under Ben’s advice. Ben dislikes Fable’s verbose interaction style and has used it less; he does not specify a Fable version in that comparison. His experience does not establish that Fable loses every visual-design comparison. High remains its documented default, not a Ben task setting. [V1, 20:12][v1-design] [V4, 06:52][v4-communication]

**Fable 5.2** remains the advisor for stalled runs and the first visual fallback. Check its proposed fix and run tests on any edits. Keep it out of long audits and swarms because of quota use. [V8, 34:14][v8-unverified] [V13, 10:00][v13-fable-limits] [V14, 21:31][v14-older]

**Opus and Fable were close on throughput in V7 and V8.** Theo measures Fable 5.2 at about 106 tokens per second, within margin of error of Opus 5.5; Fable 5.1 ran about 88. V8 repeats this at about 110 for Fable 5.2 and 120 for Opus 5.5, though Theo still finds Fable 5.2 on High too slow. [V8, 26:46][v8-speed] [V8, 06:38][v8-fable-slow] Ultimate capability and orchestration skill are not deciding factors either; both do those well. [V7, 18:15][v7-speed-opus] [V7, 19:12][v7-speed] [V7, 20:07][v7-not-relevant]

**GPT-6.3 Astra** replaces the 6.2 generation for heavy computer use and CAD by version policy. Its planning and design roles follow the December reports. It is the first fallback for coding and investigation. When it builds, check for leftovers and side effects. Theo says nearly every recent T3 Code revert was an Astra PR, one of which made new messages start four to eight times slower without saying so. Ben found tens of thousands of lines of its one-off scripts in his repository. [V22, 10:13][v22-trust] [V22, 11:00][v22-regression] [V22, 11:37][v22-scripts] Ben’s report on computer use concerned 6.2. [V10, 14:04][v10-cu] [V14, 07:09][v14-default] [V15, 15:28][v15-dashboard]

**GPT-6.2 Sol** retired from routing on 15 December by user preference. Astra 6.3 High takes its remaining tasks, including routine computer use, chat visualizations, general questions and standalone research. Historical results retain the model tested. [V10, 19:04][v10-sol-cu] [V12, 10:03][v12-stop-reviews] [V14, 05:52][v14-loop]

**Gemini 4 Carbon (V8):** not a daily driver: slow, hallucination-prone and only on Google’s $200 tier. V18 leaves it out of routing. [V18, 11:04][v18-carbon] In V8 it was a second opinion in a security review council, where it once beat Mythos 5.2 and Anthropic’s models rerouted to Opus 4.8. [V8, 06:58][v8-carbon-fix] [V8, 08:40][v8-carbon-security] [V8, 11:24][v8-council-tool]

**GPT-6 Astra:** superseded on 18 November by GPT-6.2 Astra for heavy computer use, by your decision. It was the specialist for heavy computer use or an exceptional demonstrated capability. Ben also uses it to try Ultrafast, but recommends almost never enabling that mode for ordinary work. Ultrafast is a service/speed mode, not a thinking level. [V4, 11:45][v4-astra] [V4, 16:25][v4-ultrafast]

## General questions and non-coding use

**Start with GPT-6.3 Astra / High** for everyday questions, explanations and summaries. Theo finds Astra the better communicator. The videos establish no general-chat ranking. If Astra is unavailable, use Opus 5.6 Medium for factual answers or Gemini 4 Neon High for explanations and summaries. Verify factual claims against sources. [V21, 40:12][v21-astra-faster] [V4, 08:25][v4-sol-communication] [V9, 08:43][v9-readable]

| Your task | Suggested model and thinking level | When to use it |
| --- | --- | --- |
| Everyday questions, explanations, summaries, or a straightforward discussion | **GPT-6.3 Astra / High**; fallback **Opus 5.6 / Medium** or **Gemini 4 Neon / High** | The ordinary starting point; provide the relevant context or text to summarize. |
| Difficult analysis, comparing options against several constraints, or synthesizing conflicting evidence | **GPT-6.3 Astra / High**; fallback **Opus 5.6 / High** | Supply the evidence and identify which constraints matter most. |
| Open-ended brainstorming or planning with vague goals and many judgment calls | **Fable 5.2 / High** for a wide variety of options; **Opus 5.6 / High** otherwise | V7: Fable gives a better variety of options and challenges the premise; Opus’s options can be too similar. Assess whether the suggestions fit your actual goal. [V7, 36:38][v7-challenge] [V7, 38:34][v7-options] |
| Current facts or a question requiring external sources | **GPT-6.3 Astra / High with browsing/source tools**; fallback **Opus 5.6 / Medium–High** with source tools | Retrieve and cite sources first. A higher thinking level does not supply missing or current information. |

**Choosing what to do next.** Theo asks his personal agent, “I have 20 minutes. What are the most effective things I could do right now?” Recommend work the user can finish in that window. Start a timed run only if the user asks for one. [V17, 10:23][v17-priority]

## Choose a thinking level

**GPT-6.3 Astra / High** is the observed T3 Code setting for new threads at 07:09. The picker shows High with Standard service. This is the basis for using High across everyday Astra routes. The local Codex catalog defaults to Medium. The task assignments are a synthesis. [V14, 07:09][v14-default]

**Persistent** is for explicitly requested sustained Astra work. Plan on **High** first. Set a deadline with a time zone or give a duration, checkpoints and a completion test. Then switch to **Persistent** if supported, otherwise stay on High with the same budget. A deadline alone leaves specialist routes intact. Theo saw early stops after a failed attempt and compaction. In T3 Code, `persistent` and `ultra` are mutually exclusive values of `reasoningEffort`. [V16, 21:22][v16-mixed] [V16, 22:00][v16-stop] [V16, 23:28][v16-deadline] [V16, 24:24][v16-ultra] [V19, 16:51][v19-high-to-persistent]

**Across compactions**, keep a short record of the goal, constraints, verified results, failed approaches and next step. Recheck it against the original request when resuming. One failed approach can look like an impossible task after summarization. Theo reports better continuity with more context. The local Codex catalog on 13 December listed 272,000 tokens by default and 872,000 maximum for Astra 6.3. Keep the existing default. [V16, 06:40][v16-music] [V16, 20:25][v16-context] [V16, 22:41][v16-notes]

**Deadline controls.** In T3 Code, put the deadline in the task brief. The [Responses API](https://developers.openai.com/api/docs/guides/persistent-reasoning) exposes a separate deadline mechanism. [V15, 07:53][v15-budget]

**Opus 5.6 uses High by default in this workflow (V21).** Theo mostly drives it on High and occasionally uses Extra High to go deeper. He says not to use Max, which makes it check everything and run far too long. T3 Code defaults to Medium, so pass High explicitly. [V21, 37:04][v21-high] [V21, 36:55][v21-max]

**Opus 5.5 set the pattern (V7).** Theo used to run Extra High, switched to High on a friend’s advice, and calls it “the goat”: it rarely fails a task, does not overdo it, and is not much less token-efficient. Medium and Extra High are both very good; Medium is slightly too quick to end its turn and check things. He keeps Extra High for check-heavy work (Windows, large log corpora, exploratory every-stone PRs). Low and Max are “garbage”. He agrees with Anthropic’s advice to start at Medium and step up when the model misses things, and adds that if Medium is always enough you should ask for bolder work. This supersedes Ben’s Extra High default from V4, which stays recorded. Medium is the official API default and this guide’s suggested level for bounded lookups. [V7, 07:24][v7-opus-effort] [V7, 07:48][v7-high] [V7, 09:00][v7-high-balance] [V7, 09:21][v7-medium-bolder] [V7, 13:10][v7-xhigh] [V4, 17:27][v4-effort]

**Gemini 4 Neon: Extra High is Theo’s observed T3 Code setting (V9, V12).** He ran his review bench on it and reran a 3D build on it after running High by accident (the Extra High build was better) in V9, and V12’s T3 Code PR screenshots visually show `4 Neon Extra` on real daily build threads; he states no setting for the V9 TS Rust run. Google makes High the default and Extra High the level for the hardest engineering work; Neon has no Max. High for skills, technical writing and small fallback edits is this guide’s suggestion. [V16, 17:28][v16-skills] [V12, 00:29][v12-10k] [V12, 00:35][v12-61k] [V9, 24:25][v9-review] [V9, 25:41][v9-3d-xhigh] [Neon announcement][neon-blog] [Neon API][neon-api] [Neon thinking levels][neon-levels]

**Extra High versus the next model up.** Anthropic’s guide notes that past High one more effort level can cost as much as a bigger model, so test the next model up at a lower effort instead. Theo relays this and adds that overthinking hurts: Max forces long thinking even on simple tasks. Ultracode is now a separate toggle for deliberately burning many tokens on absurd goals, not an effort level. [V7, 08:17][v7-max] [V7, 08:40][v7-overthinking] [V7, 12:04][v7-past-high] [Claude model guide][claude-dev-models]

**Earlier GPT-6.2 settings.** Neither Ben nor Theo prescribes task-by-task effort levels for Sol 6.1, Sol 6.2 or Astra 6.2. In V4 the on-screen Codex session at 13:55 shows Sol 6.1 Medium, which is an observed configuration rather than a blanket rule. In V10 Ben relays OpenAI’s announcement comparing GPT-6.2 Astra on Extra High against GPT-6 Astra and mentions running Astra subagents on Max reasoning during death loops while gauging usage limits — neither is a recommended everyday thinking level. [V4, 13:55][v4-medium-visible] [V10, 14:13][v10-xhigh-claim] [V10, 19:40][v10-max-subagents]

**Sonnet 5.6** uses Low here for thread titles. This is a suggested starting point based on Theo’s discussion of lower effort and his timed title test, both on 5.5. [V18, 14:04][v18-low] [V18, 15:06][v18-titles]

| Level | Practical use in this guide |
| --- | --- |
| **Low** | Sonnet for short thread titles only. Avoid Low on Opus. |
| **Medium** | Opus for bounded lookups. Neon for the read-only bulk fallback. |
| **High** | Opus for engineering, performance, bulk automation and review. Astra for product plans, visual work, computer use and general questions. Fable for advice. Neon for skills, technical writing and small fallback edits. |
| **Extra High / `xhigh`** | **Gemini 4 Neon for code reduction, fallback performance work and builds, and cross-family review of GPT and Claude PRs with verified claims (V18).** Opus 5.6 for check-heavy work and optimizations that plateau. Fable 5.2 Extra High scored highest on Anthropic’s Frontier Code chart; use it for the hardest advisor questions. |
| **Max** | Avoid. Ben rejects Max on Claude; Theo calls it garbage in V7 and says Fable 5.2 consistently scores worse on Max than on Extra High in most benchmarks. Some Sol benchmark regressions remain supporting observations. |
| **Persistent** | Astra 6.3 for explicitly requested sustained work after planning on High, with a deadline or duration and completion check. Choose Persistent or Ultra, never both. |

What the videos explicitly establish:

- **Theo, Opus 5.6 (V21).** Mostly **High**, occasionally **Extra High**, never Max. [V21, 37:04][v21-high] [V21, 36:55][v21-max]
- **Theo, Opus 5.6 (V22).** He repeats never Max. He also muses about a router that sends quick questions to Medium in fast mode and real work to Extra High. That is an idea, so High stays the default. He reads out a reply from Jared Sumner, who mostly uses Medium and goes higher for unattended runs. [V22, 55:01][v22-max] [V22, 54:43][v22-router] [V22, 55:11][v22-jared]
- **Ben, GPT-6.3 Astra (V19).** He plans on **High** and switches to **Persistent** for timed execution. He used **Medium** once for quick feedback on a plan while conserving quota. [V19, 11:00][v19-budget] [V19, 16:51][v19-high-to-persistent] [V19, 17:24][v19-medium-feedback]
- **Theo, Opus 5.5 and Fable 5.2 (V7; V8 states no levels):** High is his everyday Opus setting; Medium and Extra High are very good; Low and Max are garbage; Fable 5.2 does worse on Max than on Extra High. [V7, 07:48][v7-high] [V7, 08:17][v7-max]
- **Ben, GPT-6.2 Astra and Sol (V10):** no prescribed task thinking level; relays OpenAI’s Extra High announcement benchmark claim for Astra 6.2 and mentions running Astra subagents on Max during death loops while checking usage limits. Uses Sol 6.2 on Ultrafast (a speed tier, not a thinking level) for quick Codex desktop and computer-use tasks. [V10, 14:13][v10-xhigh-claim] [V10, 19:04][v10-sol-cu] [V10, 19:40][v10-max-subagents]
- **Ben, Opus 5.5 (V4, superseded as default):** Extra High works well in his heavy everyday use; he sets it once and leaves it there. He rejects Max on Claude. This is hands-on advice rather than a universal proof that lower levels cannot work. [V4, 03:11][v4-game] [V4, 17:27][v4-effort]
- **Theo, V1 Anthropic models:** avoid Low and Max; Medium is substantially more convincing on Opus than on Sonnet. Preserve the model-specific historical scope. V7’s High governs Opus; Haiku’s later supported settings require their own assessment. V5 explicitly rejects Sonnet Max. [V1, 16:24][v1-effort] [V5, 15:04][v5-max]
- **Theo, Sol 6.1:** Low/High perform well in some Deep SWE runs; Extra High/Max sometimes regress, while other terminal tasks benefit from High/Extra High. These remain benchmark observations, not a task-by-task effort rule from Ben. [V2, 03:38][v2-bench-effort] [V2, 08:46][v2-terminal]

Official documentation clarifies the controls:

- Sol 6.1 supports **Low, Medium, High, Extra High, and Max**; its API default is Medium. `none` and `minimal` are not supported. OpenAI’s Ultrafast documentation lists `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-astra`, and `gpt-6.1-sol` on the `ultrafast` service tier. [OpenAI model page][sol-docs] [Ultrafast documentation][ultrafast-docs]
- T3 Code lists `claude-opus-5-6` and `claude-sonnet-5-6` with Low through Max and a Medium default, checked on 22 December.
- Opus 5.5, Sonnet 5.5, and Fable 5.1 support those five effort levels too. Opus defaults to Medium and Fable to High. Sonnet defaults to High in the API, but Medium in Claude apps and Claude Code. Select the level explicitly when reproducing a workflow across tools. Fable 5.2 (`claude-fable-5-2`) offers the same levels in T3 Code, where its default is Medium, so pass High explicitly; its [API default](https://platform.claude.com/docs/en/models/overview) is High. [Anthropic effort documentation][effort-docs] [Fable documentation][fable-docs] [Sonnet announcement][sonnet-docs]
- Haiku 5.5 (`claude-haiku-5-5`) supports the same five levels; Medium and adaptive thinking are defaults. Its context window is **1M tokens**. The **100k prompt threshold is a pricing boundary, not a context limit**. Low/Medium can omit coding checks, so require a check that exercises the actual change. With thinking disabled, only Low–High are accepted. These are official controls/caveats, not Theo’s tested effort recommendations. [Haiku overview][haiku-overview] [Haiku prompting][haiku-prompting]
- Gemini 4 Neon (`gemini-4-neon`) supports Low, Medium, High and Extra High (`xhigh`), with High the default; `minimal` and a token thinking budget are rejected. Antigravity labels the top level Extra High. [Neon thinking levels][neon-levels] [Neon in Antigravity][neon-antigravity]
- Effort is guidance, not a fixed thinking duration or a promise to use a certain number of tokens. Equal level names are not calibrated equally across models. Theo's explanation that Max raises a reasoning “floor” is his interpretation; Anthropic's documentation does not guarantee such a minimum and says a request can skip thinking even at Max. [Anthropic thinking documentation][thinking-docs]

When a result is poor, first check whether the model had the relevant files, sources, tools, and a clear success criterion, including a way to verify its own work. Raise effort when reasoning is the problem. Switch models when the problem is fit: Opus going in circles, missing an idea, or offering options that are too similar is a reason to ask Fable, not automatically Max. Anthropic’s guide gives the same order: verification, then one effort level, then the next model up at a lower effort. [V7, 38:11][v7-variety] [V7, 41:21][v7-ship] [Claude model guide][claude-dev-models]

## Planning and frontend workflow

These procedures combine the current model roles with practical checks. Each creator’s own workflow is recorded in the source notes.

### Write skills and technical documentation

Use **Neon High** for instructions another agent or developer must follow. For example, give Astra the product brief and Neon the installation guide. When revising a skill, remove workarounds for old model behavior and compare the result against the original. Check that the trigger, user preferences, safety boundaries, fallback order and verification steps still work. Theo’s 50% reduction was an experiment, not a required target. [V16, 16:20][v16-trim] [V16, 17:18][v16-shorter] [V16, 17:28][v16-skills]

### Plan coding work

Use **Astra High** to define the end state and identify decisions that would change the design. Ben describes the goal by voice, asks Astra to restate it and corrects assumptions such as a resource cap or a mandatory pilot. Turn the decisions into verifiable milestones. Theo asks for an announcement-style HTML draft when the audience needs to see the result. [V15, 21:25][v15-plan] [V14, 09:28][v14-plan] [V19, 07:01][v19-end-state] [V19, 08:31][v19-context-cap] [V19, 09:17][v19-limits] [V19, 15:42][v19-audio] [V19, 16:51][v19-high-to-persistent]

Building defaults to Opus High once the plan is settled. [V21, 40:34][v21-default]

If a small change starts to need a new service, abstraction or extensive test infrastructure, trace that need back to the original request before building it. [V16, 40:01][v16-scope]

If distinct approaches remain hard to judge, give **Fable High** the constraints and ask for an alternative. [V7, 36:15][v7-unprovable]

### Design and build a frontend

1. **Explore with Astra High** when the direction is open. Supply the audience, content and constraints. For a small exploration, try three to five distinct directions, choose one and refine it. This count is a suggestion. Ben showed 15. If scrolling carries the page, explore with Opus High instead. [V15, 17:03][v15-variants] [V16, 35:36][v16-variety] [V16, 58:21][v16-ui] [V22, 1:02:55][v22-scroll]
2. **Implement with Astra High.** Use the project’s design skill if available. Watch for recurring layouts or irrelevant motifs. For an existing design, start here. [V14, 09:44][v14-patterns]
3. **Inspect the real result.** Check relevant screen sizes and inputs, and that the visual still shows what it must. For animations, assess timing, interruption, reduced motion, and performance. If the user supplies a narrated recording and the harness supports it, match comments to moments in the recording and replay the affected interactions after editing. [V16, 38:16][v16-playtest] [V16, 1:01:47][v16-screen]
4. **Use independent technical review when needed.** Follow the [cross-review rules](../skills/ai-workflow/SKILL.md#cross-review-before-merge). Check logic, regressions and performance evidence. Judge aesthetics against the intended design and rendered output. [V18, 23:19][v18-review] [V7, 36:15][v7-unprovable] [V6, 32:54][v6-slop] [V6, 22:38][v6-redesign] [V6, 45:29][v6-coherent] [V4, 10:35][v4-refactor] [V1, 20:12][v1-design]

For animation or 3D work, inspect the movement in context. Ben caught a hand passing through a character during a grapple and checked the corrected shot. A reference clip can show the intended movement. A narrated playthrough can show where the result feels wrong. Theo still found rough audio and animation in an otherwise playable build. [V15, 02:52][v15-motion] [V15, 03:25][v15-fix] [V14, 16:15][v14-motion] [V19, 18:30][v19-animation] [V19, 20:21][v19-playthrough] [V19, 21:58][v19-verify]

## When and how to research

### Codebase investigation

This is the kind of research the videos actually demonstrate: inspecting code, tracing behavior, testing a hypothesis, and giving a builder or reviewer useful evidence.

Use a separate investigation step when you do not yet understand the cause, the change spans several modules, a rewrite needs scoping, or a fix could introduce a regression. A tiny change with an obvious cause and a clear check usually needs only local inspection.

Suggested workflow, combining the newer video's model roles with a practical handoff:

1. State the expected behavior and what remains unknown. **Opus High** leads the investigation.
2. Reproduce the issue and test competing explanations. Use Opus Medium for bounded lookups and Opus High for bulk automation.
3. **Ask for evidence.** Require file/line references, a causal explanation, a reproduction or check where possible, and remaining uncertainty.
4. When stuck, give Fable High the evidence, environment and attempted fixes. Ask whether the reproduction actually measures the reported problem. [V7, 29:37][v7-fable-verify] [V11, 15:58][v11-fable-bench]
5. Implement with Opus High. For an optimization target, include the benchmark and stopping rule.
6. **Review independently.** Use the [reviewer for the author’s family](../skills/ai-workflow/SKILL.md#cross-review-before-merge). Ask for plain-English findings with concrete triggers. Treat speculative edge cases as nits and escalate if the review itself keeps growing the diff.
7. **Verify the result.** Run the appropriate tests or inspect the actual behavior. A second model's agreement is useful feedback, not proof.

V21 returns investigation to Opus after V14 moved it to Astra. V12’s independent cross-family review still applies. [V21, 40:34][v21-default] [V14, 22:18][v14-investigate] [V14, 05:36][v14-noise] [V12, 10:03][v12-stop-reviews]

Example investigation prompt:

```text
Investigate why [observed behavior] happens in this repository.
Expected behavior: [desired behavior].
Work read-only and trace the relevant code paths.
Return the likely cause, file/line evidence, a reproduction or verification
step, the smallest plausible fix, and anything still uncertain.
```

Example review prompt:

```text
Review this change against [expected behavior].
Look for concrete regressions and edge cases across the affected code paths.
For each finding, give the location, trigger, impact, and supporting evidence.
Check the running behavior or tests when available.
```

You can perform the handoff manually by copying reports between chats. Automatic delegation requires an agent setup that can call the selected model; choosing Opus by itself does not establish that setup.

### Web and documentation research

V5 suggested Haiku for reading documentation and comparing projects; V7 retires Haiku side tasks, so a coding lead now hands bounded source collection to an Opus subagent. Anthropic suggests Fable for deep research and qualitative analysis. The source-selection and synthesis procedure below remains **additional practical guidance**, rather than a demonstrated general web-research comparison. [V5, 33:20][v5-research] [V7, 11:18][v7-haiku] [Claude model guide][claude-dev-models]

Research before deciding when the answer depends on a current library/API version, an unfamiliar tool, changing product behavior, or conflicting factual claims. Use source access when facts are missing; higher thinking alone cannot retrieve them.

- For a focused standalone question outside a coding session, use **Astra High**. Under a coding lead, an **Opus Medium** subagent collects a bounded set of primary-source facts, with links and clear uncertainty.
- Use **Opus High** to reconcile conflicting sources or synthesize a technical question for coding work, or **Astra High** for a standalone question. Ask **Fable High** when the synthesis is qualitative or needs novel ideas; give it the timeline and outside events, which V6 showed it forgets to check. [V6, 17:40][v6-timeline]
- Try **Extra High** only when the source material is available and the unresolved difficulty is the analysis itself.
- Give a clear scope, relevant version/date, desired output, and a stopping criterion. Prefer official documentation, source code, specifications, and original research. Require links that support the conclusions.

Example:

```text
Research [question] for [project/version/use case].
Use current primary sources and open the pages supporting key claims.
Compare publication/update dates when sources conflict.
Return a recommendation, the supporting links, unresolved uncertainties,
and a short explanation of what would change the recommendation.
```

Browsing, a dedicated Deep Research workflow, and thinking effort are separate controls. Research requires source tools. The dedicated API workflow has its own setup. [OpenAI web search][web-docs] [OpenAI Deep Research][research-docs]

## Delegate side tasks and automate bulk analysis

**Opus 5.6 / High normally leads with the full context.** Use a specialist when its expertise matters, split genuinely independent work or get the required cross-family review. Routing a straightforward implementation through another model can cost more in briefing and corrections than doing it directly. Give reviewers the original request and evidence so they can challenge the builder’s assumptions. [V16, 55:00][v16-overhead] [V16, 1:07:15][v16-lead] [V16, 1:07:43][v16-frame]

**When to use a swarm.** A repository-wide search for bottlenecks can uncover many independent fixes. A single difficult regression usually needs one builder. For open-ended parallel work, [choose the lead and builders together](../skills/ai-workflow/references/long-runs.md#parallel-execution). Our defaults are Opus High for engineering and performance and Neon Extra High for code reduction. Use scripts first for bulk analysis. These pairings apply our existing routes to Theo’s same-family advice. [V20, 02:24][v20-tasks] [V20, 11:08][v20-family]

**When several PRs are ready for assessment.** [Rank the requested batch](../skills/ai-workflow/references/cross-review.md#reviewing-a-batch-of-prs) by user benefit and shipping risk. A small saving on every search may matter more than a large saving on a rare folder load. Require the usual evidence for each PR and separate the recommendation from permission to act. [V20, 15:52][v20-risk] [V20, 19:11][v20-frequency]

**Side tasks go to Opus 5.6 / Medium (suggested).** Locating files, reading logs or specified documentation, and collecting facts for a lead run on an Opus subagent. V7: Theo would never use Haiku for a side task, and rejects Anthropic’s framing that Haiku or Sonnet subagents should search files, read logs, or summarize. Anthropic’s reasoning (“keep small models on work where a mistake is cheap to spot”) is recorded as provider guidance; Theo’s hands-on view governs. The Medium level is this guide’s inference; raise it to High if the subagent stops before the question is answered. [V7, 11:18][v7-haiku] [V7, 14:48][v7-addy-table] [Claude model guide][claude-dev-models]

**For bulk analysis, try a query or script first.** If one is missing, have Opus High write and test it. Theo suggests a specialized classifier such as Jev for suitable text batches. Keep ambiguous cases for individual judgment and spot-check a sample. The lead owns the conclusion. [V18, 17:05][v18-bulk]

Keep each brief explicit about inputs, scope, expected evidence, permitted tools, and completion. For bulk API work, let the lead retrieve/cache the shared data and partition it into bounded batches; set a request budget and handle error responses before parsing. Verify that a promised wait or retry was actually scheduled. These are practical adaptations to Theo’s observed rate-limit, error-handling, and early-stop failure, not a universally tested API recipe. A clean merge status is not a substantive review result. [V5, 30:42][v5-audit-failure] [V5, 33:48][v5-rate-limit] [V5, 35:05][v5-orchestration]

If Opus is unavailable, try Astra High, then Neon Medium for read-only inspection with file and line evidence. These fallbacks are workflow choices.

Example read-only prompt for ambiguous cases

```text
Check the flagged files in [batch] for [pattern, with one positive and one
negative example]. Work read-only. For each match, return the file, line, the
matching snippet, and a confidence. Return nothing else for files without a
match. Stop when every file in the batch has been checked; list any file you
could not read.
```

Example Opus Medium side-task prompt, ready to adapt:

```text
Find the implementation of [specific behavior] within [repository paths].
Work read-only. Start with deterministic searches and inspect relevant files.
Return file/line evidence, the relevant callers, and facts the lead needs.
Separate confirmed facts from hypotheses. Do not decide the final fix.
Use only [allowed tools] and at most [request budget] external requests.
Stop when the bounded question is answered; if blocked, return the exact gap
and partial evidence. Do not claim a wait or retry unless you scheduled it.
```

**Historical Haiku context.** Haiku’s **1M-token capacity** and **100k prompt pricing boundary** are separate. Theo relays an optional Haiku-only compaction setting for API-billed work; its exact current configuration is not verified here, and this guide changes no settings. Compacting can discard needed evidence, so choose based on task needs rather than treating the threshold as a hard model limit. Browser/computer use likewise needs an implemented tool environment; it does not come with selecting the model. [V5, 06:38][v5-context] [V5, 08:29][v5-compaction] [Haiku overview][haiku-overview] [Haiku migration][haiku-migration]

## Recommendations retained from each video

This section keeps the broader advice alongside the task chooser. It separates current recommendations, superseded preferences, reported opinions, and tentative suggestions. Numerical benchmark scores and prices are not needed to preserve the recommendations. Read older recommendations in their recording context. The current chooser and change table take precedence over earlier descriptions of what was newest at the time.

### V1 — Theo: OpenAI should be scared of this one

- **Main coding model:** Opus 5.5 has taken over Theo's own workflow, even though Fable 5.1 was previously his favorite coding model. Sonnet 5.5 impresses him, but he does not recommend selecting it as the main everyday coder when choosing between these models. **V4 temporarily supplied a Sol-first general default; V5 reaffirms Opus as the current coding builder.** [V1, 00:00][v1-opening] [V1, 21:04][v1-main-choice] [V5, 39:07][v5-final-pairing]
- **Frontend design:** Fable 5.1 remains his preferred model for attractive frontend and marketing-site designs. Opus is more steerable and better at following specific design instructions. He is unimpressed by Sonnet's frontend examples. **Retained as older marketing-page evidence; V4 makes Opus the general design collaborator without a head-to-head comparison on this exact task.** [V1, 18:54][v1-design-demo] [V1, 20:12][v1-design]
- **Investigation and planning support:** Let Opus or Fable call Sonnet to examine a large codebase, explain behavior, help scope work, check API-related hunches, or prepare a breakdown of a large change. These are investigative tasks, not the same as implementing code. **Superseded as Theo's preferred assistant: V2 chose Sol 6.1, and V7 moves investigation to Opus. Sonnet's demonstrated usefulness remains recorded.** [V1, 21:44][v1-sonnet-role] [V1, 24:13][v1-sonnet-research] [V1, 30:02][v1-delegation]
- **Deep analysis:** At the time of V1, Astra produces his strongest detailed breakdown of a large change. **Routine preference superseded by V2's Sol recommendation, and later by V7: Opus investigates.** [V1, 22:28][v1-astra-analysis]
- **Thinking levels:** Avoid Max for ordinary work and avoid Low on the Anthropic models discussed in V1. Medium is more convincing on Opus than Sonnet; High/Extra High can help more demanding work. Do not assume that the highest level gives the best result. **Historical model-specific observation; V7’s Opus High now governs. Do not extend the Low caution automatically to the later Haiku release.** [V1, 11:25][v1-max] [V1, 16:24][v1-effort]
- **Game-building results:** Sonnet produces an impressive game whose movement and mechanics feel good to him, despite reservations about its frontend design and efficiency. This distinction matters: a model can perform well on a game-building task and poorly on a marketing-site design task. **Retained as a demonstrated strength, not a claim that Sonnet should replace Opus.** [V1, 27:04][v1-game]
- **Writing and office artifacts:** Theo notices clearer writing and collaboration from Sonnet than its predecessor. He also relays Anthropic's document/slide/spreadsheet claims and later suggests its investigative strengths may extend to documents and office work. **Limited evidence: he does not establish a personally tested best model for those artifacts.** [V1, 04:24][v1-office] [V1, 06:57][v1-writing] [V1, 30:54][v1-office-inference]
- **Efficiency:** Evaluate whole tasks. Faster token generation does not guarantee a faster finish; token volume, repeated context reads, and caching affect the outcome. Sonnet did not consistently deliver the everyday savings its model tier might suggest in his examples. **Retained as selection advice, without price tables.** [V1, 07:45][v1-efficiency] [V1, 17:30][v1-speed]
- **Other models and upcoming releases:** Theo dislikes Sonnet 5 and is unimpressed by GPT-6 Sol. Haiku 5.5 was only upcoming in V1; V5 supplied worker roles, and V7 narrows Haiku to bulk analysis. **Historical context retained; GPT-6 Sol must not be confused with the later GPT-6.1 Sol.** [V1, 03:33][v1-old-models] [V1, 05:06][v1-haiku] [V1, 15:00][v1-sol6]

### V2 — Theo: OpenAI fights back

- **His overall pairing:** Keep Opus 5.5 as the preferred collaborator and implementation model. Use Sol 6.1 for investigation and independent review. Sol can plausibly be a default coding model for people whose work fits its strengths, but it has not displaced Opus in Theo's own workflow. **V7 moves investigation to Opus; Sol keeps independent review until V8 hands it to GPT-6.2 Astra.** [V2, 21:34][v2-investigate] [V2, 27:51][v2-tandem] [V2, 29:26][v2-sonnet]
- **Scoped work:** Sol is particularly appealing for bounded work. The video includes an assessment written by Opus calling it a default for scoped work; keep that attribution separate from Theo's stronger personal preference for Opus as the main builder. [V2, 15:41][v2-model-assessment] [V2, 18:28][v2-scoped]
- **Code review and regression hunting:** Sol can investigate deeply and find real problems that Fable and Opus miss. Theo trusts it to review work even while remaining less comfortable merging its authored code. He wants Opus to call Sol for reviews, root-cause investigation, codebase analysis, and triage. **V7 moves investigation to Opus; Sol keeps review until V8 hands it to GPT-6.2 Astra.** [V2, 13:08][v2-audits] [V2, 21:34][v2-investigate] [V2, 26:23][v2-regressions]
- **Large rewrites and unattended loops:** Prefer Opus. Theo describes Sol following process rules while failing to make progress or ask for help. His compiler rewrite advances with Opus after unsuccessful work with OpenAI models. A long-running agent is useful only when the project is actually advancing. [V2, 15:51][v2-rewrites]
- **Cleanup after successful implementation:** Keep independent review in the workflow. Opus made the compiler work but left a large amount of obsolete code; Sol's later audit exposed it. Successful implementation and thorough cleanup are separate checks. [V2, 27:51][v2-tandem] [V2, 28:46][v2-cleanup]
- **Browser and computer use:** Sol becomes a practical default for his everyday computer tasks. Astra still has stronger capability in some cases, but Sol's more consistent behavior makes it attractive to him. His invoice/investment example has Sol find information and prepare tabs/forms, with Theo completing the final send step. [V2, 11:22][v2-computer] [V2, 12:35][v2-computer-default]
- **Astra's remaining strengths:** Its exceptional peaks, including 3D and computer use, remain acknowledged. In Theo's fleet-management examples, Astra makes fewer mistakes than Sol or Opus. Still, he says he is moving away from Astra after this release. Preserve both observations rather than declaring it worse at every task. [V2, 11:10][v2-peaks] [V2, 16:41][v2-astra]
- **Frontend/UI design:** Avoid Sol as the default designer. Theo criticizes its excessive text, poor taste, and game UI despite impressive graphics. Strong analysis or coding-benchmark performance does not imply good visual judgment. [V2, 22:18][v2-game-ui] [V2, 24:34][v2-ui]
- **Blender and 3D assets:** Sol is good at making a requested model using Blender through the CLI, including from a reference screenshot. Separate that asset work from gameplay mechanics. Theo suggests that Opus or Sonnet could improve how the attractive Sol-generated game plays. [V2, 24:59][v2-blender] [V2, 25:31][v2-game-handoff]
- **Sonnet's role:** Sol 6.1 effectively replaces Sonnet as Theo's investigation/review assistant. Sonnet remains capable; the recommendation is about which model he now reaches for. [V2, 29:26][v2-sonnet]
- **Automatic model routing:** Theo advises against the particular OpenRouter cost-routing approach he tests. He argues that a router choosing from a prompt without the task's context cannot judge its difficulty well; his runs also take more steps and longer to finish. Preserve this as criticism of that tested routing setup, not proof that every form of routing fails. [V2, 19:33][v2-router]
- **Thinking levels and benchmarks:** Try settings against real tasks. Sol Low/High looks strong in some runs, while Extra High/Max can regress. His runs have methodological limits, so use them as support rather than an intelligence ranking. [V2, 03:38][v2-bench-effort] [V2, 08:46][v2-terminal]
- **Earlier GPT-6 releases:** He was unimpressed by GPT-6 Sol and Luna and did not make dedicated videos about them. That is a negative overall impression, not a detailed task-by-task evaluation. Sol **6.1** is the release he recommends here. [V2, 00:04][v2-opening]
- **Limits of his Sol coding experience:** Pre-release restrictions kept him from putting Sol-authored code into his open-source projects, so much of his testing involved audits. His review recommendation has more direct support than a blanket claim that Sol should write all your production code. [V2, 26:06][v2-testing-scope]
- **Future acceleration:** He is excited about the possibility of faster OpenAI execution, but describes it as something he is waiting for. It is not an established capability to rely on for the recommendations in these videos. [V2, 12:35][v2-computer-default] [V2, 25:38][v2-future]

### V4 — Ben Davis: So Who Won?

**Governing source from 3 October until V5; retained where compatible.** These are direct Ben recommendations and observations unless otherwise labelled. V5 supersedes the Sol-first coding default; Ben’s explicit Opus effort and compatible specialist evidence remain active.

- **Default tier and exact versions:** Sol 6.1 and Opus 5.5 are both successful daily-driver models; most people need this tier most of the time rather than automatically choosing Astra/Fable. Reconsider Sol **6.1** even if GPT-6 Sol disappointed you: Ben experiences a substantial capability improvement, closer to Astra, with fewer of its unusual behaviors. Astra’s exceptional peaks remain distinct. [V4, 00:00][v4-opening] [V4, 00:46][v4-version] [V4, 02:13][v4-sol]
- **Overall choice:** Sol 6.1 is Ben’s reliable general workhorse. If selecting one ecosystem he chooses Codex/OpenAI; he recommends both Sol and Opus when practical. This preference combines useful output, efficiency, and ecosystem access, rather than declaring Sol superior on every task. Ben also says he has used Opus more and regards it as the strongest overall model, with Astra’s occasional higher peaks. **Retain his experience; V5’s newer Opus-led coding preference supersedes this coding/ecosystem starting choice.** [V4, 13:33][v4-capability] [V4, 19:31][v4-workhorse] [V4, 19:50][v4-default] [V4, 21:50][v4-final]
- **Opus improvement and collaboration:** Ben had low expectations after Opus 5, but Opus 5.5 became a heavily used model with readable outputs and clear explanations. Better communication makes complicated work easier to manage. Both models communicate usefully: Opus is more personable; Sol is pragmatic and mechanical. Ben dislikes Fable’s verbose interaction style; he does not establish a new Fable-versus-Opus visual-aesthetics contest. The captions contain an apparent version slip at 07:09; the clear surrounding Opus 5 comparison is used instead. [V4, 02:31][v4-opus] [V4, 06:52][v4-communication] [V4, 08:25][v4-sol-communication]
- **Implied intent and discretionary choices:** Opus is especially good at filling in a vague request in a way Ben likes. GPT models’ decisions about unspecified frameworks, layouts, and implementation details can drift from what he wanted during long tasks. His dungeon example illustrates fitting a hookshot exit target naturally into the existing area. Prefer Opus when judgment and incomplete requirements matter; with Sol, specify important choices. [V4, 09:08][v4-intent] [V4, 09:37][v4-gpt-choices] [V4, 10:12][v4-game-intent]
- **Design, substantial ports, and simplification:** Ben explicitly values Opus for design, long complicated ports, refactoring, and simplification. In his thumbnail/asset-catalog project, many commits and PRs improved performance, UX, and code quality while the codebase got smaller. This supports a practical role more directly than a benchmark intelligence score. [V4, 10:35][v4-refactor]
- **Complexity and supervision:** Ben finds OpenAI models more likely to add unnecessary exception handling, tests, or complicated structure when left unconstrained. Sol is less prone to this than Astra and can be easier to work with when Astra’s top-end capability is unnecessary. This is his observed tendency; it is not a recommendation to remove necessary tests or exception handling. [V4, 11:02][v4-complexity]
- **Game/3D work:** Opus 5.5 at Extra High ran for hours on a decompiled Majora’s Mask project, creating a custom area, mini-dungeon, enemies, and puzzles. Ben praises its 3D handling and layout choices, while explicitly saying the result is not a shippable game. This establishes a modding/integration example rather than proof that every 3D task should switch from Sol/Astra. [V4, 03:11][v4-game] [V4, 10:12][v4-game-intent]
- **Effort:** Ben leaves Opus 5.5 on **Extra High** and calls it the sweet spot. **Superseded as the default by V7’s High; Extra High stays for check-heavy and long unattended runs.** He advises against **Max on Claude**. No narrated task-specific Sol effort assignment is supplied. His long Sonnet experiments in “Ultra mode” were experimentation and consumed substantial usage; the unspecified mode/harness is not a recommended API effort setting. [V4, 17:27][v4-effort] [V4, 17:41][v4-limits]
- **Astra’s specialist role:** Ben now chiefly reaches for Astra for heavy computer use, where he considers it strongest, or to try Ultrafast. The former is a positive specialist recommendation; the latter comes with his advice to almost never enable Ultrafast for normal work. He reports rapid usage consumption and finds the speed rarely worthwhile. No thinking level is stated for either role. [V4, 11:45][v4-astra] [V4, 16:25][v4-ultrafast]
- **Sol Ultrafast roadmap:** Ben says Sol 6.1 Ultrafast is not available yet at recording time and looks forward to it. Expected speed, efficiency, and allowance are predictions, not a tested setup. Official Ultrafast documentation checked on 2026-10-03 establishes Astra access but does not establish a generally available Sol 6.1 Ultrafast setup; verify again before proposing that handoff. [V4, 16:39][v4-roadmap] [Ultrafast documentation][ultrafast-docs]
- **Harness/access tradeoffs:** Ben compares model access, usage allowance, interaction style, unique capabilities, and daily preference. He describes Claude subscription use as primarily Claude Code or wrappers such as Conductor/T3 Code, with less portability into Hermes, Pi, or OpenCode. This is a dated subscription-access assessment, not a restriction on Opus API availability. He praises supported Sign in with ChatGPT integrations beyond Codex desktop, naming Amp, Conductor, Devin, Hermes, and T3 Code. Preserve his ecosystem preference, while verifying a particular integration before promising it works. Official documentation supports plan usage for **eligible requests in participating integrations**, rather than arbitrary software. [V4, 06:14][v4-selection] [V4, 18:13][v4-harness] [V4, 18:39][v4-portability] [Sign in with ChatGPT documentation][siwc-docs]
- **Visualization and data investigation:** Ben demonstrates Sol 6.1 producing graphs/interactive HTML in Codex desktop and recommends asking the model to visualize the information in chat. He still uses that app for this capability despite performance/sidebar issues. He also uses Sol to analyze model-usage data across his current machine and Linux box. Its task categories/counts are approximate, exclude his Windows game work, and are not a standardized productivity metric. Neither example specifies a narrated reasoning level. [V4, 13:01][v4-visualize] [V4, 20:12][v4-telemetry]
- **Efficiency and limits:** Judge completed work, including steps, token volume, and repeated file reads, rather than API sticker price alone. Ben’s ordinary Sol/Opus usage feels generous; that is personal experience, not an unlimited-usage guarantee. His interpretation of subscription-accounting changes includes short observation time and a changed subscription, so it cannot establish a settled entitlement comparison. Numerical prices, usage totals, and task-price charts are omitted under the guide’s scope. [V4, 03:59][v4-opus-limits] [V4, 14:09][v4-efficiency] [V4, 15:17][v4-accounting] [V4, 17:41][v4-limits]
- **Benchmark limits:** Ben values Deep SWE for efficiency comparison but doubts its intelligence ranking, citing apparent contamination and implausibly high placements. Treat contamination as his assessment, not an independently proven finding. His chart commentary and approximate task telemetry support efficiency observations; they do not replace hands-on evidence of judgment or design. The exaggerated repeated-read example is not a measured file-read rate. [V4, 01:44][v4-benchmarks] [V4, 14:09][v4-efficiency] [V4, 20:12][v4-telemetry]
- **Competition explanation:** Ben views the labs as corrective forces pushing each other toward better models, access, and efficiency. This is his interpretation of the market, not verified causation and not a separate model/task recommendation. [V4, 21:03][v4-competition]

### V5 — Theo: finally a good small model

**Added on 9 October; V6 and V7 are newer.** Its Haiku support role and Sol investigation role are superseded by V7; the rest stays where compatible. The full review was read; sponsor content is excluded. No narrated task-specific Haiku or Sol effort rule is supplied.

- **V5 coding trio:** keep Opus 5.5 as the builder and Sol 6.1 as the independent auditor. Add Haiku 5.5 for collecting data, reading material, and categorizing. Theo now finds his Claude subscription more useful for his own coding work. This supersedes V4’s coding starting choice, while preserving compatible older specialist evidence. **V7 keeps Opus as builder and Sol as reviewer (V8 replaces Sol with GPT-6.2 Astra), moves investigation to Opus, adds Fable, and narrows Haiku to bulk analysis.** [V5, 38:28][v5-audit] [V5, 39:07][v5-final-pairing] [V5, 40:55][v5-ecosystem]
- **A real small worker, distinct from Haiku 4.5:** Theo now considers Haiku 5.5 worth using in some roles and intends to remove his blanket Opus/Sol-only delegation rule. He continues to reject Haiku 4.5. Do not apply that older rejection to the new exact version. [V5, 00:16][v5-old-haiku] [V5, 24:00][v5-delegation-change] [V5, 40:14][v5-small-verdict]
- **Best deployment:** embed Haiku in applications or let stronger agents call it for bounded support. Theo explicitly declines it as his own primary coding agent. Useful examples include locating files, categorizing incoming data, reading documentation, checking theories, and comparing projects. **Superseded by V7 except for bulk categorization and pattern-matching; side tasks go to Opus.** [V5, 22:00][v5-subagents] [V5, 31:31][v5-coding] [V5, 33:20][v5-research]
- **Checkable attempts:** Haiku may help when several cheap candidates can be objectively evaluated and repeated attempts matter more than each candidate’s judgment. Anthropic’s egg-drop demonstration supports the idea but is not Theo’s independent trial. His Opus-led bulk-PR rerun is shown starting; the review does not establish its completed success. [V5, 22:21][v5-egg-demo] [V5, 23:25][v5-attempts] [V5, 32:58][v5-candidates] [V5, 35:05][v5-orchestration]
- **Keep reasoning enabled for general Haiku workers:** Theo discusses another person’s worse automation results after disabling reasoning; his own Claude Code speed impression with reasoning enabled is favorable. This is not a controlled effort comparison. For no-reasoning text categorization he suggests Jev; with vision, Haiku or Luna are possibilities and he tentatively favors Luna. Jev’s provider identity is separately verified as TypeSafe AI; the nearby mention of an OpenAI Decisions API does not identify Jev as an OpenAI model. [V5, 10:20][v5-no-reasoning] [V5, 11:09][v5-classification] [V5, 11:29][v5-speed] [Jev identity][jev-docs]
- **Provider-positioned applications:** the announcement he reads lists summaries, compaction, database queries, classification, coding subagents, customer support, and browser use. Preserve these as provider claims. Theo’s browser/computer-use enthusiasm is based on benchmarks and reports; he explicitly says he has not tried it. Existing Sol/Astra hands-on computer-use roles remain active. [V5, 04:00][v5-provider] [V5, 09:44][v5-computer]
- **Frontend and programmatic video:** he praises community examples and observes a substantial improvement with the design skill enabled. He calls Haiku usable for constrained frontend work but does not present it as sufficient for all application/design work. His dataset/taste explanation is speculation. These examples do not displace Opus or establish a video/animation-specific effort level. [V5, 24:24][v5-video] [V5, 25:24][v5-design] [V5, 27:07][v5-design-limits]
- **Game-building limits:** his Fish Slop trial lacks mouse movement and sound, has corner and attack-timing problems, and fails to honor the source as desired. Haiku’s output does not establish reliable gameplay or a replacement for a stronger builder. Most requests in that run crossed the lower pricing threshold; shrinking context could also lose quality. [V5, 28:19][v5-game] [V5, 30:10][v5-game-context]
- **PR triage is not final audit:** Haiku finds performance-related PRs but treats GitHub’s clean status as readiness without enough substantive examination. Theo hands a candidate to Opus for judgment and correction. Sol’s independently thorough audit was his preferred cross-family check before a PR is opened (V8 replaces Sol with GPT-6.2 Astra). [V5, 27:39][v5-pr-trial] [V5, 30:42][v5-audit-failure] [V5, 38:28][v5-audit]
- **Bulk API and continuation failure:** a large PR run exhausts shared GitHub quota, saves an error body as data, then claims it will wait without scheduling a continuation. Theo reruns the task with Opus coordinating Haiku workers. Preserve these demonstrated limits; stronger orchestration is not proof of the rerun’s final outcome. [V5, 33:48][v5-rate-limit] [V5, 35:05][v5-orchestration]
- **Judge completed work:** context gathering, verification, repeated attempts, and failures can dominate a task. A cheap small model that cannot finish can be worse value than a capable builder. V5 prefers the strong model for implementation and places Haiku around it for suitable support. This is workflow advice, not a claim that every repository has the same cost distribution. [V5, 31:31][v5-coding] [V5, 36:07][v5-lead-choice]
- **Anthropic-only pairing and Sonnet:** Theo considers Opus + Haiku a sufficient current lineup for many users and suggests Sonnet can be omitted. Sonnet’s improved cache economics are acknowledged, but he does not supply a new hands-on Sonnet task ranking. He explicitly rejects Sonnet Max. Historical Sonnet successes stay recorded. [V5, 15:04][v5-max] [V5, 19:17][v5-cache-update] [V5, 37:31][v5-anthropic-pairing]
- **Benchmark-qualified alternatives:** his chart-based API-value lineup includes GPT-6 Luna, GPT-6.1 Sol, and Opus 5.5; he calls **MiMo-V2.6-Pro** an underrated open-weight option. His chart comments about Fable, Gemini, Grok, or Astra do not establish universal task losses or undo earlier task-specific evidence. The video’s charts change as effort runs and cache data arrive. Preserve the caveat rather than promoting the chart to an intelligence ranking. [V5, 13:18][v5-benchmark-limits] [V5, 17:05][v5-value-lineup] [V5, 17:20][v5-mimo] [V5, 40:00][v5-final-chart] [MiMo name/release][mimo-docs]
- **Context and access:** the low prompt-price tier ends above 100k input tokens; it is not the model’s capacity. Theo relays a Haiku-specific compaction option for API-billed work. He also welcomes subscription API credits for building apps and beta SDK browser/computer support, and describes T3 Code using installed Claude Code/Codex backends. These are dated access observations; verify the current integration before a handoff. No prices, credit amounts, or account changes are included here. [V5, 06:38][v5-context] [V5, 08:29][v5-compaction] [V5, 19:44][v5-access] [V5, 21:09][v5-sdk]
- **Future release:** Fable 5.5 is an anticipated release, not a tested model or a recommendation to use now. [V5, 40:26][v5-future]

### V6 — Theo: Nobody Is Competing With Anthropic

**Added on 11 November; V7 is newer.** Theo spent a launch day with Fable 5.2 and landed about 20 PRs with it. It adds an advisor role and Fable-specific limits; it did not change the V5 coding trio. Sponsor content is excluded.

- **Opus stays the daily driver:** Anthropic’s own guidance calls Opus 5.5 its strongest daily driver and suggests moving up to Fable only as scope requires; Theo agrees “beyond hard”. Fable 5.2 is not the model he will use for everything. He ran a project audit on Opus 5.5 High by mistake and was impressed; V7 then makes High his everyday setting. [V6, 07:02][v6-anthropic-guidance] [V6, 07:43][v6-daily-driver] [V6, 39:52][v6-opus-audit] [V6, 46:42][v6-verdict]
- **Advisor when stuck:** after hours of Opus 5.5 and Muse going back and forth on MCP guidance, Fable saw the problem at once, pushed back, and disproved its own claim once pointed at his history. When Terra kept producing noise about a slow machine, Fable gave the one-line cause; Opus also answered well. Anthropic offers Fable as an adviser other models consult or as an orchestrator of smaller models. Direct experience plus provider framing. [V6, 07:13][v6-advisor] [V6, 35:30][v6-terra] [V6, 36:43][v6-mcp] [V6, 38:01][v6-pushback]
- **More capable, not more autonomous:** a friend with early access put it that way, and Theo agrees from his own runs: Fable unblocks itself on hard problems but needs a human in the loop more than Opus, can spiral on an unimportant decision, and makes mistakes Opus would not, such as putting his email in a safe-mode banner meant to hide it and leaving out the diagram an explainer needed. He describes it as clever and spiky, the “wise owl”. [V6, 10:17][v6-wise-owl] [V6, 33:27][v6-in-loop] [V6, 33:56][v6-spiral] [V6, 38:22][v6-safe-mode] [V6, 38:46][v6-autonomy] [V6, 40:56][v6-diagram]
- **Codebase analysis:** in Theo’s own eval set Fable 5.2 underperforms Opus and Sonnet. On the TS-in-Rust codebase Sol 6.1 made 38 claims with none false, the best value; Fable got 4 of 61 wrong. On T3 Code Opus came first, Terra second, and Fable third with 6 of 83 wrong. This reaffirmed Sol for investigation. **Superseded by V7: Opus now investigates; Sol stayed the reviewer until V8 handed review to GPT-6.2 Astra.** [V6, 09:46][v6-evals] [V6, 20:12][v6-analysis] [V6, 20:47][v6-t3-analysis]
- **Review:** Fable reviews carefully and lets nitpicks slide, so it rarely gets stuck, but it misses some things and took about 120 minutes for eight PRs, against his unlogged estimate of 20 to 30 minutes for GPT models. When Fable calls a PR ready it usually is. Sol stays the cross-family auditor. **V7 reframes the slip-through as a strength for unblocking stuck work; V8 replaces Sol with GPT-6.2 Astra as the auditor.** [V6, 21:12][v6-review] [V6, 21:38][v6-ready] [V6, 21:46][v6-nitpicks]
- **Thinking level:** Theo says Fable 5.2 Max scores worse on most coding tasks and developers should not use it unless they evaluate it against lower levels. On Anthropic’s Frontier Code chart Extra High scores highest; Max does slightly better on two other charts (provider benchmarks). He states no Fable level of his own; High is this guide’s suggested start. [V6, 11:29][v6-xhigh] [V6, 11:54][v6-max-intro] [V6, 12:10][v6-max]
- **Design and games:** Fable needs the design skill; without it Theo gets template slop. Its redesign of a usage chart hid the differences it was asked to show until he complained twice. Its Fish Slop game looked better and stayed more coherent, while Opus’s was more fun; he concludes a combination of Opus and Fable works best. [V6, 22:38][v6-redesign] [V6, 32:21][v6-design-skill] [V6, 32:54][v6-slop] [V6, 44:06][v6-combination] [V6, 45:29][v6-coherent]
- **Data analysis:** more novel ideas, but it makes leaps and forgets to check events outside the data set; Theo had to remind it to look up model release dates as confounders. Give it the timeline. [V6, 17:29][v6-analysis-leaps] [V6, 17:40][v6-timeline]
- **Writing:** Fable seems better at prose and at writing for other models; Theo used it to overhaul copy and skills. It still adds needless eyebrow text and subheadings; he asked it what they are called and added a rule to his AGENTS.md. [V6, 34:12][v6-eyebrow] [V6, 34:22][v6-agents-md] [V6, 34:28][v6-prose]
- **Usage and speed:** on Claude subscriptions Fable has its own weekly limit on top of the regular one, and two points of it cost one regular point, so heavy Fable use cuts total usage sharply. Fable 5.2 now runs close to Opus speed; its optional fast mode is a service mode, not a thinking level. Prices stay outside this guide. [V6, 05:51][v6-fast-mode] [V6, 23:14][v6-subscription] [V6, 23:41][v6-limit] [V6, 28:18][v6-speed]
- **Provider claims and access:** Anthropic reports gains in science, hardware CAD and robotics, and Mythos 5.2 is the same model behind looser safeguards for vetted cyber and life-science work. Fable still has no zero-data-retention option for enterprises, which Theo credits for Opus 5.5’s wider adoption. These inform access, not task routing. [V6, 04:26][v6-mythos] [V6, 13:06][v6-cad] [V6, 17:49][v6-zdr]
- **Future release:** Fable 5.5 is still unreleased; Theo reads the 5.2 number as a smaller gap over Opus than Opus has over Sonnet. [V6, 46:48][v6-future]

### V7 — Theo: I think I figured it out

**Added on 14 November; V8 is newer.** Theo’s comparison of Opus 5.5 and Fable 5.2 after about two days of heavy Fable 5.2 use, against far more Opus use. It walks through Addy Osmani’s claude.dev model guide and then gives his own split. Direct experience unless labelled. Sponsor content is excluded.

- **Only two models for real-world coding:** of the current lineup (Opus, Fable, Sonnet, Haiku, Astra, Sol, Terra, Muse, Gemini 4 Carbon, Kimi), he keeps Opus 5.5 and Fable 5.2 and calls anything else “cope” without very good, specific reasons. [V7, 00:43][v7-opening] [V7, 01:09][v7-only-two] [V7, 05:14][v7-two-matter]
- **Subscriptions over cheaper models:** a Claude subscription gives far more work than API spend on any other model, and on a chart of intelligence against subscription cost per task Opus leads; he would take Opus Medium over Sol Max for real code and for how it feels to work with. Benchmark and pricing evidence, kept qualitative under this guide’s scope. [V7, 02:50][v7-subscription] [V7, 03:36][v7-sub-chart] [V7, 04:53][v7-opus-medium-sol]
- **Simple split, with nuance:** Opus for most things, Fable for hard things; but Opus has outperformed Fable in some of his own benchmarks, and Fable misses things Opus catches. [V7, 05:32][v7-nuance] [V7, 06:56][v7-fable-misses]
- **Effort:** start Opus at Medium as Anthropic says, step up when it misses things; his own setting is now High, which he calls the best balance. Extra High for check-heavy work; Low and Max are garbage; Fable 5.2 does worse on Max than on Extra High (the caption’s “Why is X high worse?” reads as a slip for Max). Max forces long thinking even on simple tasks. Ultracode is a toggle now, not an effort level. If Medium always suffices, ask for bolder work. [V7, 07:24][v7-opus-effort] [V7, 07:48][v7-high] [V7, 08:17][v7-max] [V7, 08:40][v7-overthinking] [V7, 09:00][v7-high-balance] [V7, 09:21][v7-medium-bolder]
- **Extra High uses:** Windows development, which needs many extra checks; analysing big log corpora and building a way to replay them against the implementation; exploratory PRs where every stone should be turned. Opus Extra High beats Fable at stone-turning. [V7, 13:10][v7-xhigh] [V7, 13:34][v7-logs] [V7, 13:59][v7-stones]
- **Sonnet 5.5:** he does not know when he would pick it now. It cost more than Opus on Fish Slop and made a worse version, and burns output tokens when it lacks a clear path. At most a scoped tool agents call, not a model-picker choice. Anthropic suggests it for well-scoped work; even with a clear spec, hard migrations or performance work warrant Opus or Fable. [V7, 09:43][v7-sonnet] [V7, 10:05][v7-sonnet-spec] [V7, 10:58][v7-sonnet-picker]
- **Haiku 5.5:** never for side tasks; use it for bulk analysis, pattern-matching over lots of data, or visiting every file to flag a pattern a script cannot find. Do not use it to write code. [V7, 11:18][v7-haiku] [V7, 11:40][v7-haiku-code]
- **Orchestration:** Opus 5.5 led and implemented his full compiler rewrite in Rust and handles huge migrations with many subagents; Fable does not unlock subagents Opus cannot run, and is only slightly better. Anthropic’s guide suggests Fable for leading many subagents. [V7, 15:33][v7-orchestration] [V7, 15:55][v7-migrations]
- **Usage limits:** Anthropic’s cost-per-task comparison uses API pricing. On subscriptions Fable can use at most half the weekly limit, and that half buys much less work than the same share spent on Opus. [V7, 16:17][v7-api-cost] [V7, 16:41][v7-fable-limit]
- **Speed:** Opus 5.5 runs about 100–115 tokens per second, Sonnet about 145, Haiku about 255; Fable 5.2 runs about 106, within margin of error of Opus, while Fable 5.1 ran about 88. Speed, ultimate capability, and orchestration skill no longer separate the two models. [V7, 18:15][v7-speed-opus] [V7, 19:12][v7-speed] [V7, 20:07][v7-not-relevant]
- **Opus, the teacher’s pet:** too willing to do too much, takes the teacher’s word, rarely misses anything, and reminds the teacher about forgotten homework. It bloats specs, lets features creep, and does not stop unless told to. It is not sycophantic, but it does not challenge the task. Opus 5.5 was more capable than Fable 5.1. [V7, 20:30][v7-fable51] [V7, 21:14][v7-teachers-pet] [V7, 21:39][v7-bloat] [V7, 23:16][v7-opus-summary]
- **Prompting Opus to push back:** adding “If you think this is a good idea, do it. Otherwise, suggest something else.” meaningfully improved his results. It still misses things: sometimes its alternative is bad, and once he insists on his plan Opus agrees it was better. [V7, 23:43][v7-prompt-tip] [V7, 24:05][v7-prompt-caveat]
- **OpenAI models on long runs:** they keep working but slowly lose track of reality, and after many compactions their output becomes hard to understand; Opus and Fable stay coherent. [V7, 22:25][v7-sol-coherence] [V7, 22:52][v7-coherence]
- **Fable, the student at the back:** the smartest in the room, lazy, willing to cheat, finds genius shortcuts; it will fail the read-the-whole-test-first exercise that Opus passes. If the model should know everything about the task before it starts, Opus does better. [V7, 25:55][v7-stoner] [V7, 26:42][v7-read-test] [V7, 27:12][v7-lazy]
- **T3 Code long-thread example:** Opus built a thorough repro environment and made real progress on loading very long threads, but missed that an unresolved to-do list kept the whole history in the projection. Fable, asked to verify Opus’s environment and find the edges, spotted it at once; exposing the goal separately cut data over the wire by about 150x in some cases. Fable building the environment in parallel did worse, but fixed the problem. [V7, 27:39][v7-t3-perf] [V7, 28:26][v7-opus-repro] [V7, 29:37][v7-fable-verify] [V7, 30:19][v7-fable-env]
- **Feedback loops:** Opus applies any feedback, good or bad, so an unchecked Sol review can turn a 30-line PR into a thousand-line one; he reworked his sol-loop skill to steer against that. Fable is the only model he has seen that knows when to stop. His published sol-loop asks for the minimal change that satisfies the reviewer, guards against scope creep, and caps the rounds. [V7, 30:41][v7-stop] [V7, 31:06][v7-sol-loop] [tstack sol-loop][tstack-sol-loop]
- **Allan and Brad:** the meticulous long-tenured engineer you call when a risky change must be perfect, versus the very experienced newcomer who glances for the risks that are hard to fix later and says LGTM when you need to ship. Opus is nervous to be wrong and checks hard before answering; Fable answers on intuition. [V7, 31:27][v7-allan-brad] [V7, 32:30][v7-when-to-call] [V7, 34:20][v7-nervous]
- **Provable versus unprovable:** if the work can be verified and hill-climbed, Opus is more than good enough; if no check can say one result is better, Fable finds things Opus never would. Examples: better graphics, a visualizer that does not suck, a clever way to cut infrastructure cost. Fable challenges premises and will discard poor earlier work. [V7, 35:27][v7-provable] [V7, 35:51][v7-provable-split] [V7, 36:15][v7-unprovable] [V7, 36:38][v7-challenge]
- **Use Opus until you want more:** he has rerun Fable prompts on Opus and got the right result. Reach for Fable when Opus is not doing a good enough job, or when its options are too similar; Fable gives a wider variety, some much better and some much worse. His explanation that Opus is a smaller distillation trained to regress to the mean is speculation. [V7, 37:00][v7-opus-first] [V7, 37:24][v7-rerun] [V7, 37:49][v7-regress-mean] [V7, 38:11][v7-variety] [V7, 38:34][v7-options]
- **Fable to ship stuck work:** when work has run in circles with the agent second-guessing itself, Fable is both smarter and more willing to let hypothetical edge cases slide. He asked it to audit unmerged Opus work and say what should actually happen next; it called the work fine, and so far everything it called good to merge was. [V7, 38:55][v7-merge] [V7, 39:14][v7-let-slide] [V7, 39:35][v7-merge-audit] [V7, 40:41][v7-good-to-merge]
- **Review evals revisited:** in his feedback evals Fable underperforms Sonnet and Opus because it lets slightly wrong code through; Sol 6.1, one of the judges, punishes any miss. A deeper audit of Fable’s missed and incorrect comments convinced him the gap does not matter. This revises his V6 reading. [V7, 39:55][v7-review-evals] [V7, 40:17][v7-eval-audit]
- **Switch old threads:** if an old thread has run in circles, switch it to Fable: it may fix what Opus is not smart enough to fix, and if the work is already good enough it will say so. [V7, 41:21][v7-ship] [V7, 41:45][v7-switch]
- **Provider guidance he relays (Addy Osmani, claude.dev):** start most work on Opus 5.5 at Medium; Sonnet for well-scoped work; Haiku for high-volume classification, routing, and extraction, and for search/log/summary subagents; Fable 5.2 for the hardest technical work, when Opus High falls short, or for long unattended runs; past High, test the next model up at lower effort. Theo agrees on effort stepping and disagrees on Haiku side tasks and on needing Fable to orchestrate. Prices and benchmark figures from the post are omitted. [V7, 05:57][v7-addy] [V7, 11:40][v7-fable-when] [V7, 12:04][v7-past-high] [V7, 14:48][v7-addy-table] [Claude model guide][claude-dev-models]

### V8 — Nerd Snipe, Theo and Ben: Astra 6.2 Is A Step Back

**Added on 18 November; V9 is newer.** Theo and Ben discuss Gemini 4 Carbon, Fable 5.2 and the new OpenAI model they call “Astra 6.2”. They recorded before that model’s release, and Codex now lists it as **GPT-6.2 Astra**. Theo’s claims rest on his own evals and T3 Code work; Ben’s on his long build loops, his Among Us benchmark and a robot project. Direct experience unless labelled. Speaker attribution comes from context because the captions carry no names; two independent passes agreed on every attribution used here. Sponsor content is excluded. V8 is a Nerd Snipe episode like the ignored V3, but you supplied it, so it is active.

- **Opus stays the everyday model; Fable is the atomic bomb (Ben):** work with Opus 5.5 most of the time, and bring out Fable 5.2 for the specific things that need its intuition, when you hit a wall and every model keeps producing nonsense. Fable 5.2 complements Opus rather than replacing it. Theo calls Opus 5.5 the greatest code production machine ever made, and would pick the Claude $200 subscription over OpenAI’s even if he could have several. [V8, 21:39][v8-complement] [V8, 42:51][v8-atomic] [V8, 57:21][v8-zdr] [V8, 71:28][v8-greatest]
- **Fable directs, Opus implements (Theo):** across about 20 Fable PRs, Fable repeatedly called work done or safe without running the tests, the checks or the change itself. One preview build opened on a broken chat screen, a first on a project otherwise built almost entirely with Opus. He concludes Fable works best as an orchestrator or reviewer, an oracle that directs Opus to implement and grind the work out. His Cloudflare-bill case fits: Opus proposed spending more on Cloudflare, the new OpenAI model proposed self-hosting, and Fable proposed the right variant, one that keeps latency and bandwidth intact. Opus then implemented it well. [V8, 32:31][v8-fable-daily] [V8, 32:51][v8-cloudflare] [V8, 34:14][v8-unverified] [V8, 34:55][v8-oracle]
- **How Fable works:** Theo compares it to the smartest kid in the class answering from memory instead of checking the dictionary, and getting 75–80% right. He relays from Anthropic employees and testers that it has not much more autonomy than Opus, only more capability at the edges, and that specified tasks gain little from it (the speaker of this second point is uncertain): it feels its way around a problem, while Opus measures thrice and cuts once. It often hits anyway. [V8, 33:54][v8-dictionary] [V8, 35:16][v8-edges] [V8, 35:36][v8-measure]
- **Fable as the loop’s final reviewer:** Ben swapped the reviewer at the end of his build loops from Opus to Fable and saw an instant improvement, with fewer iterations because Fable shows restraint. Theo sees the same in his council and sol-loop skills. Opus bloats the spec unless held back, while Fable stopped a council at 9 of a requested 9.5 because the remaining suggestions were bad, which no other model he has used will do. Ben counters that Astra has overridden its judges a couple of times; Theo says he would not have noticed through its unreadable output. [V8, 36:16][v8-reviewer-swap] [V8, 43:53][v8-restraint] [V8, 44:13][v8-council] [V8, 44:34][v8-astra-override]
- **Fable for the last 10% (Theo):** Fable 5.2 has pushed a bunch of T3 Code work that was stuck at the last 10% over the line, helped by the confidence of a smarter model saying it is fine. This reaffirms V7’s ship-it role. [V8, 43:12][v8-last-ten] [V8, 43:53][v8-restraint]
- **Fable in review evals (Theo):** his own evals (a factual overview of a large codebase; eight PRs seeded with right and wrong changes) show Fable is not the most trustworthy reviewer. It bombs code review, misses important things, has poor recall, and is slow and expensive. Its precision is excellent, though: of its findings, 24 were valid, 1 plausible and 1 wrong, against GPT-6.2 Astra’s 36 findings (24 valid, 12 plausible, none wrong). He likens it to an expert half-listening at the back of a design review: about two-thirds of what it says is correct and often useful, but it lies more. Ben adds that panel-judged evals undercount Fable, because it calls other models’ code fine while Astra lets nothing slide. [V8, 40:01][v8-evals] [V8, 40:22][v8-design-review] [V8, 41:05][v8-eval-set] [V8, 41:46][v8-recall] [V8, 42:07][v8-findings] [V8, 63:55][v8-panel]
- **Fable orchestrating Opus transformed Ben’s game:** his FPS game was mostly built by the new Astra, with Opus 5.5 reviewing and play-testing each run. A loop with Fable orchestrating Opus then produced what Ben calls a night-and-day difference, shown live during the recording. [V8, 31:49][v8-game-loop] [V8, 59:27][v8-game-live] [V8, 60:33][v8-fable-opus]
- **Opus and Fable clean up GPT code:** Theo calls them the best thing to happen to Codex users, because they can clean up what GPT models did to a codebase. One host deleted projects GPT models had built entirely (the passes disagree on which) and rebuilt them with Opus or Fable in a few hours, with much better results. [V8, 36:37][v8-gpt-slop] [V8, 37:18][v8-rebuild]
- **Fable limits and speed:** on the $200 plan Fable may use at most half the weekly points and is subsidised less, so it buys much less work than Opus. Ben is more than one subscription deep and nearly out of Fable. Theo measures Opus 5.5 at about 120 tokens per second, Fable 5 and 5.1 at 70–80, and Fable 5.2 at about 110, and suspects a silent tier swap to a smaller model. Even so, he finds Fable 5.2 on High too slow. Prices stay out. [V8, 01:24][v8-ben-subs] [V8, 23:00][v8-fable-points] [V8, 26:06][v8-burn] [V8, 26:46][v8-speed] [V8, 27:26][v8-tier-swap] [V8, 06:38][v8-fable-slow]
- **GPT-6.2 Astra reviews best (Theo):** in his benches it is “one straight line”, sweeping Sol 6.1 on every measure. It finds the most issues, finds things nothing else finds, and is liked most by the judges, though he notes his judges seem to prefer Astra in general. Theo credits it with the best proposal for cutting T3 Code’s infrastructure bill, though his fuller account has Fable refining its self-hosting idea into the right one. It needs a very clear task, and a better model to translate what it says. Theo knows no use for it other than code review, and even there its findings are as likely to bloat the spec as to help. [V8, 50:49][v8-astra-bench] [V8, 51:10][v8-astra-sweeps] [V8, 51:32][v8-translate] [V8, 57:42][v8-review-only] [V8, 69:04][v8-no-other-use]
- **GPT-6.2 Astra is hard to work with:** its outputs are unreadable, its tool use is often stupid, and it asks the user questions meant for its parent agent or subagents. It does not surface what matters: in Ben’s Among Us benchmark it silently spun up a new agent session for every move until one player hit a 100-session limit, and explained this only after three prompts. Theo says it will be unusable in Codex, because Codex cannot switch to a readable model mid-thread. When it wrote paragraphs of timings on a VPS slowdown, he forked the thread to Opus, which explained the cause in plain English in 11 seconds. He confesses that the dumb “Terra 6.1” in an earlier video was this model. OpenAI says it improved output formatting before release; Ben had not seen the change. [V8, 51:55][v8-questions] [V8, 52:56][v8-surface] [V8, 53:58][v8-handoff] [V8, 55:20][v8-opus-explains] [V8, 56:01][v8-terra] [V8, 56:21][v8-formatting]
- **GPT-6.2 Astra for building:** Ben says OpenAI models need extensive specification and a human in the loop, while Anthropic models reach a described end state on their own. It flooded Theo’s Mac with permission requests until it froze, and Ben has rescued several projects and machines from it. On Theo’s TS Rust fork it made the binary about 40% smaller and the compiler 56% slower. Ben gets equally good 3D, renders and games from Fable with a tenth of the effort, and Theo makes ZDR needs the only exception. Ben still uses it as a workhorse sent off by a smarter orchestrator, keeps it on his game’s review panel next to Fable, and used it to design and source parts for a robot. [V8, 47:02][v8-ben-astra] [V8, 49:47][v8-spec] [V8, 50:29][v8-freeze] [V8, 56:41][v8-tenth] [V8, 57:21][v8-zdr] [V8, 58:24][v8-tsrust] [V8, 62:55][v8-robot] [V8, 66:21][v8-workhorse] [V8, 69:25][v8-human-loop]
- **Check a new reviewer against the last one (Theo):** add the previous model next to the new one on a review panel, as he ran Carbon next to Argon, to see whether the new one adds anything. He tells Ben to put Sol 6.1 next to Astra, and Ben adds Opus to measure what Fable adds as a reviewer. Theo suggests the extra panelists only log their findings, with nothing acting on them, as he does with Gemini “jesters”. [V8, 67:01][v8-last-gen] [V8, 67:42][v8-log-only]
- **Ultrafast:** Ultrafast on GPT-6.2 Astra is slower than Fable’s fast mode, and costs far more for its speed-up. [V8, 68:44][v8-ultrafast]
- **Gemini 4 Carbon (Theo):** too slow to use even if it were good, with a large cache-miss rate and frequent hallucinations. A two-line fix took it 20 minutes, and anyone who daily-drives it got lucky. It has one use. On a T3 Code security report, Fable 5.2 and Opus 5.5 rerouted to Opus 4.8, which failed, and Mythos 5.2 suggested making the product worse, while Carbon gave the best suggestion; Theo still merged Mythos’s code, because Carbon took too long to implement its own. At most a second opinion in a review council, logged rather than followed. Only Google’s $200 tier can use it. [V8, 12:26][v8-carbon-tier] [V8, 67:42][v8-log-only] [V8, 03:29][v8-carbon] [V8, 05:58][v8-carbon-cache] [V8, 06:58][v8-carbon-fix] [V8, 07:58][v8-reroute] [V8, 08:40][v8-carbon-security] [V8, 10:02][v8-carbon-daily] [V8, 11:24][v8-council-tool]
- **Double-check what a model says (Theo):** someone went viral presenting a PR, made on a model’s advice, to cut T3 Code’s RAM use. In Theo’s heavy usage it would have saved about 16 MB during search and made search on long threads four times slower. Knowing to check is still the skill. [V8, 72:28][v8-ram] [V8, 73:30][v8-ram-cost] [V8, 73:51][v8-check]

### V9 — Theo: holy sh*t

**Added on 20 November; V11 is newer (reinforces V9).** Theo’s review of **Gemini 4 Neon**, Google’s medium-sized model, after about two days of heavy use, run through Antigravity inside T3 Code. Direct experience unless labelled. Sponsor content is excluded.

- **His new favourite model:** he took extra time because early hype has got him in trouble before, and still calls Neon his favourite, the first real Opus 5.5 competitor, the most pleasant model he has worked with, and one he would pick over GPT-6.2 Astra and everything else OpenAI has out. It hit him instantly, as Fable once did, where Opus impressed him gradually. [V9, 00:53][v9-favorite] [V9, 01:12][v9-competitor] [V9, 04:04][v9-openai] [V9, 04:45][v9-pleasant] [V9, 28:38][v9-instant] [V9, 32:06][v9-new-favorite]
- **Coherence is the new frontier:** most models are smart enough now; coherence is what separates them, and Neon closed that gap. By coherent he means easy to read, on task, understanding him, finishing work, collaborating (including with copies of itself), and not losing track on very long runs. He finds it more coherent than any Anthropic model and comically more so than any OpenAI model. [V9, 05:57][v9-coherency-gap] [V9, 16:19][v9-coherence-def] [V9, 17:01][v9-more-coherent] [V9, 31:21][v9-frontier]
- **More capable for code:** after pushing it hard on code he finds Neon more capable than Opus as well: it solves harder problems more often and writes code he is more likely to merge. He calls it level with Opus for dev work, says “Fable is still Fable”, and calls Neon quite possibly the best model for code right now. He has started landing real T3 Code changes with it. [V9, 15:15][v9-landing] [V9, 15:30][v9-contender] [V9, 17:12][v9-capable] [V9, 30:49][v9-best-code]
- **TS Rust:** with one goal (make it smaller and faster than the official build and its rivals), GPT-6.2 Astra ran for over seven days and made it 46% smaller and 56% slower, then spent four more days and landed nothing, because none of its attempts could type-check apps properly. Opus then made it slightly faster in a few days, and Opus with Fable reached about 20% faster after many more. From the same fork point, Neon with Antigravity’s swarm feature took 10 hours: 47.44 MB down to 7.97 MB, up to 20x faster on warm starts, 1.5x faster overall, 2.3x on the Sentry repo, and whole-suite time down 48.6%. [V9, 17:56][v9-tsrust-astra] [V9, 18:40][v9-tsrust-opus] [V9, 18:54][v9-tsrust] [V9, 19:56][v9-tsrust-days]
- **Diagnosis:** in his VPS disk-speed thread, where Astra had produced pages unrelated to disk speed, Neon named three concrete causes; the largest, a volume formatted for a spinning disk, explained 3.8 s of the 6.3 s gap and was news to Theo after three weeks of using the thread as a test. [V9, 07:49][v9-disk] [V9, 08:08][v9-disk-cause]
- **Readable output:** its replies read naturally, with clear pacing and focus, and say what it did, what it wants and what he must care about. His only copy complaint is a few em dashes, which he has not bothered to prompt away. [V9, 08:43][v9-readable] [V9, 09:40][v9-readme] [V9, 10:11][v9-em-dash]
- **Planning and writing:** brought into a Lakebed source-control plan he was writing with Fable and Astra, Neon’s design was adopted by Astra at once, and Theo moved the thread to Neon. Asked to write the plan as a blog-style HTML page through his plan skill while ignoring the skill’s style guide, Neon was the first model to do it well; Fable makes a nice page but cannot write like a blog post, OpenAI models fixate on the question in the prompt, and nearly every model keeps the skill’s minimal style. Ben, shown the page, found it read too well to feel LLM-written. [V9, 10:39][v9-lakebed] [V9, 11:11][v9-switch] [V9, 20:55][v9-press] [V9, 21:20][v9-plan-prompt] [V9, 22:09][v9-style] [V9, 22:31][v9-plan-page]
- **Loosely bounded tasks:** asked to get Antigravity running on his Windows PC so another thread could use Neon, it worked eight minutes, accepted a mid-run steer, configured and verified the setup in T3 Code, found the waiting thread and messaged it. That thread has gone much better since. Theo would never have trusted an earlier Gemini model with this. [V9, 11:27][v9-setup] [V9, 11:50][v9-setup-done] [V9, 12:37][v9-trust]
- **Working around a broken harness:** asked for a throughput visualisation, it seemed to stop twice; it then worked out that T3 Code’s Antigravity adapter was hiding its rendered HTML, showed screenshots instead, explained the bug, and filed a PR fixing it when asked. [V9, 12:52][v9-viz] [V9, 13:32][v9-viz-diag]
- **The one issue:** asked to use his full-stop and council skills by name, it did not trigger them; he does not know whether Antigravity or the model is at fault. He then added Neon to his council skill and dropped Gemini’s “jester” label. [V9, 14:32][v9-skills] [V9, 15:23][v9-council]
- **Hallucination and review evals (benchmarks):** 10 of its 72 claims in a TS Rust architecture analysis were wrong, slightly behind Fable 5.2 and ahead of Fable 5.1, and half Carbon’s rate; it placed 13th on understanding the architecture yet improved the repo most and fastest. Asked about a repo it does not check what it says, but when implementing it verifies its claims. In his code-review bench at Extra High it found 21 valid and 5 plausible issues with none wrong, slightly slowly. Its aggregate rank rose from Carbon’s 12th to 6th. He has lost faith in these benches and says they do not reflect his experience. [V9, 23:27][v9-hallucinate] [V9, 23:48][v9-bench-faith] [V9, 23:59][v9-13th] [V9, 24:12][v9-verify] [V9, 24:25][v9-review] [V9, 24:48][v9-aggregate]
- **3D:** still weak. His Fish Slop build had broken fonts and details; run on High by accident, then rerun on Extra High, which was better but still behind Opus 5.5 and recent models. He calls 3D a poor guide to day-to-day work. [V9, 25:18][v9-3d] [V9, 25:41][v9-3d-xhigh]
- **Computer use (limited and relayed):** Google says it is very good; his minimal use has gone well, and friends doing browser-use and CUA work call it level with OpenAI or better. He does not know whether it beats OpenAI’s. [V9, 06:27][v9-computer] [V9, 06:36][v9-cua]
- **Harness and speed:** he uses it only in T3 Code and recommends the nightly, since Antigravity fixes ship constantly; the Antigravity app is “kind of garbage” and its CLI slow and fine-ish. Google cut Gemini’s time to first token by over 50%, which he credits to his earlier complaints. [V9, 07:30][v9-ttft] [V9, 30:27][v9-antigravity] [V9, 30:33][v9-t3-only]
- **Provider claims and benchmarks he relays:** Google positions Neon for software engineering, knowledge work and science; it scores 61 on the Artificial Analysis index at Extra High (third overall), second on the Vals index and second on steerability on the Agent Arena index. Theo thinks Google benchmaxes and does not care. [V9, 00:14][v9-bench] [V9, 04:19][v9-announce] [V9, 04:36][v9-steer] [Neon announcement][neon-blog]
- **Where it came from (speculation and relayed):** Theo speculates DeepMind research tried engineering’s feedback on a medium-sized model; friends at DeepMind told him engineers loved it so much they begged to ship it early, and that it was intentionally undersold. Google’s model card says it is adapted from Gemini 4 Carbon. [V9, 27:16][v9-origin] [V9, 28:09][v9-rushed] [Neon model card][neon-card]

### V10 — Ben Davis: Why is Everyone Mad About GPT-6.2 Astra?

**Added on 23 November; published 19 November, between V8 and V9 (V9 is newer).** Ben’s post-release review of **GPT-6.2 Astra** and **GPT-6.2 Sol** after about 46 billion tokens on Astra across 3D-printed hardware projects, 3D game development, normal dev work, orchestration and long-running loops. Does not test or mention Gemini 4 Neon, so it cannot override V9’s Neon routes. Direct experience unless labelled. Sponsor content is excluded.

- **Powerful raw capability, awful to work with:** Ben calls GPT-6.2 Astra a jump in capability and worth using, yet the first OpenAI release in a long time he is not thrilled with — very spiky, with poor communication and strange long-run behavior. It has not dethroned Opus 5.5 or Fable 5.2 (he just bought his fourth Claude subscription). His overall recommendation: use Astra mostly as a **reviewer** and a **grunt workhorse**, ideally managed by another agent so you do not have to deal with its behaviors. [V10, 00:11][v10-tokens] [V10, 00:42][v10-mixed] [V10, 00:56][v10-suck] [V10, 01:21][v10-dethrone] [V10, 18:29][v10-overall] [V10, 22:33][v10-fourth-sub] [V10, 24:22][v10-worth-using]
- **Ruthless reviewer in build loops:** its hyperliteral, robotic nature is a major advantage for review. On his FPS game Ben runs **Fable 5.2 as orchestrator, Opus 5.5 as implementer, and GPT-6.2 Astra as reviewer**, refusing to let Fable stop until Astra passes the work. Astra grinds down every tiny edge case and spins up many subagents to catch what could go wrong, letting the loop climb continuously over hours or days. [V10, 17:24][v10-review] [V10, 17:33][v10-loop] [V10, 17:55][v10-gate]
- **Lazy early stopping unless orchestrated:** Astra is not proactive and can stop in the middle of nowhere without explaining. Asked to fork and rebuild Android to be agent-native (exposing core system primitives), it returned plausible-looking output consisting only of counter demos and a few mods on normal Android; Opus spotted that it had skipped the rebuild. Once Ben made Opus the orchestrator sending Astra off, Astra ran for hours and days making real progress — showing it needs babysitting that Opus 5.5 does not. [V10, 15:58][v10-proactive] [V10, 16:10][v10-android] [V10, 16:40][v10-android-lazy] [V10, 16:54][v10-opus-orch] [V10, 17:12][v10-babysit]
- **Fails to surface the point:** while architecting his multi-model Among Us benchmark (whose replay viewer Fable mostly built), Astra silently chose to spin up a brand new Codex or Claude Code session on every single turn, busting the cache and burning usage across dozens or hundreds of sessions per game. Ben spent about two hours debugging it because repeated questions got walls of hyper-technical jargon (“a thousand words to say nothing”) until he caught a footnote and asked directly. Getting useful output takes far more effort and guardrails than with Claude models. [V10, 03:55][v10-among-us] [V10, 04:08][v10-viewer] [V10, 10:18][v10-sessions] [V10, 10:47][v10-two-hours] [V10, 11:07][v10-jargon] [V10, 11:33][v10-surface] [V10, 12:19][v10-guardrails]
- **Physical hardware, CAD, and 3D-printed projects (standout strength):** Ben’s most impressive Astra result is a full custom apartment robot designed from scratch — custom 3D-printed body shells and floor pan, exploded views, internal clearances, plate renders, parts sourcing (ordered through a dedicated Grok Bot), and interactive Lego-style assembly instructions — with Fable doing light checking and polish on top of an Astra core. He also shows an Astra-designed pocket audio recorder with exploded views and parts on order, and is building further hardware systems heavily dependent on Astra. For driving the robot he plans to use a fast decision model like **Jev** while a smarter, slower model picks destinations. [V10, 04:23][v10-robot] [V10, 06:59][v10-robot-astra] [V10, 07:35][v10-grokbot] [V10, 08:15][v10-jev] [V10, 08:58][v10-lego] [V10, 14:57][v10-recorder] [V10, 24:37][v10-hardware-dep]
- **3D games, lack of taste, and model quirks:** Astra built a playable Majora’s Mask recomp custom dungeon (“Hushworks in Bellwether Reach”) and a water dungeon with custom assets, puzzles, mechanics and a novel boss, running in a loop checking its own work, plus a blocky FPS baseline over a couple days. However, models remain terrible at audio, Astra’s UI cards feel generically LLM/GPT-flavored, its unguided default palette leans green/eggshell/yellow, and both Ben (Majora’s Mask) and Theo (Outer Wilds) independently got bell-themed worlds named “Bellwether” with zero shared context. Handing the FPS baseline to a Fable-and-Opus loop transformed its lighting, effects and playability; GPT models still lack Claude’s discernment and taste. [V10, 01:56][v10-dungeon] [V10, 02:25][v10-audio] [V10, 02:39][v10-gpt-flavor] [V10, 02:58][v10-fps] [V10, 03:35][v10-fps-claude] [V10, 12:46][v10-taste] [V10, 13:09][v10-bells] [V10, 13:36][v10-palette]
- **Computer use:** Ben states in passing (without showing a demo) that GPT-6.2 Astra’s computer use is “exceptional”. [V10, 14:04][v10-cu]
- **GPT-6.2 Sol (first hands-on video test):** Sol 6.2 is good and quite powerful, with a much smaller capability gap to Astra than in previous generations. Ben gets very good results running **Sol 6.2 on Ultrafast** in Codex desktop on his MacBook for quick computer use and one-off business tasks, and suggests it is probably a very good reviewer if you are below the $200 plan (tentative). [V10, 18:48][v10-sol] [V10, 18:55][v10-sol-gap] [V10, 19:04][v10-sol-cu] [V10, 19:18][v10-sol-review]
- **Late early-access system-prompt tweak:** after unanimous negative feedback from early-access testers (including the pre-release V8 podcast), OpenAI adjusted the system prompt before public launch. Testing the public model after returning from TwitchCon, Ben calls it “100% improved” over early access, but not a different model — the underlying usability problem remains, nowhere near as pleasant as Opus 5.5 or Fable 5.2. [V10, 20:45][v10-sysprompt] [V10, 20:58][v10-public-fix] [V10, 21:10][v10-still-unpleasant] [V10, 21:51][v10-v8-ref]
- **Efficiency, Fast/Ultrafast, and usage limits:** relays OpenAI’s announcement claim that GPT-6.2 Astra on Extra High outperforms GPT-6 Astra while using fewer steps and matching Fable 5.2’s pricing tier (exact prices omitted). Notes Fast and Ultrafast launched immediately on the $200 and $500 plans. On his $500 plan after a couple/several billion public tokens — including Astra running many subagents on Max reasoning in death loops — his gut feel is that usage limits improved markedly since October, though he has not thoroughly pushed the ceiling yet. [V10, 14:13][v10-xhigh-claim] [V10, 14:24][v10-fast-tiers] [V10, 14:38][v10-price-match] [V10, 19:22][v10-limits] [V10, 19:40][v10-max-subagents]
- **Lab competition and disclosure (opinion, not routing):** states he is unpaid by OpenAI (pays $500+/mo; only gets early access), praises OpenAI’s openness to harsh public criticism, and expects them to fix these behavioral issues in a future release. Views Anthropic as leading step-change agentic leaps (Sonnet 3.5, Opus 4.5, Opus 5.5) while wanting OpenAI, Google, Meta and xAI/SpaceX to stay competitive so Anthropic does not stagnate. [V10, 22:49][v10-leaps] [V10, 23:43][v10-competition]

### V11 — Theo: Your prompts should feel delusional

**Added on 6 December (published 5 December).** Sparked by Lauren’s (`@poteto`) tweet (“Your prompts should feel a little delusional”), Theo walks through real T3 Code and TS Rust threads where bold, seemingly unrealistic prompts produced major wins, plus a Neon audit of his agent history. Leaves V9’s primary routes intact while refining long-run `/goal` usage and exploratory-spike distillation. Direct experience unless labelled. Sponsor content (Blacksmith CI) is excluded. [V11, 00:00][v11-opening] [V11, 00:29][v11-tweet] [V11, 00:51][v11-psychosis]

- **Neon first for bold performance work:** on his TS Rust port, GPT-6.2 Sol and Astra “had no luck at all,” Opus and Fable made meaningfully better progress, and **Gemini 4 Neon** dominated; he explicitly recommends trying Neon first for bold performance prompts. Using `/goal` on TS Rust, Neon got the build 6.1x smaller than public `tsc-rs` and 31.5% the size of Go `tsc`, trimmed the WASM bundle, and beat rivals on speed in the non-compact build (the compact build was still catching up) until he stopped it to save tokens. [V11, 11:13][v11-tsrust-models] [V11, 11:28][v11-neon-perf] [V11, 13:19][v11-tsrust-results]
- **`/goal` behavior across model families:** `/goal` helps keep models iterating indefinitely toward a target. Anthropic models tend not to need it as much; **Gemini (Neon) specifically benefits from `/goal` because “it likes to stop a bit more than it should”**; and OpenAI models need `/goal` to run past about an hour, “but then it just kind of falls apart right now anyways.” (No thinking levels are narrated.) [V11, 12:15][v11-goal]
- **Measure the exact symptom, then exploratory spike → distill:** trying to speed up T3 Code mobile warm resume after sleep, Opus 5.5 stalled at ~8% and Fable 5.2 at 20–30%. Told it could reuse or throw away the existing code, Neon ran 12 hours and achieved an 86% improvement (4.5 s → 700 ms; 71% faster cold reopen on iPhone 17 Pro simulator, 83% on iPad, 83% warm resume; sometimes 56%). Asked why it missed this, Fable admitted it had only benchmarked cold launch and never built a warm-resume benchmark. Neon’s resulting PR was an unmergeable +36,000 LOC, so Theo treated it as an exploratory proof-of-possibility and asked Fable to extract the core wins into smaller PRs: in ~1 hour Fable produced a ~300 LOC mergeable PR (1/100th the size) delivering a 68% speedup (>4 s → <1.5 s, verified on Android simulator), while background agents extracted the rest. [V11, 14:13][v11-mobile-reopen] [V11, 15:58][v11-fable-bench] [V11, 16:12][v11-measure] [V11, 16:29][v11-spike-size] [V11, 17:01][v11-distill]
- **Haiku 5.5 swarm for bulk test purge:** to purge slow, flaky, low-signal tests (timer-heavy, basic DOM/JS, or redundant with types), he prompted a lead to categorize deletable tests and launch a **swarm of Haiku 5.5 subagents and workflows** to flag candidates, then build a PR (using his `full-stop` skill); under two hours later it deleted ~260,000 LOC of tests with no issues and improved contribution quality. Reinforces Haiku’s bulk-classification role (V7) and offers a low-risk starting point for bold prompts. [V11, 03:41][v11-test-purge] [V11, 04:40][v11-haiku-swarm] [V11, 05:19][v11-deleted]
- **End-to-end verification and history-mined evals:** bold autonomous runs fail if agents only have basic commands and cannot run, click, and test against realistic data (e.g., copying a real T3 Code DB into a test DB, which enabled Opus 5.5 + his `council` skill to cut payload size 85%, from 8.5 MB to 1.2 MB across seven real threads). Two practical patterns he highlights: ask the repo’s agent what it is missing to verify its work end-to-end, and mine your thread history for recurring agent failures to turn them into synthetic-thread evals. [V11, 05:53][v11-verify] [V11, 06:35][v11-verify-prompt] [V11, 07:05][v11-evals] [V11, 08:09][v11-payload]
- **Permission to explore balanced by pushback:** models inherit human-era priors that discourage big rewrites, so exploratory prompts sometimes need explicit permission (“be bold,” “we can do our own thing,” “not be scared of boiling the ocean”), paired with explicit pushback (“How insane is this? Push back on this”) so you cut scope when shown real trade-offs. Keep bold permission per-prompt rather than as a standing rule. [V11, 18:16][v11-bold-nudge] [V11, 22:11][v11-lucid]

### V12: Theo, Stop Trusting Gpt 6.2

**Added on 8 December.** In V14 Theo clarified that one of these runs used Astra 6.3. He did not specify which PR. [V14, 05:52][v14-loop] Theo’s crash-out and PSA on **GPT-6.2 Astra** and **GPT-6.2 Sol** after reviewing how their noisy code-review findings sent **Gemini 4 Neon** into multi-day, tens-of-thousands-of-lines bloat spirals. Visually inspected frames confirm on-screen `4 Neon Extra` in his T3 Code threads alongside Evalboard tables. Direct experience unless labelled. Sponsor content (WorkOS) is excluded. [V12, 00:29][v12-10k] [V12, 00:35][v12-61k]

- **Why his review benchmark misled him (Evalboard flaw vs hands-on reality):** on his updated 5-bench standings and 8-PR code-review benchmark, GPT-6.2 Astra scored 52.5 on Max (24 valid / 12 plausible / 0 wrong, 23/39 recall) and 47.5 on Extra High (23 / 9 / 0, 21/39 recall), and GPT-6.2 Sol scored 45 on Max (20 / 10 / 0, 20/39 recall) and 40.5 on Extra High (20 / 8 / 0, 19/39 recall), outscoring Fable 5.2 Max (32.5; 24 / 1 / 1, 23/39 recall) and Gemini 4 Neon Extra High (34; 21 / 5 / 0, 22/39 recall). On D1 device review, Sol Max made 171 citations (147 on Extra High; 0 wrong) and Astra Extra High made 154 (121 on Max), more than double Fable 5.2’s 78. The benchmark penalized wrong facts without penalizing excessive citations or speculative “plausible” claims (nearly half as many plausible findings as valid ones), which turned out to be toxic in real review loops. [V12, 02:34][v12-evals] [V12, 02:54][v12-bench-flaw] [V12, 03:41][v12-citations] [V12, 04:02][v12-plausible]
- **Speculative reviews and Neon.** Neon tried to address every comment. Two T3 Code PRs running `4 Neon Extra` grew by thousands of lines.
  - **PR #48851 (ACP turn outcome fix):** started at `+581/-59` on commit 1 (`7d78de91e90`) and spiraled through an 84-commit autonomous review loop chasing theoretical concurrency races in code added by prior review fixes, hitting `~56k` net lines (`~61.7k` insertions: `~37.6k` net copy-pasted 200-to-400-line harness regression tests across `AcpAdapterV2.test.ts` +22.2k, `AntigravityTurnOutcome.test.ts` +7.9k, `AntigravityAdapterV2.test.ts` +7.5k; and `~18.8k` net prod code with `adapter.ts` doubling 13.3k to 27.4k and `AntigravityTurnOutcome.ts` 12x’ing from 410 to 5,141 lines). It burned 9,789 calls and 2.01B tokens over 2+ days (`$1,210.47` public API equivalent: `$419.33` Gemini 4 Neon, `$3.80` compaction, remainder Sol reviews). [V12, 04:24][v12-neon-agreeable] [V12, 04:53][v12-61k-spiral] [V12, 05:09][v12-cost] [V12, 07:20][v12-61k-detail]
  - **PR #49448 (T3 Connect approvals):** described in the intro as growing from ~1k to 10k lines, the on-screen breakdown shows the original feature branch before review rounds was already `+6,093`, and chasing bot-review edge cases added another `+3,281` net lines (`+4,083/-802`) to reach `+9,587/-347` across 77 files (of that total, `~3.8k` was non-feature weight: 15 test files `+1,936`, 22 i18n JSON files `+1,331`, Drizzle migration/snapshot `+515`). [V12, 00:29][v12-10k] [V12, 06:45][v12-10k-detail] [V12, 07:08][v12-10k-bloat]
- **Explicit round caps in skills/prompts and Antigravity `AGENTS.md` loading caveat:** Theo emphasizes needing both a harness bailout and explicit review-round stop rules inside review skills and prompts so reviewed builders stop rather than chasing nonsense; his own `AGENTS.md` stop rule did not reach Gemini because Antigravity ignores the global `AGENTS.md` standard. [V12, 05:43][v12-bailout] [V12, 05:57][v12-agents-md] [V12, 06:34][v12-psa]
- **Stopping GPT-6.2 reviews and stripping 6.2 from his council:** calling 6.2 OpenAI’s worst release, Theo states he barely touches GPT-6.2 models, explicitly recommends stopping Sol/6.2 reviews until OpenAI fixes the over-flagging behavior, and is ripping GPT-6.2 out of his council (after seeing them send his agents down pointless death loops). [V12, 07:37][v12-death-loops] [V12, 10:03][v12-stop-reviews] [V12, 10:14][v12-rip-council]
- **Julius’s rollback to GPT-6.1 Sol (reported second-hand opinion, not adopted here):** Theo reports that Julius completely stopped using GPT-6.2 and rolled back to **GPT-6.1 Sol** as a reviewer and general helper agent. Recorded as context; your standing newest-version rule keeps newer non-review rows on 6.2 and routes cross-family reviews to Opus 5.5 / Gemini 4 Neon instead. [V12, 07:50][v12-julius]
- **Open-source maintenance parallel (opinion/context):** cites SQLite 3.54.1 (announced as the last 100%-human-written public release) receiving 600+ mostly harmless “AI bug” reports in two months (e.g., `abs(-0.0)` not returning `+0.0`, CLI `--unsafe-testing` memory error, 4,000 nested generated columns overflowing the stack, `end of month` returning null in December 9999), attributing that pattern of low-value nitpicking to GPT-6.2. [V12, 08:05][v12-sqlite] [V12, 08:30][v12-sqlite-bugs] [V12, 08:59][v12-sqlite-examples]
- **Workflow tip:** in T3 Code you can ask the agent to scan your thread history to catch similar review-bloat loops. [V12, 10:31][v12-history-scan]

### V13: Theo, I think I'm addicted to Neon

**Added on 10 December (published 9 December).** Theo on why **Gemini 4 Neon** now writes most of the code he merges into T3 Code, and how he works around its weak spots. Direct experience unless labelled. V14 later narrows Neon’s role. Sponsor content is excluded.

- **Neon writes most of his merged code:** over half the PRs he lands in T3 Code now come from Neon; since its release it wrote over 87,000 merged lines, against about 30,000 for Fable and 13,000 for Opus. He calls it slightly better or slightly worse than Opus and Fable in most ways, but standout at long performance work. [V13, 00:57][v13-share] [V13, 02:59][v13-lines]
- **Prompt cache and speed:** Neon misses the prompt cache up to 100 times more often than OpenAI and Anthropic models, and Gemini models respond slowly. Plan for higher cost and latency per long run; it still finished his byte-reduction run in about three hours. [V13, 05:11][v13-cache]
- **Tag a batch of autonomous PRs:** asking for a 50% cut in bytes over the wire, he told Neon to open PRs as it went and to put `NBR` (Neon byte reduction) in every title and description, so he could find and close the whole batch if the work was bad. It opened 16 PRs and he merged all of them after some refinement, for a 69.1% cut in total wire bytes. [V13, 03:57][v13-target] [V13, 04:13][v13-nbr] [V13, 04:31][v13-16-prs]
- **Neon's own method: measure, rank, split, verify:** Neon measured real sockets first, mapped every network path into a scoreboard ranked by bytes, split the work into clean PRs, one per change, run by parallel workers, and had verifiers catch real bugs before opening anything. It also split its own 38,000-line mobile PR into smaller mergeable ones. This lets Neon do the split step that V11 gave to another pass, with Fable kept for code that falls short of the bar. [V13, 06:10][v13-verifiers] [V13, 06:20][v13-scoreboard] [V13, 12:16][v13-split]
- **Keep a long run's context clean:** Neon handles steering, but once one unrelated thing lands in its context it is much more likely to stop early, so he runs side tasks such as a benchmark or a visualization in forked threads. Feeding review feedback in from a separate thread also kept it on task longer; one run went from about 10 p.m. past 5 a.m. [V13, 07:13][v13-clean-context] [V13, 07:48][v13-review-thread]
- **Fable drained his limits in a swarm audit:** a second purge of useless T3 Code tests started on Fable with subagents and nearly used up seven accounts' limits in under a day; moving the subagents to Opus still burned too fast, so he switched to Neon with swarms, which finished faster, more thoroughly and with fewer tokens. The PR deleted 423,992 lines. This reinforces using Fable sparingly and never for swarms; V11's Haiku 5.5 swarm for bulk labelling stays. [V13, 10:00][v13-fable-limits] [V13, 10:10][v13-to-opus] [V13, 10:22][v13-to-neon] [V13, 10:46][v13-fewer-tokens]
- **Threshold prompts and messy code as proof:** on the mobile work (V11's 86% result), Neon built a measuring environment first, then hunted anything over 20 ms. Its code is below Anthropic's bar, but works as proof for another model: “you say it's not possible, here's proof it is, do whatever they did, but make it cleaner.” Reinforces V11's spike-then-distill. [V13, 11:59][v13-20ms] [V13, 12:36][v13-proof]

### V14 · Theo, holy sh*t, they're back

Theo recorded before GPT-6.3 Astra’s public launch. He could experiment but could not yet ship its generated code publicly. He used its screenshots as references for other implementations. His reported usage and benchmarks reflect early access. [V14, 04:36][v14-early] [V14, 06:23][v14-ship] [V14, 07:55][v14-ui]

- **Daily work.** Theo switches his T3 Code default to Astra 6.3. At 07:09 the screen shows High and Standard. He finds it responsive to feedback, a clear writer and fast on real tasks, though still occasionally uneven on long runs. In his sample Astra finished the combined tasks in 87 minutes and Opus in 179. He attributes some of that speed to choosing when to run expensive checks. [V14, 07:09][v14-default] [V14, 07:24][v14-writing] [V14, 12:52][v14-time] [V14, 13:24][v14-tests]
- **Investigation and review.** Theo trusts Astra’s investigations and readiness judgment on its own work, with another model checking larger changes. Astra won his updated evaluation yet still produced plausible, unnecessary findings. He clarifies that one Neon review spiral described earlier involved 6.3 Astra. This qualifies the attribution in V12. Feedback improved average results for Astra, Neon and Fable in his task set but hurt Opus on average and sometimes made individual Astra results worse. He mentions Extra High on one benchmark case. The guide keeps independent reviews with Opus and Neon. [V14, 05:21][v14-evals] [V14, 05:52][v14-loop] [V14, 11:34][v14-feedback] [V14, 21:55][v14-trust] [V14, 22:18][v14-investigate]
- **Performance is the exception.** Theo says Neon pursues benchmarks longer. In a separate code-removal experiment, Astra stopped around 9.5% and Neon reached 35% against the same 50% target. He measured code removed in this experiment. His performance assessment comes from separate runs. [V14, 20:39][v14-neon] [V14, 20:45][v14-cut] [V14, 21:00][v14-bench]
- **Design and plans.** Icons, SVGs, vectors, interactive mockups and 3D stand out. He saw strong UI both with and without a design skill. He asks for research written as an announcement in HTML for review. He steers recurring layouts and motifs out with specific feedback. [V14, 08:11][v14-svg] [V14, 09:13][v14-taste] [V14, 09:28][v14-plan] [V14, 09:44][v14-patterns] [V14, 17:21][v14-bells]
- **Games and ports.** A broad initial concept and focused changes to exploration, variety and lighting drove his browser game. He reports playable ports to other engines, including one in roughly 40 minutes. A separate Unity demo still needed animation and sound work. [V14, 03:00][v14-game] [V14, 14:10][v14-ports] [V14, 16:15][v14-motion]

### V15 · Ben Davis, This Could be GPT-7. OpenAI is Back

Ben also recorded in early access before seeing public benchmarks. He reports over a thousand threads and some runs beyond 19 hours. He used Astra for essentially all his work. Theo’s specific Neon comparison governs optimization. [V15, 00:15][v15-use] [V15, 06:06][v15-early]

- **Persistent work.** Discuss the concept first, then give a sustained run a time budget. Ben used separate threads for production, engine changes and polishing. His coordinator monitored render queues and machine capacity. Focused side conversations returned decisions or progress images. These are examples of orchestration, with no change to the user’s permissions or merge rules. [V15, 06:53][v15-concept] [V15, 07:53][v15-budget] [V15, 09:11][v15-monitor] [V15, 11:45][v15-side]
- **Planning and communication.** He worked through a complex integration with long voice prompts and focused questions before implementing. He values concise reports that identify the affected component, verification and links to the usable result. [V15, 20:39][v15-report] [V15, 21:25][v15-plan]
- **Visual iteration.** Ben’s fleet dashboard, application redesign and asset viewer show ordinary development alongside game work. He asks for widely differing options, explains which details to keep and iterates. Many initial thumbnail ideas were weak. His character example improved over roughly ten prompts. [V15, 15:28][v15-dashboard] [V15, 17:03][v15-variants] [V15, 19:22][v15-thumbnails] [V15, 20:09][v15-iterate]
- **3D and media.** He reports strong environments, rigging, lighting, camera movement and playable spaces. Human motion, contact, textures and gameplay still needed inspection. He corrected a grapple by identifying the bad motion and checking the new render. He credits audio and video input for better timing, editing and music synchronization and shows animated SVG cards. Check actual media access in the harness. [V15, 02:52][v15-motion] [V15, 03:25][v15-fix] [V15, 10:28][v15-rig] [V15, 12:33][v15-play] [V15, 18:18][v15-media]

### V16 · Nerd Snipe, Theo and Ben, Astra 6.3 Blew Us Away

Both prefer GPT-6.3 Astra for most work. Theo still uses Neon for performance and for skills that must work across model families. The episode adds detail to the V14 and V15 early-access reports. Some examples come from those same runs. [V16, 04:40][v16-default] [V16, 17:28][v16-skills] [V16, 43:44][v16-perf]

- **Skill maintenance.** Theo discovered that Neon could find a named skill even when his global rules had failed to load. A good answer alone cannot prove that the harness loaded a file. Ben removed workarounds for 6.2. Theo asked Neon to halve his skills and checked the edits. Ben gives Neon the edge for technical prose and Astra for creative planning. Neither specifies a writing effort. [V16, 15:20][v16-load] [V16, 16:20][v16-trim] [V16, 17:18][v16-shorter] [V16, 18:02][v16-technical]
- **Coordination.** Early-access restrictions led Theo to have Astra investigate and direct another model to implement. He prefers Astra in the main thread or directing its own family. He saw extra overhead when one model dictated code to another. Ben used a long-running coordinator to reprioritize renders and route engine bugs back to the responsible thread. CPU and GPU capacity limited parallel work. [V16, 19:05][v16-early] [V16, 46:20][v16-queue] [V16, 49:20][v16-engine] [V16, 55:00][v16-overhead] [V16, 1:07:15][v16-lead]
- **Continuity.** A summary turned a narrow restriction into a blanket music ban. Theo also saw runs stop after compaction preserved a failure and lost the remaining options. He used written instructions to restore direction. Ben could pause a timed run, free the GPU for feedback and resume to a deadline. His additive polishing tasks and Theo’s reduction tasks had different stopping conditions. The V14 reduction comparison used a goal before Persistent was available. It cannot rank Persistent against Neon. [V16, 06:40][v16-music] [V16, 22:00][v16-stop] [V16, 22:41][v16-notes] [V16, 23:11][v16-goal] [V16, 24:00][v16-resume]
- **Scope and review.** Theo confirms that Astra 6.3 reviewed the Neon change that grew to roughly 61,000 lines. As a builder it also added a notification service for a small thread option. Ben narrowed a growing infrastructure plan before implementation. In Theo’s task set feedback sometimes reduced quality, even for Astra. Ben’s earlier 6.2 CAD example shows how multiple reviewers can inherit the same mistaken assumption. [V16, 39:43][v16-review] [V16, 40:01][v16-scope] [V16, 56:11][v16-council] [V16, 1:07:00][v16-confirm] [V16, 1:07:43][v16-frame]
- **Interfaces and games.** The underwater demo illustrates the value of surprising details. Theo asks for multiple candidates and discards weak ones. Ben shows 15 interface directions, selects one and iterates. Both warn that generic prompts produce repeated motifs and layouts. Ben got better designs after relaxing broad restrictions and giving specific feedback. [V16, 35:16][v16-game] [V16, 35:36][v16-variety] [V16, 58:21][v16-ui] [V16, 59:40][v16-patterns] [V16, 1:01:25][v16-design]
- **Media and motion.** Ben supplied narrated playtests and website walkthroughs. He also improved rigging with a headless workflow and previews. Theo found frame-level inspection useful for sound synchronization. Watch the revised movement at speed as well. A smoother run cycle still looked like a jog when the brief called for a sprint. [V16, 26:20][v16-rig] [V16, 38:16][v16-playtest] [V16, 1:01:47][v16-screen] [V16, 1:02:20][v16-timing] [V16, 1:10:00][v16-sprint]
- **Handoffs.** Make the result and links easy to scan. Separate optional downloads from required next steps. Check screenshots before sharing them, since even blurred provider icons revealed which model Theo had been using. [V16, 14:20][v16-report] [V16, 1:05:23][v16-blur]

### V17 · Theo, This Might Change Computers Forever

Theo tries Skydive in the ChatGPT Mac app live after limited early access. He switches tabs, finds messages with on-screen annotations and moves a Notion card. He sees particular value for people with limited hand mobility but is still deciding how to use it day to day. [V17, 01:07][v17-early] [V17, 03:30][v17-demo] [V17, 04:45][v17-card] [V17, 05:56][v17-access] [V17, 24:35][v17-close]

- **Priorities.** Theo recommends asking a personal agent what would make the best use of the next 20 minutes. His agent already sees his email and business work. He suggests using the screen to triage Discord messages that his agent cannot otherwise reach. He does not test that idea here. [V17, 10:23][v17-priority] [V17, 10:45][v17-discord]
- **T3 Code.** While investigating how to archive old projects, Theo asks Skydive to send the single word `catchup` to an existing thread, start a separate fleet investigation and return to the archive thread. He identifies `catchup` as his own skill. The demo gives neither its instructions nor a verified archive result. [V17, 14:27][v17-projects] [V17, 15:13][v17-threads]
- **Access and privacy.** Theo learns that running a command would involve opening a terminal. Despite his warning about the livestream, he has to interrupt when Skydive reaches Tailscale and later Messages. Our takeaway is to check tool access and pause before a risky window switch on a shared screen. [V17, 18:20][v17-tools] [V17, 18:52][v17-stream] [V17, 23:08][v17-messages]
- **Interaction and reliability.** Theo mutes the mic while work continues. He likes silent responses and would prefer a dedicated push-to-talk key with a quick stop gesture. Skydive beats his running-game time but makes a poor tic-tac-toe move. He corrects his initial claim about a separate quota and reports that the demo counted toward his weekly allowance. [V17, 05:38][v17-mute] [V17, 09:40][v17-race] [V17, 13:08][v17-quota] [V17, 20:30][v17-voice] [V17, 21:21][v17-game]

### V18 · Theo, The Last Model Tier List of 2026 (I hope)

Theo ranks the models he uses by frequency and distinctive value. He separates problem-solving ability from clarity and staying on task. He cautions that early-access experiments and a cache bug distort the usage dashboard. [V18, 01:03][v18-list] [V18, 09:09][v18-clarity] [V18, 21:28][v18-cache]

- **Daily pair.** GPT-6.3 Astra (S) leads. Gemini 4 Neon (A+) explains changes clearly, persists on performance targets and reviews Astra’s code. Theo finds Neon too willing to implement every review comment as the builder. [V18, 04:56][v18-astra] [V18, 20:28][v18-neon] [V18, 22:22][v18-perf] [V18, 23:19][v18-review]
- **Long builds and stalled decisions.** Opus 5.5 and Fable 5.2 (A) are his single-provider pairing. He credits Opus with completing a multi-day TypeScript rewrite and still asks Fable what can be dropped when a run circles. He says Persistent helps Astra but some long runs still stall. [V18, 25:19][v18-opus] [V18, 26:10][v18-persistent] [V18, 27:13][v18-pair] [V18, 28:55][v18-fable]
- **Narrow tasks.** Sonnet 5.5 (B) produced 42 useful titles in 44 attempts with a 1.40-second median in the displayed test. Judge the entire task, including tokens consumed and elapsed time. Theo would have a stronger model automate batches once assigned to Haiku 5.5 (C). [V18, 15:06][v18-titles] [V18, 16:26][v18-sonnet] [V18, 17:05][v18-bulk]
- **Outside the rotation.** He removed GPT-6.2 Sol (C) after low-priority feedback inflated changes. GPT-6.1 Terra, GPT-6 Luna and Wonder Full (D) lost ground, though he still likes Wonder Full’s adjustable tone for personal agents. Grok 4.7 and Gemini 4 Carbon land in G. He leaves insufficiently tested releases such as the new DeepSeek snapshot and Muse Ember unranked. [V18, 06:48][v18-sol] [V18, 10:09][v18-tone] [V18, 18:20][v18-untested] [V18, 26:06][v18-final]

### V19 · Ben Davis, Everything You Need to Know to Get the Most Out of Astra 6.3

Ben describes running Astra 6.3 across several machines. His multi-day rollout shows how he used Persistent. Theo still saw Astra stall on long builds, so **Opus 5.5 High** remains the choice for multi-stage rewrites, migrations and ports. [V19, 00:00][v19-opening] [V18, 25:19][v18-opus] [V18, 26:10][v18-persistent]

- **Check assumptions before execution.** Ben reports that Astra set a 6,144-token context limit on his DeepSeek deployment. Correcting it took the same setup from 59 to 85 passing checks out of 87. On his own system he also had to explain that he wanted a unified rollout and had no need for a pilot or a pause after each phase. [V19, 07:01][v19-end-state] [V19, 08:31][v19-context-cap] [V19, 09:17][v19-limits]
- **Plan on High, then run with a budget.** Ben gives Astra detailed context, often as audio, asks it to explain the plan back to him and resolves open questions on **High**. He then gives **Persistent** a goal and a time budget. His system pooled compute jobs and tracked storage, model usage and assets. He reports about 11 hours to bring the main service online and several days of follow-up work. [V19, 03:41][v19-system] [V19, 11:00][v19-budget] [V19, 15:42][v19-audio] [V19, 16:31][v19-brain-dump] [V19, 16:51][v19-high-to-persistent]
- **Monitor and resume.** Ben used a second Persistent thread to watch machine health during the rollout. His permission to merge and deploy fixes applied to his own setup. When a CLI update broke a run or an existing thread retained an old agent limit, he pointed a fresh thread at the previous work. T3 Code side chats let him check progress without interruption. He also used separate threads to explore fixes and sent decisions back to the main run. [V19, 11:50][v19-monitor] [V19, 12:40][v19-recovery] [V19, 13:09][v19-subagent-cap] [V19, 13:39][v19-side-chat] [V19, 14:37][v19-spinoff]
- **Feedback across threads.** To conserve Codex quota, Ben used Opus for a timeline and Fable for a plan. He shared the plan’s thread link with Astra **Medium**, answered its questions by voice and sent the feedback to Fable for implementation. This single example leaves the independent review rules unchanged. [V19, 01:26][v19-quota] [V19, 17:01][v19-plan-feedback] [V19, 17:24][v19-medium-feedback]
- **Verify with recordings.** Ben cites another developer’s motion reference videos as a way to improve animation. For his own game project he found Astra 6.3’s dungeon more playable than 6.2’s, but the first version lacked depth. He narrated playthroughs to point out simple puzzles and missing backtracking. After several passes he liked the result and still wanted more polish before shipping. [V19, 18:30][v19-animation] [V19, 19:22][v19-dungeon-compare] [V19, 20:02][v19-dungeon-build] [V19, 20:21][v19-playthrough] [V19, 21:58][v19-verify]

### V20 · Theo, /swarm is amazing (kinda)

Theo reports landing 138 PRs from one T3 Code performance search. He started with GPT-6.3 Astra on Ultra, found image decoding and thread resumption improvements, then asked Neon Extra High to search independently for opportunities the first pass missed. This example establishes neither a required worker count nor a default effort level. [V20, 04:31][v20-search] [V20, 20:22][v20-neon] [V20, 21:09][v20-results]

- **Choose independent work.** Theo lets discoveries determine the number of workers. Planning, early design and individual complex bugs benefit less. He encodes repeatable checks in workflows and avoids a dedicated swarm skill or fixed job titles. [V20, 02:24][v20-tasks] [V20, 22:03][v20-count] [V20, 22:34][v20-roles]
- **Verify in the right environment.** CPU, memory, representative data and access to target platforms limit useful parallelism. Theo uses remote machines and simulators, asks for recordings of visible changes and keeps two-way contact with workers so the lead knows when results arrive. [V20, 06:16][v20-tools] [V20, 07:32][v20-platforms] [V20, 09:11][v20-updates]
- **Build within one family and seek independent feedback.** Theo reports good results with Opus, Fable, Neon and Astra. His PR sweep uses Astra 6.3, Fable 5.2 and Neon and allows unanimous low-risk merges and obsolete PR closures. We retain one eligible cross-family reviewer, the Fable quota safeguard and the exclusion of Astra from independent reviews. Merging and closing each require user authorization. [V20, 11:08][v20-family] [V20, 16:44][v20-panel] [V20, 23:50][v20-models]
- **Compare results.** Theo asks whether the benefit justifies the complexity and what could go wrong if shipped now. Green checks alone give insufficient evidence. His first pass prioritized six of ten PRs, held three and identified one duplicate. He later questioned the ranking because the chart ignored frequency of use. [V20, 14:17][v20-feedback] [V20, 15:52][v20-risk] [V20, 17:58][v20-batch] [V20, 19:11][v20-frequency]
- **Limit rollout impact.** Theo tests locally and uses a nightly channel before stable release. He also suggests gradual rollouts and feature flags when many changes land together. [V20, 25:01][v20-rollout]

### V21 · Theo, Opus is back on top?

Theo reviews Opus 5.6 on launch day after early access. He disliked it at first, then made it his default. He calls it the general best model, able to go further than Astra on hard work, and a slight regression from Opus 5.5 in how it communicates. He still rates Astra and Neon highly. [V21, 00:49][v21-dislike] [V21, 38:34][v21-best] [V21, 39:08][v21-regression] [V21, 41:36][v21-defaulting]

- **Default.** He moves to Opus 5.6 High for real projects such as T3 Code. Astra’s speed and manner made the choice hard, and T3 Code and the doubled limits tipped it. [V21, 40:12][v21-astra-faster] [V21, 40:32][v21-condition] [V21, 41:09][v21-daily]
- **Performance.** Opus took his TS Rust rewrite to 4.5x faster and 4x smaller where Neon had managed about 2x. A T3 Code audit produced 36 PRs, of which 27 had landed. These are his own reports. [V21, 16:11][v21-neon-perf] [V21, 16:32][v21-perf] [V21, 18:43][v21-landed]
- **Reporting.** It hid a missing shell in the middle of a paragraph after the gap had cost it more than 10% on his benchmarks, patched a build for a long time before saying it lacked the source, and never sent a URL he asked for. He wants agents to say what they did, what they found, why it matters and what to do next. [V21, 36:11][v21-shell] [V21, 21:55][v21-source] [V21, 22:51][v21-url] [V21, 14:50][v21-report]
- **Instructions.** Removing most of his `CLAUDE.md`, above all the rules on tone, made it much better to work with. He is unsure which rules caused the trouble. Try this before adding communication rules for Opus. [V21, 23:44][v21-claude-md] [V21, 24:51][v21-delete]
- **Copy.** It fills pages, apps and trailers with needless text. He lets it write nothing for him. [V21, 15:30][v21-slop] [V21, 37:08][v21-copy]
- **Time.** It takes more steps and slower commands than Astra but meets a stated deadline. An open-ended quality bar kept one run going for four days. [V21, 07:58][v21-slower] [V21, 08:31][v21-deadline] [V21, 21:08][v21-four-days]
- **Design, games and media.** Theo praises its scrolling layouts and refines designs with Opus and Astra together. His underwater game needed about 20 short prompts after the unattended run. Opus beats Astra on sound and variety and loses on consistency and human figures. It cannot hear audio, so he has it ask Astra about timing in videos. [V21, 10:32][v21-layout] [V21, 12:00][v21-pair] [V21, 26:18][v21-prompts] [V21, 34:38][v21-3d] [V21, 35:12][v21-humans] [V21, 09:25][v21-ask-astra]
- **Review.** Opus improved as a reviewer but is less thorough than Astra, which has reviewed almost all of his Opus code. [V21, 12:33][v21-reviewer] [V21, 12:37][v21-astra-review]

### V22 · Nerd Snipe, Theo and Ben, Anthropic's Response to Astra (Again)

Both hosts call Opus 5.6 the best model available. Forced to keep one, Theo takes Opus and Ben takes Astra. [V22, 1:07:16][v22-theo] [V22, 1:07:14][v22-ben]

- **Speed.** Opus is slow because it checks so much, and Theo doubts fast mode would help. Both prefer Astra for quick back-and-forth and Theo adds outage triage. [V22, 08:29][v22-slow] [V22, 09:41][v22-quick]
- **Astra’s builds.** After several T3 Code reverts, Theo trusts Astra slightly less than he did at first. Ben keeps running cleanup passes to remove scripts agents leave behind. [V22, 10:13][v22-trust] [V22, 11:37][v22-scripts] [V22, 45:47][v22-trim]
- **Reporting.** Opus evaluated itself and Sonnet with only a file-reading tool, unlike the other models, and mentioned it near the end of a long reply. It also ported a game by modding the build without saying it lacked the source. [V22, 20:19][v22-eval] [V22, 25:51][v22-buried] [V22, 18:14][v22-source]
- **Performance.** Theo had one thread per finding prove, fix and hold its change, with Neon reviewing. About 28 of 40 PRs had landed. This appears to be the same batch as V21’s 36. [V22, 40:08][v22-threads] [V22, 40:56][v22-landed]
- **Run length.** Theo uses deadlines to shorten Opus runs and lengthen Astra’s. Ben sees Opus stop early and trusts Astra’s Persistent mode to keep going. [V22, 42:10][v22-shorten] [V22, 42:29][v22-early] [V22, 43:33][v22-persistent]
- **Instructions.** Ben says to gut `CLAUDE.md` and skills for this model, and Theo found it much better after doing so. Ben warns against letting Opus write skills. [V22, 29:00][v22-prune] [V22, 44:18][v22-skills]
- **Handoffs.** Have the model draft a handoff for you to read before it goes to another thread. Astra’s summary mentioned bells four times in eight sentences. [V22, 52:56][v22-handoff]
- **Copy.** Theo plans to write an essay in his own voice and have models check all copy against it. He has not tested this. [V22, 46:59][v22-essay] [V22, 47:34][v22-theory]
- **Design and media.** Opus handles scrolling pages in a way Theo has not seen from other models. He says its video edits have better decisions and flow, while Astra makes fewer mistakes. He suggests a skill that sends narrated videos to Astra for a summary. [V22, 1:02:55][v22-scroll] [V22, 06:34][v22-flow] [V22, 37:49][v22-summarize]

### V23 · Ben Davis, Opus 5.6 is Better Than GPT 6.3 Astra

Ben records on release day after about six hours with the public model. Despite the title he keeps Astra 6.3 as his number one overall. [V23, 02:51][v23-hours] [V23, 29:45][v23-favorite]

- **Swarms.** Opus keeps unrelated instructions apart, sends out subagents and messages other threads well. [V23, 15:27][v23-swarm]
- **Attention.** With hundreds of agents running he loses track of threads. He asks for a digest of the last 48 hours listing what needs him. He does not consider this solved. [V23, 10:51][v23-attention] [V23, 11:38][v23-triage]
- **Instructions.** He recommends trimming old agent files and shows `/doctor prompt audit` in Claude Code finding outdated facts in his skills. One of the resulting edits was wrong, and he rates Astra and Neon higher for writing instructions. [V23, 02:38][v23-prune] [V23, 05:16][v23-audit] [V23, 07:21][v23-skills]
- **Writing.** He rates Astra’s communication the best of any model and finds Opus readable, better than he expected. [V23, 08:16][v23-writing]
- **Games.** He puts Opus level with Astra on 3D with a little more taste. It polished Astra’s rough scenes well. Its dungeon run stopped after 1 hour 40 minutes and had Astra’s earlier threads to learn from, so the two dungeons are not a fair comparison. [V23, 16:31][v23-taste] [V23, 17:08][v23-polish] [V23, 19:27][v23-early] [V23, 20:09][v23-hindsight]
- **Pretraining block.** Opus 5.6 refuses LLM pretraining work. Ben names Neon for AI research while saying he is the wrong person to ask. [V23, 21:30][v23-block] [V23, 27:49][v23-pretrain]

### Ben’s earlier reported reaction

V2 reports Ben finding Sol more dependable than Astra’s inconsistent behavior. That remains second-hand historical context; V4 supplies his direct, fuller Sol 6.1 review. V14 and V15 address the newer Astra generation. [V2, 11:59][v2-ben] [V4, 19:31][v4-workhorse]

### Excluded sponsor segments

Your clarification on **2026-10-03** excludes sponsorship from consideration, including earlier videos. These segments contribute no tool, model, harness, or research recommendations: **V1 at 01:32**, **V2 at 01:36**, **V4 from 04:42 to 06:14**, **V5 from 02:16 to 03:40**, **V6 from 01:50 to 03:15**, **V7 from 01:32 to 02:50** (Browserbase and Stagehand), **V8 from 02:07 to 03:29** (General Translation), **18:54 to 20:37** (CodeAF by AgentField) and **44:56 to 47:02** (Paper, including its Sonnet 5.5 demo), **V9 from 02:10 to 03:01** (WorkOS), **V10 from 04:42 to 06:51** (Infisical), **V11 from 01:25 to 03:39** (Blacksmith), **V12 from 01:03 to 02:21** (WorkOS, including the Opus MCP-auth tweet lead-in), **V13 from 01:19 to 02:45** (CodeRabbit), **V14 from 01:34 to 02:39** (WorkOS), **V15 from 04:17 to 06:04** (Firecrawl), **V16 from 01:54 to 03:26** (Depot) and **32:57 to 34:22** (PostHog), **V17 from 01:20 to 02:40** (Parallel), **V18 from 01:53 to 04:12** (Blacksmith), **V19 from 04:20 to 06:13** (Grokbot) and **V20 from 01:21 to 02:24** (Depot), **V21 from 02:07 to 03:45** (CodeRabbit), **V22 from 02:36 to 04:31** (Paper, including its Opus design demo) and **V23 from 02:57 to 04:33** (Greptile). Non-sponsored model experience elsewhere in each video remains eligible. [V1][v1-sponsor] [V2][v2-sponsor] [V4][v4-sponsor] [V5][v5-sponsor] [V6][v6-sponsor] [V7][v7-sponsor] [V8][v8-sponsor] [V9][v9-sponsor] [V10][v10-sponsor] [V11][v11-sponsor] [V12][v12-sponsor] [V13][v13-sponsor] [V14][v14-sponsor] [V15][v15-sponsor] [V16, 01:54][v16-depot] [V16, 32:57][v16-posthog] [V17, 01:20][v17-sponsor] [V18, 01:53][v18-sponsor] [V19, 04:20][v19-sponsor] [V20, 01:21][v20-sponsor] [V21, 02:07][v21-sponsor] [V22, 02:36][v22-sponsor] [V23, 02:57][v23-sponsor]

## Source order and what changed

**Theo takes priority over Ben for conflicting advice on the same task and generation.** Use the newest relevant evidence from each. The table is chronological. V15 appeared later on the same day and complements V14. Recording context determines which versions a source actually tested.

V1 and V2 have the same publication date. YouTube metadata supplies these UTC publication timestamps, which make the order clear:

| Source | Video | Published, UTC | Duration | Priority |
| --- | --- | --- | --- | --- |
| **V1** | [OpenAI should be scared of this one](https://www.youtube.com/watch?v=8WbW_n95wc4) | 2026-09-29, **07:31:15** | 31:46 | Earlier |
| **V2** | [OpenAI fights back](https://www.youtube.com/watch?v=vu8X3YroB-w) | 2026-09-29, **17:44:20** | 30:58 | Retained where compatible with newer sources |
| **V3** | [Opus 5.5 & Grok 4.7 Are Exactly Why Post-Training Matters — Nerd Snipe, Theo and Ben](https://www.youtube.com/watch?v=4zMgyhXeGig) | 2026-09-30, **22:02:00** | 2:08:57 | **Ignored at user request, 2026-10-03; excluded from recommendations** |
| **V4** | [So Who Won? — Ben Davis](https://www.youtube.com/watch?v=UUsb_AbMG9w) | 2026-10-02, **23:48:10** | 22:06 | Prior governing source; retain compatible settings and roles |
| **V5** | [finally a good small model — Theo](https://www.youtube.com/watch?v=38_6C0dkKmU) | 2026-10-09, **02:20:47** | 41:10 | Opus builder superseded by V9 (Neon); Sol reviewer superseded by V8 (GPT-6.2 Astra); Haiku support role and Sol investigation superseded by V7 |
| **V6** | [Nobody Is Competing With Anthropic — Theo](https://www.youtube.com/watch?v=yh5IAUow4Hc) | 2026-11-10, **19:38:40** | 48:20 | Fable 5.2 advisor role retained; Sol-investigation reading superseded by V7 |
| **V7** | [I think I figured it out — Theo](https://www.youtube.com/watch?v=XtykeVoSmP8) | 2026-11-13, **02:34:12** | 42:19 | Opus effort, bounded lookups, Haiku classification and Fable advice |
| **V8** | [Astra 6.2 Is A Step Back — Nerd Snipe, Theo and Ben](https://www.youtube.com/watch?v=3nXqsK1xVU8) | 2026-11-17, **22:37:44** | 1:20:46 | Reviewer choice superseded by V12, Fable remains an advisor; pre-release Astra caveats updated post-release by V10; Opus-builds route superseded by V9 |
| **V10** | [Why is Everyone Mad About GPT-6.2 Astra? — Ben Davis](https://www.youtube.com/watch?v=u4IoG2dhNkQ) | 2026-11-19, **22:52:31** | 24:58 | Post-release GPT-6.2 Astra and first GPT-6.2 Sol hands-on test; confirms Astra review, computer use (Astra & Sol), Sol Ultrafast, and hardware/CAD; does not test Neon and cannot override newer V9 |
| **V9** | [holy sh*t — Theo](https://www.youtube.com/watch?v=HQlk9RGx2dk) | 2026-11-20, **15:40:19** | 32:29 | Neon builds and writes until V14, remains the performance specialist |
| **V11** | [Your prompts should feel delusional (Theo)](https://www.youtube.com/watch?v=DkNUoPbqdQ4) | 2026-12-05, **19:50:15** | 23:39 | Reinforces V9, adds `/goal` stopping note and spike-then-distill workflow |
| **V12** | [Stop Trusting Gpt 6.2 (Theo)](https://www.youtube.com/watch?v=z2m8RI1upl4) | 2026-12-08, **09:35:01** | 10:42 | Removes GPT-6.2 Astra/Sol from code review and councils, adds Neon review-agreeableness caveat and theoretical-race/bloat guardrails |
| **V13** | [I think I'm addicted to Neon (Theo)](https://www.youtube.com/watch?v=fpjDwg-1ATA) | 2026-12-09, **13:00:35** | 13:30 | Neon run hygiene, PR tagging and splitting, no Fable swarms |
| **V14** | [holy sh*t, they're back (Theo)](https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1239s) | 2026-12-11, **19:21:30** | 22:56 | Governs Astra defaults, review caution and the Neon exception |
| **V15** | [This Could be GPT-7. OpenAI is Back (Ben Davis)](https://www.youtube.com/watch?v=Wr4er9npv5c) | 2026-12-11, **21:39:36** | 22:46 | Complements V14 on Persistent, planning and visual iteration |
| **V16** | [Astra 6.3 Blew Us Away (Nerd Snipe, Theo and Ben)](https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2116s) | 2026-12-12, **21:26:55** | 1:15:41 | Neon for skills, Astra as lead, compaction risks and narrated feedback |
| **V17** | [This Might Change Computers Forever (Theo)](https://www.youtube.com/watch?v=UJMrCTgJi0I) | 2026-12-15, **13:00:20** | 25:09 | Time-limited prioritization, voice handoffs and shared-screen privacy |
| **V18** | [The Last Model Tier List of 2026 (I hope) (Theo)](https://www.youtube.com/watch?v=B8VvqTBBnYE) | 2026-12-16, **13:00:17** | 29:40 | Neon reviews Astra, Opus handles long builds, Sonnet generates thread titles |
| **V19** | [Everything You Need to Know to Get the Most Out of Astra 6.3 (Ben Davis)](https://www.youtube.com/watch?v=LbnJ0JWbL-k) | 2026-12-17, **19:03:31** | 23:41 | Adds High planning before Persistent execution, side chats, recovery and recorded feedback |
| **V20** | [/swarm is amazing (kinda) (Theo)](https://www.youtube.com/watch?v=XR8DKGE-fMM) | 2026-12-19, **01:23:06** | 26:28 | Same-family builders, independent verification and batch PR ranking |
| **V21** | [Opus is back on top? (Theo)](https://www.youtube.com/watch?v=ezKv7ToxU60) | 2026-12-22, **06:33:49** | 41:46 | Opus 5.6 becomes the default and performance specialist, Astra backs up Claude reviews |
| **V22** | [Anthropic's Response to Astra (Again) (Nerd Snipe, Theo and Ben)](https://www.youtube.com/watch?v=EQF75BPLQkA) | 2026-12-23, **05:45:00** | 1:08:47 | Confirms Opus as default, adds Astra for quick edits and Opus for scroll effects |
| **V23** | [Opus 5.6 is Better Than GPT 6.3 Astra (Ben Davis)](https://www.youtube.com/watch?v=lsEJcimkcTo) | 2026-12-23, **07:24:56** | 31:40 | Complements V22 on swarms, instructions, game polish and the pretraining block |

**V3 status:** ignored at your request on 2026-10-03, rather than queued for future subtitle processing. No recommendations from it are used. Your earlier clarification—that it was recorded before Sol 6.1 was released—is retained solely as source-registration history. The local transcription attempt was stopped and its temporary files removed on 2026-10-01.

**V4 recording context:** its precise recording time has not been verified. It explicitly discusses Sol **6.1**, and its description and on-screen model labels confirm that version. Its auto-caption text sometimes renders names incorrectly; the corrected names used here are supported by those labels. It was the governing source at the 3 October update.

**V6 recording context:** Theo says he filmed it overnight after testing Fable 5.2 from its release that morning, so it reflects about a day of use. Its title/description and captions establish Fable **5.2**, Opus **5.5**, and Sol **6.1**; the captions render Sol as “Soul” and Terra as “Tara”. Publication timestamp comes from YouTube metadata.

**V7 recording context:** Theo says he had used Fable 5.2 for about two days, heavily, and Opus 5.5 far more than any other model; his Fable views may change. Its description and captions establish Opus **5.5**, Fable **5.2**, and Sol **6.1**; the captions render Sol as “Soul”, Fable once as “Babel”, Opus twice as “OBS”, Addy Osmani as “Addiosmani”/“Addi”, and Opus 5.5 once as “5.55”. He calls V6 his “Fable 55 video”, a slip for 5.2. Publication timestamp comes from YouTube metadata. [V7, 20:53][v7-two-days]

**V8 recording context:** recorded before the new OpenAI model’s release; the hosts call it “Astra 6.2” and say the name may change. Codex now lists GPT-6.2 Astra (“most capable”) and GPT-6.2 Sol (“go-to coding”); V8 tests only the former. The captions render Opus as “Obus”, Fable 5.2 as “Fable 52”, Sol as “soul”, the council skill’s judges as “gestures” for “jesters”, and Codex as “codeex”. The two hosts are not labelled in the captions; attribution follows two independent passes that agreed on every claim used. Publication timestamp comes from YouTube metadata.

**V10 recording context:** published 19 November after GPT-6.2 Astra and GPT-6.2 Sol launched publicly and after OpenAI’s late early-access system-prompt tweak (which landed while Ben was at TwitchCon; he tested the public release on return). Reflects ~46 billion tokens on Astra overall plus a couple/several billion public tokens, alongside first hands-on GPT-6.2 Sol testing; does not mention or test Gemini 4 Neon (V9 is newer). The captions render Opus 5.5 as “Obus” / “Obus 55”, Fable 5.2 as “Fable 52”, Sol as “Soul” / “soul”, GPT as “GBT”, Claude as “claw” / “Cloud”, Anthropic as “Enthropic”, Codex as “codeex” / “codecs”, Claude Code as “cloud code”, Majora’s Mask as “Ajora’s Mask”, Bellwether as “Bellweather”, Grok Bot as “Grockbot”, Jev as “Jevved”, Ultrafast as “ultraast” / “ultra fast”, Extra High as “XH high”, and Infisical as “In physical” / “Infysical” / “Interle”. Publication timestamp comes from YouTube metadata.

**V9 recording context:** Theo says he tested Neon for about two days before filming and took extra time to be sure. Google announced Neon on 18 November. The captions render Argon as “Argan”, Opus 5.5 as “Opus 55”, Fable 5.2 as “Fable 52”, GPT-6.2 Astra as “62 Astra”, “Astro” and “Aster”, Antigravity as “anti-gravity”, Extra High as “XI” and “X high”, cache as “cash” and Theo as “Thea”; “56 soul to six Astra era” and “Muse Wonderful Fall” stay uncertain. Publication timestamp comes from YouTube metadata.

**V11 recording context:** published 5 December, about two weeks after V9; includes older threads (e.g., his ~40-day-old Opus 5.5 payload-reduction thread) alongside recent Neon TS Rust and T3 Code mobile-reopen runs. Full English auto-captions were read without inspecting video frames, so no silent on-screen effort settings are attributed. The captions render GPT-6.2 Sol as “GBD62 Soul”, Haiku 5.5 as “Haiku 55”, Opus 5.5 as “Opus 55”, Grok 4.7 as “Groc 47”, WASM as “wom” / “was wom”, cold launch as “coal launch”, OpenAI as “open eye”, cache as “cash”, and Jira tickets as “geo tickets”. Publication timestamp comes from YouTube metadata.

**V12 recording context:** published 8 December (`2026-12-08, 09:35:01` UTC from YouTube metadata). Full English auto-captions were read alongside inspected key video frames (Evalboard standings, 8-PR review, and D1 tables, plus T3 Code screenshots of PR #49448 and PR #48851), which visually confirm `4 Neon Extra` on Theo’s daily T3 Code build threads and exact numbers. The auto-captions render GPT-6.2 as “GPT62” / “62”, Sol as “Soul”, Codex as “codecs”, Antigravity as “anti-gravity”, Gemini 4 Neon as “Gemini for Neon”, and `AGENTS.md` as “agent MD”.

**V13 recording context:** published 9 December (`2026-12-09, 13:00:35` UTC from YouTube metadata). Only the English auto-captions were read; no frames were inspected. The captions render Argon as “Argan”, PR as “poll request”, bytes as “bites”, Claude as “cloud” and “claw”, Anthropic as “Enthropic” and Antigravity as “anti-gravity”.

**V5 recording context:** exact recording time is unverified. Its title/description and full captions establish Haiku **5.5**, Opus **5.5**, and Sol **6.1**. It incorporates updated benchmark data during the edited review. Publication timestamp comes from YouTube metadata; no earlier recording date is inferred. No effort setting is attributed to an uninspected on-screen session.

**V14 and V15 recording context.** Both describe pre-release access. UTC timestamps and durations come from YouTube metadata. The videos do not establish post-release quotas or independent replication. [V14, 04:36][v14-early] [V15, 06:06][v15-early]

**V16 recording context.** The joint recording covers early access. Theo could not ship Astra’s code publicly at the time. The duration and UTC publication time come from YouTube metadata. The hosts discuss Persistent and Ultra explicitly. The writing recommendation uses the existing Neon High setting as a starting point. [V16, 19:05][v16-early] [V16, 24:24][v16-ultra]

**V17 recording context.** The English captions cover a live demonstration. YouTube metadata supplies the publication time and duration. Theo guesses that Skydive uses Terra. He gives no confirmed version, model comparison or thinking level, so the choice of Astra for computer use comes from user preference. [V17, 15:45][v17-model]

**V18 recording context.** Theo filmed after trying Astra 6.3. The final board supersedes provisional placements. Review fallback order, the boundary between timed runs and long builds, and exact effort settings are workflow choices. [V18, 26:06][v18-final]

**V19 recording context.** Ben describes his own Astra 6.3 runs and a community animation example. The full English auto-captions and YouTube metadata establish the spoken recommendations, publication time and duration. I did not inspect video frames.

**V20 recording context.** I checked the English auto-captions, publication metadata and selected frames showing the benchmarks and PR sweep instructions. The PR count is Theo’s report. The chosen effort levels and review policy are local decisions.

**V21 recording context.** Launch-day review after early access. I read the full English auto-captions and YouTube metadata without inspecting frames. The captions drop decimal points and write “Astro” for Astra, “Nino” for Neon and “slap water” for his game Slopwater. Merging Astra’s fallback review role into the rules, the Opus effort for performance work and Sonnet 5.6 for titles are local decisions.

**V22 and V23 recording context.** Both were recorded around the Opus 5.6 release. I read the full English auto-captions and YouTube metadata without inspecting frames. The V22 captions do not name speakers, so attribution follows each host’s projects and the turn markers. The captions write “rattle” for the language of Theo’s ports. High for quick Astra edits, Opus for scroll effects and the Opus polish pass on games are local decisions based on these reports.

| Topic | Earlier advice | Current governing recommendation |
| --- | --- | --- |
| Daily coding and implementation | Opus, then Neon in V9–V13, then Astra High in V14–V20 | **Opus 5.6 / High**, with Astra High as the first fallback. Product plans stay with Astra. [V21, 40:34][v21-default] [V14, 09:28][v14-plan] |
| Quick edits and incidents while you wait | Opus High, grouped with daily coding in V21 | **Astra High**. [V22, 09:41][v22-quick] [V22, 08:29][v22-slow] |
| Skills and technical writing | V14 grouped writing under Astra. | **Neon High** for skills and technical guides. Astra High keeps creative planning. [V16, 17:28][v16-skills] [V16, 18:02][v16-technical] |
| Coordination | V16 favored Astra High as lead. | **Opus 5.6 / High** by default. For swarms, prefer the primary task’s model family for coordination and implementation. [V21, 40:34][v21-default] [V20, 11:08][v20-family] |
| Batch PR review | V18 covered individual reviews. | Rank benefit and risk separately. Keep existing reviewer routes, per-PR limits and merge permissions. [V20, 15:52][v20-risk] |
| Sustained execution | V15–V16 covered timed runs and early stops. | Plan on **Astra High**. Use **Persistent** when supported for explicitly requested timed work without a more specific route. Recheck progress after compaction. [V15, 07:53][v15-budget] [V16, 22:00][v16-stop] [V19, 16:51][v19-high-to-persistent] |
| Opus thinking level | Earlier guide inferred Medium/High; V4: Ben’s Extra High. | **High**, Theo’s explicit everyday setting. Medium for bounded lookups (suggested); Extra High for check-heavy work; never Low or Max. V21 confirms this for 5.6. [V21, 37:04][v21-high] [V7, 07:48][v7-high] [V7, 13:10][v7-xhigh] |
| Investigation | Sol, then Opus High from V7, then Astra High from V14 | **Opus 5.6 / High**, with Astra High as fallback. [V21, 40:34][v21-default] |
| Review assistant | V12–V17 used Opus for GPT and Gemini work. | **Neon Extra High** reviews GPT and Claude work. **Opus High** reviews Gemini work and backs up Neon for GPT work. **Astra High** backs up Neon for Claude work, which had no fallback before V21. Retain the V12 scope and evidence checks. [V18, 23:19][v18-review] [V21, 12:37][v21-astra-review] [V12, 10:03][v12-stop-reviews] |
| Bulk analysis | Haiku Medium in V7–V17 | Reuse tools or ask Opus High to automate the batch. [V18, 17:05][v18-bulk] |
| Anthropic-only lineup | Opus and Fable with Haiku workers | Opus and Fable. Sonnet Low is a suggested setting for thread titles alone. [V18, 27:13][v18-pair] [V18, 16:26][v18-sonnet] |
| Long ports and rewrites | Astra High in V14, Opus 5.5 High in V18 | **Opus 5.6 / High**, now the same route as other building. [V21, 38:34][v21-best] [V18, 25:19][v18-opus] |
| Hardware and CAD | Ben demonstrated GPT-6.2 Astra in V10. | **GPT-6.3 Astra** by version policy. Fable can polish. V16 revisits an earlier 6.2 CAD failure. [V16, 1:07:43][v16-frame] [V10, 06:59][v10-robot-astra] |
| Visual exploration | Fable 5.2 from V7 | **GPT-6.3 Astra / High** first. Fable remains an alternative when ideas converge. [V14, 08:11][v14-svg] [V15, 17:03][v15-variants] |
| Pages built around scroll effects | Astra High with other visual work | **Opus 5.6 / High**. [V22, 1:02:55][v22-scroll] |
| Routine and demanding computer use | Sol handled routine tasks and Astra handled demanding ones. [V10, 19:04][v10-sol-cu] [V10, 14:04][v10-cu] | **GPT-6.3 Astra / High** for both by user preference. Keep the [task fallbacks](../skills/ai-workflow/SKILL.md#when-a-model-is-unavailable). |
| Very fast execution | Ben used Sol 6.2 on Ultrafast for quick desktop tasks. [V10, 19:04][v10-sol-cu] | Use Standard service for Astra High. Faster service tiers do not change the thinking level. [V14, 07:09][v14-default] [V4, 16:25][v4-ultrafast] |
| Advisor for stuck runs and hard problems | V6: Fable 5.2 / High when two attempts fail or a run circles one decision. | **Fable 5.2 / High**, also when work keeps circling before it ships: it audits and says what actually remains and directs the builder to implement (V8, Neon in V9 Astra in V14 and Opus in V21); any fix it makes itself gets its checks run (V7: switch the stuck thread to Fable); larger builds go back to the original model. [V8, 34:55][v8-oracle] [V8, 34:14][v8-unverified] [V6, 36:43][v6-mcp] [V7, 39:35][v7-merge-audit] [V7, 41:21][v7-ship] |
| Fable version and effort | V1: Fable 5.1 / High for attractive marketing pages. | **Fable 5.2**: High by default, Extra High for the hardest problems, never Max. Fable 5.2 replaces 5.1 and needs the design skill for visual work. [V6, 12:10][v6-max] [V7, 08:17][v7-max] [V6, 32:54][v6-slop] |
| Role of the advisor | V7 and V8 used Fable to direct Opus. | Ask Fable for a different direction if stuck. Verify its answer and let the original builder implement it. [V8, 34:55][v8-oracle] |
| Long-running Neon work | V9 found strong focus. | Give Neon an exact goal, keep side tasks separate and recommend `/goal` to avoid early stopping. [V11, 12:15][v11-goal] [V13, 07:13][v13-clean-context] |
| Neon review-loop agreeableness and anti-bloat guardrails (V12) | V11 handled long-run early stopping; V8–V11 treated any concurrency bug on any path as `should`. | **Explicitly require Neon to push back on speculative review comments and hold scope (V12):** keep round caps (3/5) and stop-and-escalate rules in the review skill and directly in the builder’s brief when a builder runs its own review loop (Antigravity ignores global `AGENTS.md`), count only concrete, reachable security/concurrency bugs with realistic trigger paths as `should` (speculative races stay `nit`), and stop/escalate to Fable 5.2 (`Get unstuck`) or the user if review rounds substantially bloat the diff or keep flagging review-added machinery. [V12, 04:24][v12-neon-agreeable] [V12, 05:43][v12-bailout] [V12, 05:57][v12-agents-md] [V12, 07:20][v12-61k-detail] |
| Performance | Neon Extra High from V9 to V20 | **Opus 5.6 / High** measures, explores, splits and verifies the wins. Neon Extra High is the fallback. Ask Fable for help if the split falls short. [V21, 16:32][v21-perf] [V13, 12:16][v13-split] |
| Large code reductions | Grouped with performance until V21 | **Neon Extra High**, confirmed narrowly by our [own test](#local-test-code-reduction). [V14, 20:39][v14-neon] |
| Subscription and quota fallbacks | The December 8 order predates Astra 6.3. | Use the [skill’s task-specific fallbacks](../skills/ai-workflow/SKILL.md#when-a-model-is-unavailable). Cross-family review blocks if no eligible reviewer remains. |
| Claude models from Antigravity / `agy` | `ai-workflow` had no Antigravity column outside T3 Code and did not state provider priority when Antigravity also exposes Anthropic models. | **Prefer Claude (`claudeAgent` in T3 Code; `claude -p` outside it) over Anthropic models via Antigravity/`agy` (7 Dec):** use Antigravity/`agy`’s Anthropic models (capped at `thought_level: "high"` on `antigravity`) only as a fallback when Claude is unavailable, missing that model, or out of quota, before falling back to another model family. |
| Sponsored recommendations | Earlier guide retained them separately. | **Excluded from consideration and skill guidance** by user clarification, 2026-10-03. |

V2’s benchmark evidence has limits: Theo says some runs were misconfigured, Medium was initially missing, Max was incomplete with some results filled from Extra High, and some hardware-dependent tasks were excluded. Keep those observations subordinate to his practical experience and demonstrated results; they do not prove that one model or effort level always wins. [V2, 03:38][v2-bench-effort] [V2, 08:46][v2-terminal]

Official documentation in this guide verifies settings and terminology. It is kept separate from the video-based preferences and does not silently replace them with a provider's model ranking.

### Local test: code reduction

**23 December 2026.** No video since V14 compares models on source reduction, so we ran one test on `ani-hop`, a compact Rust terminal app with about 11,000 lines of production code and 283 tests. Each model got the same brief: cut at least 25% of the production tokens without changing behavior or tests, within 75 minutes. A script counted tokens without comments, formatting or tests. Fable 5.2 High then reviewed each result without knowing the author.

| Model | Tokens | Code lines | Time | Behavior differences | Maintainability, per Fable |
| --- | --- | --- | --- | --- | --- |
| **Gemini 4 Neon / Extra High** | **-5.6%** | -2.3% | 46 min | 9 nits | About equal |
| **GPT-6.3 Astra / High** | -4.3% | -3.5% | 26 min | 2 nits | Slightly easier |
| **Opus 5.6 / High** | -4.0% | **-7.3%** | 21 min | 5 nits | Easier overall |

- **All three passed every check and stopped honestly far below the target.** They gave the same reason: the code was already compact.
- **Neon cut the most and needed the most cleanup.** It dropped comments that explained why, replaced compiler-checked matches with tables indexed by position, and added a crash on a malformed extra argument.
- **The route stays with Neon.** Its lead is small here, while V14 showed a wide gap on a larger target. Opus is a sound choice when readability matters more than size.
- **Limits:** one run per model on one compact project. A bloated codebase may rank them differently.

## Updating this guide with more videos

1. Read the new video's transcript and verify its publication date/time.
2. Add it to the source table, preserving publication order even when an older video arrives later.
3. Extract the creator's hands-on model/task recommendations, demonstrated outcomes, and any explicitly recommended thinking levels, with timestamps. Record whether a claim comes from direct experience, someone else's reported opinion, a benchmark, or an inference.
4. For conflicting recommendations on the same generation and task, **prefer Theo over Ben**. Within each creator’s reports use the newest applicable evidence. Retain Ben’s complementary findings and respect user exclusions.
5. Preserve useful older recommendations only when they remain compatible. Record replacements in the change table.
6. Prioritize Theo's and Ben Davis's experience over benchmark intelligence rankings. Keep inferred starting settings visibly separate from explicit video claims, and keep price information outside this guide.
7. Record known recording context and distinguish exact model versions before deciding whether later-published advice supersedes an earlier recommendation.
8. Preserve all non-sponsored model, thinking-level, task, and workflow recommendations. Put coding, planning, technical research, websites, UI, frontend interactions, and animations first in the practical chooser; do not filter out the other recommendations. Mark gaps rather than inventing an experience-based recommendation.
9. Exclude sponsor-segment endorsements, demonstrations, and claims from consideration. Record only the exclusion if useful for source coverage.
10. If a supplied source lacks YouTube subtitles, report that gap; wait for subtitles unless the user authorizes another transcription method. An ignored video stays excluded until the user explicitly reactivates it.
11. Carry only the resulting rules into the `ai-workflow` skill, each with a short reason. Keep creator names, videos, evals and anecdotes out of the skill, because it is used out of context; the evidence stays in this guide.
12. Check the newest released version of each active model in `orchestrator_capabilities`, `~/.codex/models_cache.json` and Anthropic’s model list. Update the skill and current recommendations only within the same model name even when no video tests the newer version. Keep historical versions in source notes and retired models out of routing.

Initial entry: **2026-09-29 — V1 and V2 incorporated; V2 governs conflicting recommendations.**

Preference update: **2026-09-29 — coding given priority; Theo and Ben Davis's hands-on experience ranked above intelligence benchmarks; planning and frontend/animation workflows added, with inferred recommendations labelled.**

Coverage clarification: **2026-09-29 — priority affects presentation, not retention; broader recommendations and superseded source advice kept alongside the current chooser.**

Source registration: **2026-10-01 — V3 registered with publication metadata and the user's pre-Sol-6.1 recording clarification; processing deferred at the user's request until YouTube subtitles are available. No V3 recommendations incorporated.**

Source and preference update: **2026-10-03 — V4 fully incorporated; original source priority (replaced 12 December); Sol 6.1 general default and Opus Extra High specialist workflow. V3 ignored. Sponsor segments excluded from current recommendations, including V1/V2.**

Scope clarification: **2026-10-03 — general questions and non-coding starting settings added as practical extensions, with their evidence limits explicit. The skill also covers general model selection and model choices for subagents and research; the portfolio keeps its development-focused summary.**

Source update: **2026-10-09 — V5 fully incorporated. Newer Theo coding advice supersedes V4’s Sol-first coding default: Opus builds, Sol audits, Haiku handles bounded supporting work. Opus Extra High remains Ben’s compatible explicit setting; Haiku/Sol levels are suggested. Provider/community examples and failed trials are retained with attribution. V5 sponsorship excluded. Portfolio content is a separate snapshot and was not edited in this video update.**

Source update: **2026-11-11 — V6 incorporated. Fable 5.2 / High joins as a read-only advisor for stuck runs and hard, open-ended problems; never Max. The V5 coding trio stands, and V6’s analysis eval reaffirms Sol for investigation and review. Fable 5.2 replaces 5.1 in the optional visual comparison. V6 sponsorship excluded. The ai-workflow skill, the user-wide AGENTS.md, and the portfolio’s AI table gained the advisor row.**

Source update: **2026-11-14 — V7 incorporated. Real-world coding uses Opus 5.5 and Fable 5.2: Opus 5.5 / High (Theo’s explicit setting, superseding Ben’s Extra High default) investigates, leads, orchestrates, and builds; Extra High for check-heavy work; Medium for bounded lookups (suggested). Fable 5.2 / High takes unprovable work (taste, visual direction, novel options) and advises when a run is stuck or work keeps circling before it ships. Sol 6.1 / High stays the cross-family reviewer, steered against scope growth per Theo’s sol-loop. Haiku 5.5 is limited to bulk analysis and does not write code; Sonnet leaves the picker. Computer-use rows unchanged. Addy Osmani’s claude.dev guide recorded as provider guidance. The linked cost-per-task charts rendered no readable data and prices stay out. V7 sponsorship excluded.**

Source update: **2026-11-18 — V8 incorporated. GPT-6.2 Astra / High (suggested level) replaces Sol 6.1 as the cross-family reviewer on Theo’s evals, with plain-English findings and Opus restating unreadable reports. Fable 5.2 becomes the oracle that directs Opus, and any change it makes itself gets its checks run, after Theo found it calling PRs done untested. Ben’s “Opus most of the time, Fable as the atomic bomb” and Fable’s restraint as a final loop reviewer recorded. Gemini 4 Carbon recorded as a logged second opinion only. GPT-6.2 Sol is untested by any video. Computer-use rows unchanged. V8 sponsorship excluded. The ai-workflow skill and the user-wide AGENTS.md follow; the portfolio’s review row still names Sol 6.1.**

Preference update: **2026-11-18 — standing rule: every update names the newest version of each model (step 12). GPT-6.2 Sol replaces GPT-6.1 Sol in all current recommendations, including general questions, Blender assets, visualizations and explanations. The guide now lives in the rstack repository as `docs/model-guide.md`.**

Preference update: **2026-11-18 — at your request, computer use moves to the current OpenAI models: GPT-6.2 Sol for routine tasks, GPT-6.2 Astra for heavy ones. No video tests either for computer use. The skill pins model versions and falls back to the newest same-family model when a pinned one is missing or rejected.**

Source update: **2026-11-20 — V9 incorporated. Gemini 4 Neon / Extra High (suggested) becomes the builder, and Neon / High (suggested) writes plans and proposals for people; Opus 5.5 / High keeps investigation, because Neon states claims about a codebase unchecked, and builds whenever Neon is unavailable. Fable 5.2, GPT-6.2 Astra, Haiku and the computer-use rows are unchanged; Astra also reviews PRs Neon opens. T3 Code’s Antigravity provider now lists Neon (`gemini-4-neon`, option `thought_level`), with Opus as fallback when Neon cannot be reached. V9 sponsorship excluded. The ai-workflow skill and the portfolio’s AI table follow.**

Source update: **2026-11-23 — V10 incorporated (published 2026-11-19, slotted between V8 and V9 in publication order). Ben Davis’s post-release GPT-6.2 Astra and first GPT-6.2 Sol review confirms GPT-6.2 Astra as a ruthless reviewer (including gating a Fable/Opus build loop) and states its computer use is exceptional, reports hands-on GPT-6.2 Sol use (including on Ultrafast) for quick Codex desktop and computer-use tasks, adds a physical hardware/CAD chooser row backed by Ben’s robot and pocket-recorder builds (with Fable polishing), and confirms Astra stays unpleasant to work with and lazy unless orchestrated even after OpenAI’s late early-access system-prompt tweak. Because V10 predates V9 and does not test Neon, V9’s Neon routes stand. V10 sponsorship (Infisical) excluded.**

Preference update: **2026-11-23 — no ChatGPT subscription fallbacks added across the guide and `ai-workflow` skill. When no Astra or Sol model is available (Codex listing only `gpt-6-luna` does not satisfy either): cross-family review falls back to Opus 5.5 / High for Gemini or GPT PRs and Gemini 4 Neon / Extra High for Claude PRs (with claims verified against the code; blocked if Neon is also unavailable); routine computer use falls back to Gemini 4 Neon / High and heavy computer use to Gemini 4 Neon / Extra High (both falling back to Opus 5.5 / High if Neon is unavailable); non-coding guide rows fall back to Opus 5.5 / Neon / Fable as evidenced per task.**

Source update: **2026-12-06 — V11 incorporated (Theo, “Your prompts should feel delusional”, published 2026-12-05). Leaves V9’s primary routes intact while reinforcing Gemini 4 Neon as the first choice for bold performance work (TS Rust and T3 Code mobile reopen) and Haiku 5.5 swarms for bulk classification (test-suite purge). Adds two workflow refinements: Gemini tends to stop early on long runs so `/goal` (or an explicit benchmark and stopping criterion) helps most with Neon (Anthropic needs it less; OpenAI still falls apart past ~1 hour), and an unmergeable Neon exploratory spike (+36k LOC) can be distilled by Fable 5.2 (or its fallback) into small mergeable PRs (~300 LOC) once the exact target symptom is benchmarked. Current model versions verified unchanged across `orchestrator_capabilities`, `~/.codex/models_cache.json`, and Anthropic/Google/OpenAI releases. V11 sponsorship (Blacksmith) excluded.**

Preference update: **2026-12-06 — complete subscription/quota fallbacks added for Fable 5.2, Opus 5.5, and Haiku 5.5 across the guide and `ai-workflow` skill (alongside the existing Neon and ChatGPT fallbacks) so every row works cleanly as subscriptions and quotas change month to month, including setups with a larger Gemini plan, limited Anthropic/Opus access without Fable, and no GPT access. Cross-family review remains strictly cross-family and blocks if no other family is available.**

Preference update: **2026-12-07 — when running in Antigravity or `agy`, Claude models (Opus 5.5, Fable 5.2, Haiku 5.5) prefer Claude (`claudeAgent` in T3 Code; `claude -p` outside it) over Anthropic models exposed via Antigravity/`agy`. Antigravity/`agy`’s Anthropic models serve only as a fallback when `claudeAgent`/`claude` is unavailable, missing that model, or out of quota (telling the user in chat), before falling back to another model family. Added a `From Antigravity (`agy`)` column to `ai-workflow`’s `Elsewhere` table. Current model versions verified unchanged across `orchestrator_capabilities` and `~/.codex/models_cache.json`.**

Source update: **2026-12-08: V12 incorporated (Theo, “Stop Trusting Gpt 6.2”, published 2026-12-08). Removes GPT-6.2 Astra and GPT-6.2 Sol from `Review code`, cross-family PR review, and review councils, promoting Opus 5.5 at High (Gemini/GPT PRs) and Gemini 4 Neon at Extra High (Claude PRs, verified `file:line` claims) to the primary cross-review routes while keeping GPT-6.2 Sol/Astra on their untested-by-V12 computer-use and hardware/CAD rows. Adds Neon’s overly-agreeable review-loop failure mode, tightens the high-risk concurrency/security severity rule to concrete, reachable triggers rather than speculative races, adds a diff/test-bloat circuit breaker and explicit autonomous-run round-cap enforcement in `ai-workflow`, and notes Antigravity’s global `AGENTS.md` loading caveat plus `4 Neon Extra` visual confirmation. Julius’s reported rollback to GPT-6.1 Sol is recorded in `model-guide.md` as second-hand context without adopting an older-version exception. V12 sponsorship (WorkOS, including the Opus MCP-auth tweet lead-in) excluded. Current model versions verified via `orchestrator_capabilities` and `~/.codex/models_cache.json`. `portfolio-next/src/content/portfolio.ts` was not edited in this update.**

**12 December 2026.** V14 and V15 incorporated with Theo first. Verified model names and settings against T3 Code, the local Codex model cache and the [Claude model list](https://platform.claude.com/docs/en/models/overview). Astra 6.3 takes daily engineering and design. Neon keeps optimization and large reductions. Independent review stays with Opus and Neon.

**13 December 2026.** V16 adds Neon High for skills and technical writing, Astra High for coordination, explicit deadlines for Persistent, recovery after compaction, early scope checks and recorded visual feedback. Checked the local Codex and T3 Code catalogs and the [Claude model list](https://platform.claude.com/docs/en/models/overview).

**15 December 2026.** V17 adds guidance on prioritizing work within a time limit and protecting private windows during screen sharing. Separately, the user retired Sol from all active routes and chose Astra 6.3 High for computer use.

**16 December 2026.** V18 changes GPT review, long builds, batch automation and thread titles. Checked T3 Code, the local Codex catalog and the [Claude model list](https://platform.claude.com/docs/en/models/overview).

**17 December 2026.** V19 adds planning on High before timed Persistent runs, side chats, recovery and recorded feedback. Theo’s routes remain in place. Checked T3 Code, the local Codex catalog and the [Claude model list](https://platform.claude.com/docs/en/models/overview).

**19 December 2026.** V20 adds swarm selection and batch PR evaluation. Checked T3 Code, the local Codex catalog and the [Claude model list](https://platform.claude.com/docs/en/models/overview).

[v1-opening]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=0s
[v1-sponsor]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=92s
[v1-old-models]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=213s
[v1-office]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=264s
[v1-haiku]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=306s
[v1-writing]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=417s
[v1-efficiency]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=465s
[v1-max]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=685s
[v1-sol6]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=900s
[v1-effort]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=984s
[v1-speed]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1050s
[v1-design-demo]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1134s
[v1-design]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1212s
[v1-main-choice]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1264s
[v1-sonnet-role]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1304s
[v1-astra-analysis]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1348s
[v1-sonnet-research]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1453s
[v1-game]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1624s
[v1-delegation]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1802s
[v1-office-inference]: https://www.youtube.com/watch?v=8WbW_n95wc4&t=1854s
[v2-opening]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=4s
[v2-sponsor]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=96s
[v2-bench-effort]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=218s
[v2-terminal]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=526s
[v2-peaks]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=670s
[v2-computer]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=682s
[v2-ben]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=719s
[v2-computer-default]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=755s
[v2-audits]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=788s
[v2-audit-results]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=804s
[v2-improvements]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=844s
[v2-model-assessment]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=941s
[v2-rewrites]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=951s
[v2-astra]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1001s
[v2-scoped]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1108s
[v2-low]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1267s
[v2-investigate]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1294s
[v2-router]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1173s
[v2-game-ui]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1338s
[v2-ui]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1474s
[v2-blender]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1499s
[v2-game-handoff]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1531s
[v2-future]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1538s
[v2-testing-scope]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1566s
[v2-regressions]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1583s
[v2-tandem]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1671s
[v2-cleanup]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1726s
[v2-sonnet]: https://www.youtube.com/watch?v=vu8X3YroB-w&t=1766s
[sol-docs]: https://developers.openai.com/api/docs/models/gpt-6.1-sol
[effort-docs]: https://platform.claude.com/docs/en/build-with-claude/effort
[thinking-docs]: https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost
[fable-docs]: https://platform.claude.com/docs/en/models/fable-5-1/overview
[sonnet-docs]: https://www.anthropic.com/claude-sonnet-5-5
[web-docs]: https://developers.openai.com/api/docs/guides/tools-web-search
[research-docs]: https://developers.openai.com/api/docs/guides/deep-research
[v4-opening]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=0s
[v4-version]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=46s
[v4-benchmarks]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=104s
[v4-sol]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=133s
[v4-opus]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=151s
[v4-game]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=191s
[v4-opus-limits]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=239s
[v4-sponsor]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=282s
[v4-selection]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=374s
[v4-communication]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=412s
[v4-sol-communication]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=505s
[v4-intent]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=548s
[v4-gpt-choices]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=577s
[v4-game-intent]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=612s
[v4-refactor]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=635s
[v4-complexity]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=662s
[v4-astra]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=705s
[v4-visualize]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=781s
[v4-capability]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=813s
[v4-efficiency]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=849s
[v4-accounting]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=917s
[v4-ultrafast]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=985s
[v4-roadmap]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=999s
[v4-effort]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1047s
[v4-limits]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1061s
[v4-harness]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1093s
[v4-portability]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1119s
[v4-workhorse]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1171s
[v4-default]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1190s
[v4-telemetry]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1212s
[v4-competition]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1263s
[v4-final]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=1310s
[siwc-docs]: https://developers.openai.com/siwc
[ultrafast-docs]: https://developers.openai.com/api/docs/guides/ultrafast-mode
[v4-medium-visible]: https://www.youtube.com/watch?v=UUsb_AbMG9w&t=835s
[v5-old-haiku]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=16s
[v5-sponsor]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=136s
[v5-provider]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=240s
[v5-context]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=398s
[v5-compaction]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=509s
[v5-computer]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=584s
[v5-no-reasoning]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=620s
[v5-classification]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=669s
[v5-speed]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=689s
[v5-benchmark-limits]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=798s
[v5-max]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=904s
[v5-value-lineup]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1025s
[v5-mimo]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1040s
[v5-cache-update]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1157s
[v5-access]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1184s
[v5-sdk]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1269s
[v5-subagents]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1320s
[v5-egg-demo]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1341s
[v5-attempts]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1405s
[v5-delegation-change]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1440s
[v5-video]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1464s
[v5-design]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1524s
[v5-design-limits]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1627s
[v5-pr-trial]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1659s
[v5-game]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1699s
[v5-game-context]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1810s
[v5-audit-failure]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1842s
[v5-coding]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1891s
[v5-candidates]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=1978s
[v5-research]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2000s
[v5-rate-limit]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2028s
[v5-orchestration]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2105s
[v5-lead-choice]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2167s
[v5-anthropic-pairing]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2251s
[v5-audit]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2308s
[v5-final-pairing]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2347s
[v5-final-chart]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2400s
[v5-small-verdict]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2414s
[v5-future]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2426s
[v5-ecosystem]: https://www.youtube.com/watch?v=38_6C0dkKmU&t=2455s
[haiku-overview]: https://platform.claude.com/docs/en/models/haiku-5-5/overview
[haiku-prompting]: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5
[haiku-migration]: https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide
[jev-docs]: https://typesafe.ai/blog/introducing-system-one-models-and-jev
[mimo-docs]: https://mimo.mi.com/docs/en-US/news/latest/v2-6
[v6-sponsor]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=110s
[v6-mythos]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=266s
[v6-fast-mode]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=351s
[v6-when-to-use]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=412s
[v6-anthropic-guidance]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=422s
[v6-advisor]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=433s
[v6-daily-driver]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=463s
[v6-evals]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=586s
[v6-wise-owl]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=617s
[v6-xhigh]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=689s
[v6-max-intro]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=714s
[v6-max]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=730s
[v6-cad]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=786s
[v6-analysis-leaps]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1049s
[v6-timeline]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1060s
[v6-zdr]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1069s
[v6-analysis]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1212s
[v6-t3-analysis]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1247s
[v6-review]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1272s
[v6-ready]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1298s
[v6-nitpicks]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1306s
[v6-redesign]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1358s
[v6-subscription]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1394s
[v6-limit]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1421s
[v6-speed]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1698s
[v6-design-skill]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1941s
[v6-slop]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=1974s
[v6-in-loop]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2007s
[v6-spiral]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2036s
[v6-eyebrow]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2052s
[v6-agents-md]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2062s
[v6-prose]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2068s
[v6-terra]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2130s
[v6-mcp]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2203s
[v6-pushback]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2281s
[v6-safe-mode]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2302s
[v6-autonomy]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2326s
[v6-opus-audit]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2392s
[v6-diagram]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2456s
[v6-combination]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2646s
[v6-coherent]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2729s
[v6-verdict]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2802s
[v6-future]: https://www.youtube.com/watch?v=yh5IAUow4Hc&t=2808s
[v7-opening]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=43s
[v7-only-two]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=69s
[v7-sponsor]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=92s
[v7-subscription]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=170s
[v7-sub-chart]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=216s
[v7-opus-medium-sol]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=293s
[v7-two-matter]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=314s
[v7-nuance]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=332s
[v7-addy]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=357s
[v7-fable-misses]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=416s
[v7-opus-effort]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=444s
[v7-high]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=468s
[v7-max]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=497s
[v7-overthinking]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=520s
[v7-high-balance]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=540s
[v7-medium-bolder]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=561s
[v7-sonnet]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=583s
[v7-sonnet-spec]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=605s
[v7-sonnet-picker]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=658s
[v7-haiku]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=678s
[v7-fable-when]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=700s
[v7-haiku-code]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=700s
[v7-past-high]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=724s
[v7-xhigh]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=790s
[v7-logs]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=814s
[v7-stones]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=839s
[v7-opus-checks]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=865s
[v7-addy-table]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=888s
[v7-orchestration]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=933s
[v7-migrations]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=955s
[v7-api-cost]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=977s
[v7-fable-limit]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1001s
[v7-speed-opus]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1095s
[v7-speed]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1152s
[v7-not-relevant]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1207s
[v7-fable51]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1230s
[v7-two-days]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1253s
[v7-teachers-pet]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1274s
[v7-bloat]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1299s
[v7-sol-coherence]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1345s
[v7-coherence]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1372s
[v7-opus-summary]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1396s
[v7-prompt-tip]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1423s
[v7-prompt-caveat]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1445s
[v7-stoner]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1555s
[v7-read-test]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1602s
[v7-lazy]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1632s
[v7-t3-perf]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1659s
[v7-opus-repro]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1706s
[v7-fable-verify]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1777s
[v7-fable-env]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1819s
[v7-stop]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1841s
[v7-sol-loop]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1866s
[v7-allan-brad]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1887s
[v7-when-to-call]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=1950s
[v7-nervous]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2060s
[v7-provable]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2127s
[v7-provable-split]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2151s
[v7-unprovable]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2175s
[v7-challenge]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2198s
[v7-opus-first]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2220s
[v7-rerun]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2244s
[v7-regress-mean]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2269s
[v7-variety]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2291s
[v7-options]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2314s
[v7-merge]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2335s
[v7-let-slide]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2354s
[v7-merge-audit]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2375s
[v7-review-evals]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2395s
[v7-eval-audit]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2417s
[v7-good-to-merge]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2441s
[v7-ship]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2481s
[v7-switch]: https://www.youtube.com/watch?v=XtykeVoSmP8&t=2505s
[v8-atomic]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2571s
[v8-unverified]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2054s
[v8-oracle]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2095s
[v8-astra-bench]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3049s
[v8-last-ten]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2592s
[v8-cloudflare]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1971s
[v8-fable-opus]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3633s
[v8-translate]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3092s
[v8-review-only]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3462s
[v8-reviewer-swap]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2176s
[v8-recall]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2506s
[v8-restraint]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2633s
[v8-speed]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1606s
[v8-fable-slow]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=398s
[v8-questions]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3115s
[v8-surface]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3176s
[v8-workhorse]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3981s
[v8-last-gen]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4021s
[v8-carbon-fix]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=418s
[v8-carbon-security]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=520s
[v8-council-tool]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=684s
[v8-complement]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1299s
[v8-zdr]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3441s
[v8-greatest]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4288s
[v8-fable-daily]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1951s
[v8-dictionary]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2034s
[v8-edges]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2116s
[v8-measure]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2136s
[v8-council]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2653s
[v8-astra-override]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2674s
[v8-evals]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2401s
[v8-design-review]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2422s
[v8-eval-set]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2465s
[v8-findings]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2527s
[v8-panel]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3835s
[v8-game-loop]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1909s
[v8-game-live]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3567s
[v8-gpt-slop]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2197s
[v8-rebuild]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2238s
[v8-ben-subs]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=84s
[v8-fable-points]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1380s
[v8-burn]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1566s
[v8-tier-swap]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=1646s
[v8-astra-sweeps]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3070s
[v8-no-other-use]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4144s
[v8-handoff]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3238s
[v8-opus-explains]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3320s
[v8-terra]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3361s
[v8-formatting]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3381s
[v8-ben-astra]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2822s
[v8-spec]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=2987s
[v8-freeze]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3029s
[v8-tenth]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3401s
[v8-tsrust]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3504s
[v8-robot]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=3775s
[v8-human-loop]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4165s
[v8-log-only]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4062s
[v8-ultrafast]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4124s
[v8-carbon-tier]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=746s
[v8-carbon]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=209s
[v8-carbon-cache]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=358s
[v8-reroute]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=478s
[v8-carbon-daily]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=602s
[v8-ram]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4348s
[v8-ram-cost]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4410s
[v8-check]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=4431s
[v8-sponsor]: https://www.youtube.com/watch?v=3nXqsK1xVU8&t=127s
[v9-bench]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=14s
[v9-favorite]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=53s
[v9-competitor]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=72s
[v9-sponsor]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=130s
[v9-openai]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=244s
[v9-announce]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=259s
[v9-steer]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=276s
[v9-pleasant]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=285s
[v9-coherency-gap]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=357s
[v9-computer]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=387s
[v9-cua]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=396s
[v9-ttft]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=450s
[v9-disk]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=469s
[v9-disk-cause]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=488s
[v9-readable]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=523s
[v9-readme]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=580s
[v9-em-dash]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=611s
[v9-t3]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=618s
[v9-lakebed]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=639s
[v9-switch]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=671s
[v9-setup]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=687s
[v9-setup-done]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=710s
[v9-trust]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=757s
[v9-viz]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=772s
[v9-viz-diag]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=812s
[v9-skills]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=872s
[v9-landing]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=915s
[v9-council]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=923s
[v9-contender]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=930s
[v9-coherence-def]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=979s
[v9-more-coherent]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1021s
[v9-capable]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1032s
[v9-tsrust-astra]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1076s
[v9-tsrust-opus]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1120s
[v9-tsrust]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1134s
[v9-tsrust-days]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1196s
[v9-press]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1255s
[v9-plan-prompt]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1280s
[v9-style]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1329s
[v9-plan-page]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1351s
[v9-hallucinate]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1407s
[v9-bench-faith]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1428s
[v9-13th]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1439s
[v9-verify]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1452s
[v9-review]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1465s
[v9-aggregate]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1488s
[v9-3d]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1518s
[v9-3d-xhigh]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1541s
[v9-origin]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1636s
[v9-rushed]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1689s
[v9-instant]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1718s
[v9-antigravity]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1827s
[v9-t3-only]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1833s
[v9-best-code]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1849s
[v9-frontier]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1881s
[v9-new-favorite]: https://www.youtube.com/watch?v=HQlk9RGx2dk&t=1926s
[neon-blog]: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
[neon-levels]: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-neon
[neon-antigravity]: https://antigravity.google/blog/gemini-4-neon-in-google-antigravity/
[neon-api]: https://aistudio.google.com/docs/models/gemini-4-neon
[neon-card]: https://deepmind.google/models/model-cards/gemini-4-neon/
[claude-dev-models]: https://claude.dev/blog/which-claude-model-should-you-build-with/
[tstack-sol-loop]: https://github.com/t3dotgg/tstack/blob/main/skills/sol-loop/SKILL.md
[v10-tokens]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=11s
[v10-mixed]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=42s
[v10-suck]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=56s
[v10-dethrone]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=81s
[v10-dungeon]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=116s
[v10-audio]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=145s
[v10-gpt-flavor]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=159s
[v10-fps]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=178s
[v10-fps-claude]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=215s
[v10-among-us]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=235s
[v10-viewer]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=248s
[v10-robot]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=263s
[v10-sponsor]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=282s
[v10-robot-astra]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=419s
[v10-grokbot]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=455s
[v10-jev]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=495s
[v10-lego]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=538s
[v10-sessions]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=618s
[v10-two-hours]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=647s
[v10-jargon]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=667s
[v10-surface]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=693s
[v10-guardrails]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=739s
[v10-taste]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=766s
[v10-bells]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=789s
[v10-palette]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=816s
[v10-cu]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=844s
[v10-xhigh-claim]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=853s
[v10-fast-tiers]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=864s
[v10-price-match]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=878s
[v10-recorder]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=897s
[v10-proactive]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=958s
[v10-android]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=970s
[v10-android-lazy]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1000s
[v10-opus-orch]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1014s
[v10-babysit]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1032s
[v10-review]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1044s
[v10-loop]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1053s
[v10-gate]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1075s
[v10-overall]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1109s
[v10-not-opus]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1116s
[v10-sol]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1128s
[v10-sol-gap]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1135s
[v10-sol-cu]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1144s
[v10-sol-review]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1158s
[v10-limits]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1162s
[v10-max-subagents]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1180s
[v10-sysprompt]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1245s
[v10-public-fix]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1258s
[v10-still-unpleasant]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1270s
[v10-v8-ref]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1311s
[v10-fourth-sub]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1353s
[v10-leaps]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1369s
[v10-competition]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1423s
[v10-worth-using]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1462s
[v10-hardware-dep]: https://www.youtube.com/watch?v=u4IoG2dhNkQ&t=1477s
[v11-opening]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=0s
[v11-tweet]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=29s
[v11-psychosis]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=51s
[v11-sponsor]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=85s
[v11-test-purge]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=221s
[v11-haiku-swarm]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=280s
[v11-deleted]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=319s
[v11-verify]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=353s
[v11-verify-prompt]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=395s
[v11-evals]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=425s
[v11-payload]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=489s
[v11-tsrust-models]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=673s
[v11-neon-perf]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=688s
[v11-goal]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=735s
[v11-tsrust-results]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=799s
[v11-mobile-reopen]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=853s
[v11-fable-bench]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=958s
[v11-measure]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=972s
[v11-spike-size]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=989s
[v11-distill]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=1021s
[v11-bold-nudge]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=1096s
[v11-lucid]: https://www.youtube.com/watch?v=DkNUoPbqdQ4&t=1331s
[v12-10k]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=29s
[v12-61k]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=35s
[v12-sponsor]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=63s
[v12-evals]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=154s
[v12-bench-flaw]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=174s
[v12-citations]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=221s
[v12-plausible]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=242s
[v12-neon-agreeable]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=264s
[v12-61k-spiral]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=293s
[v12-cost]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=309s
[v12-bailout]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=343s
[v12-agents-md]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=357s
[v12-psa]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=394s
[v12-10k-detail]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=405s
[v12-10k-bloat]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=428s
[v12-61k-detail]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=440s
[v12-death-loops]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=457s
[v12-julius]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=470s
[v12-sqlite]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=485s
[v12-sqlite-bugs]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=510s
[v12-sqlite-examples]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=539s
[v12-stop-reviews]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=603s
[v12-rip-council]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=614s
[v12-history-scan]: https://www.youtube.com/watch?v=z2m8RI1upl4&t=631s
[v13-sponsor]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=79s
[v13-share]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=57s
[v13-lines]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=179s
[v13-cache]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=311s
[v13-target]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=237s
[v13-nbr]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=253s
[v13-16-prs]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=271s
[v13-verifiers]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=370s
[v13-scoreboard]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=380s
[v13-split]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=736s
[v13-clean-context]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=433s
[v13-review-thread]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=468s
[v13-fable-limits]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=600s
[v13-to-opus]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=610s
[v13-to-neon]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=622s
[v13-fewer-tokens]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=646s
[v13-20ms]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=719s
[v13-proof]: https://www.youtube.com/watch?v=fpjDwg-1ATA&t=756s
[v14-sponsor]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=94s
[v14-game]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=180s
[v14-early]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=276s
[v14-evals]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=321s
[v14-noise]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=336s
[v14-loop]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=352s
[v14-ship]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=383s
[v14-default]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=429s
[v14-writing]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=444s
[v14-ui]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=475s
[v14-svg]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=491s
[v14-taste]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=553s
[v14-plan]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=568s
[v14-patterns]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=584s
[v14-feedback]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=694s
[v14-time]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=772s
[v14-tests]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=804s
[v14-ports]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=850s
[v14-motion]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=975s
[v14-bells]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1041s
[v14-neon]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1239s
[v14-cut]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1245s
[v14-bench]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1260s
[v14-older]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1291s
[v14-trust]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1315s
[v14-investigate]: https://www.youtube.com/watch?v=yvVo3eq0UKE&t=1338s
[v15-use]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=15s
[v15-motion]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=172s
[v15-fix]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=205s
[v15-sponsor]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=257s
[v15-early]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=366s
[v15-concept]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=413s
[v15-budget]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=473s
[v15-monitor]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=551s
[v15-rig]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=628s
[v15-side]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=705s
[v15-play]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=753s
[v15-dashboard]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=928s
[v15-variants]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=1023s
[v15-media]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=1098s
[v15-thumbnails]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=1162s
[v15-iterate]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=1209s
[v15-report]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=1239s
[v15-plan]: https://www.youtube.com/watch?v=Wr4er9npv5c&t=1285s
[v16-depot]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=114s
[v16-default]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=280s
[v16-music]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=400s
[v16-report]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=860s
[v16-load]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=920s
[v16-trim]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=980s
[v16-shorter]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1038s
[v16-skills]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1048s
[v16-technical]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1082s
[v16-early]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1145s
[v16-context]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1225s
[v16-mixed]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1282s
[v16-stop]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1320s
[v16-notes]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1361s
[v16-goal]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1391s
[v16-deadline]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1408s
[v16-resume]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1440s
[v16-ultra]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1464s
[v16-rig]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1580s
[v16-posthog]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=1977s
[v16-game]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2116s
[v16-variety]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2136s
[v16-playtest]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2296s
[v16-review]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2383s
[v16-scope]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2401s
[v16-perf]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2624s
[v16-queue]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2780s
[v16-engine]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=2960s
[v16-overhead]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3300s
[v16-council]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3371s
[v16-ui]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3501s
[v16-patterns]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3580s
[v16-design]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3685s
[v16-screen]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3707s
[v16-timing]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3740s
[v16-blur]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=3923s
[v16-confirm]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=4020s
[v16-lead]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=4035s
[v16-frame]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=4063s
[v16-sprint]: https://www.youtube.com/watch?v=FKKO0O7DjZA&t=4200s
[v17-early]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=67s
[v17-sponsor]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=80s
[v17-demo]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=210s
[v17-card]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=285s
[v17-mute]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=338s
[v17-access]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=356s
[v17-race]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=580s
[v17-priority]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=623s
[v17-discord]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=645s
[v17-quota]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=788s
[v17-projects]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=867s
[v17-threads]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=913s
[v17-model]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=945s
[v17-tools]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=1100s
[v17-stream]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=1132s
[v17-voice]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=1230s
[v17-game]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=1281s
[v17-messages]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=1388s
[v17-close]: https://www.youtube.com/watch?v=UJMrCTgJi0I&t=1475s

[v18-list]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=63s
[v18-sponsor]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=113s
[v18-astra]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=296s
[v18-sol]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=408s
[v18-clarity]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=549s
[v18-tone]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=609s
[v18-carbon]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=664s
[v18-output]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=800s
[v18-low]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=844s
[v18-titles]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=906s
[v18-sonnet]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=986s
[v18-bulk]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1025s
[v18-untested]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1100s
[v18-neon]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1228s
[v18-cache]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1288s
[v18-perf]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1342s
[v18-review]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1399s
[v18-opus]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1519s
[v18-final]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1566s
[v18-persistent]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1570s
[v18-pair]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1633s
[v18-fable]: https://www.youtube.com/watch?v=B8VvqTBBnYE&t=1735s

[v19-opening]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=0s
[v19-quota]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=86s
[v19-system]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=221s
[v19-sponsor]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=260s
[v19-end-state]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=421s
[v19-context-cap]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=511s
[v19-limits]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=557s
[v19-budget]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=660s
[v19-monitor]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=710s
[v19-recovery]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=760s
[v19-subagent-cap]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=789s
[v19-side-chat]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=819s
[v19-spinoff]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=877s
[v19-audio]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=942s
[v19-brain-dump]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=991s
[v19-high-to-persistent]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1011s
[v19-plan-feedback]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1021s
[v19-medium-feedback]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1044s
[v19-animation]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1110s
[v19-dungeon-compare]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1162s
[v19-dungeon-build]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1202s
[v19-playthrough]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1221s
[v19-verify]: https://www.youtube.com/watch?v=LbnJ0JWbL-k&t=1318s
[v20-sponsor]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=81s
[v20-tasks]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=144s
[v20-search]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=271s
[v20-tools]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=376s
[v20-platforms]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=452s
[v20-updates]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=551s
[v20-family]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=668s
[v20-feedback]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=857s
[v20-risk]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=952s
[v20-panel]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1004s
[v20-batch]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1078s
[v20-frequency]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1151s
[v20-neon]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1222s
[v20-results]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1269s
[v20-count]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1323s
[v20-roles]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1354s
[v20-models]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1430s
[v20-rollout]: https://www.youtube.com/watch?v=XR8DKGE-fMM&t=1501s
[v21-dislike]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=49s
[v21-sponsor]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=127s
[v21-limits]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=349s
[v21-slower]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=478s
[v21-deadline]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=511s
[v21-audio]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=551s
[v21-ask-astra]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=565s
[v21-sonnet]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=575s
[v21-layout]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=632s
[v21-pair]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=720s
[v21-reviewer]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=753s
[v21-astra-review]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=757s
[v21-report]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=890s
[v21-slop]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=930s
[v21-neon-perf]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=971s
[v21-perf]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=992s
[v21-port]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1008s
[v21-v8]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1051s
[v21-audit]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1091s
[v21-landed]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1123s
[v21-four-days]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1268s
[v21-source]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1315s
[v21-url]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1371s
[v21-claude-md]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1424s
[v21-delete]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1491s
[v21-prompts]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=1578s
[v21-3d]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2078s
[v21-humans]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2112s
[v21-commander]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2121s
[v21-shell]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2171s
[v21-slow]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2196s
[v21-max]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2215s
[v21-high]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2224s
[v21-copy]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2228s
[v21-best]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2314s
[v21-hard-perf]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2327s
[v21-regression]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2348s
[v21-astra-faster]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2412s
[v21-condition]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2432s
[v21-default]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2434s
[v21-daily]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2469s
[v21-defaulting]: https://www.youtube.com/watch?v=ezKv7ToxU60&t=2496s
[v22-sponsor]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=156s
[v22-video]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=288s
[v22-listen]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=345s
[v22-flow]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=394s
[v22-slow]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=509s
[v22-quick]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=581s
[v22-trust]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=613s
[v22-regression]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=660s
[v22-scripts]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=697s
[v22-source]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=1094s
[v22-eval]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=1219s
[v22-buried]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=1551s
[v22-prune]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=1740s
[v22-summarize]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2269s
[v22-threads]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2408s
[v22-landed]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2456s
[v22-shorten]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2530s
[v22-early]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2549s
[v22-persistent]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2613s
[v22-skills]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2658s
[v22-trim]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2747s
[v22-essay]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2819s
[v22-theory]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=2854s
[v22-handoff]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=3176s
[v22-router]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=3283s
[v22-max]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=3301s
[v22-jared]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=3311s
[v22-scroll]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=3775s
[v22-three]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=3816s
[v22-ben]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=4034s
[v22-theo]: https://www.youtube.com/watch?v=EQF75BPLQkA&t=4036s
[v23-prune]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=158s
[v23-hours]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=171s
[v23-sponsor]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=177s
[v23-audit]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=316s
[v23-skills]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=441s
[v23-writing]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=496s
[v23-attention]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=651s
[v23-triage]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=698s
[v23-swarm]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=927s
[v23-taste]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=991s
[v23-polish]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1028s
[v23-firstpass]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1070s
[v23-early]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1167s
[v23-hindsight]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1209s
[v23-block]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1290s
[v23-pretrain]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1669s
[v23-favorite]: https://www.youtube.com/watch?v=lsEJcimkcTo&t=1785s
[anthropic-pretraining]: https://www.anthropic.com/news/expanding-safeguards-ai-research
