# Handoffs outside T3 Code or from Antigravity

Apply the model, effort and fallback rules from [AI workflow](../SKILL.md#settings) to these examples.

| Model | From Claude Code | From Codex | From Antigravity (`agy`) |
| --- | --- | --- | --- |
| Gemini 4 Neon | `agy --model gemini-4-neon-xhigh -p "<prompt>"` (`--model` before `-p`); `gemini-4-neon-high` for High rows, `gemini-4-neon-medium` for Medium fallback | the same `agy` command | the same `agy` command |
| Opus 5.6 | Agent tool, `model: "opus"`, `effort: "high"`, not a `fork` (forks ignore the model) | `claude -p --model opus --effort high "<prompt>"` | the same `claude -p` command |
| Fable 5.2 | Agent tool, `model: "fable"`, `effort: "high"`, not a `fork` | `claude -p --model fable --effort high "<prompt>"` | the same `claude -p` command |
| GPT-6.3 Astra | `codex exec -m gpt-6.3-astra -c model_reasoning_effort=high "<prompt>"` | `spawn_agent` with `model: "gpt-6.3-astra"`, `reasoning_effort: "high"` and `fork_turns: "none"` (full-history forks take no overrides); without those fields, the `codex exec` command | the same `codex exec` command |
| Sonnet 5.6 | Agent tool, `model: "sonnet"`, `effort: "low"`, not a `fork` | `claude -p --model sonnet --effort low "<prompt>"` | the same `claude -p` command |

## Claude models from Antigravity

When running in Antigravity or `agy`, route Claude models through Claude (`claudeAgent` via `delegate_task` in T3 Code; `claude -p` outside it) in preference to the Anthropic models exposed via Antigravity/`agy` (including native subagents or swarms). Fall back to an Anthropic model via Antigravity/`agy` only when `claudeAgent` or `claude` is unavailable, missing that model, or out of quota (check `agy models` outside T3 Code; on T3 Code's `antigravity`, pass `thought_level`, capped at `"high"` for Claude models only), tell the user in chat, and fall back to another model family only if that is unavailable too.
