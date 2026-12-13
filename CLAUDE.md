# CLAUDE.md — progress

Read `AGENTS.md` first: it is the primary instruction file for this repo.
Do not assume another instruction file was auto-loaded. If anything here
conflicts with `AGENTS.md`, surface the conflict instead of silently
weakening the repo's rules.

## Claude Code notes

- Skills discovery: `.claude/skills/` is the Claude Code skills slot for
  this repo, where skills are present.
- Project memory, where present, lives under `.agents/memory/`.
- This is a documentation board, not a code package: the only edit
  surface is `TRACKER.md`, and only under the gate rule in `AGENTS.md` —
  a bar moves only on verified gate evidence, never on a claim.
- Keep board edits to one project per commit, with the conventional
  message form named in `AGENTS.md`.
