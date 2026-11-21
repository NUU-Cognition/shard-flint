# Migrations

Migration notes for Flint. Latest version at top, separated by `---`.

# 0.6.0

- No shard migration step: the folder `migrations/` of the shard is empty. The Flint migration 0.7.0 to 0.8.0 (`flint migrate run`, NUU Flint Task 1362) moves the content of each Flint: the files of `Mesh/Main/` go to `Mesh/Sections/(Section) Main/` (with their subfolders, and the tags `#ie/sections/new`, `working`, and `consolidated` become `#ie/sections/main`), the files of `Mesh/Archive/` go flat to `Mesh/Sections/(Section) Archive/`, the three old headers are deleted, and `Mesh/Metadata/Sources`, `Related`, `References`, and `Constitutive` go. The step also writes `(Section) Main.md` with the text of `inst-f-section_main.md` when the Flint had `Mesh/Main/`.
- Order: build or install the Flint shard 0.6.0 before the first `flint sync` after the migration. With the build 0.5.5, `flint sync` heals the missing payloads of its manifest and writes the three old headers into `Mesh/Main/` again.
- The lock record of the Flint shard keeps the payload entries of the three old headers after the update (the installer keeps prior payloads). They name files that are absent. No command reads them for `payload-missing`.

---

# 0.3.6

- No migration step. The install replaces `Shards/(Shards) Obsidian Templates/otmp-f-default.md` when the lock records it and nobody changed it. The new copy has no `#readonly` tag.
- A copy that the lock does not record, or a copy that somebody changed, stays when it differs from the new note template. The install prints `Kept note template … Next: flint shard reinstall <alias> --replace-note-templates`. Run that command: it saves a backup of the old copy and installs the new note template.
- The Flint migration of 0.7.0 does not change note templates (NUU Flint Task 1055, decision S33 of `(Spec) Flint Obsidian`). The rollout of 0.7.0 does it in each Flint: run `flint shard update`, then run `flint shard reinstall <alias> --replace-note-templates`. No note changes.
