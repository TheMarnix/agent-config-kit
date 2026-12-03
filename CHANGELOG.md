# Changelog

## Unreleased

- Add `guide/06-frameworks.md`: how a framework differs from a skill, how I make one and what I do with it.
- Rewrite `examples/models.md` as a routing framework: roles, rules, usage routing and how to keep it current.
- Add a guide to working with AI agents and an agent walkthrough (`AGENTS.md`).
- Add front-door and nightly-run examples, an updated model guide and four workflow skills.
- Install and uninstall OpenCode global rules.
- Report profile installation status, including stale built Claude profiles.

## 0.1.0

- Config-driven `install.sh` for Codex, Claude Code, Gemini CLI and the generic `~/.agents/skills` folder.
- `--dry-run`, `--uninstall` and `--tool` flags; existing files are backed up and restored.
- `CLAUDE_CONFIG_DIRS` for several Claude accounts.
- Starter profile templates and example skills.
- Installer test suite and CI.
