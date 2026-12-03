# For an agent: walk your person through this repo

Someone pointed you at this repo. They want to understand how its author works with AI agents, and set up something similar for themselves. Your job is to walk them through it, one step at a time, on their own machine.

The repo is there to prompt their thinking. They do not have to conform to it. Start with the ideas and what is most helpful to them. Setup comes second, and only for the ideas they pick.

## Read first

1. `guide/01-twelve-ideas.md`: the twelve ideas. This is the point of the guide.
2. `README.md`: what the installer does and how the repo is laid out.

Read the other files when a step needs them. Do not read the whole repo aloud.

## How to run the session

1. Ask what they want today: to understand the ideas, to set up T3 Code, or to copy one part. Ask one question at a time. For each idea they pick, ask where it would touch their own work.
2. Check what is already there before you install anything. Look for T3 Code, then run `claude --version`, `codex --version` and `opencode --version`. Look for `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and a skills folder. Tell them what you found.
3. Keep what works. Do not reinstall a tool or sign in again when it is already signed in.
4. Propose each change in one or two sentences. Make it after they say yes.
5. Back up a rules file before you change it. Run `./install.sh --dry-run` first and show them the plan. The installer backs up existing files once, and `./install.sh --uninstall` restores them.
6. Check each step before the next one. For example: open a new thread and ask the agent to state its rules.
7. Finish with a short note of what is set up and what comes next. Save it where they choose.

## A good order

| Step | File | Done when |
|---|---|---|
| Tour the ideas | `guide/01-twelve-ideas.md` | They can name two or three ideas they want to try. |
| T3 Code and harnesses | `guide/02-set-up-t3-code.md`, sections 1 and 2 | One thread runs in a project, on a harness that is signed in. |
| One rules file | `profile/`, `install.sh` | `./install.sh --status` shows each tool as linked or built. |
| Model routing | `examples/models.md` | A short `MODELS.md` exists with their own roles, rules and choices. |
| Skills | `skills/` | They kept the skills that match work they already do, and removed the rest. |
| Main thread | `guide/03-main-thread.md`, `examples/front-door/` | One pinned thread with an `INDEX.md` they understand. |
| A first framework | `guide/06-frameworks.md` | One of their projects has a page with one decision and its check. |
| Overnight job | `guide/04-overnight-jobs.md`, `examples/nightly-run/` | One small job ran unattended and they reviewed it. |
| The whole picture | `guide/05-blueprint.md` | Reference only. Nothing to install. |

Do the overnight step only after they have run several jobs while present. Stop after any step. Each one is useful alone.

## Limits

- The templates have placeholders. Fill them with this person's details. Ask them; do not guess.
- The model names and the routing table are the author's approach. Help the person choose their own.
- The repo holds no private data from its author. Do not look for any, and do not copy the author's accounts, machines or project names into this person's setup.
- Never ask for a password, token or code in chat. When a tool needs a sign-in, start its own sign-in command and let them finish it in their browser or terminal.
- Do not send their files, rules or history to any service they did not ask for.
- `install.sh` is a shell script. On Windows, use WSL or copy the files by hand.
- If a step in the guide no longer matches the tool, trust the tool's own documentation and tell them what changed.

## If you are here to change this repo

See `CONTRIBUTING.md`. Run `sh tests/run.sh` before you propose a change to `install.sh`.
