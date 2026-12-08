# MySkills

A small public collection of **Cursor Agent Skills** (each skill is a folder with a `SKILL.md`).

## Install

Copy a skill folder into one of these locations:

| Scope | Path |
|-------|------|
| Personal (all projects) | `~/.cursor/skills/<name>/` |
| Project (this repo only) | `.cursor/skills/<name>/` |

Cursor picks up `SKILL.md` automatically. Then invoke with `@<name>` in Agent chat.

**Example (personal install of `consistency-partner`):**

```bash
# macOS / Linux
cp -R skills/consistency-partner ~/.cursor/skills/consistency-partner

# Windows (PowerShell)
Copy-Item -Recurse skills\consistency-partner $HOME\.cursor\skills\consistency-partner
```

## Skills index

| Skill | When to use | Mention |
|-------|-------------|---------|
| [`consistency-partner`](skills/consistency-partner/SKILL.md) | Keep a side project moving: take the reins, open/close sessions, always leave one written next step | `@consistency-partner` |

## `consistency-partner` quickstart

Anchor files (created in the **target project** root, not in this skills repo):

- `NEXT-STEP.md` — the single next action
- `SESSION-HISTORY.md` — effort log (start, end, duration, summary)

Typical loop:

1. **Take the reins** on an existing or stalled repo (inventory + write the two anchor files).
2. **Open session** when you are about to work the written step.
3. **Close session** when you stop — update history and derive the next step.

```
@consistency-partner
take the reins

Name: my side project
What already exists: …
Why I stopped: …
```

```
@consistency-partner
open session
```

```
@consistency-partner
close session — finished X
```

Other modes: `realign`, `plan`, `history`. See the skill file for templates and non-negotiable principles.

## Contributing

PRs welcome for new skills that are:

- Self-contained (one folder + `SKILL.md` with `name` + `description`)
- Trigger-clear (`description` lists concrete phrases)
- Preferably under ~500 lines of instruction

Do not invent sibling skills here without a real use case.

## License

[MIT](LICENSE)
