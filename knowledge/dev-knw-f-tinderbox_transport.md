---
description: "flint tinderbox git sync, resume, resolve, and publish; the full command table with flags and exit codes; and the safety rules of each command that moves, deletes, or writes"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Tinderbox — Transport, Commands, and Safety Rules

A leaf of the Tinderbox reference. The map is [[dev-knw-f-tinderbox]]. Read this leaf before you run any write command of `flint tinderbox`, and before you exchange the history of the box with origin.

## Transport

`flint tinderbox git sync` is the transport of the box. It exchanges the history of the box repo and of each member with origin, with the local sync in the middle. The order is the order of `flint git sync`: checkpoint, fetch, integrate, local sync, checkpoint, push. `--no-sync` is transport only. The Git journal and the lock of a run live in `.tinderbox/`. A reference member is `skipped (reference)`: its own Flint moves its history.

The steps of a run:

1. **The box:** checkpoint, fetch, integrate. No push yet. When the box does not integrate, the run stops before the members: a halt exits 2 (`blocked`), and an error exits 1.
2. **The local sync of the box:** the box phase of `flint tinderbox sync`, with no member runner. A member that the pull declared for the first time is cloned here.
3. **The members,** 4 at a time. Each member runs the flow of `flint git sync`: checkpoint, fetch, integrate, the local sync, checkpoint, push.
4. **The box:** the second checkpoint (it commits the writes of the local sync), then the push.

Rules:

- With `--no-sync`, no local sync runs in the box or in the members.
- `--only <names...>` selects members. The box repo always syncs.
- `--force-local` and `--force-remote` choose the strategy for overlapping changes in each member, as in `flint git sync`.
- The write gate runs before any Git work in `git sync`, `git resume`, `git resolve`, and `git publish`. A newer or malformed record, or a `.tinderbox` that is a link, refuses the command with exit 1. Nothing is written.
- A conflict in the box repo aborts the rebase of the box, because no command resolves the box repo. The run is `blocked`. The next step is Git in the box repo: `git pull --rebase`, resolve, `git rebase --continue`, then `flint tinderbox git sync`.
- A required member that is still not on this machine after the local sync of the box is a failed row. It keeps the reason and the next command of that local sync. When the roster lists the Flint at another path, the member is `blocked` with `flint tinderbox import <name>`. With `--no-sync`, an absent member is `failed` with the next command `flint tinderbox sync`. An optional member that is not on this machine is `skipped (optional, not on this machine)`.
- A conflict in a member holds the rebase. The member is `blocked` with one next command: `flint tinderbox git resolve <member>`. The text "the rebase was aborted" prints only when a rebase was aborted.
- A merge, a cherry-pick, or a revert that holds a member blocks the member (exit 2). The run changes nothing in it. The next command is `git <kind> --continue` in the member. Then run `flint tinderbox git resolve <member>`. The same halt in the box repo stops the run before the members, with the next command `git <kind> --continue` in the box repo.
- Each member run holds the Git run lock of the member (`<git dir>/flint-git-sync.lock`), as `flint git sync` does. When another Git run holds it and the wait times out (60 seconds), the member row is `blocked` (exit 2) with the issue `member-locked`.
- The journal `.tinderbox/git-sync-state.json` records the box, each member of a run, and the member filter of the run (`--only`). The lock `.tinderbox/git-sync.lock` stops a second `git sync` of the same box on this machine.
- The run keeps the lock until every started member ends. When a checkpoint of the journal fails, no new member starts, the box does not push, and the journal stays. The run exits 1 with the next command `flint tinderbox git sync`.
- `git status` shows the journal and the Git state of each member. It writes nothing. A reference member is never `pending`. `git status` reads no journal through a `.tinderbox` link: it names the link as a failure.
- `git resume` continues the last run after an interruption. It does the box first: checkpoint, fetch, integrate, and the local sync of the box. Then it selects the members again. It takes each member with an open entry and each member that holds a rebase. When the box did not finish, it also takes each member of the filter of the run with no entry. So a member that the pull declared is transported in the same run.
- In `git resume`, an absent member is a failed row with its next command. The journal stays until every required member is settled. A journal entry of a member that `tinderbox.toml` no longer declares is settled as skipped, so the journal can end. `Nothing to resume` prints only when no entry is open and no member holds a rebase. `git resume` never advises `resume` again.
- `git resolve <member>` fixes one member. It continues the held rebase, or it syncs the member again with `--local` or `--remote`. Use `--replay` after a remote history rewrite. It takes the Git run lock of the member before it reads or aborts the held rebase.
- `git publish <url>` sets origin of the box repo, names the branch `main`, commits pending changes, and pushes. It compares the configured URL of origin (`git config --get remote.origin.url`), so an `insteadOf` rule is not a change of origin. It asks unless `--yes`. A declined prompt exits 1, and the next command adds `--yes`. With `--json` or with no terminal, it refuses unless `--yes` (exit 1), and nothing is written.
- Each Git command takes `--json`: one JSON value on every path. The block of members is `Members` and the row of the box is `Box` in each Git command.

