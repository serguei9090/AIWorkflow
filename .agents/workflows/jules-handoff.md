---
description: jules-handoff - Triggers the jules CLI for asynchronous task processing and syncing results.
---

For detailed information on Jules CLI commands and usage guidelines, refer to the [Jules CLI Documentation & Rules](../../.agents/rules/JulesCLI.md).

1. **Verify Local State**: Ensure your local build artifacts are up-to-date if Jules needs them.
2. **Commit Current Work**:
// turbo
`git add . ; git commit -m "chore: Local changes before handoff"`
3. **Trigger the Session**:
```powershell
jules remote new --repo . --session "<Insert task description here>"
```
4. **Monitor Status**:
```powershell
jules remote list --session
```
5. **Inspect the Result**:
```powershell
jules remote pull --session <ID>
```
6. **Apply the Patch**:
// turbo
`jules remote pull --session <ID> --apply`
26. **Log State**: Update `docs/track/JULES.md` with the new State/Branch info.
27. **Verification**: Run relevant project verification steps.
