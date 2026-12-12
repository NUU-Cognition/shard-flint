---
description: "The map of the Tinderbox reference: what a box is, the safety essentials, and the leaf for the box files and local sync, the members and repos, and the transport and commands"
orbh-sessions:
  - "[[2ed34533-a12f-4692-a0b1-e88495548403]]"
  - "[[c08435a9-8e1d-4833-adf5-99a2928c5669]]"
  - "[[96f34e4f-b89e-4f22-b801-38f3ad1668fe]]"
  - "[[6ca3f8d9-0148-433a-b327-1d355a60a895]]"
  - "[[0e5e27b5-779f-4068-941e-a93a7a39d3c8]]"
  - "[[1fe72314-c531-4439-81fd-b8f136b7e2cc]]"
orb:
  - "@v1/nuucognition/session/f0af5aeb-4ff5-4424-aefb-a4176b6b5a3b#flint/nuu-flint"
  - "@v1/nuucognition/session/4db340d2-6b37-4e68-b91c-e38fb1179d9f#flint/nuu-flint"
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
orbh-fleet:
  - flint-cleanup-1122
---

# Knowledge: Tinderbox

The model of the Tinderbox and the `flint tinderbox` commands. Read this file before you run a `flint tinderbox` command. This file is the map. Read the leaf of your intent before you run a write command. The command table of [[dev-knw-f-cli_tinderbox]] is the short form. The spec is [[(Spec) Tinderbox System]].

## What a Tinderbox is

A Tinderbox (the box) is a folder that holds many Flints as one unit. Each Flint of the box is a member. The box is not a Flint, and a Flint is a member of at most one box. Most Flints are in no box.

The folder of a box is `(Tinderbox) <name>`. It is a Git repository: the box repo. The box repo tracks `tinderbox.toml`, `tinderbox.json`, and `.gitignore`. It does not track the members, `Repos/`, or `.tinderbox/`. Each member and each repo is its own Git repository. `.gitignore` of the box lists the folder of each owned member, `Repos/*/`, `.tinderbox/`, and `/.tinderbox-*/` (the staging folders of a clone or an import). It does not list a reference member, because a reference member is outside the box.

A member is a normal Flint. `flint sync` and `flint git sync` work in a member as in any Flint. The box adds three things: one intent for many Flints, one local sync for all of them, and one transport for all of them.


## Safety Essentials

The full rules are in [[dev-knw-f-tinderbox_transport]] § Safety rules. These rules come first:

- **Know which box you are in.** A command acts on the nearest `tinderbox.toml` above the current folder. Never run a write command in a box that you do not own.
- **Preview first.** Run `--dry-run` where it exists (`sync`, `heal`, `dissolve`). `org set` without `--apply` is a plan.
- **Use the commands, not the file system.** Do not move, rename, or delete a member folder by hand.
- **Some commands move or delete folders.** `start`, `import`, `remove --move-out`, `dissolve --move-to`, `rename`, `heal`, and `flint move` move folders. `repo remove --purge` deletes a clone.
- **The write gate comes first.** A write command refuses a newer or malformed record before its first effect.

## Routes

| Intent | First command | Leaf |
|---|---|---|
| Read the state of the box and each member | `flint tinderbox status`, `flint tinderbox check` | [[dev-knw-f-tinderbox_sync]] |
| Edit the intent, run the local sync, read an exit code | `flint tinderbox sync --dry-run` | [[dev-knw-f-tinderbox_sync]] |
| Add, import, remove, or rename a member; add or remove a repo; set the org | `flint tinderbox repo list` | [[dev-knw-f-tinderbox_repos]] |
| Exchange history with origin, resume, resolve, publish | `flint tinderbox git status` | [[dev-knw-f-tinderbox_transport]] |
| Look up a command, a flag, or an exit code | `flint tinderbox --help` | [[dev-knw-f-tinderbox_transport]] § The commands |

## See also

- [[dev-knw-f-cli_tinderbox]] — the command table of the Tinderbox in the CLI reference.
- [[(Spec) Tinderbox System]] — the spec: Configuration, Discovery, Sync Protocol, Health, CLI, Move.
- [[Guide - Using Tinderbox]] — the guide for the operator.
- [[(Spec) Flint State Contract]] — what `flint.toml`, `flint.json`, and `.flint/` hold.
