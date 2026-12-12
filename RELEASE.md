# Flint Releases

## Release 0.6.0

Two small models in place of five features (NUU Flint Task 1362). Requires a Flint CLI with Task 1362: `flint references`, `flint workspace add`, and the migration 0.7.0 to 0.8.0.

- `shard.yaml`: `folders:` has no `Mesh/Main`. The three install entries of the staging sections New, Working, and Consolidated are gone. One entry installs the staging section Main: `install/inst-f-section_main.md` to `Mesh/Sections/(Section) Main/(Section) Main.md` (mode `once`, tags `#ie` and `#ie/sections/main`).
- `init-f` § Flint: a **reference** is a name for a thing on this machine (`[references]` of `flint.toml`, the path in `.flint/references.json`), and a **workspace repo** is a Git repo that the Flint owns (`[workspace] repositories`, the folder `Workspace/Repos/<name>/`). `git-repos` and `codebase` hold a plain name. § Mesh: one staging section Main and the flat section Archive, both in `Mesh/Sections/`; no `Mesh/Main/` and no `Mesh/Archive/`; an artifact that is done keeps its folder and gets a terminal status. § Deleting Artifacts: no `--archive`. § Available Commands: the commands of the references and of the workspace repos. The sync line: `flint sync` clones a missing workspace repo and fetches each one, and writes no note into the Mesh.
- `knw-f-cli`: new sections § References and § Workspace (the formats, `flint references [--json]`, `add`, `fulfill`, `remove`, `flint workspace add|list|remove`, the plain name of a codebase, the old format, and the removed commands with the refusal `command-removed`). § Delete: no `--archive`. § Sync: no source repository, no Metadata note, no fulfil by sync. § Tinderbox: the box writes only the paths of the references of a member.
- `knw-f-artifacts` § Notes and § Archiving, `knw-f-types` (no archive folder, no `Archive` row in a type file), `knw-f-tinderbox`, `tmp-f-flint_init`, `sk-f-init_full_update`, and the README say the same.
- The format of `[references]` (change C1b of Task 1362; `init-f` § Flint, `knw-f-cli` § References and § Tinderbox, `knw-f-tinderbox`): the references are one list, `[references] paths = [ { name = "flint", note = "The Flint monorepo" }, { name = "main" } ]`, with the shape of `[workspace] repositories`. `[references]` has one key, `paths`. Each item has a `name` and an optional `note`. `add` puts a new item at the end. A hand edit with an item that is not valid or with a duplicate name gives a warning, and a key of `[references]` that is not `paths` is not a reference. The names `codebases`, `flints`, `lattices`, and `bundles` are valid names. The old format of Flint 0.7.0 does not change: an array at one of these four old list keys gives no references and one warning with `flint migrate run`, and each writer refuses it. `knw-f-cli` § References quotes the texts of the warnings and of the refusals, the next command of each refusal (`flint migrate run` only for the old format), the field order of an item, and the remove of each item of a name. A hand-edited item whose name is a property name of the code is skipped with one warning, and `fulfill` and `remove` of that name refuse with `flint references`. The last `remove` leaves no extra blank line. `knw-f-tinderbox`: the four old list keys, and the member whose `.flint/references.json` is not a paths file of Flint. Requires a Flint CLI with C1b.
- The delete of `Sources/` (change C7b of Task 1362; `knw-f-migrations` § The Delete of `Sources/`, and `knw-f-cli` § Workspace): the migration 0.7.0 to 0.8.0 deletes `Sources/` for good after one consent when it holds an entry, the question of `flint migrate run` in a terminal or `--delete-sources`. With no terminal or with `--json`, it stops before the delete with the next command `flint migrate run --delete-sources`. The check of `Sources/` gives warnings only. No hold folder, and a rollback does not bring `Sources/` back. The dry run asks nothing. A hold folder of an earlier build stays until a person removes it with `rm -rf`. An empty `Sources/` (no entry: only top folders with no item, and system files such as `.DS_Store` or a `.gitkeep` of 0 bytes) goes with no consent and no question, with the one line `Deleted Sources/ (it held no entry).`; a folder or a link with a system name, and a `.gitkeep` with content, is an entry, and an entry can be a `link`. `knw-f-migrations` quotes the texts of the code: the stop (`blockedAt.code` `SOURCES_DELETE_CONSENT`), the question, the stop after a no, the output lines, the failed delete, and the dry run. Requires a Flint CLI with C7b.
- Removed from the text: `flint reference`, `flint fulfill`, `flint source`, `flint worktree`, `flint workspace create|clone|register|update`, `flint helper delete --archive`, `Sources/`, and the Metadata notes `Mesh/Metadata/Sources`, `Related`, `References`, and `Constitutive`.
- `knw-f-cli` § Shard Install / Update and `knw-f-types`: an install of a new version deletes each payload that the new version drops and that has no change. A changed payload stays, and the lock record stops listing it (NUU Flint Task 1371).
- No shard installs a dashboard (NUU Flint Task 1375). `init-f` § Mesh says that a dashboard is a note that a person makes. The `inst-` row of the file types and the field `install:` name no dashboard. `knw-f-artifacts` and `knw-f-types` give examples with no shard dashboard.
- Progressive elaboration and initial context reduction (NUU Orbh Task 831 / `jn7a4mwa`). `init-f` is a rich map-first init (16.8 KB) with `knowledge/knw-f-models.md` as its sole `required-reading` file. `knw-f-cli`, `knw-f-invocations`, and `knw-f-tinderbox` are split into topic maps plus 16 focused leaves (all under 200 lines) while keeping every rule intact. `flint shard start <ref> --brief` is documented, retired Strike references are removed, and the manifest description is concise for the shard index.

