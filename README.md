# Flint (Core Shard)

The foundational shard of every Flint. Defines the rules agents must follow — how to load and use shards, how to read templates, the conventions of a Flint, and note types.

Every Flint requires this shard. It provides the base conventions that all other shards build upon.

## Structure

```
Shards/(Dev) Flint/
  shard.yaml                    # Manifest
  init-f.md                     # Init — shard rules, template rules, required reading
  skills/
    sk-f-init_update.md         # Update Flint Init from session changes
    sk-f-init_full_update.md    # Full research & rewrite of Flint Init
    sk-f-shard_browse.md        # Browse the shard catalog, suggest shards for the Flint's purpose, install picks
  templates/
    tmp-f-flint_init-v0.1.md    # (System) Flint Init template
  knowledge/
    knw-f-templates.md          # Template syntax reference
    knw-f-artifacts.md          # Artifact conventions reference
    knw-f-models.md             # Models of the Flint (the one required reading)
    knw-f-types.md              # Artifact types
    knw-f-migrations.md         # Migrations of the Flint
    knw-f-cli.md                # CLI map: intent, first command, leaf
    knw-f-cli_*.md              # CLI leaves: helpers, setup, shards, sync, modules, references, tinderbox, obsidian, inbox
    knw-f-invocations.md        # Shard invocations: safe-start map
    knw-f-invocations_*.md      # Invocation leaves: readiness, steps, continuation, recovery
    knw-f-tinderbox.md          # Tinderbox map
    knw-f-tinderbox_*.md        # Tinderbox leaves: sync, repos, transport
  install/
    inst-f-flint_init.md        # Default Flint Init for a new Flint (installs as Mesh/(System) Flint Init.md)
    otmp-f-default.md           # Note template (Templater): bare note (UUID only)
```

## What This Shard Covers

- **Shard rules** — How to load, use, and discover shards (strict protocol)
- **Choosing shards** — look before you install or create a shard: `flint shard browse` (the registry and the sources of this machine) and `flint shard list`; `flint shard install --core` repairs a missing core shard
- **Template rules** — How to read and generate from templates (strict protocol)
- **Agent environment** — Working directory, capabilities, sessions
- **Workspace structure** — Mesh, Shards, Types, Notes, Sections (Main and Archive)
- **References and workspace repos** — `flint references` (a name and a path of this machine) and `flint workspace` (a Git repo in `Workspace/Repos/<name>/`)
- **Artifact conventions** — Frontmatter, tags, naming, session tracking
- **Notes** — Base notes, concept notes (`#note/concept`), record notes (`#note/record`)
- **Navigation** — Search-first, find files by name/tag
- **CLI commands** — Available tools and helpers
- **Shard invocations** — Run a workflow as a durable record: `flint shard invoke`, `flint shard step`, the stack of a session, and the `next:` hints
