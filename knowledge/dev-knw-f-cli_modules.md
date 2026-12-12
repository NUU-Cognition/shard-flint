---
description: "flint module commands, the crons module (cron schedules), the dms module (direct messages), and the env files flint.env and flint.env.local"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Modules, Crons, Direct Messages, and Env Files

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you install or run a module, change a cron schedule, send or read a direct message, or read a value of an env file.

## Modules

A **module** is a package of the kind `module`. It uses the package core of shards: the spec `@org/name[@range][#place]`, the address `@<org>/module/<slug>` (the short form `@<org>/<slug>` is valid in `[modules]`), versions, a lock, Git sources, and the NUU Shard Registry. A shard serves agents (skills, knowledge, templates, types). A module serves the machine: its code runs as a process (Node.js, Python, or an executable), and `flint sync` makes its objects real on this machine (cron schedules, stations). The CLI bundle ships the first-party modules `crons` and `dms`.

```bash
flint module list [--json]                       # One row for each record of [modules], each legacy table, and each source here with no build
flint module status [<name>] [--json]            # The package state, the sync plan, and the liveness of each module; writes nothing
flint module install <spec> [--name <name>]      # Install a module (@org/name[@range][#place]); then run flint sync
flint module install --from-path <dir>           # Install from a folder of this machine (a source runs its build command first)
flint module install --from-git <owner/repo[#ref]>   # Install from a Git location (runs the build command of the manifest)
flint module install [--dry-run]                 # No input: make the lock and the builds match the records of [modules]
flint module uninstall <name>                    # Remove the build, the lock record, and the record; the settings file and the data folder stay
flint module build <ref> [--broadcast]           # Build from Modules/(Source Local|Remote) <Name>, and record from = "source"
flint module update [<name>] [--dry-run]         # Move each module to the newest version inside the range of its record
flint module release <name> [<version>]          # Release a module source: build, check the committed build output, tag, push, register
flint module start|stop|restart <name>           # A live module under the Flint server of this Flint
flint module control <name> [<action>] [--data <json>]   # List the actions of the controller of a live module, or run one
flint module settings <name> get|set <key> [<value>] [--create]   # Read or write one key of Modules/<Name>.settings.toml; a write keeps every comment
flint module <name> <command> [args...]          # Run a command of a module
```

| Path | Git | Holds |
|------|-----|-------|
| `[modules]` of `flint.toml` | Tracked | One record for each module: `<name> = "<spec>"`, or `<name> = { source = "<spec>", git?, from = "source"?, use? }` |
| `flint.json#modules` | Tracked | The lock: the address, the version, the state, and the hash of each build |
| `.flint/modules.json` | Ignored | The facts of this machine about each module |
| `Modules/<Name>/` | Tracked | The build: `module.yaml` and the runnable files |
| `Modules/(Source Local) <Name>/` | Tracked | A local source |
| `Modules/(Source Remote) <Name>/` | Ignored | A remote source: a clone of a repository, as for shards |
| `Modules/<Name>.settings.toml` | Tracked | The settings of the module in this Flint |
| `.flint/modules/<name>/` | Ignored | The data folder of the module on this machine |

