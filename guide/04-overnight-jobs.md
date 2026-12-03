# Overnight jobs

A job that needs no decision from you can run while you're away. Your next morning is review.

Making sure an overnight job actually gets done is its own framework. Mine came from a lot of runs that went wrong first. Yours won't be right the first time either. Each run shows you what to fix, and getting better at it is your own skill.

## The brief

Hand one thread a brief with these parts:

1. **Outcomes, numbered.** Each one says what you'll see when it's done and how to check it. Narrow lists finish. Broad asks go idle.
2. **Limits.** What it must not do: for example no merging, no deploying, no messages to anyone, no live accounts.
3. **Stop rules.** One fix round per item, then park it for the morning. The same error three times: stop that item and write why.
4. **Report.** "When you finish, write a morning report: one line per outcome marked done, partly done or not done, with the proof."

## My framework, for bigger runs

Once single jobs work, a run with several workers needs more structure. Mine is in `examples/nightly-run/`, with one file per step:

| File | What it does |
|---|---|
| Intake | Turns what I said into tonight's plan and a numbered list of outcomes. |
| Lead brief | One lead agent plans, assigns, verifies and reports. |
| Worker rules | Each worker owns one outcome and one branch. An independent reviewer checks it. |
| Merger | One owner for anything that merges, and only after the tests pass. |
| Sweep | A scripted check on a schedule. It starts a model only when something has failed. |
| Morning report | Each outcome marked against the original list, with proof. |

Two skills sit beside it. `session-control` picks the shape of a long job and keeps approved work moving without stopping to ask. `fleet` places work on the right machine.

## Next morning

1. Read the report against your own numbered list.
2. Check the proof yourself: open the page, run the thing on a real input, look at the before and after.
3. Anything partly done gets one line on why and what happens next.
4. Write down what went wrong with the run itself and change the brief or the rules. That's how the framework gets built.

## Good first overnight jobs

- Run 20 real questions through a prompt or GPT, with the old and new instructions, and mark which answer is better and why.
- Screenshot every page of a website on desktop and list the layout problems, with a still for each.
