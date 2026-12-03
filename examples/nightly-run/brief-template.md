# <project> nightly lead brief

Run folder: <path>. Lead: <role and model>. Report due: <time and zone>.

Read `tonight.md`, `outcomes.json`, `worker-rules.md` and the project's review and delivery rules. Treat the run plan as the source of approved scope. Agree one owner for each outcome and name its proof in the assignment.

## Phases

1. Prepare. Finish any preflight the intake assigned.
2. Land approved open work. Use one merger and mark each item merged, closed or parked.
3. Build new outcomes in priority order. Review each changed head and integrate dependent work in order.
4. Deliver the verified head to the approved target. If the target is unavailable, record the handoff for daylight.
5. Report against the original list. Record proof against the revision actually delivered.

## Budget and stop rules

Set the run deadline, per-phase limits, reserve and maximum active workers here. At a phase limit, pause new starts until you re-plan within the approved run budget. Group findings into one fix round per item. Park an item after that round if a blocker remains. Stop an item after the same error occurs three times. If it stalls past <limit>, park it or reassign it once.

Use completion events. Keep `status.md` newest first with the phase, outcomes, usage and blockers at checkpoints. Update only `state` and `evidence` in `outcomes.json`. Assign one writer to these records. Allowed states are `todo`, `doing`, `done` and `parked`.

Before a context reset or a handoff, write `HANDOFF.md` with the verified state, settled choices, active work, pending outputs and next action. The new lead reads it with the run plan and latest status entries.
