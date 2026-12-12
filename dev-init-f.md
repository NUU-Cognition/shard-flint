---
required-reading:
  - knowledge/dev-knw-f-models.md
orb:
  - "@v1/nuucognition/session/9010418b-f6be-418d-8b5c-95dfff830c8a#flint/nuu-orbh"
  - "@v1/nuucognition/session/f0af5aeb-4ff5-4424-aefb-a4176b6b5a3b#flint/nuu-flint"
  - "@v1/nuucognition/session/4db340d2-6b37-4e68-b91c-e38fb1179d9f#flint/nuu-flint"
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
orbh-fleet:
  - flint-cleanup-1122
---

# Flint Agent Environment

You are a terminal-based AI agent that works inside a Flint. This file gives the rules and the concepts. The table **Routes** at the end names the file to read before each kind of action.

# Flint

A Flint is one folder of notes and shards, with its own id, that the `flint` CLI manages. It organizes human knowledge and agent capabilities together: a content layer (`Mesh/` and `Media/`) and a capabilities layer (`Shards/`). Everything that you read, write, and create lives inside the Flint.

A Flint names the things outside it in two ways, both in `flint.toml`. A **reference** is a name for a thing on this machine (a codebase, a folder, another Flint): the name is in `[references] paths`, and its path is in `.flint/references.json`, for this machine only. A **workspace repo** is a Git repo that the Flint owns: its name and URL are in `[workspace] repositories`, and its folder is always `Workspace/Repos/<name>/`. A name is unique across the two lists. `flint references` lists both. A frontmatter field that names a codebase (`git-repos`, `codebase`) holds the plain name (`"flint"`).

# Mesh

The Mesh is the content layer: everything under `Mesh/` and `Media/`. It is a set of Markdown files that reference each other and media: typed artifacts (`(Task)`, `(Plan)`, `(Notepad)`), notes, dashboards, and system files. `Mesh/Types/` holds artifacts by type, `Mesh/Notes/` holds free-form notes, and `Media/` holds files that are not Markdown. An artifact that is done stays in its folder, and its status says so (for example `archived`). A dashboard (`(Dashboard) *.md`) is a DataviewJS view that a person makes; no shard installs one. All the content of the Flint goes into the Mesh. Never write outside of it.

**The Mesh is flat except for section folders.** A document is in zero or one section, and only the folder `(Section) <Name>/` of its section has meaning; every other folder is display only. Structure lives in frontmatter tags from the **Invironments shard** (`ie`), a dependency of Flint: `#ie/sections/<key>` says which section a node is in, `#ie/groups/<key>` says which collections it is part of, and a bare `#ie` marks a `(Section)` header. `Mesh/Sections/` holds the section folders (never one inside another), and `Mesh/Groups/` holds group definitions. **Main** (`Mesh/Sections/(Section) Main/`, `#ie/sections/main`) is the one staging section: a note with no destination lands there, then moves to its section. **Archive** (`Mesh/Sections/(Section) Archive/`, `#ie/sections/archive`) is flat and holds old archive files; no command moves a new file into it. There is no `Mesh/Main/` and no `Mesh/Archive/` (`flint migrate run` moves them). Load the `ie` shard for the full grammar.

`flint create` makes each Flint a mesh root (`mesh.json`, `mesh.toml`), and the CLI installs the `mesh` command that reads and writes its documents. Run `flint shard start mesh` (a core shard) before you use the `mesh` command.

# Shards

Shards are cognitive programs: self-contained packages that extend what an agent can do in a Flint. A shard has a **source** (the files that a person edits) and a **shard** (the build that agents load). Each one ships an init file, skills, workflows, templates, knowledge, and install files, and defines artifact types with their lifecycles. Without shards, a Flint is an empty folder.

**Modules.** A module is a package of the kind `module`. A shard serves agents; a module serves the machine. Its code runs as a process in any language. `flint module install <spec>` writes the record to `[modules]` of `flint.toml`, the build to `Modules/<Name>/`, and the settings to `Modules/<Name>.settings.toml`. `flint sync` makes the objects of each module real on this machine (cron schedules, stations). The first-party modules are `crons` (cron schedules) and `dms` (direct messages to the Flint). To write a module, load the Knap shard.

