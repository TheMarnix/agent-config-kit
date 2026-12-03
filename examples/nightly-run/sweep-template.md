# Scheduled sweep

Use two pieces on one agreed schedule, and provide both for your own tools. A read-only check command records a short result and exits non-zero when a check fails. A separate dispatcher starts a recovery session only on that failure. Test both the normal result and an alert before the unattended run.

## Check

- Lead state against the remaining outcomes.
- Merger's last completed run and lock state, if enabled.
- Host availability and resource floors.
- Time and usage against run and phase limits.
- Age of the last checkpoint and any change awaiting its owner.

Record the time, checks and result in `sweeps.md`. Choose intervals and stale thresholds in the run plan. Use events for routine worker and CI completion.

## Recover

Read `tonight.md`, the failing check and the last few status lines. Queue one specific recovery action per affected owner. Resume an idle lead from its handoff, flag a stalled item, or pause new starts on a constrained host. Keep a verified single merger owner before attempting recovery. Escalate missing authority and unresolved access in the report. End the sweep schedule at the run deadline.
