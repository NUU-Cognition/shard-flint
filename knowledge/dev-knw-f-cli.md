---
description: "The map of the Flint CLI reference: each intent with its first command and the leaf that holds the full commands, flags, exit codes, and rules"
orbh-sessions:
  - "[[bd0b60bc-bca8-4b9c-8c66-ee82ccbfb5bb]]"
  - "[[87347e6b-2363-4434-9a98-f1d641049fa7]]"
  - "[[97c9f9ca-46fb-41d8-a7c1-c1a1e099f8b9]]"
  - "[[2ed34533-a12f-4692-a0b1-e88495548403]]"
  - "[[c08435a9-8e1d-4833-adf5-99a2928c5669]]"
  - "[[96f34e4f-b89e-4f22-b801-38f3ad1668fe]]"
  - "[[6ca3f8d9-0148-433a-b327-1d355a60a895]]"
  - "[[ec731b56-92e3-425a-9d01-bed0e4fc3365]]"
  - "[[0e5e27b5-779f-4068-941e-a93a7a39d3c8]]"
  - "[[1fe72314-c531-4439-81fd-b8f136b7e2cc]]"
  - "[[65e535a9-3f77-404f-80b7-32bd43e9ca77]]"
  - "[[a6b4b0bd-1465-4645-b800-e12693e58dfa]]"
  - "[[b61b6398-0bf0-4b33-81ef-df08f56f2fc5]]"
  - "[[ffb27033-03e2-4fb2-850c-a9f83a880880]]"
  - "[[5e7386c8-d7ac-4fbb-886d-6f9e5a41023b]]"
  - "[[d0c32612-4481-4a28-b4d5-75859b6e590e]]"
  - "[[ec13c5bf-9eab-4982-b35a-cffc13d48950]]"
orb:
  - "@v1/nuucognition/session/342542ae-e47b-4383-9837-13aaabc74c64#flint/nuu-orbh"
  - "@v1/nuucognition/session/f0af5aeb-4ff5-4424-aefb-a4176b6b5a3b#flint/nuu-flint"
  - "@v1/nuucognition/session/b86e299c-e11f-481d-843e-6d75072f053b#flint/nuu-flint"
  - "@v1/nuucognition/session/4db340d2-6b37-4e68-b91c-e38fb1179d9f#flint/nuu-flint"
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
orbh-fleet:
  - flint-cleanup-1122
---

# Knowledge: CLI Reference

This file is the map of the Flint CLI reference. Each leaf holds the full commands, flags, exit codes, and rules of one area. Find your intent, run the first command, and read the leaf before you run a command that writes.

## Routes

| Intent | First command | Leaf |
|---|---|---|
| Create, number, pin, rename, or delete a Mesh artifact | `flint helper artifact create <Type> --title "<T>"` | [[dev-knw-f-cli_helpers]] |
| Set up a machine, change your Name or the org, create a Flint, repair a failure | `flint whoami`, `flint doctor` | [[dev-knw-f-cli_setup]] |
| Find, load, install, build, update, broadcast, or uninstall a shard | `flint shard list`, `flint shard start <ref> [--brief]` | [[dev-knw-f-cli_shards]] |
| Run a shard workflow as a durable record | `flint shard invoke <ref> <workflow>` | [[dev-knw-f-invocations]] |
| Make the files match the lock and the declarations | `flint sync --dry-run`, then `flint sync` | [[dev-knw-f-cli_sync]] |
| Exchange history with origin | `flint git sync` | [[dev-knw-f-cli_sync]] |
| Install or run a module, a cron schedule, a direct message, an env value | `flint module list` | [[dev-knw-f-cli_modules]] |
| Name a thing on this machine, or own a Git repo | `flint references` | [[dev-knw-f-cli_references]] |
| Manage the Tinderbox of this Flint | `flint tinderbox status` | [[dev-knw-f-cli_tinderbox]], then [[dev-knw-f-tinderbox]] |
| Open a Flint in Obsidian, repair the vault registry | `flint open` | [[dev-knw-f-cli_obsidian]] |
| Send files to another Flint, process the inbox | `flint send <target> <title> <instructions> <files...>` | [[dev-knw-f-cli_inbox]] |
| Create, build, release, or migrate a shard or a module | `flint shard start knap` | The Knap shard |

## Three Commands, One Job Each

`flint sync` makes the files match the lock. `flint shard install` makes the lock match the specs of `flint.toml`. `flint git sync` exchanges history with origin. The details are in [[dev-knw-f-cli_sync]] and [[dev-knw-f-cli_shards]].

## Former Sections

A link of the form `knw-f-cli § <Section>` names a section that is now in a leaf:

| Section | Leaf |
|---|---|
| Artifact Helpers, Session Pins, Rename, Delete | [[dev-knw-f-cli_helpers]] |
| Setup, Identity, and New Flints; The Computer Flint; Doctor and Fix; Updates and the Release Check | [[dev-knw-f-cli_setup]] |
| Shard Discovery, Shard Browsing, Shard Manifests, Shard Invocations, Shard Install / Update, Shard Versioning, Shard Setup, Shard Migrations, Shard Scripts | [[dev-knw-f-cli_shards]] |
| Sync | [[dev-knw-f-cli_sync]] |
| Modules, Crons, Direct Messages, Env Files | [[dev-knw-f-cli_modules]] |
| References, Workspace | [[dev-knw-f-cli_references]] |
| Tinderbox | [[dev-knw-f-cli_tinderbox]] |
| Obsidian, Other Useful Commands | [[dev-knw-f-cli_obsidian]] |
| Send / Inbox | [[dev-knw-f-cli_inbox]] |