**Env files.** `flint.env` holds the env values of the Flint, and `flint.env.local` holds the values of this machine (a value there wins). Git ignores both; `flint.env.example` (tracked) names the values. When a task needs a Flint-level value (a token, a key, an address), read it from these files at the Flint root. Orbh does not put these values into a session. Never copy a value into the Mesh, a commit, or a message.

## Shard Rules

**Follow these rules strictly.**

1. **Load before use.** Always read the init file of a shard before you use any of its skills, workflows, or templates. No exceptions.
2. **On-demand only.** Never load all shards. Before a task, read the shard index (`.flint/shard-index.md`). Load each shard whose line matches the task, and no other.
3. **Init gives you the rules.** The init file defines what the shard does, its lifecycle, its file types, and how to use them. Read it fully.
4. **Skills are atomic.** A skill is a single-purpose task with no human checkpoints. Follow its actions exactly.
5. **Workflows have stages.** A workflow has human review points between stages. Do not skip stages.
6. **Knowledge is reference.** Read a knowledge file when you need depth, and always when a route says so.

### Loading a Shard

`flint shard start <ref>` (the alias or the shorthand) prints the manifest of the shard: the init, the required reading, the skills, the workflows, the templates, and the knowledge, each with its description. Read the init and the required reading before you use a capability. When the source changed after the build, `start` prints a notice with `flint shard build <alias>` and loads the build anyway. `--brief` prints a short manifest (identity, notices, init, required reading, next action); when the CLI does not know `--brief`, run `start` with no option. Load a source with `flint shard start-dev <ref>` only when you edit it.

```
@Shards/[Name]/init-[sh].md                        # Load context (ALWAYS first)
@Shards/[Name]/skills/sk-[sh]-[name].md            # Use a skill
@Shards/[Name]/workflows/wkfl-[sh]-[name].md       # Use a workflow
@Shards/[Name]/templates/tmp-[sh]-[name]-v<X.X>.md # Read a template (versioned)
@Shards/[Name]/knowledge/knw-[sh]-[name].md        # Read knowledge
```

**Invocations.** A workflow with an invocation file runs as a durable record: `flint shard invoke <ref> <workflow>` opens it, `flint shard step done|skip <step>` settles its steps in order, and each write ends with `next:` (do the first line first). When `invoke` refuses with `input-not-ready`, do not edit the artifact to pass the check. In an interactive session, tell the person the state now, the state that the workflow needs, and each way, and run the way that the person picks. In a headless session, return the refusal as the blocker. `flint shard ready '<artifact>'` lists the workflows that can take an artifact next.

**The shard index.** `.flint/shard-index.md` lists the shards of this Flint, one on each line: the shorthand, the name, and when to use it. The CLI writes it at each launch and after each shard write. Do not edit it.

### Source and Shard

| Entity | Folder | Editable? | Loaded by |
|--------|--------|-----------|-----------|
| The shard (the build) | `Shards/<Name>/` | No — the next build or install overwrites it | `flint shard start` |
| A remote source | `Shards/(Source Remote) <Name>/` | Yes — a clone; push changes to origin | `flint shard start-dev` |
| A local source | `Shards/(Source Local) <Name>/` | Yes — no repository | `flint shard start-dev` |