## Release 0.5.5

- The shard index (`init-f` § Shard Rules, § First Action, § Shard Manifest; `knw-f-cli` § Shard Discovery): the Flint CLI writes `.flint/shard-index.md` with one line for each installed shard, and the launch prompt attaches it. Before a task, an agent reads the index and loads each shard whose line matches. The `description` of `shard.yaml` says when to use the shard (about 20 words, a recommendation). NUU Flint Task 1338. Requires a Flint CLI with Task 1338.
- The description of the Flint shard says when to use it.
- Session Pins (`knw-f-cli`): a pin is a Markdown file, an HTML file, or a link. An Ops task is not a pin: a session keeps it as an object (`flint orbh objects add <address> --subscribe`). The task pin (`flint orbh task`) is removed (NUU Flint Task 1323). A stored task pin of an earlier build reads as a link.
- The Mesh shard is a core shard, the Flint CLI installs the `mesh` command, and `flint create` makes each new Flint a mesh root (`init-f`, `knw-f-cli`). An agent runs `flint shard start mesh` before it uses the `mesh` command.

## Release 0.5.3

- The stamp rule (`init-f` § Session Tracking, `knw-f-artifacts`, `knw-f-templates`, `sk-f-stitch`, and the install files of the staging sections): an agent stamps a note with the field `orb:` and the v1 address of `flint address me`. Old notes keep `orbh-sessions`. A writer never removes it, and each reader reads both fields (NUU Orbh Mission 027).
- A stamp item counts as the stamp of the session only by an exact form: the address of `flint address me`, the short form `@v1/<org>/session/<uuid>`, `[[<uuid>]]`, or the bare UUID (revision R27 of Mission 027).
- Requires a Flint CLI with Mission 027 (flint `9314abc` or later) for `flint address me`.

## Release 0.5.2

- `knw-f-invocations`, `init-f`, and `knw-f-cli` describe readiness, continuation, assumed states, the next workflow, and modes (NUU Orbh Task 748): the refusals and their ways, `--not-ready`, `--toward`, `--fresh`, `continue-open`, `then` and `flint shard ready`, `flint shard assumed`, the artifact index and `reindex`, and the mode of the Orbh session.
- Headless workflows, headless inits, `flint shard hstart`, and `--headless` are removed. The docs give the refusals `hstart-removed` and `headless-flag-removed`, and the health problem of a headless file.
- Requires a Flint CLI with NUU Orbh Task 748.

## Release 0.5.1

- `init-f`, section Mesh: the mesh is flat except for section folders. A document is in zero or one section, and the folder of a sectioned document has meaning: it lives in the folder `(Section) <Name>/` of its section; every other folder is display only. `Mesh/Sections/` holds section folders at any depth, and a section folder is never inside another one. The staging sections New → Working → Consolidated stay. (Spec) Mesh Section and Group Model, Migration section 4; NUU Mesh Task 697.
- `shard.yaml`: the range of `@nuucognition/invironments` is `^0` (was `^0.1.1`), so a Flint can install Invironments 0.1.x or 0.2.x. The ruling asked for `>=0.1.1 <0.3.0`; the shard resolver parses only an exact version, a caret range, and a tilde range, so `^0` (every 0.x version) is the nearest accepted form. Each Flint keeps its own Invironments version until it migrates (Migration section 3).

## Release 0.5.0

The use side of shard invocations. Requires a Flint CLI with NUU Orbh Tasks 743 and 744 (flint `117821f` or later).

