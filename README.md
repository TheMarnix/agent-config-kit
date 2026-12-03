# agent-config-kit

One place for your instructions to AI coding agents, installed into every tool you use.

If you use more than one of Codex, Claude Code, Gemini CLI and OpenCode, or more than one machine, you end up with several copies of the same instructions that drift apart. This repo keeps a single profile and a single set of skills, and `install.sh` wires them into each tool.

- **One profile, every tool.** Edit `profile/AGENTS.md` once. Codex and Gemini get a symlink; Claude Code gets a built file (shared profile plus Claude-only additions).
- **Shared skills.** Each installable folder in `skills/` is linked into Codex, Claude Code and the generic agents folder when configured.
- **Safe.** Existing files are backed up once. `--dry-run` shows the plan. `--uninstall` removes only what this script created and restores your originals.
- **Tested.** The installer has an integration test suite that runs on Linux and macOS in CI.

## Quick start

```sh
git clone https://github.com/TheMarnix/agent-config-kit.git ~/agent-config
cd ~/agent-config
./install.sh --dry-run    # see what would change
./install.sh              # do it
```

Then edit `profile/AGENTS.md` and re-run `./install.sh` whenever you pull. Symlinked files update instantly; the built Claude file needs the re-run.

Tools are configured only if their folder already exists (`~/.codex`, `~/.claude`, `~/.gemini`, `~/.config/opencode`, `~/.agents`). Use `--tool NAME` to force one.

Check the current state of each tool at any time:

```sh
./install.sh --status
```

`linked` and `built` are healthy. `stale` means the built Claude file no longer matches `profile/`; re-run `./install.sh`. `foreign` is a file this repo did not create.

## Layout

```
profile/AGENTS.md    shared instructions (every tool)
profile/CLAUDE.md    Claude-only additions
skills/              one folder per skill, each with a SKILL.md
skills/_template/    copy this to start a new skill (not installed)
AGENTS.md            for an agent: how to walk someone through this repo
guide/               twelve ideas for working with AI agents, and how to set them up
examples/models.md   optional model-roles table
examples/front-door/ main agent, worker threads and routing index
examples/nightly-run/ unattended run templates and a worked example
examples/project-framework/ one project's decisions, checks and feedback
docs/tools.md        where each tool reads from, multi-account setup
tests/run.sh         installer tests
```

## Guide

[guide/](guide/01-twelve-ideas.md) is how I work with AI agents: twelve ideas, then how to set up T3 Code, a main thread and overnight jobs. Nothing in it needs the installer.

If you use an agent, point it at this repo. [AGENTS.md](AGENTS.md) tells it how to walk you through the setup on your own machine, one step at a time.

## Examples

- [Front door](examples/front-door/README.md) gives one main agent responsibility for intake, worker assignments, tracking and closeout.
- [Nightly run](examples/nightly-run/README.md) sets up an approved unattended run, from intake through recovery and the morning report.
- [Project framework](examples/project-framework/README.md) explains how a framework differs from a skill, with templates for a design system and for staged work.
- [Model roles](examples/models.md) shows one way to choose models for different jobs.

Copy and adapt the examples you need in your own workspace.

## Skills

I use few skills now. The models handle most general work without one. These are the ones that still earn their place, plus two small examples.

| Skill | When to load |
| --- | --- |
| [browser-work](skills/browser-work/SKILL.md) | Choose or verify a browser session before using it. |
| [document-style](skills/document-style/SKILL.md) | Write a report, plan, brief or spec for a reader. |
| [session-control](skills/session-control/SKILL.md) | Run work that needs several attempts, owners or checkpoints. |
| [review-surface](skills/review-surface/SKILL.md) | Gather the decisions and finished work the user needs to review. |
| [writing-style](skills/writing-style/SKILL.md) | Write or revise a document a person will read. |
| [code-review](skills/code-review/SKILL.md) | Review a code change before it merges. |

### Not included

| Item | Reason |
| --- | --- |
| Machine storage rules | Depend on the host and available capacity. |
| Voice, outreach, article and machine-placement skills | Personal, or tied to one setup. |
| Product-specific review and writing skills | Depend on product decisions and style guides. |
| History search | Depends on private session records. |
| Usage reports | Depend on local tools and provider accounts. |

Third-party skills are available from their publishers. See [grill-me and grill-with-docs](https://github.com/mattpocock/skills) and [Superpowers](https://github.com/obra/superpowers).

### Writing a skill

Copy `skills/_template` to `skills/<name>`, fill in the frontmatter and rules, and re-run `./install.sh`. The `description` line is what tools use to decide when to load the skill, so say when it applies.

## Several machines

Keep this repo in Git, clone it on each machine, and run `./install.sh` after each pull. For a second Claude account set `CLAUDE_CONFIG_DIRS`; see [docs/tools.md](docs/tools.md).

## Uninstall

```sh
./install.sh --uninstall
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Licence: [MIT](LICENSE).
