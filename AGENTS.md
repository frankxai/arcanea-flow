# arcanea-flow — Agent Instructions

Read `CLAUDE.md` first when present. This file is the cross-agent entry point.

## Repo Role

`arcanea-flow` contains Arcanea workflow primitives. Treat it as shared infrastructure used by other Arcanea systems.

## Work Pattern

1. Inspect package scripts and source layout before editing.
2. Preserve public package behavior and backward compatibility.
3. Prefer tests or narrow smoke checks for workflow changes.
4. Do not touch unrelated dirty/untracked files.

## Commands

```bash
pnpm test
pnpm build
git status
```

If package scripts differ from the registry, update the registry after verification.


## Skill spine

Four owned skills are canonical in this repo's skill directory: `ambition` (Altitude/Depth/Range), `spec-spine` (only spec entry point), `outside-judge` (only authority on done; evidence ladder 0-5), `agent-loop` (PLAN -> BUILD -> VERIFY -> RECORD, state at `.loop/<slug>.md`).

Upstream is vendored and pinned, not copied: `addyosmani/agent-skills` 0.6.19 and `cursor/plugins/pstack`. Routers `pstack` and `agent-skills` index them.