- New knowledge `knw-f-invocations`: the record of one use of a shard (`.flint/invocations/<id>/events.jsonl`), the kinds `load` and `workflow`, and the commands to see them (`flint shard invocations`, `show`, `stack`, `flint shard step`). A workflow run: `flint shard invoke <ref> <workflow> --input`, the steps in order (`flint shard step done <step> --evidence`, `step skip <step> --reason`), `invocations set-input`, `set-output`, `close --outcome done|abandoned`, `--abandon-children`, and `unlock`. The stack: the default parent (the top of the stack of the session), `--parent`, `--root`, `FLINT_PARENT_INVOCATION` for a child session, and `back in:` after a child closes. How to follow the hints `now:`, `read:`, `next:`, `part of:`. The Page block `INVOCATIONS` and the Page after a compaction; Steel (the page Invocations, ⌘9, and the tab Story of a session). The refusals and the way out of each (`step-out-of-order`, `evidence-required`, `steps-open`, `outputs-missing`, `children-open`, `parent-closed`, and more). NUU Orbh Task 744.
- `knw-f-cli`: a new section "Shard Invocations" with the commands and a link to `knw-f-invocations`.
- `init-f`: one line under "Loading a Shard" that points to `knw-f-invocations`. The authoring side (the invocation file) is in the Knap shard (`knw-knap-invocations`).
- `sk-f-shard_browse`: for work on a codebase, the browse suggests the ITE shard (`NUU-Cognition/shard-ite`, a program of the template `software`) in place of OrbCode (NUU Flint Task 1241).

## Release 0.4.1

- `knw-f-cli` § Modules: each line of a module in `flint sync` and `flint module status` is `(module) <name>: …`; a real sync shows the detail of `apply` after ` — `; the logs of a module show in the section `Module logs` and in `--json` as `moduleLogs`. Requires a Flint CLI with NUU Flint Task 1130.

## Release 0.4.0

The docs of the Flint 0.7.0 CLI. Requires a Flint CLI of 0.7.0 (`flint module`, `flint feedback`, the new `flint setup`).

- `init-f` and `knw-f-cli`: **modules** are packages of the kind `module` (`@<org>/module/<slug>`, `Modules/`, the records in `[modules]`, the lock `flint.json#modules`). The commands `flint module list | status | install | uninstall | build | update | release | start | stop | restart | control | settings` and `flint module <name> <command>`; the settings file `Modules/<Name>.settings.toml` and its write; desired objects and the rule "pause, never delete"; live modules under the Flint server; the row `Modules` of `flint doctor`; a legacy `[modules.<id>]` table with the steps by hand (no migration). NUU Flint Tasks 1109 and 1125.
- `init-f` and `knw-f-cli`: the **env files** `flint.env`, `flint.env.local` (wins), and `flint.env.example`; an agent can read Flint-level values from them and must never copy a value. NUU Flint Task 1125.
- `knw-f-cli`: the first-party modules **crons** (`flint module crons list | run | result | own`, the owner rule) and **dms** (`flint module dms send | show | inbox`). NUU Flint Tasks 1110, 1111, and 1125.
- `init-f` and `knw-f-cli`: module authoring is in the Knap shard (workflow `knap_module`). NUU Flint Task 1128.
- `knw-f-cli`: `flint feedback` (the kinds, the privacy rule, the consent, the agent path with `--json` and `--yes`). NUU Flint Task 1116.
- `init-f` and `knw-f-cli`: `flint setup` in seven steps (the first copy of the Orbh profiles in step 4, the Computer Flint always made, the onboarding session, no setup with no network), the reserved word `computer`, and the daily release check. NUU Flint Tasks 1075, 1077, 1083, and 1103.
- `knw-f-cli`: `flint sync` fetches each workspace repository and reports its result; the lock text of a build of a source or a path record; `flint shard broadcast`. NUU Flint Tasks 1085, 1101, and 1122.

## Release 0.3.6

- `init-f`: the word for an `otmp-` file is **note template** (Report 083, the glossary of the Flint Obsidian model). A note template is a Templater template. A CLI of NUU Flint Task 1055 installs it with `force` semantics and a conflict check, byte for byte: no `#readonly`, no install-time placeholders, and no `id` in the lock. The install replaces an unchanged note template. It keeps a changed copy and names the next command `flint shard reinstall <alias> --replace-note-templates`.
- `otmp-f-default.md` is unchanged. It is valid Templater (`<%* tR += crypto.randomUUID() %>`). The new CLI removes the `#readonly` tag that older CLIs added to the installed copy, when the lock records that copy and nobody changed it (NUU Flint Task 1055). Another copy stays; see `MIGRATIONS.md`.

## Release 0.3.5

