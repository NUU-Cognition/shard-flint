---
description: "The members of a Tinderbox, the repos of the box and the reference paths of the members, a local box with no org, and where a box command runs"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Tinderbox — Members, Repos, and Where to Run

A leaf of the Tinderbox reference. The map is [[dev-knw-f-tinderbox]]. Read this leaf before you add, import, remove, or rename a member, add or remove a repo, or set the org of a box.

## Members

A member is a Flint that `[flints]` of `tinderbox.toml` declares. Each entry has a `name` and a `source`. It can also have a `mode` and a `type`. The `name` must be the `[flint].name` of the member.

- **Owned member** (`mode = "own"`; the default for a Git source). The box owns the Flint. The source is a Git source. The local sync clones it into the box as `(<Type>) <name>`, for example `(Flint) NUU Mesh`. Each machine that has the box clones the same member. When the roster lists a Flint with the name of an absent owned member at another path, the local sync does not clone it. The member is `blocked` with the next command `flint tinderbox import <name>`. `git sync` gives the same block.
- **Reference member** (`mode = "reference"`; the default for `registry:<name>`). The Flint stays at its path on this machine. The local sync finds it in the roster (`~/.nuucognition/places.json`). It never clones, copies, or moves it. Every reference spelling works: the name, the folder form, and the address (`@org/flint/<slug>`, `@/flint/<slug>`). When the roster of this machine does not have the Flint, the member is `blocked`. The next command is `flint create <name>`, or `flint register <path>` when the Flint is on disk.
- **Required and optional.** `[flints].required` holds the members that the box needs. `[flints].optional` holds the members that some machines cannot reach. A failed clone of an optional member is a warning, not a failure. Its row says `skipped (optional, not on this machine)`. An optional member with a roster collision is `skipped` with a warning.
- **Type.** `type` (a lowercase slug) is the Flint type of the member. It sets the folder prefix: `type = "computer"` gives `(Computer) <name>`. The default is `flint`.

"On this machine" is the column `PRESENT` of `status`. It means an owned member that is cloned in the box, or a reference member at its roster path.

A **Git source** is a source that `git clone` accepts. One classifier decides it for `import`, `start`, `add`, and the validation of `tinderbox.toml`:

- A URL of a Git transport: `https`, `http`, `ssh`, `git`, `file`, `ftp`, `ftps`, `git+ssh`, or `ssh+git`.
- SCP syntax with any user or with no user, for example `alice@host:repo.git`.
- `<helper>::<address>`, or an absolute local path.

A relative path is refused, because `tinderbox.toml` goes to other machines. `import` and `start` resolve a relative origin to its absolute path before the move. `registry:<name>` is the source of a reference member: a lookup in the roster of this machine, not in the shard registry. `path:<dir>` is the source of a reference repo.

## Repos and the references of the members

A **repo** is a codebase that is not a Flint and that the box shares with its members. `[repos].required` declares it.

- An owned repo (`mode = "own"`; the default for a Git source) has a Git source. The local sync clones it into `Repos/<slug>/`. The slug is the last path segment of the source, without `.git`, and it must be one folder name. A source that gives `.`, `..`, `.git`, a path separator, or a folder outside `Repos/` is refused before any write.
- A reference repo (`mode = "reference"`) has `path:<dir>` as its source. It stays at its path.

**The box fulfills references. It declares none.** A member declares its references in its own `flint.toml` (`flint references add <name> <path>`, or an item `{ name = "<name>" }` in the list `paths` of `[references]`). For each name that a member declares and that is the name of a repo of the box, the local sync writes the path of the repo into `.flint/references.json` of the member: `Repos/<slug>/` of an owned repo, or the folder of a `path:<dir>` repo. It writes a path only when the folder exists. The declaration of the member decides: the box has no list of the members of a repo. The compare of the names ignores case. The key is the name as the member declares it. The box writes nothing into `flint.toml` of a member. The box reads the names through the one reader of the references of Flint: an item that the reader skips (an item that is not valid, or a key of `[references]` that is not `paths`) gives no name. A member that declares no name of a repo gets no path. When the path in a member is missing or names another folder, the next `flint tinderbox sync` writes the path of the box again, and `check` reports it as repo drift. `tinderbox.json` keeps no list of the paths that the box wrote: the paths are facts of one machine, and Git tracks `tinderbox.json`.

- A member with the old format (an array at one of the four old list keys `codebases`, `flints`, `lattices`, or `bundles` in `[references]`, or a `.flint/references.json` of version 2 beside them) gets no write. The report gives a warning with the next command `flint migrate run` in that member. A member whose `.flint/references.json` is not a paths file of Flint gets no write, and the warning tells the person to correct or delete that file. The other warnings of the reader of the member (an item that is not valid, a duplicate name, a key that is not `paths`) do not stop the write.
- Only `repo remove` removes a path: the path of that name in each member, only when that path is the folder of the repo in the box. A path to another folder is the choice of a person, and it stays. The declaration of the member stays, so the member shows the name as "not fulfilled".
- `remove` of a member and `dissolve` change no reference of a member. The paths that the box wrote stay: they point at `Repos/` of the box folder, which stays.
- There is no command that renames a repo. When a person changes the name of a repo in `tinderbox.toml`, the old path stays in each member, and the next sync writes the path for the new name.
- The connections are removed (NUU Flint Task 1362). The box wires no Flint reference between its members. `flint tinderbox connection` (alias `connections`) is hidden from the help and refuses with the code `command-removed` and the next command `flint references add --help`. To give a member the path of another member, run `flint references add <name> <path>` in that member.

## A local box (no org)

- A box with no org is local. It reads clean: no command asks for an org or an account. Its address is `@/tinderbox/<slug>`.
- `flint tinderbox org set <org> --apply` gives the box and each owned member the org. `--id <uuid>` gives the id when this machine does not know the org yet. Without `--apply` the command prints the plan and changes nothing. A reference member keeps its own org.
- `flint tinderbox org set none --apply` removes the org of the box and of each owned member. `none` takes no `--id`.
- In a box with an org, an owned member with no org or another org is a notice. `sync`, `sync --dry-run`, and `check` give it, with the next command `flint tinderbox org set <org> --id <uuid> --apply`. No command heals it: the local sync never writes the org of a member.
- `status` shows the org of the box in its title, or `no org (local tier)`. A `tinderbox.json` that this CLI cannot read is not local: the title says `org not known (tinderbox.json cannot be read)`.
- A `registry:` source resolves from the roster with every reference spelling, the `@/` address included.
- No Tinderbox command checks the account.

## Where to run

- Each command except `init` and `start` walks up from the current folder to the nearest `tinderbox.toml`. So it runs from the box root or from any folder in a member. The walk stops at the home folder and at a file-system boundary.
- With no `tinderbox.toml` above the current folder, a command refuses with one text and the next command.
- A folder that holds both `tinderbox.toml` and `flint.toml` is refused. The refusal names `flint.toml`.
- `init <name>` makes the box in the current folder, and `init --from <url>` clones it there. Both refuse in a Flint or in a folder of a Flint (the next command is `flint tinderbox start`), and in a box.
- `start` runs in the Flint that becomes the first member. The Flint must have a Git origin that is a Git source. A relative local origin is resolved to its absolute path.
