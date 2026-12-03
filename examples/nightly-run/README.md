# Nightly run kit

Run a bounded set of approved outcomes while the user is away. Use a short run plan and standing instructions. Test one stage through the real launch route before leaving it unattended.

1. Use [intake](intake.md) to write `tonight.md` and `outcomes.json` in a private run folder.
2. Fill in the [lead brief](brief-template.md). Copy the [worker rules](worker-rules-template.md) into the run folder as `worker-rules.md`.
3. Add one [merger](merger-template.md) if the run includes approved merges. Set up the [sweep](sweep-template.md) if your tools can check state and trigger recovery. These files describe the workflow. Supply and test your own scheduler and check command.
4. Confirm go or no-go before starting. Launch the lead and record its link in the domain index or project tracker.
5. Read the [morning report](morning-report-template.md) against the original outcomes and current delivery state.

## Fill once per project

Record the source repository, target branch, required checks, review policy, approval boundaries and delivery target. Define what counts as landed and what evidence proves delivery. Set the report deadline and time zone. Set time, usage, concurrency and storage limits to suit the available tools. Merging and delivery are optional phases. Use an authorised non-live destination for trials.

The lead plans, assigns, verifies and reports. Each worker owns one outcome and branch. An independent reviewer checks the work. The merger owns the target branch gate. Combine roles only where the review remains independent and the merge has one owner.

The invented [website example](example-website/tonight.md) shows a small run.
