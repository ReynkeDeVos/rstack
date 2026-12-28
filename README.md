# rstack

My setup for Codex, Claude Code, and Antigravity.

## What's in here

- `global/AGENTS.md`: user-wide instructions for all three tools
- `skills/ai-workflow`: which model and thinking level each task gets, plus the cross-review before merge
- [`skills/catch-up`](skills/catch-up/SKILL.md) adapts [Theo's skill](https://github.com/t3dotgg/tstack/tree/main/skills/catch-up) to recommend whether to continue, hold or drop earlier work when you say "catch me up". Actions require an explicit request.
- [`skills/full-stop`](skills/full-stop/SKILL.md) adapts [Theo's skill](https://github.com/t3dotgg/tstack/tree/main/skills/full-stop): say "full stop" and the agent finishes the task, proves it, gets it reviewed and opens a PR that is ready for you to merge
- `skills/modernize-web-project`: audit a JS/TS web project against the current Node LTS and the latest TypeScript (e18e, oxlint, Tailwind canonical classes) and propose changes
- [`skills/tune-up`](skills/tune-up/SKILL.md) adapts [Theo's codebase prompts](https://x.com/theo/status/2136193752117252340) into one skill you start by hand with `/tune-up [project] [jobs]` (`$tune-up` in Codex): speed, CI time, slop, tests, backlog and evals from your agent history
- `docs/model-guide.md`: the evidence behind the `ai-workflow` routes, source by source, with timestamps
- `docs/cross-harness-subagents-research.md`: how Claude Code, Codex and T3 Code hand work to each other

## What I install

| Plugin | Marketplace | Claude Code | Codex | Antigravity |
| --- | --- | --- | --- | --- |
| `mattpocock-skills` | `mattpocock/skills` | ✓ | ✓ | ✓ |
| `ponytail` | `DietrichGebert/ponytail` | ✓ | ✓ | ✓ |

Alongside the skills in this repo, I install `impeccable` (`pbakaus/impeccable`, installed globally via the `impeccable` CLI) and `find-skills` (skills.sh). Omarchy links in `omarchy` and its `omarchy-*` skills, and Superwhisper links in `superwhisper`. Codex also has OpenAI's own plugins from the app, and Antigravity has Google's `modern-web-guidance-plugin`.

Skill packs go in as plugins, never also via `skills add`, so nothing loads twice.

## Setup on a new machine

```sh
git clone git@github.com:ReynkeDeVos/rstack.git ~/Documents/Custom-Skills/rstack
cd ~/Documents/Custom-Skills/rstack
mkdir -p ~/.agents/skills ~/.claude/skills ~/.codex ~/.gemini/config/skills ~/.gemini/config/rules

# Instructions: one file for all three tools
ln -sfn "$PWD/global/AGENTS.md" ~/.agents/AGENTS.md
ln -sfn ~/.agents/AGENTS.md ~/.codex/AGENTS.md
ln -sfn ~/.agents/AGENTS.md ~/.claude/CLAUDE.md
ln -sfn ~/.agents/AGENTS.md ~/.gemini/config/AGENTS.md

# My skills (Codex reads ~/.agents/skills, Claude Code ~/.claude/skills, Antigravity ~/.gemini/config/skills)
for name in $(ls skills); do
  ln -sfn "$PWD/skills/$name" ~/.agents/skills/"$name"
  ln -sfn ../../.agents/skills/"$name" ~/.claude/skills/"$name"
  ln -sfn ~/.agents/skills/"$name" ~/.gemini/config/skills/"$name"
done

# find-skills (pick global and the agents in the menu; symlink into ~/.gemini/config/skills if needed)
aubx skills add https://github.com/vercel-labs/skills --skill find-skills
ln -sfn ~/.agents/skills/find-skills ~/.gemini/config/skills/find-skills

# Plugins (Claude Code, Codex & Antigravity; `agy plugin install` converts Claude Code plugins into plugin.json)
for repo in mattpocock/skills DietrichGebert/ponytail; do
  claude plugin marketplace add "$repo"
  codex plugin marketplace add "$repo"
  agy plugin install "https://github.com/$repo"
done
for plugin in mattpocock-skills@mattpocock ponytail@ponytail; do
  claude plugin install "$plugin"
  codex plugin add "$plugin"
done

# Claude Code: keep rarely used skills out of the automatic list (they still run as /name)
f=~/.claude/settings.json
[ -s "$f" ] || echo '{}' > "$f"
jq '.skillOverrides += (["omarchy-browser", "omarchy-computer", "omarchy-phone", "omarchy-make-app", "omarchy-make-game", "omarchy-make-plugin", "omarchy-make-theme", "superwhisper", "find-skills"] | map({(.): "user-invocable-only"}) | add)' "$f" > "$f.new" && mv "$f.new" "$f"

# Claude Code: Ponytail stays off by default and Claude cannot turn it on; /ponytail:ponytail full does, for one session
jq '.env.PONYTAIL_DEFAULT_MODE = "off" | .permissions.deny |= ((. // []) + ["Skill(ponytail:ponytail)"] | unique)' "$f" > "$f.new" && mv "$f.new" "$f"

# Codex: turn off ponytail-task-to-pr, whose manual-only flag Codex does not read
grep -qs 'name = "ponytail:ponytail-task-to-pr"' ~/.codex/config.toml || cat <<'EOF' >> ~/.codex/config.toml

[[skills.config]]
name = "ponytail:ponytail-task-to-pr"
enabled = false
EOF

# Impeccable (global skill + hooks for all three tools)
aubx impeccable install --providers=claude,codex,antigravity --scope=global

# Ponytail always-on rule for Antigravity (no lifecycle hooks in agy)
cat <<'EOF' > ~/.gemini/config/rules/ponytail.md
---
trigger: always_on
description: "Ponytail lazy senior dev mode (full level)"
---

@[Ponytail](~/.gemini/config/plugins/ponytail/AGENTS.md)
EOF

# Writing style always-on rule for Antigravity
cat <<'EOF' > ~/.gemini/config/rules/writing-style.md
---
trigger: always_on
description: "Avoid em-dashes in Antigravity output"
---

Avoid em-dashes (—) in replies, docs, comments, and PR descriptions.
EOF
```

In T3 Code, symlink `AGENTS.md`, `plugins`, `rules`, and `skills` inside `~/.t3/userdata/providers/antigravity/<hash>/config/` to `~/.gemini/config/` so T3 Code shares the same Antigravity setup.

## Update

```sh
claude plugin marketplace update && claude plugin update <plugin>
codex plugin marketplace upgrade
agy plugin install https://github.com/mattpocock/skills
agy plugin install https://github.com/DietrichGebert/ponytail
aubx --package impeccable@latest impeccable update --scope=global --yes
```

`docs/how-to-write-skills.md` covers how Codex and Claude Code load skills. The `ai-workflow` routes come from `docs/model-guide.md`, and `portfolio-next/src/content/portfolio.ts` summarizes the development routes in five rows and model notes. Keep all three in sync. The skill carries only the rules; the guide keeps the sources. Every update names the newest version of each active model, even one no video has tested; a version never jumps to a different model name.