## The commands

Every command runs from the box root or from any folder in a member (see "Where to run" in [[dev-knw-f-tinderbox_repos]]). A command that writes nothing is marked "reads".

| Command | What it does | Flags | Exit |
|---|---|---|---|
| `init <name>` | Makes `(Tinderbox) <name>` in the current folder with the three files and a first commit. | — | 0, 1 |
| `init --from <url>` | Clones the box from its Git URL into the current folder, then runs the local sync. It prints one report. A blocked member exits 2. | — | 0, 1, 2 |
| `start <name> [path]` | Makes a new box and moves the current Flint into it as its first owned member. | — | 0, 1 |
| `import <name> [source]` | Moves a Flint of the roster into this box as an owned member, or declares it from `[source]` when the roster does not have it. One operation with one restore. After the move, it opens the Flint in Obsidian unless `--no-open`. | `--no-open`, `--yes` | 0, 1 |
| `add <name> <source>` | Declares a member without cloning or moving it: an owned member from a Git source, or a reference member from `registry:<name>`. It writes `tinderbox.toml` and `.gitignore`, and it records a member with a known id in `tinderbox.json`. It makes `.tinderbox/` and the roster row of the box when they are absent. | `--json` | 0, 1 |
| `remove <name>` | Removes a member from `tinderbox.toml` and the record. No reference of the member changes. The folder and its roster row stay, except with `--move-out`: the folder then moves into `<dir>`, and the roster row follows it. One operation with one restore. | `--move-out <dir>`, `--json` | 0, 1 |
| `rename <from> <to>` | Renames a member: its declaration, its record entry, its `flint.toml` name, its folder, its roster row, and its vault registry entry. It changes no reference. It backs up both box files first. One operation with one restore. | `--json` | 0, 1 |
| `rename --tinderbox <name>` | Renames the box, its folder, and its roster row, and relocates the vault registry entry of each member to the new folder. When only the folder has another name, it moves the folder. The folder `Repos/` moves with the box: the next `flint tinderbox sync` writes the new paths into the members. It backs up both box files first. One operation with one restore. | `--json` | 0, 1 |
| `dissolve` | Backs up and removes `tinderbox.toml` and `tinderbox.json`, and removes the roster row. No reference of a member changes. `.git`, the member folders, and `.tinderbox/` (with the backups) stay. One operation with one restore. A member with unsaved work blocks it (exit 2) unless `--force`. | `--dry-run`, `--move-to <dir>`, `--force`, `--yes`, `--json` | 0, 1, 2 |
| `sync` | Makes the box match its intent on this machine, then runs `flint sync` in each selected member. | `--dry-run`, `--json`, `--only <names...>`, `--skip <names...>` | 0, 1, 2 |
| `status` | Reads: the box (its name, its org, its last sync) and the state of each member and each repo. | `--json`, `--wide` | 0, 1 |
| `check` | Reads: compares the intent with this machine and gives one next command for each finding. | `--json` | 0, 1 |
| `heal` | Repairs the drift that `check` finds (with a backup of both box files), then runs the local sync of the box. It exits 1 when a finding stays. | `--dry-run`, `--yes`, `--json` | 0, 1 |
| `repo add <name> <source>` | Declares a repo and clones it from a Git source into `Repos/`, or references it at `path:<dir>`. A member gets its path when the member declares its name in the list `paths` of `[references]`. | `--mode <own\|reference>`, `--json` | 0, 1 |
| `repo remove <name>` | Removes a repo. It removes the path of that name from each member when the path is the path of the repo in the box. The declaration of the member stays. | `--purge`, `--yes`, `--json` | 0, 1 |
| `repo list` | Reads: the repos, their mode, source, path, and whether each is on this machine. | `--wide` | 0, 1 |
| `git sync` | Exchanges the history of the box repo and of each member with origin, with the local sync in the middle. | `--no-sync`, `--only <names...>`, `--force-local`, `--force-remote`, `--json` | 0, 1, 2 |
| `git status` | Reads: the Git journal of the last or interrupted run and the Git state of each member. | `--json` | 0, 1 |
| `git resume` | Continues each member that the last `git sync` did not finish. | `--no-sync`, `--json` | 0, 1, 2 |
| `git resolve <member>` | Fixes one blocked member: continues its held rebase, or syncs it again with a strategy. | `--local`, `--remote`, `--replay`, `--no-sync`, `--json` | 0, 1, 2 |
| `git publish <url>` | Sets origin of the box repo, names the branch `main`, commits pending changes, and pushes. With `--json` or with no terminal, it needs `--yes`. | `--yes`, `--json` | 0, 1 |
| `org set <org>` | Prints the plan to set the org of the box and of each owned member, and writes it with `--apply`. | `--id <uuid>`, `--apply`, `--json` | 0, 1 |

