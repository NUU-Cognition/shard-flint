---
description: "The three files of a Tinderbox (tinderbox.toml, tinderbox.json, .tinderbox/), the write gate, the local sync of the box, and status, exit codes, and next commands"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Tinderbox — Box Files, Local Sync, and Status

A leaf of the Tinderbox reference. The map is [[dev-knw-f-tinderbox]]. Read this leaf before you edit `tinderbox.toml`, run `flint tinderbox sync`, or read a status or an exit code of a box command.

## The three files

The box has three files, as a Flint has `flint.toml`, `flint.json`, and `.flint/`.

`tinderbox.toml` is the intent of the box: the name, the members, and the repos. `tinderbox.json` is the record of the box: its id, its type, its version, its org, and its members with their ids. `.tinderbox/` holds the facts of this machine: the local version, the last sync, the Git journal, the lock, and the backups. No fact lives in two files. One name is in two files on purpose: the member name is in `tinderbox.toml` and in `members[]` of `tinderbox.json`, because it joins a member to its id.

| File | In the box repo | Same job in a Flint |
|---|---|---|
| `tinderbox.toml` | Yes | `flint.toml` |
| `tinderbox.json` | Yes | `flint.json` |
| `.tinderbox/` | No | `.flint/` |

The operator edits `tinderbox.toml`, or a command writes it. A command write changes only the declarations that it edits: the comments and the layout of the file stay. A section that the write empties goes. Only the commands write `tinderbox.json` and `.tinderbox/`. Do not edit them by hand.

### `tinderbox.toml`

```toml
[tinderbox]
name = "NUU Flints"

[flints]
required = [
  { name = "NUU Flint", source = "https://github.com/nuu/flint-nuu-flint.git", mode = "own" },
  { name = "NUU Docs", source = "registry:NUU Docs", mode = "reference" },
]
optional = [
  { name = "Research", source = "git@github.com:nuu/flint-research.git" },
]

[repos]
required = [
  { name = "Main App", source = "https://github.com/nuu/main-app.git" },
]
```

The full schema and the validation rules are in [[(Spec) Tinderbox System . Configuration]]. The section `[connections]` is removed (NUU Flint Task 1362). An old `[connections]` gives one warning: `[connections] is removed: the box wires no Flint reference. Remove the section from tinderbox.toml.` The box ignores it, and the next write of `tinderbox.toml` drops it. The key `exposed-to` of a repo is removed too: an old `exposed-to` has no effect and gives one warning, and `repo add --exposed-to` refuses with `--exposed-to is removed: a member gets the path of a repo of the box when its [references] declares the name of the repo.` A validation failure stops a command before its first write. The org is not intent: a `[tinderbox].org` key has no effect.

### `tinderbox.json`

The record has the keys of `flint.json` that have the same meaning, in this order:

```json
{
  "version": "0.7.0",
  "id": "6c2682c9-9217-4bed-afc8-70a87d113ef3",
  "type": "tinderbox",
  "created": "2026-09-21T00:40:44.553Z",
  "org": { "id": "e17b42dd-1726-463c-861b-49d2a833c73e", "slug": "nuucognition" },
  "migrations": { "tinderbox-0.1-to-0.7.0": "2026-09-26T00:00:00.000Z" },
  "members": [
    { "id": "591383f0-db03-410a-9e39-b3751ae371d6", "name": "NUU Flint" }
  ]
}
```

| Key | Meaning |
|---|---|
| `version` | The Flint Version that wrote the box files, as in `flint.json`. A record with a newer version refuses every write command (see "The write gate"). |
| `id` | The id of the box. The first command that records the box mints it. It never changes. |
| `type` | Always `"tinderbox"`. |
| `created` | The time of the mint. |
| `org` | `{ id, slug }`. Absent for a local box (no org). Only `flint tinderbox org set <org> --apply` writes it. |
| `migrations` | The steps that ran on the box files: the step id and the time. `{}` until a step runs. |
| `members` | `{ id, name }` for each member with a known id, in the order of `tinderbox.toml`. A reference member gets its id from `flint.json` at its roster path. |

The key `wired` is removed: it held only the edges of the connections. The next write of an old record drops it.

