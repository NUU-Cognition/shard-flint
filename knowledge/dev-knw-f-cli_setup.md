---
description: "Machine setup in seven steps, your Name, the org of the machine, new Flints, the Computer Flint, flint doctor, flint fix, and the update check"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Setup, Identity, Doctor, Fix, and Updates

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you set up a machine, change your Name or the org, create a Flint, repair a failure, or explain the update notices.

## Setup, Identity, and New Flints

`flint setup` sets up this machine in seven steps. Each step has a header (`Step 2 of 7 - Git author`), and a summary block ends the run. Setup needs internet access. It checks the network before the first step: with no network it stops with `Flint setup needs internet access. Connect to the internet, then run flint setup again.` (exit 1, code `setup-no-network`), asks nothing, and writes nothing.

1. **Identity**: your Name and the machine display name (the name that people read, such as "Ada Laptop"). The machine name (`machine-slug`, the short word after `#` in an address) comes from the machine display name. The branch prefix (`machine-name`) takes its default from the hostname. They are in the NUU config (`config.toml` in the NUU home, `~/.nuucognition` or `$NUU_HOME`); every NUU CLI reads them.
2. **Git author**: shows the Git author, and asks the email when Git has none. A new Flint needs it for its first commit.
3. **Environment**: checks Git, Node.js, Obsidian, and the CLI of each target of the Orbh default target list (`claude`, `codex`). A missing tool is `✘` with its install command. It never stops the setup.
4. **Agent default**: first, when the Orbh home has no `default.json`, copies the Orbh profiles from the public repository `NUU-Cognition/orbh-profiles` (the pull of `flint orbh profiles update`, under the loading row `Copying the Orbh profiles`; it never writes `profiles.json`). It refuses a `default.json` of the repository that is empty, not valid, or has no profile, and a `default.json` in the Orbh home with no profile does not count as a copy. When the network goes after the check before step 1, or the pull fails, setup warns, names `Later: flint orbh profiles update`, and continues. Then it shows the default target list and the target that Orbh selects now. In a terminal, the person can put another target first; setup writes that order to the machine layer (`defaultTargets` in `~/.nuucognition/orbh/settings.json`).
5. **Computer Flint**: always makes the Computer Flint when it is missing, with no question. A Computer Flint that setup cannot make fails the run (exit 1, code `computer-not-made`, with the repair command). `--computer` and `--no-computer` are retired: each prints one line, and the run continues.
6. **Guide**: clones the Guide of NUU Cognition (`https://github.com/NUU-Cognition/guide-nuu-cognition`) into `(Guide) NUU Cognition` in the home folder, beside the Computer Flint (the answer "yes" is the default). The Guide is a public Flint that a person asks questions with an agent; its Flint Help shard answers Flint questions and explains Flint problems. When the network goes after the check before step 1, or the clone fails, setup warns, names `Later: flint setup guide`, and continues. `flint setup guide` clones it alone.
7. **Open and onboarding**: opens the Computer Flint in Obsidian on every run, and starts the onboarding session there (the launcher of `flint setup onboard`, below). The first open of a machine has the one trust click ("Trust author and enable plugins"); the plugin then reloads Obsidian once, and the session starts in a terminal tab after that reload. A later run resumes the recorded onboarding session. With `--no-open`, with Obsidian off, or with no Obsidian, the session runs in this terminal after the summary. With `NUU_HOME` set, the step opens nothing.

With `--yes`, setup asks nothing and clones the Guide. With `--json` or no terminal, it asks nothing, takes the flags, and starts no session: step 7 opens the Computer Flint and names `flint setup onboard`. With no `--guide` and no `--yes`, it skips step 6. A second run confirms the stored values, keeps the Computer Flint and the Guide, opens the Computer Flint, and resumes the onboarding session. Step 1, step 5, and a stop (Ctrl-C) fail the run; each other step gives a warning and a `Later:` line.

`flint setup onboard` starts or resumes the onboarding session in the Computer Flint. The prompt (`packages/flint/prompts/onboarding/welcome.md`) explains Flint and helps the person make the first Flint. The route, in this order: `obsidian-tab` (the plugin of the Computer Flint runs: the tab starts now), `waits-for-trust` or `waits-for-obsidian` (the CLI writes `.flint/onboarding/request.json`, then opens the Computer Flint; the plugin starts the tab), `same-terminal` (a terminal only), `new-window` (no terminal), and `printed`. The CLI records the session in `.flint/onboarding/session.json`. `--json` gives `{ ok, route, sessionId, resumed, computerFlint, handoffNote?, reason, next? }` and never uses the terminal. `--handoff <file>` writes the handoff note of the setup agent (`Mesh/(System) Setup Handoff.md`) and starts a new session that reads it first.

