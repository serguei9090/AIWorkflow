---
command: /jules-loop
description: Automated Vibe-to-Code Cycle
---
## Execution Logic
1. **Spec Extraction**: Read the active task in `docs/track/TODO.md` and its detailed spec in `docs/TODOC/<ID>.md`.
2. **TDD Specification**: Create Pure TDD tests with strict typing. AI is faster with pure code definitions than English abstraction parsing.
3. **Snapshot**: `git add . && git commit -m "pre-jules: [task-id]"`
4. **Invocation**: Execute `gemini -y -p \"Run @jules-agent to fulfill task [task-id]\"`.
5. **Autopass Loop**: Run relevant test suites. If failures occur, agents must iterate in the background for up to 3 cycles to achieve green status.
6. **Reporting**: On success (or limit reach), generate a report detailing changes and performance benchmarks.
7. **Merge**: Finalize with `git commit -m \"jules-complete: [task-id]\"` and log success in `docs/track/JULES.md` and `telemetry.csv`.
