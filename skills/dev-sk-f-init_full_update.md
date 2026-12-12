---
description: "Research entire Flint and rewrite Init from scratch"
orb:
  - "@v1/nuucognition/session/f0af5aeb-4ff5-4424-aefb-a4176b6b5a3b#flint/nuu-flint"
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
orbh-fleet:
  - flint-cleanup-1122
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start-dev f` if you haven't already.

# Skill: Full Flint Init Update

Perform a comprehensive research pass across the entire Flint and rewrite `Mesh/(System) Flint Init.md` from scratch.

# Input

- (None — this skill researches everything autonomously)

# Actions

1. **Research the Flint.** Spawn multiple parallel subagents to gather the full current state:
   - Read `flint.toml` for the configuration and the references of the Flint
   - List all shards in `Shards/` and their versions
   - Scan `Mesh/Types/Increments/` for the active increment and recent history
   - Scan `Mesh/Types/Tasks/` for active task count and status distribution
   - Scan `Mesh/Types/Plans/` for active plans
   - Scan `Mesh/Types/Workspaces/` for active workspaces
   - Run `flint references --json` for the references of the Flint (each name with its path, or not fulfilled) and the workspace repos (each with its folder)
   - Read each codebase that has a path on this machine for its development commands and its current state

2. **Synthesize findings.** Combine all research into a coherent overview:
   - What this Flint is about (its purpose)
   - Current state (active increment, recent milestones)
   - Active workspaces and their status
   - Navigation guide (dashboards, key folders)
   - Installed shards with purposes
   - References with paths
   - Development commands

3. **Rewrite the Init.** Generate a complete new `Mesh/(System) Flint Init.md` following [[dev-tmp-f-flint_init-v0.1]]. Replace the existing file entirely.

# Output

- Completely rewritten `Mesh/(System) Flint Init.md` reflecting the true current state of the workspace
