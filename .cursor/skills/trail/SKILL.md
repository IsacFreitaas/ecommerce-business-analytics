---
name: trail
description: Uses Trail-code (formerly graft) for repo context, learnings, and blast-radius checks in this project. Use for any task in ecommerce-business-analytics before grepping or opening source, and whenever the user mentions trail, graft, code map, or learnings.
---

# Trail-code

This repository is wired for **Cursor** (Grok Build) with Trail-code. The CLI is `trail`. The graft map lives in `.trail/cache/` (local, gitignored). Shared memory lives in `.trail/learnings/`.

## Before exploring source

1. If you are new to this repo, run `trail map`.
2. For the current task, run `trail ask "<question>" --source`.
3. Read matching files in `.trail/learnings/` when they exist.
4. Open source only at the `file:line` spans the graph returns.

## Match the command to the task

| Need | Command |
| --- | --- |
| Orientation | `trail map` |
| Ranked answer with code | `trail ask "<question>" --source` |
| Whole definition | `trail ask "<question>" --source --full` |
| Every occurrence | `trail grep "<literal>"` |
| File API | `trail skeleton <file>` |
| Callers | `trail callers <symbol>` |
| Callees | `trail callers <symbol> --direction out` |
| Diff vs learnings | `trail check` |
| Save a learning | `trail note` |
| After large edits | `trail build` |

Do not fall back to raw `grep`/`find` on indexed files until `trail grep` has been used. Unindexed files (docs, CSV, SQL, notebooks) may be read directly.

## This project's unindexed sources of truth

Trail currently indexes Python under `src/` and `scripts/`. Power BI work is specified in:

- `docs/powerbi_semantic_model.md`
- `docs/powerbi_measures.md`
- `docs/powerbi_dashboard_specification.md`
- `docs/powerbi_setup_guide.md`
- `docs/analytical_metrics.md`
- `docs/business_questions.md`

The report artifact is `powerbi/ecommerce_business_analytics.pbix`.

## Cursor files owned by Trail-code

- `.cursor/rules/trail.mdc`
- `.cursor/mcp.json`
- `.cursor/hooks.json`
- `.cursor/hooks/trail-hooks.cjs`
- this skill: `.cursor/skills/trail/SKILL.md`

Re-run `trail init --agents cursor --no-global` to refresh Trail-owned Cursor files. Do not mix other agent wiring into those files.
