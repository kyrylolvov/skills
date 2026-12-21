# Mimir, Forseti, and Baldr

Three independent skills for Codex and Claude Code. Use Mimir to agree on what
to build, Forseti to decide how the code should work, and Baldr to make the
interface look designed.

| Skill | Codex | Claude Code | When to use it |
| --- | --- | --- | --- |
| [Mimir](skills/mimir/) | `$mimir` | `/mimir` | Agree on scope and acceptance checks before editing, then build and verify the smallest complete change. |
| [Forseti](skills/forseti/) | `$forseti` | `/forseti` | Decide who owns a rule, which behavior callers rely on, and what tests would catch a regression. |
| [Baldr](skills/baldr/) | `$baldr` | `/baldr` | Build, restyle, or review a frontend so it looks designed, not generated, with every state covered. |

Invoke Forseti and Baldr explicitly. To combine skills in Codex, name each one in
the same prompt. Mimir manages scope and approval. Forseti guides the engineering
decisions. Baldr guides the interface.

```text
$mimir $forseti Refactor invoice reminders. Keep the deadline consistent with invoice generation.
```

## Install

**Already cloned Mimir into `~/.agents/skills/mimir`?** Skip the fresh install
and follow the [one-time migration](#migrate-an-existing-mimir-clone).

With the [Skills CLI](https://github.com/vercel-labs/skills), choose the skills
and agents you want. Use `-g` for your account or omit it for the current project.

```sh
npx skills add kyrylolvov/mimir -g --skill mimir forseti baldr
```

To install only Forseti for Codex in the current project, run

```sh
npx skills add kyrylolvov/mimir --skill forseti -a codex
```

## Install manually

Clone once outside the directories your agents scan.

```sh
mkdir -p ~/.local/share
git clone https://github.com/kyrylolvov/mimir.git ~/.local/share/mimir
```

Link only the skills you want. For [Codex](https://developers.openai.com/codex/skills/),
use

```sh
mkdir -p ~/.agents/skills
ln -s ~/.local/share/mimir/skills/mimir ~/.agents/skills/mimir
ln -s ~/.local/share/mimir/skills/forseti ~/.agents/skills/forseti
ln -s ~/.local/share/mimir/skills/baldr ~/.agents/skills/baldr
```

For [Claude Code](https://code.claude.com/docs/en/skills), use

```sh
mkdir -p ~/.claude/skills
ln -s ~/.local/share/mimir/skills/mimir ~/.claude/skills/mimir
ln -s ~/.local/share/mimir/skills/forseti ~/.claude/skills/forseti
ln -s ~/.local/share/mimir/skills/baldr ~/.claude/skills/baldr
```

To update all linked skills, run `git -C ~/.local/share/mimir pull --ff-only`.
Restart your agent if a new skill does not appear.

## Migrate an existing Mimir clone

Mimir's commands and behavior are unchanged. Its files moved from the repository
root to [`skills/mimir/`](skills/mimir/). Update any scripts that read
`SKILL.md` or `agents/openai.yaml` directly to use that prefix.

If you followed the original clone instructions, run this once after the new
layout is published. It moves your checkout and restores the old Mimir path as
a link. The original Claude Code link to `~/.agents/skills/mimir` keeps working.

```sh
old="$HOME/.agents/skills/mimir"
repo="$HOME/.local/share/mimir"
mkdir -p "$HOME/.local/share" &&
  test -d "$old/.git" && test ! -e "$repo" &&
  git -C "$old" pull --ff-only &&
  test -f "$old/skills/mimir/SKILL.md" &&
  mv "$old" "$repo" &&
  ln -s "$repo/skills/mimir" "$old"
```

Forseti and Baldr are optional. To add one, run its link command for each agent
you use under [Install manually](#install-manually).

## Add a skill to the collection

Create `skills/<name>/SKILL.md` with a matching `name` and a `description`
in its YAML frontmatter. Put any Codex settings in
`skills/<name>/agents/openai.yaml`. Keep the repository root free of
`SKILL.md` so the CLI discovers every skill by default.

Run `npx skills add . --list` from the repository root to check discovery.
