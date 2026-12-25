# alantushenko — Claude Code Skill

A personal [Claude Code](https://claude.com/claude-code) skill with Alex Lantushenko's coding style and conventions. Claude applies it automatically whenever it writes or edits code.

See [SKILL.md](SKILL.md) for the full conventions.

## Installation

Clone the repo and symlink `SKILL.md` into your Claude Code skills directory:

```bash
git clone git@github.com:lantushenko-alex/claude-skill.git
mkdir -p ~/.claude/skills/alantushenko
ln -sf "$(pwd)/claude-skill/SKILL.md" ~/.claude/skills/alantushenko/SKILL.md
```

The symlink keeps the installed skill in sync with the repo — edit or pull in the repo and changes take effect immediately.

If you want to load this skill in all your Claude sessions, add it to `~/.claude/CLAUDE.md`.

## Java and Python skills

The `java/` and `python/` folders hold `alantushenko-java` and `alantushenko-python`, the conventions for each language. Claude applies them when it writes or edits code in that language.

Run this from the root of the cloned repository:

```bash
for language in java python; do
  mkdir -p ~/.claude/skills/alantushenko-$language
  ln -sf "$(pwd)/$language/SKILL.md" ~/.claude/skills/alantushenko-$language/SKILL.md
done
```

## Design skill

The `design/` folder holds `alantushenko-design`, the user interface design rules (buttons, forms, controls). Claude applies it when it designs, builds, or reviews user interface elements.

### Enable the design skill

Run this from the root of the cloned repository:

```bash
mkdir -p ~/.claude/skills/alantushenko-design
ln -sf "$(pwd)/design/SKILL.md" ~/.claude/skills/alantushenko-design/SKILL.md
```

Start a new Claude Code session. Claude picks the skill when your request matches its description, and you can call it directly with `/alantushenko-design`.

## SDLC skills

The `sdlc/` folder holds three skills based on the [AI-Native SDLC Playbook](https://academy.claude.com/courses/ai-native-sdlc-playbook). Two of them write one artifact each of the chain `intent.md` → `spec.md`, and PR review later checks the diff against the spec. The third one, `sdlc-survey`, checks that you know the technologies of the task.

| Skill | Stage | Writes | Input |
|---|---|---|---|
| `sdlc-intent` | Plan | `intent.md` | a brainstorm, ticket, or incident |
| `sdlc-spec` | Design | `spec.md` | approved `intent.md` |
| `sdlc-survey` | any, best before the spec is approved | memory records | `spec.md`, `intent.md`, or a task description |

By default each feature has one folder, `features/<feature-slug>/`, in the product repository. Both files live there together with everything else about the feature: mockups, decisions, notes.

`sdlc-survey` lists the technologies of the task and looks in Claude's memory for each one. A technology with no record is probably new for you, so the skill asks a few questions about how it works, explains the gaps, and records the result. The next survey skips what you already know.

### Enable the SDLC skills

Run this from the root of the cloned repository. It creates one symlink per skill in your Claude Code skills directory:

```bash
for skill in intent spec survey; do
  mkdir -p ~/.claude/skills/sdlc-$skill
  ln -sf "$(pwd)/sdlc/$skill/SKILL.md" ~/.claude/skills/sdlc-$skill/SKILL.md
done
```

Check the result:

```bash
ls -l ~/.claude/skills/sdlc-*/SKILL.md
```

Start a new Claude Code session. The skills load on demand: Claude picks `sdlc-intent`, `sdlc-spec`, or `sdlc-survey` when your request matches its description, and you can call one directly with `/sdlc-intent`, `/sdlc-spec`, or `/sdlc-survey`. Because the files are symlinks, pulling the repo updates the installed skills immediately.

To disable a skill, remove its folder from `~/.claude/skills/`.
