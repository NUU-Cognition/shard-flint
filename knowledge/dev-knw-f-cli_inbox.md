---
description: "flint send: send files to the inbox of another Flint as a bundle, and process the bundles that come in"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: CLI — Send and Inbox

A leaf of the CLI reference. The map is [[dev-knw-f-cli]]. Read this leaf before you send files to another Flint or process the inbox.

## Send / Inbox

```bash
flint send <target> <title> <instructions> <files...>  # Send files to another Flint's inbox as a bundle
flint send "My Other Flint" "Auth Migration" "Move tasks to Tasks/" file1.md file2.md
```

Files land in the target Flint's `Inbox/(Bundle) Title/` directory. Use [[dev-sk-f-inbox_process]] to process incoming bundles.
