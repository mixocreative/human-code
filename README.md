# human-code

An agent skill (Claude Code, Codex, any agent that reads `SKILL.md`) that keeps a codebase one a person can read,
find their way in, edit safely and audit - especially apps with screens, modes and multi-step flows.

- **Ten rules** for module boundaries (jobs, not hubs), comments that name traps, size debt, docs that move with the
  code, guard tests and reviewable commits.
- **Traceable stages**: one registry of screen/mode/step ids, stable `data-ui` handles, transitions through one
  function with a trace line each, a "where am I" overlay, and a counted browser walk.
- **A done check** for the end of every coding task.
- **Scripts**: `commits-check.mjs` (every unpushed commit builds on its own), `folder-maps.mjs` (big folders get a
  README map).

## Install

Clone into your agent's skills folder, e.g. `~/.claude/skills/human-code` or `~/.codex/skills/human-code`.

Start with `SKILL.md`; `references/` holds the details and templates.

## License

MIT