`flint config org set <slug>` sets the org of this machine: each new Flint gets it. The id comes from `--id <uuid>`, from the enrollment of this machine, or from a Flint of that org on this machine. `flint config org unset` makes new Flints local again. A NUU account and an org are optional.

```bash
flint setup                              # The seven steps (once per machine; a second run confirms)
flint setup --yes                        # Ask nothing: take each default and clone the Guide
flint setup --no-open                    # Do not open Obsidian: the onboarding session runs in this terminal
flint setup --no-guide                   # Skip step 6 (later: flint setup guide)
flint setup guide                        # Clone the Guide of NUU Cognition alone (a present Guide stays)
flint setup onboard                      # Start or resume the onboarding session in the Computer Flint
flint setup onboard --handoff <file> --target claude --json   # The form of the agent of the setup page (no terminal)
flint setup onboard --print              # The plan: the target, new or resume, the session id; writes nothing
flint setup --name "<Name>" --machine-proper-name "<name>"   # Give the answers of step 1 as flags
flint whoami                             # Show your Name, this machine, your org, and the NUU account
flint config name "<Name>"               # Change your Name only
flint config org set <slug> [--id <uuid>]   # The org of this machine: new Flints get it
flint create "<name>"                    # Create a Flint (init is an alias)
flint create "<name>" --preset default   # Create a Flint with the shards of a preset
flint create --from <url>                # Clone a Flint from a Git repository
flint org show                           # The org and the address of this Flint
flint org set <org>                      # Give this Flint an org; its id does not change
```

A Flint with no org is local. Its address starts with `@/` (for example `@/flint/my-notes`). An address that starts with `@/` names no org. It works only on this machine. To share the Flint, give it an org: `flint org set <org>`.

`flint create` prints `Or start an agent: cd '<path>' && flint orbh i`. After the trust click of step 6, a new Flint opens in Obsidian with its plugins on and no trust prompt.

## The Computer Flint

The Computer Flint is the home of this machine: a Flint of the type `computer`, one for each machine. Its folder is `(Computer) <Machine Display Name>` in the home folder, for example `~/(Computer) Ada Laptop`. The word `computer` is reserved for it: `flint open computer` and `flint cd computer` resolve to it from any folder, in any letter case, before any other name. The old spelling `your computer` resolves to it too. No other Flint can take the word: `flint create`, `flint rename`, the registry, and the machine display name refuse it, a Flint that arrives with the name `Computer` gets the local name `Computer (1)` with a warning, and `flint doctor` names each such Flint with a rename. With no Computer Flint, the word refuses with `Next: flint setup computer`. It is private, and it is a local Git repository with no remote (the next `flint setup` or `flint setup computer` makes a missing repository). It holds `Mesh/Start Here.md` (what it is for, how to make a Flint, start an agent, and use `flint doctor` and `flint fix`), `Mesh/(System) Computer Flint.md`, and the repair notes of `flint fix`. `flint open` opens a new Flint through it with trust when no other vault runs the NUU Flint plugin.

The machine display name and the name of the Computer Flint are one name. Two commands rename both: the folder, the `name` in `flint.toml`, the roster row, the vault registry entry of Obsidian, and `machine-display-name` in the NUU config. The word `computer` follows. The machine name (`machine-slug`) does not change; the last line says `The machine word of addresses stays <slug>.` A name of another Flint of this machine, or an open vault, refuses before any write.

```bash
flint setup computer                     # Make the Computer Flint later (--dry-run); it never converts a Flint
flint setup computer --show-claim        # The claim of this machine (~/.nuucognition/computer-flint.json): held or stale
flint rename "<name>"                    # In the Computer Flint: rename the machine and the Computer Flint
flint setup --machine-proper-name "<name>"   # The same rename, from any folder
flint move computer "<new path>"        # Move it; the claim follows, so Flint still finds it
```

`nuu setup --machine-proper-name` renames only the machine and prints `Later: flint setup --machine-proper-name '<name>'`. Do not move the Computer Flint by hand: the claim then names a missing folder (`--show-claim` says `stale`).

## Doctor and Fix

`flint doctor` checks this machine and the current Flint and starts no agent. The rows of the machine: Identity, NUU home, Git, Node.js, Obsidian, the terminal of Obsidian (PATH, font, python3), Agent (the default target list of Orbh), Launcher, Computer Flint, Flint registry, Flint version (it names a newer release from the release check and never fails for it), Orbh profiles (it fails with `Next: flint orbh profiles update` when the Orbh home has no `default.json`). In a Flint (the working folder, or `-p <dir>`): Lock, Sync plan, Git, Obsidian payload. Each failed row has one `Next:` command that runs from the working folder. A row whose repair needs judgement has `Next: flint fix`; then the doctor writes one failure record and ends with `Or: flint fix`. It writes nothing else. Exit 0 when each check passes, else 1. `--json` gives `{ ok, kind: "doctor", code, reason, next, flint, checks: [{ id, label, ok, detail, scope, next? }], failureRecord? }`.