The record has no `source`, no `mode`, and no repos: they are intent, and they live in `tinderbox.toml`. A write keeps an unknown top-level key. `remove` and `rename` update the record at once, and a member that is not on this machine keeps its id across a rename.

A record of the old shape (`"spec": "0.1"`, with `source` and `mode` for each member) is read for one release. The first write command upgrades it once: it backs up the old bytes to `.tinderbox/backups/`, writes the new record, and records `tinderbox-0.1-to-0.7.0` in `migrations`. `status`, `check`, `git status`, and each `--dry-run` never write, so they never upgrade.

### `.tinderbox/`

```text
.tinderbox/
├── local.json            the local version and the local steps: { "version", "migrations" }
├── sync.json             the time of the last local sync that changed something: { "synced" }
├── git-sync-state.json   the Git journal of the last or interrupted `git sync`
├── git-sync.lock         the lock of a running `git sync`
└── backups/
    ├── tinderbox.toml.<UTC time>
    └── tinderbox.json.<UTC time>
```

Each command that writes the record makes the folder when it is absent: `init`, `start`, `sync`, `import`, `add`, `remove`, `rename`, `rename --tinderbox`, `heal`, `org set --apply`, and `git sync`.

The box phase of the local sync stamps `sync.json`. It stamps it only when it has no error, it changed something, and every selected required member is on this machine. The box phase inside `git sync` stamps it too. A dry run never stamps it.

`rename` and `heal` back up `tinderbox.toml` and `tinderbox.json` before they rewrite them. `dissolve` backs up both files before it removes them. The record upgrade backs up `tinderbox.json`. `remove` writes no backup file. A corrupt journal is kept beside the journal as `git-sync-state.json.corrupt-<time>`.

The Git run writes the journal and the lock only in a real folder `.tinderbox/`. A `.tinderbox` that is a link is refused.

### The write gate

Every command that writes a box file runs one write gate before its first effect. The box files are `tinderbox.toml`, `tinderbox.json`, `.gitignore`, and `.tinderbox/`. The gate reads the record through places, and it reads `.tinderbox/local.json`. It writes nothing.

- A record with a newer version refuses the command. The compare is the full version, so `0.7.1` is newer than `0.7.0`. The next step is to update the CLI.
- A malformed record refuses the command. The next command is `flint tinderbox check`.
- A `.tinderbox` that is a link, or a `local.json` that is newer or that cannot be read, refuses the command.
- A refusal exits 1 with the reason. Nothing is written.

These commands run the gate: `add`, `import`, `remove`, `rename`, `rename --tinderbox`, `dissolve`, `repo add`, `repo remove`, `heal`, `org set`, `git sync`, `git resume`, `git resolve`, and `git publish`. `heal --dry-run` gives the same refusal as `heal`. `flint tinderbox sync` alone does not refuse. It reports the refusal of the record as an issue, does not write `tinderbox.json`, and is `partial`. `sync --dry-run` asks the same gate: it gives the same issue and proposes no write of `tinderbox.json`.

## Local sync

`flint tinderbox sync` is the local sync of the box. It makes the box match its intent on this machine. It clones a missing owned member and a missing owned repo, finds each reference member in the roster, registers the members, writes the paths of the repos into the references of the members, and records the box. The clone is the one fetch: bytes that the intent names and that are absent, the same exception that `flint sync` has. Then it runs the local `flint sync` in each selected member. It never asks the registry, never moves a lock, and never touches the origin of a member. `--dry-run` shows the plan and writes nothing.

The box phase, in order:

1. Read and validate `tinderbox.toml`. A failure stops the run before the first write.
2. Make the box repo when it is absent, and refresh `.gitignore` of the box.
3. Clone each missing owned repo and each missing owned member.
4. Find each reference member in the roster.
5. Register the members in the roster. The sync registers no Obsidian vault: a vault enters the vault registry when Obsidian opens it.
6. Write the path of each repo into `.flint/references.json` of each member that declares the name of the repo.
7. Record the box in `tinderbox.json`.

Then the member runner runs `flint sync` in each selected member, in this process, 5 at a time. The box phase does not make the standard folders of a member: the `flint sync` of the member makes them.

Rules:

