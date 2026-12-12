---
description: "The short command table of flint tinderbox; the model and the safety rules are in knw-f-tinderbox"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Tinderbox Commands

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. This leaf is the short form. Read [[dev-knw-f-tinderbox]] and its leaves before you run a write command of `flint tinderbox`.

## Tinderbox

A Tinderbox (the box) holds many Flints as one unit. Each Flint of the box is a member.

`tinderbox.toml` is the intent of the box: the name, the members, and the repos. `tinderbox.json` is the record of the box: its id, its type, its version, its org, and its members with their ids. `.tinderbox/` holds the facts of this machine: the local version, the last sync, the Git journal, the lock, and the backups. No fact lives in two files.

`flint tinderbox sync` is the local sync of the box. It makes the box match its intent on this machine. It clones a missing owned member and a missing owned repo, finds each reference member in the roster, registers the members, writes the paths of the repos into the references of the members, and records the box. The clone is the one fetch: bytes that the intent names and that are absent, the same exception that `flint sync` has. Then it runs the local `flint sync` in each selected member. It never asks the registry, never moves a lock, and never touches the origin of a member. `--dry-run` shows the plan and writes nothing. The box fulfills references and declares none: for each name that a member declares in the list `paths` of `[references]` and that is the name of a repo of the box, it writes the path of the repo into `.flint/references.json` of the member, when the folder exists. It writes nothing into `flint.toml` of a member. The connections (`[connections]`, `flint tinderbox connection`), the key `exposed-to` of a repo (`repo add --exposed-to` refuses), and `tinderbox.json#wired` are removed: the box wires no Flint reference between its members. `flint tinderbox connection` (alias `connections`) refuses with the code `command-removed` and the next command `flint references add --help`. `remove` and `dissolve` change no reference of a member.

`flint tinderbox git sync` is the transport of the box. It exchanges the history of the box repo and of each member with origin, with the local sync in the middle. The order is the order of `flint git sync`: checkpoint, fetch, integrate, local sync, checkpoint, push. `--no-sync` is transport only. The Git journal and the lock of a run live in `.tinderbox/`. A reference member is `skipped (reference)`: its own Flint moves its history.

Read [[dev-knw-f-tinderbox]] for the model, the write gate, the exit codes, and the safety rules before you run a write command.

```bash
# The box and its members
flint tinderbox init <name>                   # Make (Tinderbox) <name> here with the three files and a first commit
flint tinderbox init --from <url>             # Clone a box from Git, then run the local sync; exit 2 when a member is blocked
flint tinderbox start <name> [path]           # Make a new box and move the current Flint into it as an owned member
flint tinderbox import <name> [source]        # Move a Flint of the roster into the box, or declare it from [source]; --no-open: no Obsidian launch after the move [--no-open --yes]
flint tinderbox add <name> <source>           # Declare a member without cloning or moving it: a Git source (owned) or registry:<name> (reference) [--json]
flint tinderbox remove <name>                 # Remove a member and keep its folder, unless --move-out moves it [--move-out <dir> --json]
flint tinderbox rename <from> <to>            # Rename a member: declaration, record, flint.toml name, folder, roster row, vault registry entry; backs up both box files first [--json]
flint tinderbox rename --tinderbox <name>     # Rename the box, its folder, its roster row, and the vault registry entry of each member; backs up both box files first [--json]
flint tinderbox dissolve                      # Remove the box and keep the member folders; backs up both box files first [--dry-run --move-to <dir> --force --yes --json]

# The local sync and the health of the box
flint tinderbox sync                          # Make the box match its intent, then run flint sync in each selected member [--dry-run --json --only <names...> --skip <names...>]
flint tinderbox status                        # The box (name, org, last sync) and each member and each repo [--json --wide]
flint tinderbox check                         # Compare the intent with this machine; one next command per finding [--json]
flint tinderbox heal                          # Repair what check finds (with a backup of the box files), then run the local sync of the box; exit 1 when a finding stays [--dry-run --yes --json]

# Repos
flint tinderbox repo add <name> <source>      # Declare a repo: clone a Git source into Repos/, or reference path:<dir> [--mode <own|reference> --json]
flint tinderbox repo remove <name>            # Remove a repo and the path of that name in each member when it is the path of the box; the declaration stays [--purge --yes --json]
flint tinderbox repo list                     # The repos and whether each is on this machine [--wide]

# The transport
flint tinderbox git sync                      # Exchange the box and member histories with origin, with the local sync in the middle [--no-sync --only <names...> --force-local --force-remote --json]
flint tinderbox git status                    # The Git journal and the Git state of each member; writes nothing [--json]
flint tinderbox git resume                    # Continue each member that the last git sync did not finish [--no-sync --json]
flint tinderbox git resolve <member>          # Fix one blocked member: continue its rebase, or sync it again; finish a held merge with git first [--local --remote --replay --no-sync --json]
flint tinderbox git publish <url>             # Set origin of the box repo (the configured URL is compared), name the branch main, commit, and push; with --json or no terminal it needs --yes [--yes --json]

# The org
flint tinderbox org set <org>                 # The plan for the org of the box and of each owned member; --apply writes it; none removes the org [--id <uuid> --apply --json]
```