When `flint sync`, `flint create` (`init`), `flint git sync`, `flint shard install`, `flint setup` (and its subcommands), or `flint tinderbox sync` fails, Flint writes one **failure record** and prints `Or: flint fix` after the `Next:` lines. With `--json`, the envelope has `failureRecord` (the path) and no line. An input refusal (a wrong command line: an unknown flag, a bad value, a name in use, not in a Flint, a missing Name or Git author) and a stop (Ctrl-C) write no record. The record is `<NUU home>/flint/failures/<id>.json` (mode 600, spec `flint-failure/0.1`) with `command`, `args`, `exitCode`, `code`, `reason`, `next`, `stderrTail`, `stdoutTail` (40 lines each), `flintVersion`, `flintPath`, `cwd`, and `time`. Flint removes the secrets first (credentials in URLs, token forms, secret `name=value` pairs, secret flags) and keeps the newest 20 records.

`flint fix` starts a **repair session**: `flint orbh i --prompt-file <id>.prompt.md -p <Flint>` on the default target. The prompt file is beside the record. The session runs in the Computer Flint; with no Computer Flint, in the failed Flint (and it prints `Later: flint setup computer`); with neither, in the Flint of the working folder. A Flint that cannot select an agent passes the session to the next one (a `Fallback:` row); when none can, the list of this machine gives the target (a `Target:` row). The agent follows [[dev-sk-f-repair]]: it asks the person before each change to the Git history, the lock, or `flint.toml`, and it writes one repair note in the Computer Flint.

`flint feedback ["<text>"]` sends feedback about Flint to NUU Cognition (`--bug`, `--idea`, `--question`; default `feedback`). It builds a report with the text and a context block (the Flint version, the OS and the arch, the Node.js version). `--with-failure` adds only the facts of the newest failure record: the command words, the exit code, the error code, the version, and the time (no arguments, output, reason, or paths). Each line of the text with a secret key, a secret flag, or an `Authorization` or `Cookie` header loses the rest of the line; private key blocks, URL user information, known tokens, and home folder paths go too. It shows the report, asks in a terminal, and then opens a prefilled new issue of `NUU-Cognition/flint-public` (`--email`: an email to `hello@nuucognition.com`); the person submits it. `--no-open`, `--json`, and no terminal only print the report and the link; `--yes` opens with no question. To help a person, an agent runs it with `--json`, shows the report, and runs it again with `--yes` only after the person agrees. A local copy goes to `<NUU home>/flint/feedback/`.

```bash
flint doctor [-p <dir>] [--json]         # Check this machine and a Flint; one next command per failed check
flint fix                                # Repair the newest failure record in a repair session
flint fix --list [--json]                # The failure records, the newest first
flint fix <n|id|file>                    # Repair an older record (n = the number of --list)
flint feedback --bug "<text>" --json     # Build a feedback report and its link; opens nothing without --yes
```

## Updates and the Release Check

`flint update` installs the newest release of the npm dist-tag `latest` of `@nuucognition/flint-cli` (an exact version, with `npm install -g`). The package also installs the `mesh` command, at the version of `@nuucognition/mesh-cli` that this release of the package names. It compares the versions by semver, so it never offers an older version. A flint that is a build of a checkout (ndv, a dev build) installs nothing: update the checkout, then build it. `--check` installs nothing; `--json` prints one value with `current`, `latest`, `state` (`newer`, `current`, `ahead`, `unknown`), `available`, and `install` (the channel of `flint where`). The registry is `npm_config_registry` when set.

**The release check.** Once a day, a command in a terminal starts one background process (`flint update --check --background`). It asks the registry for the newest Flint and compares the `default.json` of the Orbh profiles repository with the local file. It writes a state file in the cache folder of the system (`~/Library/Caches/nuucognition/flint/` on macOS, `$XDG_CACHE_HOME` or `~/.cache` on Linux), never in the NUU home. A later command in a terminal prints one line for each newer item, at most once a day: `Flint <version> is available (this machine has <version>). Next: flint update`, and `Newer Orbh profiles are available. Next: flint orbh profiles update`. The command never waits for the network. Nothing installs by itself.

No check runs and no notice prints in a pipe, with `--json`, in CI, in an Orbh session (`ORBH_SESSION_ID`), for `flint update` and `flint setup`, on a machine that is not set up, with `FLINT_NO_UPDATE_CHECK=1`, or after `flint config set update-check off`.

```bash
flint update                             # Install the newest release (an npm install only)
flint update --check [--json]            # Name the newest release; install nothing
flint config set update-check off        # Turn the daily release check off (on turns it back on)
```
