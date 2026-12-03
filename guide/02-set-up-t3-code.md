# Set up T3 Code

T3 Code is a wrangler. It runs the coding agents on your machines (Claude Code, Codex, OpenCode and others) and gives you one place to drive all of them. I use it for four things: handing work between computers, reaching my threads remotely, using several models in one job, and running different harnesses side by side. This is how I'd set it up from clean. Each step ties back to an idea in [01-twelve-ideas.md](01-twelve-ideas.md).

## 1. Connect more than one harness (idea 3)

A harness is the program that drives a model. T3 Code supports a long list of them, and it can drive each one that's installed and signed in on the machine. I use Claude Code, Codex, OpenCode, Antigravity and Pi. They're all great, and they suit different jobs.

If you're starting from nothing, install [T3 Code](https://github.com/pingdotgg/t3code), [Claude Code](https://claude.com/product/claude-code), the [Codex CLI](https://developers.openai.com/codex/cli) and [OpenCode](https://opencode.ai) first.

1. Sign in to Claude Code and Codex on the machine. Claude Code uses `claude auth login`. Codex connects with your ChatGPT account in T3's settings, or with `codex login`.
2. Add OpenCode if you want models from other providers, and sign in with `opencode auth login`. I run DeepSeek through it, and Grok for searching X.
3. Open **Settings → Providers** in T3 and turn on each one you use.

With more than one connected, you can change model part way through a thread, and one harness can hand a task to another.

## 2. One project per piece of work (idea 5)

A project is a folder or a repo. Every thread starts inside one, so the agent sees the right files and rules.

1. Add each repo you work in as its own project.
2. Make one plain folder for work that has no repo, like prompts, research and notes. Keep them as files there so agents can read and change them.
3. Make one folder for your main thread, with an `INDEX.md` and a `decisions.md` (see [03-main-thread.md](03-main-thread.md)).
4. Archive old threads you don't need. Keep any raw data with people's names in it out of every repo.

## 3. One rules file for every harness (idea 7)

Each harness reads its own rules file. Claude Code reads `~/.claude/CLAUDE.md`. Codex reads `~/.codex/AGENTS.md`. Keep one source and give both the same text, so a correction lands once.

1. Fill in `profile/AGENTS.md` in this repo. That text is your rules for every tool.
2. Keep the skills you want in `skills/` and delete the rest.
3. Run `./install.sh`. It installs the profile into Claude Code, Codex, Gemini CLI and OpenCode, and the skills into Claude Code and Codex, on a Mac or Linux. On Windows, use WSL or copy the files by hand.
4. When you correct an agent on the same thing twice, write the rule into that file.

## 4. Write down which model does which job (idea 3)

Keep a short `MODELS.md` next to your rules and tell your agents to read it.

| Role | What it does |
|---|---|
| Lead and judge | Your strongest model. Reads the brief, makes the calls, judges the result. |
| Builder | Does the work: writes, builds, tests, fixes. |
| Bulk reader | A cheap model that reads a lot and pulls out facts. |
| Checker | A model from a different family than the builder. It catches different mistakes. |

Mine today: Opus and Fable lead and judge, Sol builds, Luna and Terra do the bulk reading, and Sonnet often checks. That's my approach. Change it to whatever you think works best.

Update it when a new model comes out. That one edit changes every agent.

## 5. Work in threads (ideas 1, 4 and 5)

1. Pin your main thread.
2. Open one thread per outcome and name it for the outcome, like "Pricing page: new layout live on preview".
3. Dictate the brief. Then let the agent question you, or ask for a quick prototype and react to that.
4. Each thread ends with a short result: what changed, what's checked, what needs you.
5. Close the thread when the result is checked, and update INDEX.

## 6. More than one machine

This part is optional. T3 Connect is the simplest route: it links your machines without port forwarding. One window can then open threads on any of them, and the phone app shows the same threads.

1. On the machine that runs the agents, open **Settings → Sharing & access**, sign in and turn on **T3 Connect**.
2. Sign in to the same T3 Connect account on your other devices and pick the machine.
3. Keep your repos on a machine that stays awake. A thread can't reach a machine that's asleep.

I connect mine over Tailscale and SSH, which T3 also supports. Either route works.