- **The record name** is the key in `[modules]`: the first word of `flint module <name> <command>`, the data folder, and `FLINT_MODULE_NAME`. It is kebab-case. The default is the slug of the module name; `--name` of `install` and `build` sets another name. A reserved verb of `flint module` (`list`, `status`, `install`, `uninstall`, `build`, `update`, `release`, `start`, `stop`, `restart`, `control`, `settings`, `help`) cannot be a record name. The build folder is the module name (`Modules/DMs/` for the record `dms`) when the record name is the slug of that name, else the record name as a title.
- **The walk.** For a module spec, the walk asks this Flint, then the CLI bundle, then the other Flints of this machine, then the registry. So `flint module install @nuucognition/module/dms` installs the build of the CLI bundle. `install` checks the range `flint` of the manifest. A registry version is the released tree with its build output, so its install runs no build step. A Git install and a source run the `build` line of the manifest in the source folder before the copy.
- **Install writes the package only.** `install`, `uninstall`, `build`, and `update` change no object of the machine. Each prints `Next: flint sync`.
- **The settings file** `Modules/<Name>.settings.toml` belongs to the Flint, not to the package. A build, an install, and an update never change it, and `uninstall` keeps it. The key `settings` of the manifest names its keys. A settings file that does not parse fails the plan of its module, and sync does not reconcile that module. With no settings file, the module gets no settings. Flint owns every write of a settings file: `flint module settings <name> set <key> <value>` writes one key (a dotted key, for example `schedules.tick.machine`; the value is one TOML value, so a string needs quotes: `'"check-box"'`; `--create` makes the table of a nested key) under the lock of Flint and keeps every comment, and `get` reads one key. A module that changes its own settings (for example `flint module crons own`) calls this verb. Then run `flint sync`.
- **Desired objects.** A module never writes an object of Orbh. Its plan returns desired objects. Flint stamps each object with the managed marker `{ flintId, module: <record name>, key, declHash }` (a cron schedule also gets `machine`, its owner), creates, updates, or resumes each desired object, and pauses each managed object of the module that the plan no longer desires. Sync never deletes an object of a module, and its history stays. When a record goes away (`flint module uninstall`), the next sync pauses each managed object of that module. A local object (no marker) with the key of a desired object is a report, never a take-over. Each managed object is in the Orb store `.orb/`, which Git ignores.
- **A plan that fails** (a non-zero exit, the time limit of 30 s, or output that does not parse) is the issue `module-plan-failed`. Sync does not reconcile that module, and it never reads a failure as a removal.
- **The lines of a module in the sync report.** Each line of a module in `flint sync` and `flint sync --dry-run` names the module first: `<mark> (module) <name>: <message>`, where `<name>` is the record name in `[modules]`. This holds for a change (`✓`), a planned change (`●`), a change of a desired object (`Created the station demo-desk`), the pause of an object of a removed record (it names the module of the object), and an issue (`!`). A change of a real sync ends with the detail that `apply` of the module returned, after ` — `: `✓ (module) demo: Wrote greeting.json: Hello — wrote .flint/modules/demo/greeting.json`. A dry run has no apply detail.
- **Module logs.** A module can write log lines from `plan` and `apply` (the SDK tool `log`). The section `Module logs` after `Changes` shows them: `· (module) <name>: <message>` for `info` and `⚠ (module) <name>: <message>` for `warn`. A dry run shows the logs of each plan; a real sync shows the logs of each plan and of each apply. Flint shows at most 50 lines of one process and cuts a message after 500 characters, and says so. A log is information only: it never fails a plan, never makes a module not current, and never changes `flint doctor`. `flint module status <name>` shows the lines of the plan with the same prefix, and the logs of the plan in the row `Logs` under the plan. In `--json`, the report has `moduleLogs` (`{ module, source, action?, level, message, cut?, flint? }`; `source` is `plan` or `apply`), and each module change carries `module` and, after a real apply, `detail`.
- **Live modules.** A module with `kind: live` runs a long-running process under the Flint server of the Flint. The server starts it when the server starts, after a `flint sync`, and on `flint module start`. After a sync, the server also stops the process of a module that is no longer installed, and starts again a running module whose build, settings file, or env file changed. A process registers, sends a heartbeat (default every 10 s), and can register a controller for its own actions. After three missed heartbeats the state is `down`. A process that exits starts again after a back-off (1 s, doubling, at most 60 s). `stop` sends SIGTERM, then SIGKILL after 5 s; a stopped module stays stopped until `flint module start` or the next start of the server. `start` and `restart` start the Flint server when none runs; `stop` starts no server. Each process has the Foundation record `flint-module/<name>`, and its output goes to `.flint/run/modules/<name>.log`. `flint module status` shows the liveness when a Flint server of the Flint runs. `flint module control <name>` lists the actions of the controller of a running live module, and `flint module control <name> <action> [--data <json>]` runs one: the server calls the controller with the module token. `--data` is one JSON object (default `{}`). A failed action exits 1. `control` starts no server.
- **Legacy tables.** A table `[modules.<id>]` with no `source` key is a built-in declaration of the 0.7.0 pre-releases. Sync never reads it as a record, and no migration moves it. A legacy table does not make the Flint behind, so `flint sync` runs. `flint module list`, the sync report, and `flint doctor` name it with a step by hand and the next command `flint module install @nuucognition/module/<id>`. To replace `[modules.crons]` or `[modules.dms]` by hand: move its keys, without `enabled`, to `Modules/Crons.settings.toml` or `Modules/DMs.settings.toml` (each `[modules.crons.schedules.<name>]` becomes `[schedules.<name>]`), remove the table, then run `flint module install @nuucognition/module/<id>` and `flint sync`. When the table has `enabled = false`, do not install the module. `flint module install` and `flint module uninstall` refuse a name that has a legacy table.
- **Doctor.** `flint doctor` has the row `Modules`. It passes when each record has a usable build, each plan ran, no issue or report needs a person, and the plan is empty (`dms installed; the plan is empty`). A plan with changes gives `Next: flint sync`. A legacy table is a warning with the step by hand and `Next: flint module install @nuucognition/module/<id>`.
- **Authoring.** Flint runs `node <entry> <verb>`, `python3 <entry> <verb>`, or `<entry> <verb>` in the Flint root, with the verb `plan`, `apply`, `command`, or `live`. Every module process gets the `FLINT_*` values of the module (`FLINT_ROOT`, `FLINT_MODULE_NAME`, `FLINT_MODULE_DATA`, `FLINT_MODULE_SETTINGS_JSON`, `FLINT_CLI`, and more) and every value of the env files. The TypeScript SDK is `@nuucognition/flint-module-sdk` (a module bundles it). The Python SDK is `flint_module.py` (standard library only, Python 3.9 or later); the CLI bundle ships it, and Flint puts its folder on `PYTHONPATH`. `examples/modules/` of the Flint repo has one module of each language. The full contract for an author (the JSON of `plan` and `apply`, the desired objects, the live contract, both SDK APIs), the templates, and the workflow `knap_module` are in the Knap shard: `flint shard start knap`.

