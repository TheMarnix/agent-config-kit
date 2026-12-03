# Merger

Use one merger per target branch. If scheduled, use an exclusive lock scoped to the target. Keep a heartbeat and track the owner. Recover a stale lock only when both the heartbeat has expired and the owner is confirmed stopped. Read `merger-handoff.md` before retrying.

## Gate each change

Verify authority, target, ready state, required checks, independent review and evidence on the current head. Reuse the review for an unchanged head. Apply the project rules when a head changes. Park a change that still fails after its fix round.

## Test the combined result

1. Record the target revision. Build a candidate from it with the eligible heads in dependency order. Return conflicts to their owners.
2. Run the full required suite on the candidate. Isolate a real failure with a bounded number of smaller batches. Park unresolved batches.
3. Confirm the target is still at the recorded revision. If it moved, build and test a fresh candidate. Land only the tested contents through the host's protected merge route. Use a route that detects target movement at merge time, or park the batch.
4. Read the target back and compare its contents to the tested candidate. Record what landed and any approved delivery or rollback action.

Write `merger-handoff.md` with the target revision, candidate result, parked changes and next action. Release the lock after the work ends or after a safe handoff. Track any late proof in the morning report.
