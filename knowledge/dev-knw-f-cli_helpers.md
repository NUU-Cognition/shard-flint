---
description: "The flint helper commands: create an artifact, reserve a number, session pins, rename with link rewrite, and delete with the frontmatter sweep"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Artifact Helpers, Pins, Rename, and Delete

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you create, number, pin, rename, or delete a Mesh artifact with `flint helper`.

## Artifact Helpers

```bash
flint helper artifact create <Type> --title "<Title>"   # Reserve the next number and write the file
flint helper artifact create Task --title "Fix login"   # → Created Mesh/Types/Tasks/(Task) 119 Fix login.md
flint helper artifact create Task --title "Fix login" --content-file draft.md   # Write the full content
flint helper type newnumber <Type>    # Read the next number (zero-padded, 3 digits); it reserves nothing
```

To make a numbered artifact, use `flint helper artifact create`. It holds a lock on the type while it takes the number and writes the file, so two agents never get the same number. It writes `(<Type>) <NNN> <Title>.md` in the folder of the type: the folder of the artifacts of that type, else the location of the type definition. When more than one folder fits, it refuses; then set `--folder <path>` (a folder under `Mesh/`). With no `--content-file`, the file has only the frontmatter `id`, `tags`, and `authors`; then edit the file. A `--content-file` can contain the tokens `{{number}}`, `{{id}}`, `{{name}}`, and `{{author}}`; the command replaces them. `--json` prints the result as one JSON value.

`flint helper type newnumber` is a read. It shows the next number and reserves nothing. Do not write a file with the number that it gives: another agent can take the same number.

## Session Pins

Use pins to show the important things of the current session first. A pin is a Markdown file or an HTML file in the Flint, or an http or https link. An Ops task is not a pin: keep it in the session as an object (`flint orbh objects add <address> --subscribe`; the Orbh skill `use_object`). The Orbh menu (`Ctrl-]`) shows the first nine pins: press the digit of a pin to open it. The finder (`Ctrl-]` then `o`) shows all pins above the other files.

```bash
flint helper pins set "Mesh/Types/Tasks/(Task) 687 Example.md" "Mesh/Notes/Design.md"
flint helper pins add "Mesh/Notes/Decision.md"
flint helper pins add "Mesh/Reports/Board.html"
flint helper pins add "https://ops.nuucognition.com/nuucognition/tasks" --name "Ops tasks"
flint helper pins remove "Mesh/Notes/Decision.md" "https://ops.nuucognition.com/nuucognition/tasks"
flint helper pins list
flint helper pins clear
flint helper pins list --session <id> --path /path/to/flint
```

| Kind | Target | Opens |
|---|---|---|
| `markdown` | A `.md` or `.markdown` file in the Flint | From the menu: in Obsidian when the pane runs in Obsidian, else in the Markdown viewer. From the finder: in the Markdown viewer |
| `html` | A `.html` or `.htm` file in the Flint | With the default app of the system, usually the browser |
| `link` | An http or https URL | In the browser |

The helper uses `ORBH_SESSION_ID` unless you pass `--session`. Use `--orb-root` or `--at` for an explicit store.
It follows the current session's workspace after a shell directory change. It rejects a target from another Flint.

`set` replaces the list in argument order. `add` puts the new pins first, in argument order, and removes duplicates: a pin that is already in the list moves to the start, with the new name. So the latest pin is at the top. `remove` finds a pin by its path or its URL, and accepts missing files.
`list` prints JSON. `clear` writes an empty list. Quote each target.

The extension of a path gives the kind of a file. `--type <kind>` sets the kind (`markdown`, `html`, or `link`), and it must agree with the target. `--name <name>` sets the name that the menu and the finder show. It takes one target only.
A v1 address or a `nuu://` URI is an object, not a pin: the add refuses it and names `flint orbh objects add`. The task pin of before (`flint orbh task`) is removed (NUU Flint Task 1323).