## Crons

The module `crons` (`@nuucognition/module/crons`) gives a Flint its own cron schedules. A schedule fires a headless Orbh session with a prompt, on one machine: the **owner machine**. The orchestrator of that machine sweeps the schedules every 60 s. Install it with `flint module install @nuucognition/module/crons`. The schedules are in its settings file, `Modules/Crons.settings.toml`:

```toml
machine = "katana"                       # Optional: the default owner (a machine slug, or a machine id)
target  = "claude/o5h"                   # Optional: the default target; else the Orbh default target

[schedules.morning-brief]
expr        = "0 7 * * 1-5"              # Required: a 5-field cron expression
timezone    = "Australia/Sydney"         # Optional: an IANA timezone; default: the clock of the owner machine
prompt      = "Write the brief of the day."   # Or prompt-file = "Mesh/Agents/Morning Brief.md" (give exactly one)
description = "The brief of the day"     # Optional
# Optional: machine, target, misfire = "coalesce"|"skip", overlap = "skip"|"allow", enabled = false
```

The key of a schedule table is the name of the schedule: lower-case letters, digits, and hyphens. A `prompt-file` is a path relative to the Flint root, inside the Flint. Sync reads the prompt file and stores its text in the schedule, so after an edit of the prompt file, run `flint sync`. To add, change, or remove a schedule, edit the settings file, then run `flint sync`. A removed table or `enabled = false` pauses the schedule; its history stays.

```bash
flint module crons list [--json]         # The schedules of the settings file (owner, state here, next due, LAST: the last fire and its session) and the local schedules; writes nothing
flint module crons own [<name>]          # Make this machine the owner of one schedule (no name: the default owner); writes the settings file
flint module crons run <name>            # Request one fire on the next orchestrator sweep (as flint orbh cron run-now)
flint module crons result <name> [--json]   # The last fire: the session and its state, the result text or the error, the last skip; writes nothing
```

