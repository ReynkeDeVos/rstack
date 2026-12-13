# Handoffs outside T3 Code

Apply the model, effort and fallback rules from [AI workflow](../SKILL.md#settings) to these examples.

| Model | From Claude Code | From Codex | From Antigravity (`agy`) |
| --- | --- | --- | --- |
| Gemini 4 Neon | `agy --model gemini-4-neon-xhigh -p "<prompt>"` (`--model` before `-p`); `gemini-4-neon-high` for High rows, `gemini-4-neon-medium` for Medium fallback | the same `agy` command | the same `agy` command |
| Opus 5.5 | Agent tool, `model: "opus"`, `effort: "high"`, not a `fork` (forks ignore the model) | `claude -p --model opus --effort high "<prompt>"` | the same `claude -p` command |
| Fable 5.2 | Agent tool, `model: "fable"`, `effort: "high"`, not a `fork` | `claude -p --model fable --effort high "<prompt>"` | the same `claude -p` command |
| GPT-6.3 Astra | `codex exec -m gpt-6.3-astra -c model_reasoning_effort=high "<prompt>"` | `spawn_agent` with `model: "gpt-6.3-astra"`, `reasoning_effort: "high"` and `fork_turns: "none"` (full-history forks take no overrides); without those fields, the `codex exec` command | the same `codex exec` command |
| GPT-6.2 Sol | `codex exec -m gpt-6.2-sol -c model_reasoning_effort=medium "<prompt>"` | as GPT-6.3 Astra, with `model: "gpt-6.2-sol"` and `reasoning_effort: "medium"` | the same `codex exec` command |
| Haiku 5.5 | Agent tool, `model: "haiku"`, `effort: "medium"`, not a `fork` | `claude -p --model haiku --effort medium "<prompt>"` | the same `claude -p` command |