- The one fetch is `git clone` of an owned member or an owned repo that the intent names and that is absent.
- The box phase never moves or deletes a folder. Undeclared folders stay. `check` and a run with no `--only` and no `--skip` report them. The `flint sync` of a member can move or remove folders that Flint owns in that member, for example a shard build that a rename moves.
- The plan of `--dry-run` names the box repo, `.gitignore`, `.tinderbox/`, the roster rows, the clones, the paths of the references, and `tinderbox.json` (made, upgraded, or written). Then it gives the plan of each selected member.
- In a dry run, an absent owned member has the plan state `planned`. Its row says `would clone, then sync`, and its JSON has `"status": "planned"` and `"plan": "clone"`.
- A newer or malformed record does not stop the local sync. The run reports it as an issue, does not write `tinderbox.json`, and is `partial`. This is the one exception to the write gate.
- `--only <names...>` and `--skip <names...>` select members. The repos are synced only in a run with no `--only` and no `--skip`. A run with `--only` or `--skip` reports no undeclared folder.
- In a box with an org, an owned member with no org or another org is a notice. Its next command is `flint tinderbox org set <org> --id <uuid> --apply`. The local sync never writes the org of a member.
- `--json` prints one operation report for the box, with `members[]` (one report for each member). A refusal is one JSON value too (see "Status, exit codes, and next commands").
- `--no-git` and `--no-update` are retired. Each prints one line that names the right command, and the sync runs.

## Status, exit codes, and next commands

Each Tinderbox command renders as `flint sync` and `flint git sync` do. It prints one title line with the status, sections with glyphs, and each block once. `dissolve` and `org set` use the same report.

`tinderbox sync` and `tinderbox git sync` use one status rule. The rows of the members and the steps of the box give the counts, and the counts give the status:

| Status | Meaning | Exit |
|---|---|---|
| `ok` | Each member is done, current, or skipped | 0 |
| `partial` | Some members failed, and other members succeeded | 1 |
| `failed` | Every member failed, or the command was refused | 1 |
| `blocked` | A block and no failure. Examples: a held rebase, a held merge, cherry-pick, or revert, a lock wait that timed out, an absent reference member, a roster collision, a halt of the box repo | 2 |

- A step of the box counts only when it changed something, failed, or is blocked. A required member that is still not on this machine is a failed row, not a fatal issue.
- A halt of the box repo is `blocked` and stops the run before the members.
- A skipped row gives its reason in brackets in both verbs, for example `skipped (reference)`.
- `tinderbox sync` exits as `flint sync` does. `tinderbox git sync`, `git resume`, and `git resolve` exit as `flint git sync` does.
- A refusal (no box, an invalid `tinderbox.toml`, a refusal of the write gate, a bad argument) exits 1 with the reason and one next command on a `Next` line. The reason does not repeat the next command.
- `check` counts each finding as failed and exits 1 when it has a finding. A warning and a notice do not count. A required reference member that the roster does not have is a finding. A malformed or newer `tinderbox.json` is a finding. A member with its declared name in a folder with another type prefix is the finding `folder`. `heal` moves that folder and does not write `tinderbox.toml`. The finding `Repo drift` is an owned repo that is not cloned, or a member that declares the name of a repo and has no path or another path; the next command is `flint tinderbox sync`.
- `status` exits 0 also when this CLI cannot read `tinderbox.json`. Its title then says `org not known (tinderbox.json cannot be read)`, and a warning gives the next step.
- A dry run marks nothing `synced` and counts nothing `done`. A blocked member in a dry run is `blocked`, not `failed`. An absent owned member in a dry run is `planned`.
- Each issue gives at most one next command, and the report prints each next command once.
- `--json` prints one JSON value on every path, with `status` and `next`. `status --json` adds `org`, `synced`, `members`, and `repos`.
- In `--json`, a refusal is a report with `status: "failed"` and one fatal issue with `code: "refused"`. `issues[].target` names what the refusal is about: a file, a member, or a folder. `issues[].next` is the next command, as in the top-level `next`. `issues[].data.key` is the key of `tinderbox.toml` for a validation failure, for example `flints.required[0].source`. After a failed operation, `issues[].data.restore` says whether every completed step was undone.
- A wait for a lock that timed out is a report with `status: "blocked"` and one issue with `code: "lock-timeout"` (exit 2).