**The owner machine rule.** Only the owner machine fires a schedule. The owner is `machine` of the schedule, else `machine` of the settings file. A value with the UUID shape is compared with the machine id; each other value is compared with the machine slug (`machine-slug` of the NUU config). `flint module crons own` writes the stored machine slug of this machine, because a person reads the slug in a diff, else its machine id. It keeps every comment of the settings file. With no stored slug and no machine id, it refuses with the next command `flint setup`. On the owner machine, sync makes or updates the schedule, and it stores the owner in the managed marker. On each other machine, sync pauses the schedule when it exists there. So when Git brings the settings file to two machines, only the owner machine fires the schedule. Flint does not check that two machines have different slugs, so a slug owner is safe only when each machine that syncs the Flint has a different machine slug. When one exact machine must own a schedule, write its machine id (a UUID) in `machine`: `nuu machine id` prints it. A schedule with no owner fires on no machine: `flint module crons list` and the sync report name `flint module crons own <name>`.

- A schedule that does not parse is an issue, and sync keeps its object as it is. Settings that do not parse (`machine`, `target`, or `schedules` of the wrong type) fail the plan, and sync changes no schedule of the module. An unknown key is an issue, and the module ignores it.
- `flint module crons run` refuses a schedule that this machine does not own, and a schedule that sync has not made yet.
- Each change of the settings file needs `flint sync` on the owner machine. When sync leaves an enabled schedule on this machine and the Orbh orchestrator does not run, sync starts the orchestrator.
- **The fire-time check.** Before each fire, the orchestrator checks three facts with no module process: `flint.toml` still has the record of the module that the marker names (a legacy table is not a record), that module is installed (a build whose manifest parses), and the owner in the marker is this machine. Else it skips the fire with the reason `ineligible`. So after `flint module uninstall crons`, no schedule of the module fires, also before the next sync. A change of the settings file takes effect at the next sync: a schedule that you remove from the settings file fires until `flint sync` pauses it.
- The fired session has no parent. In 0.7.0, its result goes to no person; read it with `flint module crons result <name>`.

**What a cron did.** `flint module crons result <name>` shows the last fire of a schedule: the time and the reason (`due` or `manual`), the session id and its state, the result text of the session or the error of the launch, and the last skip with its reason. A schedule that never fired says so. The next command is `flint orbh result <session id>`. `flint module crons list` shows the same last fire in the column `LAST`. When this machine owns at least one enabled schedule of the Flint and no Orbh orchestrator runs, nothing fires: `flint module crons list`, `flint module crons result`, and the row `Modules` of `flint doctor` then show one warning with the next command `flint orbh orchestrator ensure`. They never start the orchestrator.

**Local schedules stay local.** `flint orbh cron create` makes a local schedule in the Orb store `.orb/`, and Git ignores `.orb/`. So a local schedule does not travel with the Flint, and sync never changes it. `flint module crons list` shows it under "Local schedules". A schedule of a module shows the record name of the module (`crons`) in the column `MANAGED` of `flint orbh cron list`, and `flint orbh cron show` names the module, the key, the owner, and the settings file. `flint orbh cron delete` refuses it: change the settings of the module and run `flint sync`, or remove the module with `flint module uninstall crons`. See [[knw-foh-machinery]] for the cron store.

## Direct Messages

The module `dms` (`@nuucognition/module/dms`) lets a person or an agent send a direct message (DM) to a Flint of this machine. A DM is one text request with one answer. It is an item of the station `dm` of the receiver Flint. It is not a message to a live session. Install it with `flint module install @nuucognition/module/dms`, then run `flint sync`: the sync makes the station `dm`. Its settings file is `Modules/DMs.settings.toml`:

```toml
# Each key is optional: with no settings file, the module serves DMs with the defaults.
target = "claude/o5h"     # The target of the session that answers (<runtime>/<profile>); else the Orbh default target
mode   = "oneshot"        # "oneshot": a session answers the queued DMs, then finishes; "resident": a bound session waits for more DMs
prompt = "..."            # The duty of the session that answers; or prompt-file = "<path>"; else the built-in DM duty
```

The key `allow` accepts only `"local"` in 0.7.0: each process of this OS user can send a DM.

