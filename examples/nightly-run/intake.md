# Nightly intake

Turn the request into a fixed run plan named `tonight.md`. Record the exact request, its time zone and its source link. Resolve facts from the live project and decision records. Ask once for missing authority or a prerequisite only the user can supply.

1. List a bounded set of outcomes in priority order. Give each an owner role and a check that proves what the user will see. Put deferred requests under Not tonight with a reason.
2. Record the approved actions, exclusions and expiry. Identify any merge or release gate with its exact source.
3. Record the run folder, lead, worker slots, target branch, required hosts, report deadline, run limits and delivery route.
4. Save the outcome list as `outcomes.json`. Use this shape and start each entry in `todo`:

```json
[{"id":"O1","see":"<visible result>","check":"<proof>","priority":1,"owner":"builder","state":"todo","evidence":""}]
```

## Go or no-go

- Confirm each retained outcome has an owner, proof and authority.
- Check host access, capacity, required sign-ins and available usage.
- Prove one stage using the real launch path. Check the merger and sweep schedules if used.
- Start outcomes that pass. Defer the rest with the exact blocker.

Reply with the outcome count, lead link and report deadline, or the exact blocker that prevents a start.
