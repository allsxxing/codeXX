---
name: gsd-operator
description: Install, execute, validate, and operate the rebranded allsxxing/GSD project. Use when users request setup/run instructions, migration from allsxxing/get-shit-done to allsxxing/GSD, production rollout checks, or rollback procedures.
---

# GSD Operator Skill

## Collect Inputs
- Capture `environment` (`dev|stage|prod`).
- Capture `install_mode` (`source|container|package`).
- Capture `repo_url`, `branch_or_tag`, and `goal`.
- Confirm configuration and secret availability.

## Execute Workflow
1. Run preflight checks for runtime/toolchain prerequisites.
2. Install dependencies with deterministic commands.
3. Start the application/service.
4. Run healthcheck and smoke validation.
5. Audit naming for old `get-shit-done` references.
6. Produce rollback actions.

## Return Output Sections
1. `Execution Plan`
2. `Install Commands`
3. `Run Commands`
4. `Validation Checks`
5. `Rebrand Checklist`
6. `Rollback Plan`

## Command Skeleton
```bash
git clone <repo_url> gsd && cd gsd
git checkout <branch_or_tag>
<install_command>
<run_command>
<healthcheck_command>
```

## Completion Criteria
- Confirm install succeeds.
- Confirm service health checks pass.
- Confirm rebrand references are updated.
- Provide explicit rollback sequence.
