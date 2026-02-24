---
name: gsd-execution-rebrand
description: Execute and install allsxxing/GSD with full rebrand migration from allsxxing/get-shit-done. Use for environment setup, deterministic runbooks, CI/release readiness, migration checklists, and rollback planning.
---

# GSD Execution + Rebrand Skill

## Required Inputs
- `repo`
- `target_name` (default `GSD`)
- `environment` (`dev|stage|prod`)
- `execution_target` (`local|container|ci`)

## Procedure
1. Discover runtime stack, entrypoints, and config surface.
2. Install dependencies and verify lockfile integrity.
3. Execute runtime startup path.
4. Validate build/test/healthcheck outcomes.
5. Rebrand references from `get-shit-done` to `GSD`.
6. Emit cutover and rollback instructions.

## Output Format
Return in exact order:
1. `Summary`
2. `Install Commands`
3. `Run Commands`
4. `Validation Commands`
5. `Rebrand Change List`
6. `Cutover + Rollback`

## Rebrand Mapping
- Repo: `allsxxing/get-shit-done` → `allsxxing/GSD`
- Name: `Get Shit Done` → `GSD`
- Binary (if applicable): `get-shit-done` → `gsd`
- Container image (if applicable): `get-shit-done` → `gsd`

## Quality Gates
- Build passes.
- Tests pass.
- Install steps are reproducible.
- Runtime healthcheck passes.
- Legacy naming references are resolved.
