---
description: "flint references (names for things on this machine) and flint workspace (Git repos that the Flint owns in Workspace/Repos)"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — References and Workspace Repos

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you add, fulfill, or remove a reference, or add, list, or remove a workspace repo.

## References

A **reference** is a name for a thing on this machine: a codebase, a folder, or another Flint. The name is an item of the list `paths` in `[references]` of `flint.toml`, with an optional note. The path is in `.flint/references.json`, for this machine only: Git ignores the file. A reference has no URL and no type. On another machine, the name comes with Git, and the reference is "not fulfilled" until a person or an agent writes its path.

```toml
[references]
paths = [
  { name = "flint", note = "The Flint monorepo" },
  { name = "main" },
]
```

- `[references]` has one key: `paths`. Its value is a list of inline tables, one item on each line, as in `[workspace] repositories`. Each item has `name` (a string) and an optional `note` (a string). The field order of an item is `name`, `note`, then each other field. An item has no URL, no type, and no path: the path of each name is in `.flint/references.json` of this machine.
- `add` puts a new item at the end of the list (a new list goes after the last key of the section `[references]`, or right after the header line when the section has no key, or into a new section `[references]` at the end of the file; `paths = []` gets its first item in its place). The file keeps the order of its items. `flint references` and `--json` give the references in name order. `remove` removes each item with the name (the compare ignores case). When the last item goes, the key `paths` goes, and the section `[references]` goes when it has no other key (no extra blank line stays).
- A name is unique across the references and the workspace repos (the compare ignores case). A name cannot be empty, cannot start or end with a space, and cannot be a property name of the code (`__proto__`, `constructor`, and the others), because `.flint/references.json` is a map by name. `add` refuses such a name with `The name "<name>" is reserved (a property name of the code). Use another name.` `codebases`, `flints`, `lattices`, and `bundles` are valid names.
- A hand edit that is not valid gives a warning, and Flint reads the other items. `--json` puts each warning in `warnings` and ends it with a period. `<n>` is the position of an item (the first item is item 1). Flint ignores a field of an item that is not `name` or `note`, and a write keeps it.
  - `[references] paths of flint.toml: item <n> is not a table. Flint skips it. Use the form: paths = [ { name = "<name>" } ]`
  - `[references] paths of flint.toml: item <n> has no text name. Flint skips it.`
  - `[references] paths of flint.toml: item <n> has an empty name. Flint skips it.`
  - `[references] paths of flint.toml: item <n> has the name "<name>", which is a property name of the code. Flint skips it.` (`__proto__`, `constructor`, `toString`, and the others). Then `fulfill` and `remove` of that name refuse: no reference has the name.
  - `[references] paths of flint.toml: item <n> has the name "<name>", and item <m> has it already. Flint reads only item <m>.` (the compare ignores case; the first item stays)
  - `[references] paths of flint.toml is not a list. Flint reads no references from it. Use the form: paths = [ { name = "<name>" } ]`. A write refuses with `flint.toml was not changed: [references] paths is not a list. Change it by hand to the form paths = [ { name = "<name>" } ].` (refusal `paths-not-a-list`).
- A key of `[references]` that is not `paths` and not an old list (also a value at an old list key that is not an array) is not a reference. One warning lists these keys: `[references] of flint.toml has the keys "<key>", which are not references. Flint reads only the list paths. Write each reference as one item of the list: paths = [ { name = "<name>" } ]`. A write keeps the keys. No command converts them.

```json
{ "version": 3, "paths": { "flint": "/abs/path/to/Repos/flint" } }
```

```bash
flint references [--json] [--wide]                              # Each reference with its path or "not fulfilled", then each workspace repo with its folder
flint references add <name> <path> [--note "<text>"] [--json]   # Declare the name in flint.toml and write the path of this machine
flint references fulfill <name> <path> [--json]                 # Write the path of a declared name on this machine
flint references remove <name> [--json]                         # Remove the declaration and the path; delete no file and no folder
```

- `add` refuses a name that a reference, a workspace repo, or a shard repo (the field `repos:` of an installed shard) has (the compare ignores case). It refuses a path that does not exist.
- The next command of a refusal of `add`, `fulfill`, or `remove`: `flint migrate run` only for the old format (the refusals `references-legacy` and `paths-legacy`). `flint references` for a state that is not valid (`paths-not-a-list`, `paths-invalid`), a name that is taken, a `fulfill` of the name of a workspace repo or of a property name of the code, and a `remove` of a name that no reference has (also a property name of the code). `flint workspace remove <name>` for a `remove` of the name of a workspace repo. `flint references add <name> <path>` for a `fulfill` of a name that is not declared and is not a property name of the code. `flint references <verb> --help` for each other refusal (a name that the name rule refuses, a path that does not exist).
- `fulfill` refuses a name that `flint.toml` does not declare, and a path that does not exist.
- `--json` prints exactly one JSON document: the envelope of the CLI (`ok`, `kind`, `next`, `warnings`) and the two lists `references` and `repositories`. Each list is in name order:

```json
{
  "ok": true,
  "kind": "references",
  "next": [],
  "warnings": [],
  "references": [
    { "name": "flint", "note": "The Flint monorepo", "path": "/abs/Repos/flint", "fulfilled": true, "exists": true },
    { "name": "main", "note": null, "path": null, "fulfilled": false, "exists": false }
  ],
  "repositories": [
    { "name": "flint-public", "url": "https://github.com/nuucognition/flint-public.git", "path": "/abs/Workspace/Repos/flint-public", "exists": true }
  ]
}
```

- `add`, `fulfill`, and `remove` with `--json`: a success prints one JSON document, the envelope of the CLI with the kind of the command (`references-add`, `references-fulfill`, `references-remove`) and `reference`, the entry that changed: `{ "name": "flint", "note": "The Flint monorepo", "path": "/abs/Repos/flint" }`. The note and the path can be `null`. `remove` gives the entry as it was before the remove. A refusal prints the refusal envelope (`ok` false, `code`, `reason`, `next`).
- **A codebase in frontmatter.** A field that names a codebase (`git-repos`, `codebase`) holds the plain name (`"flint"`), not a link. To get its path, read `flint references --json`: the path of a fulfilled reference whose path exists, else the folder of a workspace repo that exists. Code in the monorepo calls `resolveCodebasePath(flintPath, name)` of `@nuucognition/flint`.
- **The old format.** The four old list keys are `codebases`, `flints`, `lattices`, and `bundles` (`LEGACY_REFERENCE_LIST_KEYS` of `@nuucognition/places`). An array at one of them gives no references (also from a `paths` beside it) and one warning: `flint.toml has the old [references] format (the lists codebases = [...] and flints = [...]). Flint reads no references from it. Run: flint migrate run`. Each writer refuses with `flint.toml was not changed: ` and that warning. A `.flint/references.json` of version 2 beside the old lists gives no paths and the warning `.flint/references.json has an old format (not version 3). Flint reads no paths from it. Run: flint migrate run`; beside the list `paths`, Flint reads the paths of the declared names from it, and the first write makes it version 3. A file that is not a paths file of Flint gives no paths and a warning with `flint references fulfill`. Only the migration 0.7.0 to 0.8.0 changes the old format (each item of `codebases` and `flints` becomes one item of `paths`, after the items that `paths` has already, with the same name and the same note; a bundle reference goes with one line; an array at `lattices` stops the step), the old paths of `.flint/references.json`, and the old links `[[rf-cb-…]]` and `[[rf-fl-…]]` in `git-repos` and `codebase`.

## Workspace

A **workspace repo** is a Git repo that the Flint owns. Its name and its URL are in `[workspace] repositories` of `flint.toml`. Its folder is always `Workspace/Repos/<name>/`. `flint sync` clones a missing workspace repo and fetches each one ([[dev-knw-f-cli_sync]]). To update a repo, run `git pull` in its folder.

```toml
[workspace]
repositories = [
  { name = "flint-public", url = "https://github.com/nuucognition/flint-public.git" },
]
```

```bash
flint workspace add <name> <url>      # Record Workspace/Repos/<name>/ when it exists, else clone it there
flint workspace list [--wide]         # The workspace repos of this Flint
flint workspace remove <name> [--force]   # Remove the repo from flint.toml; the folder stays on disk. With no terminal, it needs --force
```

A name is unique across the workspace repos and the references. The manifest field `repos:` of a shard clones into `Workspace/Repos/` too.

**Removed (Task 1362).** `flint reference codebase|flint|remove|list`, `flint fulfill`, `flint source`, `flint worktree`, `flint workspace create|clone|register|update`, `flint helper delete --archive`, and the forms `codebase`, `flint`, `bundle`, and `source` of `flint resolve`. The help does not show a removed command. A removed command writes nothing and refuses (exit 1) with the code `command-removed` and the command that does the job now: for example `flint fulfill codebase <name> <path>` gives `flint references fulfill <name> <path>`, `flint resolve codebase <name>` gives `flint references --json`, and `flint workspace update <name>` gives `git -C Workspace/Repos/<name> pull`. With `--json` the refusal is `{ ok: false, kind, code: "command-removed", reason, next, warnings }`. The help shows `flint references` and `flint workspace` in the group Codebases. `flint resolve` keeps the package specs and the entity refs. `Sources/` and the Metadata notes that sync wrote (`Mesh/Metadata/Sources`, `Related`, `References`, and `Constitutive`) are gone: `flint migrate run` moves the old state of a Flint, and it deletes `Sources/` for good after one question (or `--delete-sources`; an empty `Sources/` needs no question; see [[dev-knw-f-migrations]]). For a Git worktree, run `git worktree add` (the NUU Repos shard gives the branch rule).
