---
description: "Flint Init system file structure"
orb:
  - "@v1/nuucognition/session/f0af5aeb-4ff5-4424-aefb-a4176b6b5a3b#flint/nuu-flint"
orbh-fleet:
  - flint-cleanup-1122
---

# Filename: Mesh/(System) Flint Init.md

/* This is the overview file of the Flint. It's the first thing every agent reads when starting a session.
   It should provide a complete, concise overview of what this Flint is about and how to navigate it.

   This file is installed with `once: true` — it gets created once, then maintained by agents using
   [[dev-sk-f-init_update]] and [[dev-sk-f-init_full_update]].
*/

```markdown
---
id: [generate-uuid4]
tags:
  - "#f/init"
---

/* Flint-specific instructions go here — anything unique to this Flint that agents need to know. */

# [Flint Name]

[detailed paragraph description of what this Flint is about and its primary purpose. Try to make this timeless. We don't want to update this very often]

## Shards

/* The shards installed for this Flint's purpose, and why. Update this list when a shard is installed or removed.
   Do not list the core shards (Flint, Orbh); list only the shards chosen for the purpose. */

| Shard | Why it is here |
|---|---|
| [[Shard name]] | [one line: the capability this Flint uses it for] |
(continue)

/* If the operator has not yet said what this Flint is for, keep the line below and run [[dev-sk-f-shard_browse]] when they do. */
[Optional: "Purpose not yet set — follow [[dev-sk-f-shard_browse]] once the operator states the purpose."]

## [Monorepo|Repo] Overview

/* If the Flint relates to a codebase, describe the codebase structure here. */

[Description of the codebase structure, key packages, and how they relate. Give the name of the codebase as `flint references` lists it: a reference (a path on this machine) or a workspace repo (`Workspace/Repos/<name>/`)]

(continue if there are more than 1 repo etc)

# Entry

[Here you can add hyperlink references to important files inside of the flint, the describe what they are]

- [[hyperlink]]
	- [describe what this is, a summary etc]
(continue)

```
