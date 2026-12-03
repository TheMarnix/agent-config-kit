# How I work with AI

- I think the main skill is figuring out long-running work that doesn't need you, and building systems so you can do more of it.
- These are twelve ideas I use to get there. They come from a few different projects, and they carry over to any job.
- They're ideas to think on. Where part of one is in this repo, I've said where.

## T3 Code is where I run everything

- T3 Code is a wrangler. It runs a lot of different harnesses in one place. A harness is the program that drives a model.
- I use Claude Code, Codex, OpenCode, Antigravity and Pi. They're all great harnesses, and they suit different jobs.
- It works across computers. An agent on one machine can hand work to another, so heavy jobs don't have to sit on my laptop.
- I can reach it remotely, from my phone or another computer, and pick up any thread.
- It works across models. One piece of work can use several of them.

## Give the agent everything you know

### 1. Talk first, then get questioned

Say everything you know about a problem, in any order. Then let the agent pull the rest out of you.

- I dictate nearly every brief. I talk through what I know and correct myself as I go.
- Public skills like [grill-me and grill-with-docs](https://github.com/mattpocock/skills) are good for the questioning part. They ask one question at a time until the plan is clear.
- These days I often prototype first instead. I find it easier to react to something real than to answer a lot of questions.

### 2. Everything you say becomes memory

Calls, dictation and old threads can all stay searchable. Before you decide something again, ask what you decided last time.

- My calls and dictation are transcribed, and my agents can search my old threads.
- Each project keeps a decisions file with dates and a short index of what's open. A new agent reads those and carries on from there. Templates for both are in `examples/front-door/`.
- Dictation works with every model, so it's worth trying it with a few of them.

## Hand the work out

### 3. Route each job to the right model

Different models suit different jobs. My framework for routing work is in `examples/models.md`, and you can change it to whatever you think works best.

- Strong models like Opus and Fable lead and judge. Sol builds. Cheap Codex models, Luna and Terra, do the bulk reading.
- A model from a different family checks the work, because it catches different mistakes. Sonnet often does that for me.
- I use DeepSeek for blunt answers, and Grok for searching X. Both run in OpenCode.
- I update the routing when a new model comes out. I also look for work to put spare usage into before a limit resets.

### 4. Talk to one agent, and let it run the others

One agent can take your message, start a worker for each job, track it and close it. I don't always work this way, but it's a good thing to do, and my setup for it is in `examples/front-door/`.

- When I work this way, I stop routing work and tracking threads myself. Inside a big job I still work in the threads directly.
- Any of my agents can show me a review surface when I ask: everything waiting on me, refreshed, each with a recommendation and a link.

### 5. Open many threads and keep them close together

Start a thread for each job, so you're never sitting around waiting for one agent. Keep the jobs related, so your head stays in one context.

- I open as many threads as I can actually respond to. The limit is how much you can juggle.
- One agent per area helps. I have one for my job and one for my own work. Everything related sits in one context, and I work with one agent at a time.

### 6. Run work while you're away

A job that needs no decision from you can run overnight, and your morning becomes review. My framework for this is in `examples/nightly-run/`.

- What works for me: a numbered list of outcomes with a check for each, tests before anything merges, and a morning report against the list.
- One of my projects has run this way for more than a month, mostly while I'm doing other things. It still requires effort, but I get far more out of my time, and I keep tuning how it runs.
- You won't get it right the first time. Each run shows you what to fix, and getting better at it is your own skill.

## Close the loop

### 7. Build systems that review, then fix the system

Set up checks that an agent's work has to pass before it reaches you. When you still have to correct something, change the system so that correction doesn't come back. How I build one is at the end of this page, with more in `guide/06-frameworks.md`.

- I use few skills now. The models are good enough at general work. What they can't know is my standard for one project.
- That standard lives in a framework inside the project. My design system is one: every rule has a check you can make on a screenshot, with my feedback logged behind it. My animation system is another, with a gate at each stage.
- An agent builds from the framework, and a reviewer checks against it before I look. When I correct something, it becomes a rule, so I don't say it twice.
- On some projects a change also goes through tests and independent reviewers before I check it myself.

### 8. Question everything

A system that runs can still waste effort or check the wrong thing. Stay involved enough to notice.

- Are two independent reviews worth it for this job? Do all of these tests need to run every time?
- Look at what a passing test actually checks. A test can pass and check nothing.
- When I notice something like that, the fix goes back into the system.

### 9. Review by looking

Judge the result itself, the way the person it's for will see it.

- I ask for one plain sentence on what changed and a before and after. I don't read the code.
- It works for a product, a PR or an animation. My animations are built in stages: script, stills, a rough cut, then motion. I review each stage by watching it.

### 10. Measure your own systems

Treat your own way of working as something to count and improve.

- I had my corrections to my main agent counted and sorted by theme, then changed its rules to remove the biggest one.
- My frameworks keep a ledger of my feedback, so I can see which corrections keep repeating.
- When a correction keeps coming back, I automate it. Some of those fixes run on a schedule.

## Keep it growing

### 11. Reuse what you've already built

Look for connections between what you already have, what's available and what you need next. A lot of work can be reworked and reused.

- I built a system for my own business. For my job I copied it and moulded it to fit, which saved building the whole thing again.
- It worked because the two jobs are on a similar theme.

### 12. Keep up with what's changing

Tools and models change fast, and it's hard to predict what will be possible next.

- It's easy to believe you're already working at full pace. Things keep getting faster.
- I follow tech news and people who show how they actually work. Most of what I try starts with seeing someone else do it.
- There's always more to learn, and keeping up is the only way forward.

## How I build a framework

Idea 7 says my standard for a project lives in a framework. This is how I make one and what I do with it. You don't have to copy it.

1. I start by reacting to real work. What I say about a rough version gets logged with the date.
2. When a correction matters or comes up twice, it becomes a rule. Each rule gets a check someone can make by looking, or a script.
3. I keep the examples I accepted and the directions I rejected, with the reason.
4. Every brief points at the framework. The agent that builds reads my latest feedback, the rules and the accepted examples first.
5. A separate agent checks the work against the rules before I see it. An old fault that comes back blocks delivery.
6. Where a review is expensive, I add a gate. I approve one cheap sample before the full build starts.
7. It all lives in the project's files, so any agent on any model can pick it up cold.
8. I count what repeats in the feedback log, then fix the rule or the check.
