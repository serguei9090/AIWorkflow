# Triad Orchestration Workflow v1.0

This workflow describes the default interaction pattern for the Antigravity-Gemini-Jules triad.

## Steps

1. **Intake & Planning**
    - Antigravity reads the user request.
    - Antigravity checks `.agents/rules` for constraints.
    - Antigravity updates `docs/track/TODO.md`.

2. **Work Assignment**
    - IF task is < 3 files and < 200 lines: Call **Gemini CLI**.
    - IF task involves system-wide refactoring or complex testing: Call **Jules**.
    - IF task is documentation only: Call **Gemini @doc-agent**.

3. **Execution & Validation**
    - Gemini/Jules executes the change.
    - Pre-commit hooks (managed by Antigravity) run quality checks.
    - Results are verified against the task ID.

4. **Completion**
    - Antigravity updates `docs/track/TODO.md`.
    - Final summary is shared with the user.