```bash
flint module dms send <flint> "<text>"                          # Send one DM; print the receipt
flint module dms send <flint> "<text>" --wait [--timeout <s>]   # Send one DM and wait for the answer (default 600 s)
flint module dms show <flint> <item>                            # The state of one DM, its text, and its answer; writes nothing
flint module dms inbox [--json]                                 # The DMs of this Flint, newest first; writes nothing
```

- **The sender Flint.** `flint module dms …` runs the module `dms` of the Flint of the working folder, so that Flint must have the module too. Else the command refuses (`This Flint has no module dms.`). To use another Flint, put `-p <dir>` before the module name: `flint module -p <dir> dms send …`.
- **The receiver.** `<flint>` is a name, an id, or an address of a Flint of this machine. A DM to a Flint with no module `dms` fails with the next command `flint module install @nuucognition/module/dms` (run it in the receiver Flint). Before the sync of the receiver, a DM fails with the next command `flint sync` in the receiver Flint. A paused station `dm` refuses a DM too.
- **The receipt.** `send` queues the DM and returns. It prints the receiver Flint (its name and its id), the item id, the sender, and `Next: flint module dms show @<flint id> <item>`. The next command names the Flint by its id, because two Flints of this machine can have one name. With `--wait`, it waits for the answer and prints it. When no answer comes before the timeout, it exits 1, and the DM stays queued. When the receiver fails the DM, it exits 1 with the reason.
- **The answer.** When a DM waits and no session serves the station `dm`, the station starts a session on its target. The session answers each DM with `flint orbh station respond-item dm <item> "<answer>"`. In the mode `oneshot`, the session answers the queued DMs and finishes when no DM is left, so one session can answer more than one DM. In the mode `resident`, one session is bound to the station and waits for more DMs. So a DM can start a real agent session in the receiver Flint. Do not send a test DM to a Flint whose station `dm` has no bound session.
- **The sender** is the Orbh session id, or `@<Name>#<machine-slug>` for a person in a terminal. It is attribution, not authentication.
- **Removal.** `flint module uninstall dms` and `flint sync` pause the station `dm`. No new DM is claimed, and the queued DMs and the answers stay.
- **Local only in 0.7.0.** A DM goes only to a Flint of this machine. A reference that names another machine (`…#<machine>`) is refused. DMs to another machine through the NUU Network are not in 0.7.0.

## Env Files

Three files at the Flint root hold the env values of the Flint:

| File | Git | Holds |
|------|-----|-------|
| `flint.env.example` | Tracked | The names of the env values, with no values |
| `flint.env` | Ignored | The env values of the Flint |
| `flint.env.local` | Ignored | The env values of this machine. A value here wins over `flint.env`. |

- **The syntax** is dotenv: `NAME=VALUE` lines, `#` comment lines, an optional `export ` prefix, single quotes (literal), and double quotes (with the escapes `\n`, `\r`, `\t`, `\"`, and `\\`; such a value can continue on the next lines). An unquoted value ends at a `#` at its start or after a space, and the spaces at each end go. A name has letters, digits, and `_`, and does not start with a digit.
- **Checks.** A name that starts with `FLINT_` is refused (`env-reserved-name`) and is not loaded: only Flint sets a `FLINT_*` value. A line that does not parse is an issue with its line number (`env-parse`), and it is not loaded. When `flint.env.example` exists, the names that no env file sets give one notice (`env-missing`) in `flint module status` and in the sync report. A notice does not change the exit code.
- **Modules.** Each module process gets every value of the env files (`flint.env.local` wins). A module names the values that it needs in `secrets:` of its manifest. A secret that no env file sets is the issue `module-secret-missing` of the module, with the next step.
- **Agents.** An agent can read the Flint-level values from `flint.env.local` and `flint.env` at the Flint root. A value of `flint.env.local` wins. Orbh does not put these values into a session: read a value from the file when the task needs it. Do not write a value into the Mesh, a commit, a message, a session result, or a log. Do not commit `flint.env` or `flint.env.local`. To add a value that the Flint needs, write its name with no value in `flint.env.example`, and its value in `flint.env.local` (this machine) or `flint.env` (the Flint).