Paths are relative to the Flint root. Absolute paths within that root also work.
Additions must be readable `.md` or `.markdown` files of at most 2 MiB, or regular `.html` or `.htm` files.
Hidden paths, symbolic links, and dependency or build directories are outside the finder scope.
The helper checks all additions before it writes. An invalid addition leaves the list unchanged.

The session interface key `flint:pins` holds a JSON array with one object for each pin: `type`, an optional `name`, `path` (a file) or `url` (a link). A stored pin of the kind `task` of an earlier build reads as a link. It is separate from `artifacts`.
The helper uses the normal session setter, including manager routing and durable events.
Pins stay with the session across resume and compaction. Child sessions start with their own list.

The finder shows matching pins first in stored order, and the Orbh menu shows the first nine pins in stored order. Other matches keep the usual fuzzy ranking.
It refreshes pins while open. A missing file remains visible as unavailable.
Renames do not update pins automatically. Remove the old path and add the new path after a rename.
Malformed interface values produce an error without a write.

Pins belong to the displayed session in Flint attach, interactive, and explicit transcript or detail views.
A general cockpit list or picker has no pin owner. Standalone Orbh and dashboards do not use these pins.

Task workflows pin the task note (a Markdown file) with `add` when `ORBH_SESSION_ID` is set. Keep completed task notes pinned until the session changes the list.
Do not pin every file that an agent reads or edits.

## Rename

**Always use this** when renaming a Mesh artifact — it renames the file **and** rewrites every `[[Old Name]]` wikilink (including `[[Old|alias]]`, `[[Old#heading]]`, and `![[Old]]` embeds) under `Mesh/` in one pass. Don't do manual `mv` + grep/sed for artifact renames.

```bash
flint helper rename "<old>" "<new>"   # Rename by title; Unix-mv arg order (old first, new second)
flint helper rename "(Task) 050 Smoke Old" "Smoke New"
flint helper rename "(Task) 050 Smoke Old" "(Task) 050 Smoke New"   # Full new name also accepted
```

Behavior:
- Looks up `<old>` by Mesh title (Mesh names are globally unique — no ambiguity).
- Strips any `(Type) ` / `(Type) NNN ` / `(Type) X.N - ` prefix from `<new>`, keeping the prefix from the old filename.
- Scope is `Mesh/` only. Files under `Shards/`, `Inbox/`, etc. are not touched.
- Errors if the destination already exists or `<old>` is not found.

Also available over HTTP as `POST /api/artifacts/by-title/<old>/rename` with body `{"title": "<new>"}`.

## Delete

**Always use this** when deleting a Mesh artifact — it removes the file **and** strips every wikilink to it from YAML frontmatter across `Mesh/` (scalar fields like `parent:` get their key removed; array fields like `artifact-refs:` get filtered, and the key is removed if the array becomes empty). **Body text is left untouched by design** — a dangling `[[Name]]` in prose is a harmless informational trace, not a structural invariant.

```bash
flint helper delete "<name>"                # Hard delete (rm) + frontmatter sweep
flint helper delete "(Task) 042 Old Plan"
```

Behavior:
- Looks up `<name>` by Mesh title (Mesh names are globally unique).
- Scope is `Mesh/` only. `Shards/`, `Inbox/`, etc. are not touched.
- Errors if `<name>` is not found.

The option `--archive` is removed (Task 1362): the help does not show it, and it refuses with the code `archive-removed` and writes nothing. To keep an artifact that is done, do not delete it and do not move it: set its status (for example `archived`). The section `Archive` (`Mesh/Sections/(Section) Archive/`) holds only the old archive files that the migration 0.7.0 to 0.8.0 moved there. No command moves a new file into it.

Also available over HTTP as `POST /api/artifacts/by-title/<name>/delete` (and `DELETE /api/artifacts/<id>`). The query `archive=true` is refused with 400 `invalid_input`, and nothing is written.
