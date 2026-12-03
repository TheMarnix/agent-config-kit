# Blueprint of my setup

This is how my own setup fits together. It's a reference: take the parts that suit you.

## The shape

```
Me
 └─ Main agent, one per area (my job, my own projects)
      ├─ INDEX.md          waiting on me, in flight, queued, decided, parked
      ├─ decisions file    one per project, dated
      └─ Worker threads    one per outcome, each inside the project it belongs to
            └─ Helpers     readers, builders and critics, inside the worker's own thread
```

Everything runs in T3 Code, spread across a few machines.

## The parts

**1. T3 Code as the wrangler.** One window shows every thread on every machine. The harnesses behind it are Claude Code, Codex, OpenCode, Antigravity and Pi, and a single piece of work often uses more than one.

**2. One main agent per area.** I don't always work through it, but when I do, I talk to it and it does the routing. It takes work in, answers quick questions itself, opens a worker thread for anything bigger, tracks it and closes it. Each main agent has a rules file that says what it owns.

**3. Worker threads.** One per outcome, named `<project>: <outcome>`. The brief has the goal, the limits, how to check the result and what not to touch. Every worker turn ends with one short result: what changed, what is verified, what needs me.

**4. INDEX and decisions.** INDEX is the main agent's memory for routing, kept under a page. Product, wording and design decisions go in each project's decisions file with a date. A fresh agent starts from those two files.

**5. One profile for every tool.** One repo holds my rules and skills. A script installs them into Claude Code and Codex on each machine, so a correction I make once applies everywhere.

**6. Model routing.** One file says which model does which job, and every agent reads it:

| Role | Who does it |
|---|---|
| Lead and judge | Opus and Fable |
| Builder | Sol |
| Bulk reading and extraction | Luna and Terra, the cheap Codex models |
| Review | A model from a different family than the builder. Often Sonnet |
| Blunt answers | DeepSeek, in OpenCode |
| Searching X | Grok, in OpenCode |

That's my approach, and you can change it to whatever you think works best. I update the file when a new model comes out. It also tells agents which account to use first, so allowance that's about to reset gets used.

**7. Machines.** My laptop takes conversations and anything that needs my logins. An always-on desktop takes long jobs and heavy builds. A small box takes light work. The agents choose the machine, and code moves between them by git.

**8. Review surface.** A skill any agent can run when I ask what needs me. It refreshes the state of every open thread and PR, then shows each item with the thing to look at, the decision, a recommendation and a link.

**9. Review before it reaches me.** Every piece of work gets one independent critic pass and one fix round. On some projects code also goes through tests and independent reviewers before I check it myself.

**10. Overnight runs.** A framework of templates plus a scripted check on a schedule. See [04-overnight-jobs.md](04-overnight-jobs.md).

**11. Measuring it.** Every so often an agent counts my corrections and repeated prompts by theme. The biggest theme gets a rule change, and a correction that keeps coming back gets automated.

## If you copy one part

Copy parts 3 and 4: one thread per outcome with a short result, and an INDEX with a decisions file. The rest grows out of those.
