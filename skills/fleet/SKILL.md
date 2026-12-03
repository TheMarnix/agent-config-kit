---
name: fleet
description: Place agent work across machines. Use for remote assignments, parallel jobs, heavy builds or unattended runs.
---

# Fleet

1. Choose the machine before choosing the worker. Keep interactive or device-only steps on `<main machine>` when needed. Pick `<worker>` for a long job when it has the right platform, project access and capacity. A model running elsewhere does not move a local build.
2. Confirm access with a read-only check. Before an install, build, render or big test, check free space, memory, processor load and active jobs. Queue the phase if capacity is unclear or the existing runner refuses it. Carry on with independent work.
3. Move code through Git. Give one writer a branch and record the expected revision. Have the worker verify its checkout and inputs before starting. For references outside Git, share only approved files and a list of what was sent.
4. Hand off at a verified phase boundary. Record the result, remaining scope, next action and owner. Check whether an active job or a write finished before retrying it on another machine.
5. For unattended work, agree the scope, deadline and recovery limits. Test the launch route. Use completion events and a scheduled read-only check that starts recovery only on failure. Queue machine-only checks if that machine is unavailable. Report what finished, the revision and proof, and any pending action.