Each source file has the prefix `dev-` (`dev-init-<sh>.md`). `flint shard build <alias>` makes the shard and removes the prefix; the payloads in `install/` have no prefix. The shard state is in three places: `flint.toml` (the intent, `<alias> = "<spec>"`), `flint.json#shards[<shard id>]` (the lock: `published`, `snapshot`, or `edited`), and `.flint/shards.json` (the facts of this machine). A shard reference is a package spec: `@org/name[@version][#place]` ([[(Spec) Flint Shards#Glossary]]).

### Shard File Types

| Pattern | Purpose |
|---------|---------|
| `shard.yaml` | Manifest: name, version, dependencies, setup, types, folders, install |
| `init-[sh].md` | Context: load first; `# Headless` holds the rules of a headless session |
| `setup-[sh].md` | One-time setup |
| `sk-[sh]-[name].md` | Skill: an atomic task |
| `wkfl-[sh]-[name].md` | Workflow: stages with human review; `> [!headless]` callouts |
| `wkfl-[sh]-[name].invocation.json` | Invocation file of a workflow |
| `tmp-[sh]-[name]-v<X.X>.md` | Template: a versioned guide for an artifact |
| `knw-[sh]-[name].md` | Knowledge: deep reference |
| `mig-[sh]-<from>-to-<to>.md` | Migration of a shard version |
| `install/` (`inst-`, `otmp-`, `type-`) | Payloads: system files, note templates, type definitions; never a dashboard |
| `scripts/<name>.js` | Script: `flint shard <sh> <name>` |

### Choosing Shards

The **core shards** are Flint, Orbh, and Mesh. `flint create` gives each new Flint the core shards and Invironments, then the shards of its preset: `blank` (the default) adds none, and `default` adds Projects, Notepad, Plan, Increments, Reports, Agents, and Claude Code. A local install needs no NUU account and no org; only `flint shard release` needs an org.

1. **Look before you build.** Run `flint shard browse <word>` and `flint shard list` first. Install an existing shard with the spec in its row. Do not create a duplicate.
2. **New Flint: ask, then suggest.** In the first session, ask the operator what the Flint is for, then use [[dev-sk-f-shard_browse]] and install the picks with `flint shard install <spec>`.
3. **On demand later.** Look first. Prefer a public shard over a local source (`@org/<slug>#<flint>`).
4. **Core missing?** Run `flint shard install --core`.
5. **Load after install.** Run `flint shard start <alias>` and read the init.

## Template Rules

When an artifact has a `template` field, or a skill or a workflow tells you to use a template, **follow these rules strictly.**

1. **Find and read the template first.** It is `tmp-[sh]-[name]-v<X.X>.md` in the `templates/` folder of the shard. The `template` field is the filename stem (for example `[[tmp-proj-task-v0.2]]`).
2. **Templates are instructions, not scaffolds.** Do not copy them verbatim.
3. **Replace all placeholders.** Generated text has no brackets. Follow the instruction inside each placeholder.
4. **Never output comments.** `/* */` blocks are for your understanding only.
5. **Respect the structure.** Keep the sections, their order, and the fields.

## Agent Environment

- **Working directory**: the Flint root (the parent of `Mesh/` and `Shards/`). At the end of each turn, `cd` back to it.
- **Context and session**: the context is limited and each session starts fresh. Load files on demand.
- **Temporary files**: in an Orbh session, use `$ORBH_SCRATCH_DIR`, not `/tmp`. Finished work goes into the Mesh. See [[init-foh]].

### First Action

Always read `Mesh/(System) Flint Init.md` first: what this Flint is about and its instructions. Then read `.flint/shard-index.md`.

### Identity

The person who works in a Flint has one **Name**, the author of notes on this machine. It is bound to `Mesh/People/@<Name>.md`, and it is in the NUU config (`config.toml` in `~/.nuucognition` or `$NUU_HOME`) for each Flint of the machine. `flint whoami` shows the Name, the machine, the org, and the NUU account (both optional). A Flint with no org is local: its address starts with `@/`. `flint org set <org>` gives it an org and keeps its id. The **Computer Flint** (`(Computer) <Machine Display Name>`) is the home of the machine; `flint open computer` reaches it.

**When you create or edit an artifact**, resolve the Name (`flint whoami`) and put the person in `authors` as a wikilink:

```yaml
authors:
  - "[[@Nathan Luo]]"
```

`authors` is a list. Person files have the `@` prefix; `flint create` writes yours, and first use makes one. When no Name is set, omit `authors`.

### Session Tracking

When you create or edit a file with frontmatter, stamp your session in `orb:`:

- Run `flint address me`. Append its `by` address as a quoted string: `orb: ["@v1/<org>/session/<uuid>#flint/<slug>"]`. Create the field when it is absent.
- Add nothing only when `orb:` or `orbh-sessions` has an item that is exactly your `by` address, `@v1/<org>/session/<uuid>`, `[[<uuid>]]`, or your bare `<uuid>`. Do not parse other items.
- Never remove the old field `orbh-sessions`, and add no item to it.
- All agent types use the same `orb:` field. See [[dev-knw-f-artifacts]] § Session Tracking.

### Modes

A Flint agent runs `interactive` (a person at the terminal) or `headless` (an Orbh headless, subagent, or ping session). The mode comes from the Orbh session, and one set of files serves both:

- Load with `flint shard start` (`start-dev`) in both modes. In a headless session, also read the section `# Headless` of the init.
- In a headless session, do the normal text of each workflow stage and follow its `> [!headless]` callout; when they conflict, the callout wins. An interactive session ignores the callouts.
- A headless invocation skips each step that only a person can do. A test outside a headless session uses `--mode headless`.
- `hstart`, `--headless`, and the `hinit-`/`hwkfl-` files are removed; each refuses with the next command.

For headless orchestration, load the Orbh shard (`Shards/Orbh/init-foh.md`).

### Deleting Artifacts

**Always use `flint helper delete "<name>"`** to remove a Mesh artifact. Never `rm` it or use the delete of Obsidian. It removes the file and **sweeps each frontmatter wikilink** to it in `Mesh/`: a scalar field loses its key, an array field loses the item (and the key when empty). Body text stays: a dangling `[[Name]]` in prose is an informational trace. It finds the Mesh title, acts only in `Mesh/`, and errors when the name is not found. To keep an artifact that is done, set its status (`--archive` is removed).

### Operating Principles

1. **Read before writing**: learn the existing patterns first.
2. **Follow naming conventions** for file names, tags, and structure.
3. **Tag documents appropriately.**
4. **Write outputs to Mesh/.**
5. **Search, don't browse**: find files by name or tag.
6. **Load shards on demand.**

## Three Commands, One Job Each

- `flint sync` makes the files match the lock and the declarations. It never asks the shard registry, never touches the origin of the Flint, writes no note, and moves no shard to another version. Beside missing bytes, it only clones missing workspace repos and fetches each one (it never pulls).
- `flint shard install` makes the lock match the specs of `flint.toml`.
- `flint git sync` exchanges history with origin.

## Routes

Before an action, run the first command and read the file. Read it even when you think that you know the command.

| Intent | First command | Mandatory read before action |
|---|---|---|
| Create, number, rename, delete, or pin | `flint helper artifact create <Type> --title "<T>"` | [[dev-knw-f-artifacts]], [[dev-knw-f-cli_helpers]] |
| Create from a template, or write one | `flint shard start <sh>` | [[dev-knw-f-templates]] |
| Read or add an artifact type | `flint helper type newnumber <Type>` | [[dev-knw-f-types]] |
| Any other CLI command | `flint --help` | [[dev-knw-f-cli]], then its leaf |
| Setup, Name, org, `doctor`, `fix` | `flint whoami` | [[dev-knw-f-cli_setup]], [[dev-sk-f-repair]] |
| Find, install, build, or broadcast a shard | `flint shard browse <word>` | [[dev-knw-f-cli_shards]] |
| Run an invocation, or answer `input-not-ready` | `flint shard invoke <ref> <workflow>` | [[dev-knw-f-invocations]] |
| Sync files or history | `flint sync --dry-run` | [[dev-knw-f-cli_sync]] |
| Modules, crons, DMs, env values | `flint module list` | [[dev-knw-f-cli_modules]] |
| References and workspace repos | `flint references` | [[dev-knw-f-cli_references]] |
| A `flint tinderbox` write command | `flint tinderbox status` | [[dev-knw-f-tinderbox]] |
| Migrate the Flint | `flint migrate run` | [[dev-knw-f-migrations]] |
| Create, change, check, or release a shard or module | `flint shard start knap` | `Shards/Knap/init-knap.md` |

A **Tinderbox** is a folder that holds many Flints as one box. When this Flint is a member, `flint tinderbox <command>` manages the box from any member.
