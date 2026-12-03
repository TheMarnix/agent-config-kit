# How I route work

This is how I decide which model does which job, and which account it runs on. It's my approach. Change it to whatever you think works best.

One file holds it. Every agent reads that file, so one edit changes all of them. To start, list the kinds of job you give agents. Give each kind one model and one reason.

## Roles

| Role | What it does | My choice today |
|---|---|---|
| Lead and judge | Works out what I want, makes the calls, judges the result. Strategy and taste stay here. | Opus, Fable |
| Builder | Builds, tests, fixes and investigates. | Sol |
| Bulk reader | Pulls facts out of a lot of material into a fixed format. | Luna, Terra |
| Cross-family reviewer | Checks work that a model from the other family wrote. It catches different mistakes. | Sonnet for GPT work, Sol for Claude work |
| Quick helper | File search and small lookups inside a session. | Haiku |
| Search on X | Posts and threads. | Grok |

## Rules

1. **Leads orchestrate, builders do.** The strongest model plans, hands work out and checks it. It does not do routine work.
2. **Never hand work upward.** A lead does not give routine work to a model stronger than itself, or at a higher effort. An independent reviewer is the exception.
3. **Medium effort by default.** Raise it only when medium has failed or the problem is hard.
4. **Set the model and effort on every launch.** Never leave a tool's default.
5. **The other family reviews.** Whoever did the work, a model from a different family checks it before I see it.
6. **When unsure, pick the builder.** Move a job up to the lead when the result fails review twice, or when the job is mostly judgment.
7. **Keep the model fixed inside a thread.** Changing it part way makes the thread re-read its whole history.

## Usage routing

Most plans give an allowance that resets on a schedule. What is unused at the reset is lost.

- Rank your accounts by allowance left per day until the reset. Start new work on the top one.
- Spread work across accounts. When everything runs on one and it hits its limit, every thread stops at once.
- Send bulk work to the cheaper family. Keep the strong model's helpers few.
- When an account hits its limit, move its threads once, resume them, and note it.
- Before a reset, look for worthwhile work to put the spare allowance into.

## Keeping it current

- **New model:** read the release notes and independent evaluations. Then run it against the model it might replace, on one real past task. Give it a role, or park it with the reason.
- **Real results:** when a model keeps failing review, or keeps beating its role, change its line.
- **Gone:** move its role to the closest live model.
- Date every change.

To use it, copy this file as `MODELS.md`, change the choices to your own, and link it from `profile/AGENTS.md` so every agent reads it.
