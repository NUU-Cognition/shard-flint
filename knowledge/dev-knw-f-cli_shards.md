---
description: "Shard commands: list, browse, resolve, start and start-dev with --brief, invocations, install, build, update, broadcast, uninstall, versions, setup, migrations, and scripts"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Shard Discovery, Loading, and Lifecycle

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you find, load, install, build, update, broadcast, or uninstall a shard.

## Shard Discovery

**The shard index.** `.flint/shard-index.md` has one line for each shard that is built here: `- <shorthand> — <name> — <description>`, sorted by shorthand. The description says when to use the shard. The Flint CLI writes the file at each launch of a session and at the end of each shard write (install, uninstall, build, update, sync), only when its text changed. The file is in `.flint/`, so Git does not track it and each machine makes its own. The launch prompt attaches it. Do not edit it: change the `description` in the `shard.yaml` of the source, then build or release.

A shard is a package with two entities: the **source** (the files a person edits, in `Shards/(Source Local) <Name>/` or `Shards/(Source Remote) <Name>/`) and the **shard** (the build in `Shards/<Name>/`, or the alias as a Title when the alias is not the slug of the name). `flint.toml` is the intent, `flint.json#shards[<shard id>]` is the lock, and the shard registry gives the versions of each package. The words are in the glossary of the spec ([[(Spec) Flint Shards#Glossary]]).

A `<ref>` names one shard of this Flint. One resolver reads it in this order: the alias (its key in `flint.toml`), the shorthand, the address (`@org/<slug>` or `@org/shard/<slug>`), the id (`<uuid>`, `@<uuid>`, or a prefix of eight or more characters), then a former address (`@org/<former slug>` or `@org/shard/<former slug>`) or a former shorthand. A former form prints `moved: <old> is now <new>` and goes on. A bare word is an alias or a shorthand; a name is an address. The name, a former name, a bare former slug, and a folder name are not a ref: use the alias, or the address for a former name. A ref that names two shards is refused as `ambiguous`, with one next command per shard that names its alias.

```bash
flint shard list [--json]             # One row per shard: ID PACKAGE SHORTHAND VERSION STATE (ALIAS when an alias differs from its slug)
flint shard status <ref> [--json]     # The row, the Git state of the source, dependencies, pending migrations
flint shard status <ref> --health     # Also run the health check (it writes nothing)
flint shard info <ref>                # An alias of status
flint resolve <spec>                  # The answer of the walk: this Flint, this machine, or the shard registry
```

```
$ flint shard list
Shards
  ID                PACKAGE                      SHORTHAND   VERSION     STATE
  4426ad5b          @nuucognition/meeting-notes  meet        0.1.0       edited

  1 shard, 1 declared
```

`status` prints one row with the labels `Id`, `Package`, `Address`, `Alias`, `Shorthand`, `Name`, `Version`, `State`, `Request`, `From`, `Registry`, `Folders`, in this order. `Version` is the version of the build here; when the source moved past its build, the row says `stale`.

`--json`: `list` gives `{ rows: <row>[] }`; `status` gives `{ ...<row>, details, moved?, health? }`. A row is `{ id, held, alias, shorthand, name, package, address, request, state, version, from, registry, use, folders: { shard?, source? }, setup, pending, stale }`.

## Shard Browsing

`flint shard browse` shows what this Flint can install. Run it before you install a shard and before you create one. It reads only; it writes nothing.

```bash
flint shard browse [query]            # The catalog; the query matches the name, slug, shorthand, address, or description
flint shard search <query>            # The same command (search is an alias of browse)
flint shard browse --available        # Only the shards that this Flint does not have
flint shard browse --installed        # Only the shards that this Flint has
flint shard browse --json             # One value: { query, entries, warnings }
```

The catalog has two kinds of entries. A **public** entry comes from the shard registry; its spec is `@org/<slug>`. A **local** entry is a shard source (`Shards/(Source Remote) <Name>/` or `Shards/(Source Local) <Name>/`) in a Flint of this machine; its spec is `@org/<slug>#<flint slug>`. One shard can have several rows: one for the registry and one for each Flint that holds its source. The columns are `ADDRESS VERSION FROM STATE SPEC NEXT`:

- `FROM` is `registry`, `<Flint> (remote source)`, `<Flint> (local source)`, or `here (…)` for a source in this Flint.
- `STATE` is `installed <version> (<state>)`, `not installed`, or `source here`. The state comes from the lock of this Flint, matched by the shard id, then the address.
- `NEXT` is `flint shard install <spec>` for a shard that is not installed, and `flint shard build <alias>` for a source here with no build.

When the shard registry does not answer, `browse` lists the shard sources of this machine and prints one warning with the reason. Then also search the site of the shard registry, `https://shards.nuucognition.com/registry`. `flint resolve @org/shard/<slug>` says whether one package is in this Flint, on this machine, or in the shard registry. If a shard already provides the capability, install it instead of writing a duplicate. Prefer a public shard over a local source; a local source is a working version in another Flint of this machine.

**Core shards** are Flint (`@nuucognition/shard/flint`), Orbh (`@nuucognition/shard/orbh`), and Mesh (`@nuucognition/shard/mesh`). Every new Flint gets them, whatever its preset declares; a clone keeps the shard list of its files. `flint setup` also installs a core shard that an existing Computer Flint has no record of. When `flint shard list` has no row for one of them, install it:

```bash
flint shard install --core            # Install each missing core shard; leave the present ones alone
```

`--core` installs a missing core shard through the normal install path (its dependencies first, then the lock). It reads the lock by shard id, address, or Git location, never by folder. It takes no other source: with a spec, `--from-git`, `--from-path`, or `--all-dev` it refuses and names the two commands to run. `--json` gives `{ ok, shards, present }`. The core shards install from their Git locations (`NUU-Cognition/shard-flint`, `NUU-Cognition/shard-orbh`, `NUU-Cognition/shard-mesh`), because the shard registry does not serve them as `@nuucognition/<slug>` yet.

## Shard Manifests (loading shards)

`start` assembles a dynamic manifest from each shard's files (init, skills, workflows, templates, knowledge — read from each file's `description` frontmatter). One manifest serves both modes: a headless session runs `start` too, reads the section `# Headless` of the init, and follows the `> [!headless]` callouts of the workflows.

```bash
flint shard start <ref>               # The shard (loads init-<sh>.md), in both modes
flint shard start-dev <ref>           # The source (loads dev-init-<sh>.md), in both modes
flint shard start <ref> --brief       # The short manifest: identity, notices, the init, the required reading, the next action
```

`--brief` is an opt-in presentation of the same load. It prints the identity of the shard, the safety notices, the path of the init, each resolved `required-reading` path, the next action, and the command that prints the full catalog. It keeps the load record, the stale notice, the setup gate, the migration gate, and Orb Ensure. The default output, `--json`, `--dump`, and `start-dev` do not change. Fallback: when the CLI of this machine does not know `--brief`, it refuses with an option error. Then run `flint shard start <ref>` with no option. Do not retry a setup, migration, or readiness refusal as an option error.

`flint shard hstart <ref>` and `hstart-dev <ref>` are removed (NUU Orbh Task 748). They refuse with `hstart-removed` (`flint shard hstart is removed. One workflow serves each mode, and the mode comes from the Orbh session.`) and give the next command `flint shard start '<ref>'` (`start-dev`). A headless session runs `start`, reads the section `# Headless` of the init, and follows the `> [!headless]` callouts. The manifest names only `init-<sh>.md` and the `wkfl-` workflows.

The header names the shard: `# Shard: <Name> (<sh>) v<version>`, then `Id`, `Address`, `Alias`, `State` (`published <tag>`, `snapshot <sha>`, or `edited`), and `Request`. A shard bound by reference (`use = "reference"`) loads from the folder in its place. `start` of a shard whose source changed after the build prints `The build of <alias> is stale: its source changed after the build. Next: flint shard build <alias>` on stderr and loads the build.

The start refuses and exits 1 when setup is required (it prints `FORCE SETUP`, the setup file, and the `SETUP REQUIRED` banner), when shard migrations are pending, or when a reference source is gone. With `--json` the output is one JSON value, also on a refusal (`{ ok: false, code, reason, next }`).

## Shard Invocations

An invocation is the durable record of one use of a shard (`.flint/invocations/<id>/events.jsonl`). `start` writes a load record. `invoke <ref> <workflow>` opens a workflow run with its steps, outputs, and parent, and each write ends with the hint lines `now:`, `read:`, `next:`, and `part of:`. In a file of format 0.3, `invoke` first checks that each artifact input is ready (`input-not-ready` gives the ways to make it ready), links to the earlier invocation on the same artifact, and settles the steps that the state, the copy, or the mode settle. A `done` close prints the next workflow. Read [[dev-knw-f-invocations]] before you run a workflow with an invocation file.

```bash
flint shard invoke <ref> <workflow> --input <name>=<value>   # Open a workflow invocation (default parent: the top of the stack)
    [--toward '<shard> <workflow>']                          # The workflow that this one makes the artifact ready for
    [--fresh]                                                # Copy no settled step from an earlier invocation on the artifact
    [--not-ready '<why>']                                    # Open on an artifact that is not ready: only when the person asks
    [--mode interactive|headless]                            # The mode, for a test (default: the mode of the Orbh session)
flint shard step                                             # Where am I: the steps of the top of the stack and the hint
flint shard step done|skip <step>                            # Settle the current step (--evidence '<…>' or --reason '<why>')
flint shard invocations [show|stack|set-input|set-output|close|unlock]   # See, change, and close the records
flint shard invocations --artifact '<artifact>'              # The invocations that took or made an artifact, oldest first
flint shard invocations reindex                              # Rebuild the index of the artifacts (a cache)
flint shard ready '<artifact>'                               # The workflows of the installed shards that take the artifact, with each verdict
flint shard assumed '<artifact>'                             # The assumed states of the artifact and why each holds or not
flint shard assumed set|withdraw '<artifact>' <state> --reason '<why>'   # Set or withdraw an assumed state by hand
```

## Shard Install / Update

A package spec is `@org/name[@version][#place]`: `@version` is an exact version, a caret range (`^1.1`), or a tilde range (`~1.1.3`); `#place` is a machine name or the slug of a Flint on this machine. Without `#place`, the install asks this Flint, this machine, then the shard registry.

```bash
flint shard install                              # No argument: make the lock match the specs of flint.toml
flint shard install @org/name[@range][#place]    # From the shard registry (published), or from a place
flint shard install --from-git <owner/repo[#ref]>  # From a Git location; the shard registry names the state
flint shard install --from-path <dir>            # From a folder on this machine
flint shard install --core                       # Each missing core shard (Flint, Orbh, Mesh)
flint shard install <input> --alias <alias>      # Install under another key (a second shard with the same slug)
flint shard install <input> --reference          # No build under Shards/; the loader reads the folder in its place
flint shard install <input> --no-deps            # Do not install the missing dependencies first
flint shard build <ref>               # Build the shard from its source in this Flint
flint shard install --all-dev         # Build the shard of every source
flint shard reinstall [<ref>]         # Install the shard again from its record (a source record builds)
flint shard update [<ref>]            # Move the lock of each shard to the highest version inside the range of its spec
flint shard broadcast <ref>           # Update the shard in each Flint of this machine that installs it from this Flint [--dry-run --only <flint...> --json]
flint shard uninstall <ref>           # Remove the build, its lock record, and its unchanged payload files
```

`flint shard install` with no argument reads every record of `flint.toml`. A record that the lock does not satisfy (no lock line, or the range, the place, or the Git location changed) is installed or built, after its missing dependencies. A record that the lock satisfies is not moved: only `flint shard update` moves a version inside its range. `flint shard update` installs the missing dependencies of the new version first. The pins of the shard repositories (`flint.json#repos`) are lock data: only `flint shard install` with no argument and `flint shard update` write them. Then one registry read per record with a hash records the registry answer and follows a rename that the registry reports. When the registry does not answer, the notice is `The registry did not answer. The answers were not recorded.` `--dry-run` shows the plan and the answers and writes nothing.

**A payload that a new version drops** (Task 1371). Each install of a new build (`flint shard install`, `flint shard update`, `flint shard broadcast`, `flint shard build`, and a build of `flint sync`) compares the payloads of the lock record with the payloads that the new manifest declares. A payload outside the build folder that only the lock lists is a dropped payload. The install asks no question and runs no migration:

| Dropped payload | What the install does |
|---|---|
| Unchanged: its sha256 is the sha256 of the lock | Deletes it, and prints `Removed payload <path>: …` |
| Changed, or a link or a folder at the path | Keeps it, and prints `Kept payload <path>: modified. …` |
| A file that the shard took by its name | Keeps it, and prints `Kept payload <path>: not-owned. …` |
| A file that another shard declares or owns | Keeps it, and prints `Kept payload <path>: shared. …` |
| Missing, or in a retired Mesh folder | Changes no file |

The lock record lists no dropped path after the install, so a later `flint shard uninstall` keeps each kept file. A folder that the shard made goes too when it is empty after the deletes and the new manifest does not declare it (`Removed empty folder <path>: …`). Each delete is part of the transaction of the install: a failure puts the files back. `--json` of `flint shard install` gives `removedFiles` and `removedFolders` for each shard, and each kept file is in `keptFiles`. A dropped file inside the build folder (`Shards/<Name>/`) follows the rule of the build folder: an unchanged file goes, and a changed file stays.

`flint shard broadcast <ref>` runs in the Flint that holds the source of a shard, after a change to the source. It updates each direct consumer on this machine: a Flint with a record `@org/<slug>#<this Flint>`, or `#<this machine>` when its walk selects this Flint. A Flint that installs from a consumer is not updated, and a place on another machine is skipped. The broadcast reads the roster one time and stages the package one time. A consumer whose lock holds the hash of the package is `current`, and the broadcast changes none of its files. Each other consumer updates in its own transaction. The broadcast installs no missing dependency, runs no migration, and makes no commit. A consumer that cannot take the package (a range that does not hold its version, a missing dependency, a dependent whose range breaks, a 0.6.0 lock, a newer version in its lock) gets a `refused` or `skipped` row with the reason and the next command to run in that Flint; the other consumers go on, and a `refused` row makes the exit code 1. `--dry-run` prints the rows and writes nothing; `--only <flint...>` limits the consumers.

```
$ flint shard install @nuucognition/meeting-notes@^0.1
✓ Resolved @nuucognition/shard/meeting-notes 0.1.0
✓ Installed Meeting Notes 0.1.0
  Spec    : @nuucognition/meeting-notes@^0.1
  Address : @nuucognition/shard/meeting-notes
  State   : published 0.1.0
  Registry: published
```

An install writes the record `<alias> = "<spec>"` in `flint.toml` (no id), the lock record `flint.json#shards[<id>]` with the state, and the local entry in `.flint/shards.json`. From the registry it checks the shard id and the package hash of the version before any write. It installs the missing dependencies first, with one plan line each. It runs every refusal of the root shard before the first write, also before the dependency installs: the alias or the shorthand is taken, the shard is already present, a present dependency is outside its range, or the id or the hash differs from the registry. When the registry does not answer, an install from Git or from a path goes on and the lock says `registry: unchecked`.

The package hash has two rules: the current rule, and the rule of the builds before commit `5d606f91`, which included the root documents (`README.md`, `RELEASE.md`, `MIGRATIONS.md`). Every compare accepts either rule, and every write uses the current rule. `flint shard uninstall` also removes the old root documents of a build from before `5d606f91`.

## Shard Versioning

```bash
flint shard versions <ref>            # The versions in the registry, else the Git tags of its location
flint shard install @org/<slug>@<version>   # An exact version in the spec: the version does not move
```

The spec carries the version. The retired inputs (`flint://`, `--from-local`, `install --edit`, the version commands of 0.6.0, `edit = true`) each print one refusal with the new spelling; see [[(Spec) Flint Shards . Lifecycle]] § Retired Inputs.

## Shard Setup

```bash
flint shard setup <ref>               # Show the setup state (Flint layer and local layer)
flint shard setup <ref> --complete    # Mark setup complete
flint shard setup <ref> --reset       # Back to required
```

`setup` reads the setup scope that the start gate reads. So `--complete` also completes a manifest with the legacy key `state: true`.

## Shard Migrations

```bash
flint shard migrate list <ref>        # List the migration steps of a shard
flint shard migrate run <ref>         # Run the queued steps (stops at an agent or manual step)
flint shard migrate run <ref> --dry-run   # Print the steps and the rewrite plan; write nothing
flint shard migrate finish <ref>      # Mark the current agent or manual step done
```

A step with a `rewrite` block (a shorthand rename) rewrites the tags, the links, and the command texts of the Mesh as code, prints one line per file, and then stops at the agent step: follow [[dev-sk-f-migrate]]. `run`, `finish`, and `rerun` hold the lock of the shard while they run, as an install does.

## Shard Scripts

Shards can ship Node.js scripts under `scripts/`, auto-discovered and invoked via the alias or the shorthand of the shard:

```bash
flint shard scripts <ref>             # List executable scripts for a shard
flint shard <ref> <script> [args...]  # Run a declared script
```

> Authoring commands (`create`, `build`, `type add`, `id`, `rename`, `fork`, `clone`, `dev`, `push`, `pull`, `release`, `unpublish`, `published`) are documented by the Knap shard — load `Shards/Knap/init-knap.md` when authoring shards. `publish` is a deprecated alias of `release`: it prints one line and runs the release path, with the same arguments and the same result.
