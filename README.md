# Neo-Minimal Permaweb Skill

Installable agent skill for the **Neo-Minimal Permaweb** UI system (flat, border-led, light-first interfaces).

## Install

```bash
npx skills add your-github-name/neo-minimal-permaweb-skill
```

Install only this skill (monorepo path):

```bash
npx skills add https://github.com/your-github-name/neo-minimal-permaweb-skill/tree/main/skills/neo-minimal-permaweb-ui
```

### Agent targets

```bash
npx skills add your-github-name/neo-minimal-permaweb-skill -a cursor
npx skills add your-github-name/neo-minimal-permaweb-skill -a claude-code
```

Replace `your-github-name` with your GitHub user or organization.

## Layout

- **Skill folder:** `skills/neo-minimal-permaweb-ui/` (directory name matches the `name` field in `SKILL.md`.)
- **Entry point:** `skills/neo-minimal-permaweb-ui/SKILL.md` (YAML frontmatter + instructions body).

## Manual install (Claude Code)

Personal skills can live under `~/.claude/skills/<skill-name>/SKILL.md` and load when relevant or via `/neo-minimal-permaweb-ui`.

## License

Add your license here.
