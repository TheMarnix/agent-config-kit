# Your main thread

The idea: you talk to one agent in one pinned thread. It opens a thread for each job, tracks them and tells you what needs you. You stop routing work yourself. I don't always work this way, but it's a good thing to do.

Mine has been through a lot of rounds. The small version below is where it started, and it's enough to be useful.

## The small version

1. Make a file called `INDEX.md` in your work folder. Use the layout below.
2. Pin one thread and give it a name. Tell it: "You are my main thread. Read INDEX.md at the start of every turn and update it before you finish."
3. When you get a new job, tell the main thread. It writes the line and starts a new thread for the job. In T3 Code, agents can open and read other threads.
4. Ask it "what needs me?" when you sit down. It reads INDEX and each job thread's last result, and gives you a short list.

```
# <name> index (updated DD/MM HH:MM)
## Waiting on me      - <question> | why it matters | <thread link>
## In flight          - <job> | <thread link> | <state>
## Queued             - <job> | why it's waiting
## Decided            - DD/MM <decision> | <who said it>
## Parked             - <job> | why it's parked
```

Keep a `decisions.md` in each project for product, wording and design decisions, one dated line each. INDEX is only for routing.

## Rules that made mine work

- One thread per outcome. Check INDEX before starting a new one, so you don't get duplicates.
- Each job thread ends with one short result: what changed, what is checked, what needs you.
- The main thread reads a job thread once when it finishes. It doesn't keep re-reading to see if it's done.
- Open is not done. The main thread checks each result against what was asked before it closes the line.
- "What needs me?" gets a fresh answer every time: each item with the decision, a recommendation and a link.
- Keep INDEX short. Move detail into the job's own files.

A fuller version, with a rules file and templates, is in `examples/front-door/`.

## One per area

Once one main thread works, the same pattern splits by area. I have one for my job and one for my own work. Each has its own INDEX and its own rules, and everything related stays in one context. I work with one at a time.

Inside a big job I still talk in the job's own thread. The main thread doesn't relay that.
