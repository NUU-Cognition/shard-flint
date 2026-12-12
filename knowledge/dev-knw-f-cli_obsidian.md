---
description: "flint open and the flint obsidian commands: open or focus a Flint in Obsidian, and the vault registry"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Obsidian Integration

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you open a Flint in Obsidian or repair the vault registry.

## Obsidian

The Obsidian payload is the set of released files that Flint installs into `.obsidian/`. The payload source is the repository `NUU-Cognition/flint-dot-obsidian`. The pin (`flint.json#obsidian`) names the payload release of this Flint. The installed state is in `.flint/obsidian/state.json`. Flint owns the release files and verifies them by hash. The person owns the settings files (`app.json`, `hotkeys.json`, `appearance.json`, `plugins/<id>/data.json`).

- `flint sync` installs the pinned payload. It never moves the pin. It fetches the release only when the machine cache does not hold it.
- When the vault is open, `flint sync` does not install. The install waits (a pending install), and the exit code is 0. Close the Flint in Obsidian, then run `flint open "<name>"`: the pending install completes before the launch.
- `flint obsidian update` moves the pin to the recommended release (or to `--to <release>`) and installs it. It keeps every personal setting.
- A release file that changed outside Flint blocks the install (exit 2), and no file changes. Preview the fix with `flint obsidian repair --replace --dry-run`. Do not edit the release files in `.obsidian/`.
- `flint obsidian reset` is the clean slate. It puts every file of `.obsidian/` (the release files, the settings files, other plugins, `workspace.json`) into one backup, removes them, and installs the pinned release fresh with its initial settings. It always asks first: `--yes` skips the question, and `--json` or no terminal refuses with `obsidian_reset_confirm` before any write. On an open vault, it writes and then reloads Obsidian. `flint obsidian backups restore <id>` gives the old files back. Use `repair` to keep the personal settings.
- An applied setting is a key of `appearance.json` or `app.json` that the NUU Flint plugin applies at each load. To change one, use `flint obsidian applied set <file>.<key> <value>`, not an edit of the settings file.
- The machine choice turns Obsidian on or off on this machine: `flint config set obsidian off` (or `on`). When it is `off`, Flint does not install the payload and does not open Obsidian.
- With `NUU_HOME` set (isolation), `flint sync` still installs the payload, and Flint does not contact a live Obsidian.
- Community-plugin trust: with the trust setting `auto` (the default), `flint open` asks the NUU Flint plugin of an open vault to open a Flint with trust, after the trust check (the payload is installed, the plugin files are the release files, and `.obsidian/plugins` holds no other plugin). When no vault runs the plugin, the Computer Flint opens first and carries the open (one more window). The plugin never changes a vault that the person put in Restricted Mode in Settings (the trust screen's "Browse vault in Restricted Mode" lasts one load and stores nothing). Obsidian still asks ("Trust author and enable plugins") at the first open of the Computer Flint, with `flint config set obsidian-trust ask`, when the check fails, and with no open vault and no Computer Flint. `flint obsidian status` shows the setting and the check on the line `Trust`. A link opens only a folder in Obsidian's vault registry: with Obsidian stopped, `flint open` registers a new Flint first; with Obsidian running and no entry, it opens nothing and names the manual step (Open folder as vault).
- A 0.6.x Flint can hold a legacy Git payload in `.obsidian/`. Close its vault, then run `flint migrate run`: the step `l5` converts it and saves the old files in the backup store. `flint obsidian update` and `repair` convert it too. `flint sync` blocks on it (exit 2) and names the conversion command. `flint open` opens it and prints the same command.
- When the vault is open or the fetch fails, the conversion waits (a pending conversion). `flint open` (after you close the vault) or the next `flint sync` completes it.

```bash
flint obsidian status                 # The payload (pinned, installed, available, pending), the vault, the plugin, and the next command [--check --tinderbox --json]
flint obsidian update                 # Pin the recommended release and install it; keep every personal setting [--to <release> --allow-downgrade --replace --tinderbox --only <names...> --dry-run --json]
flint obsidian repair                 # Restore the release files of the pinned release [--replace --reset-settings --file <path> --dry-run --json]
flint obsidian reset                  # Replace .obsidian with a fresh install of the pin; every file goes to a backup first [--yes --dry-run --json]
flint obsidian reload                 # Reload Obsidian for this Flint; list the terminal tabs that stop [--yes --json]
flint obsidian backups list|show|restore|prune           # The backup store of the Obsidian payload
flint obsidian profiles list|activate <id>|deactivate    # The appearance profiles of the installed release
flint obsidian applied [set|unset|apply]                 # The applied settings: each key, its layer, and its last result [--machine for the machine layer]
flint obsidian vaults repair          # Complete pending vault registry changes and remove stale entries; --yes writes [--yes --json]
flint open ["<name>"]                 # Open or focus a Flint in Obsidian [--no-launch]
flint obshn <orbh-profile> [prompt]   # Open a terminal tab in Obsidian and launch flint orbh i <orbh-profile> [--account <name> --at <scope> -p <flint>]
flint config set obsidian on|off      # The machine choice: Obsidian on or off on this machine
flint config set obsidian-trust auto|ask   # The trust setting: flint open trusts a checked Flint (auto), or Obsidian asks (ask)
```

Each `flint obsidian` command takes `-p <dir>` for another Flint. The commands `flint obsidian push` and `patches` are removed: each prints the new command. `profiles apply` is now `profiles activate <id>`.

## Other Useful Commands

```bash
flint open                            # Open or focus a Flint in Obsidian (see § Obsidian)
```