## Safety rules

- **The commands that move a folder:**
  - `start` moves the current Flint into the new box.
  - `import` moves a Flint of the roster into the box. It asks unless `--yes`.
  - `remove --move-out <dir>` and `dissolve --move-to <dir>` move member folders out of the box.
  - `rename` moves the member folder and relocates its vault registry entry. `rename --tinderbox` moves the box folder and relocates the vault registry entry of each member.
  - A command that moves a member folder refuses when the vault of a member that moves is open in Obsidian. The refusal lists each open vault. `heal` does not refuse: it keeps the folder of that member. After a move, the vault registry entry follows the folder and keeps its vault id.
  - `heal` gives a member folder its canonical name. It moves a broken member folder aside as `<folder>.broken-<epoch milliseconds>`.
  - `flint move` of a member asks unless `--yes`. It removes the member from `tinderbox.toml`, then moves the folder.
- **The one command that deletes:** `repo remove --purge` deletes the clone under `Repos/`. It asks unless `--yes`.
- **The box phase of `flint tinderbox sync` never moves or deletes a folder.** It clones what is absent and keeps undeclared folders. The `flint sync` of each member can move or remove folders that Flint owns in that member.
- **The commands that write `tinderbox.toml`:** `init`, `start`, `import`, `add`, `remove`, `rename`, and `heal`. Also `repo add`, `repo remove`, and `flint move` of a member. `rename` and `heal` back up `tinderbox.toml` and `tinderbox.json` to `.tinderbox/backups/` first. `dissolve` backs up both files first.
- **The write gate comes first.** A write command refuses a newer or malformed record before its first effect, and nothing is written. See "The write gate" in [[dev-knw-f-tinderbox_sync]].
- **One operation, one restore.** `import`, `add`, `remove`, `rename`, `rename --tinderbox`, and `dissolve` plan every effect first. They keep the old bytes and roster rows. Then they do the effects, and the change of `tinderbox.toml` comes after the moves. When a step fails, the command undoes every completed step and exits 1. When an undo fails, the message names it, and the next command is `flint tinderbox check`. `dissolve` reports the box as dissolved only after both files and the roster row are removed.
- **Preview first.** Run `--dry-run` first where it exists: `sync`, `heal`, `dissolve`. `org set` without `--apply` is a plan. `heal --dry-run` names each repair and each effect of its local sync: the record upgrade, `.tinderbox/`, and the roster rows. For a member that `heal` renames, it also names the folder move, the roster row, and the vault registry entry that `heal` relocates. `check` reports a vault registry entry whose folder is gone, with the next command `flint obsidian vaults repair`. `heal` does not change that entry. `--no-open` on `init --from`, `sync`, and `heal` is retired: it prints one line, and the command runs.
- **The commands that write nothing:** `status`, `check`, `git status`, `repo list`, each `--dry-run`, and `org set` without `--apply`.
- **`dissolve` protects work.** It refuses when a member has uncommitted or unpushed work, unless `--force`. With no terminal to ask, it refuses unless `--yes`.
- **Know which box you are in.** A command walks up to the nearest `tinderbox.toml`. A command in any folder under a box acts on that box, also in a repo under `Repos/`. Never run a write command in a box that you do not own. Scripts and checks run in a scratch box with an isolated home.
- **Use the commands, not the file system.** Do not move, rename, or delete a member folder by hand. Use `remove`, `rename`, or `dissolve`.