- `shard.yaml`: the dependency on Invironments has the floor `version: "0.1.1"`, the first release of Invironments with `org: nuucognition`. The install takes the highest tag at or above the floor; a Flint with Invironments 0.1.0 updates it first (NUU Flint Task 1052).

## Release 0.3.4

- The docs name the org `nuucognition`, the slug of the account service: the package specs and addresses in `init-f`, `knw-f-cli`, `knw-f-tinderbox`, and `sk-f-shard_browse` (NUU Flint Task 1052).

## Release 0.3.3

- `shard.yaml`: `org: nuucognition`. The org slug of NUU Cognition is the slug of the account service; NUU Network was corrected from `nuu-cognition` (NUU Flint Task 1052). The address is `@nuucognition/shard/flint`.
- The knowledge and init text of NUU Flint Task 1049, and `scripts/.gitkeep` removed (NUU Flint Task 1050: sync and clone make the missing spec folders).

## Release 0.3.2

- `shard.yaml`: the dependency on Invironments has its Git source again (`dependencies: - source: NUU-Cognition/shard-invironments`), as in 0.3.0 and in Orbh. 0.3.1 declared the package spec `"@nuu-cognition/invironments": ""`. A fresh machine does not have that package, and the shard registry does not serve it. Thus the install of 0.3.1 failed on every fresh machine (`dependency @nuu-cognition/shard/invironments of Flint cannot be resolved`), and Orbh then installed Flint 0.3.0 from the default branch (NUU Flint Task 1048, ruling 36). The Git source resolves with no shard registry.
- `init-f`, `knw-f-cli`, `knw-f-tinderbox`: the behaviour of `flint git`, `flint tinderbox`, `flint sync`, and `flint shard` of NUU Flint Task 1049. `flint sync` writes no shard version and no pin; its one lock write removes a stale lock line.
- The pin of the flint CLI moves to `@nuu-cognition/flint@0.3.2` (Task 1048, ruling 36). A CLI with the pin 0.3.1 installs 0.3.1 and gets the defect above.

## Release 0.3.1

- `inst-f-flint_init` (the starter `Mesh/(System) Flint Init.md` of a new Flint): the title is `# {{name}}`, the name of the Flint. The file names the shards of each preset (`blank`, `default`, `factory`, `garden`, `lab`, `observatory`, `quarry`) and only commands that `flint --help` lists. It says that Invironments comes with Flint. The source has no `#readonly` tag, and a CLI of NUU Flint Task 1048 adds none to a payload of `mode: once` (UX7, ruling 32).
- `init-f`: the Identity section says `flint setup` (your Name and the machine names, once per machine), `flint config name` (your Name only), `flint config org set` (the org of this machine), `flint create` (`init` is an alias), and the local Flint: an address that starts with `@/` names no org and works only on this machine; `flint org set <org>` shares the Flint. The presets are described as `flint create` installs them. The terms of Task 1048 UX10: your Name, the NUU config, the NUU home, the shard registry, local.
- `knw-f-cli`: a new section "Identity and New Flints" (`flint setup`, `flint whoami`, `flint config name`, `flint create`, `flint org show`, `flint org set`); `search` is the one alias of `browse`; the empty code block is gone.
- `knw-f-artifacts`, `knw-f-tinderbox`, `sk-f-stitch`: the terms of UX10 (the Name, the NUU config, "local" for no org).
- `init-f`, `knw-f-cli`, `sk-f-shard_browse`, `inst-f-flint_init`, README: `flint shard browse` and `flint shard install --core` are in the CLI again, on the package model (NUU Flint Task 1047). Browse lists the shard registry and the shard sources of the Flints of this machine (no GitHub scan). Every new Flint gets the core shards, whatever its preset declares.
- Requires a flint CLI with `flint shard browse` and `flint shard install --core` on the package model (the `nus-nuu1` sync of canon `78b5b1ff`), and a CLI that fills `{{name}}` in a payload (NUU Flint Task 1048, ruling 32). An older CLI prints the title `# {{name}}`.

## Release 0.3.0

- New skill `sk-f-shard_browse`: browse the shard catalog, suggest shards for the Flint's purpose, install the operator's picks.
- `init-f`: new "Choosing Shards" rules — core shards come with every Flint; browse before you install or create a shard.
- `knw-f-cli`: documents `flint shard browse` (public registry + GitHub + local dev shards) and `flint shard install --core`.
- `tmp-f-flint_init`: new "Shards" table (installed shards and why).
- `inst-f-flint_init`: the default Flint Init now tells the first agent to ask the purpose, browse, and install.
- Requires a flint CLI that has `flint shard browse` and `flint shard install --core`.

