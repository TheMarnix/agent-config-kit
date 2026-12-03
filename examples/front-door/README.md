# Front door kit

Give each domain one main agent in T3 Code. It takes requests, opens worker threads, tracks the work in an index and checks delivery. Use a domain with a clear owner and a small set of projects.

1. Create a private workspace for the front doors. Keep the real index and decisions there.
2. Put the shared rules in the workspace root. In Claude Code, use `CLAUDE.md`. In Codex, copy it to `AGENTS.md`. For another harness, put the same text in the project instruction file it reads. Keep the copies in sync.
3. Create one folder per domain. Copy `AGENTS.md.template`, `INDEX.md.template` and `decisions.md.template` into it and remove the `.template` suffix. Add the domain rules to the instruction file your harness reads. If it only reads the domain folder, include the shared rules there too.
4. Fill in `MAP.md.template` at the workspace root and save it as `MAP.md`. Start with one workspace and one execution host if that is all you need.
5. Register the domain folder and each worker project in T3 Code. Start one front-door thread for the domain. Choose any available harness that can read your project and track threads. Pin the thread if the client supports it.
6. Ask the front door to handle one small task. Confirm it has read the shared and domain rules. Check that it can open a worker in the right project, record the link and verify the result. If thread creation or live state is unavailable to the harness, identify the missing capability before relying on it.

Start by copying the templates to your own workspace. The installer does not load examples. Workers inherit their own project rules and get instructions for the task in their briefs. The routing files stay with the front door.
