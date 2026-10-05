# find-skills

Agent skill: find skills that are not installed yet, and report how to install
one. It never installs anything.

## What it does

1. Defers to [`skill-router`](https://github.com/mrsixw/skill-router) to rule
   out an installed skill that already owns the request.
2. Searches GitHub for candidates, by behaviour rather than by guessed name,
   including skills held inside larger collections.
3. Enumerates a candidate repository read-only with
   `npx skills add <owner>/<repo> --list`, which also resolves the subpath an
   install needs.
4. Reads the candidate's `SKILL.md` and reports what it would let an agent do:
   credentials it expects, commands it would run, instructions aimed at the
   agent rather than the task.
5. Prints the `manage-skills.sh add` command and stops.

## Why it does not install

Skills on this machine are cloned into `~/.agents/skills` and linked per skill
into each agent's directory, with routing metadata in
`~/.agents/skill-catalog.json`. `manage-skills.sh` owns that layout.
`npx skills add` would install into its own layout and lock file instead, so
this skill uses that CLI only with `--list`, for enumeration.

Stopping at the command is also the point: a third-party skill becomes
instructions to your agent, and that is worth a deliberate step rather than a
one-word approval.

## Relationship to other skills

| Skill | Owns |
|---|---|
| `find-skills` | discovering skills that are **not** installed |
| `skill-router` | choosing between skills that **are** installed |

Their triggers are mutually exclusive, recorded as `excludes` on both
catalogue entries.

## Installing

```bash
manage-skills.sh add find-skills
```

Or by hand: clone into `~/.agents/skills/find-skills` and link it into each
agent's skills directory.

## Prior art

A rework of the `find-skills` skill that ships with the open-source
[`skills` CLI](https://github.com/vercel-labs/skills), changed to defer to a
local router first, to treat the CLI as read-only, and to hand installation to
the machine's own tooling.
