---
description: "Each refusal of the invocation commands with its reason and its way out, and the invocation block of the Page and Steel"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Invocations — Refusals and Recovery

A leaf of the invocations reference. The map is [[dev-knw-f-invocations]]. Read this leaf when an invocation command refuses, or when you read the invocation block of the Page.

## Refusals

A refusal writes nothing. It prints `✘ <reason>`, then the commands that get you out: `Next:` first, then `Or:`. With `--json`, it is `{ ok: false, code, reason, next }`. Read the reason, then run the `Next:` command or an `Or:` command.

```
$ flint shard step done gather --invocation inv-fb7aa19ea2b0
✘ Steps settle in order. The step 2/4 gather of ntpd start · Dry Chain waits for 1. create. The current step is 1/4 create.
  Next: flint shard step done create --evidence '<…>' --invocation inv-fb7aa19ea2b0
  Or:   flint shard step skip create --reason '<why>' --invocation inv-fb7aa19ea2b0
```

| Code | Verb | Cause | The way out |
|---|---|---|---|
| `step-out-of-order` | `step done`, `step skip` | The step is not the current step: a step before it is not done or skipped. | Settle the current step first: `Next: flint shard step done <current> …`, or `Or: flint shard step skip <current> --reason '<why>'`. |
| `evidence-required` | `step done` | The step needs evidence, and `--evidence` is missing or empty. | `Next: flint shard step done <step> --evidence '<…>'` with what proves the step, or `Or:` skip it with a reason. |
| `reason-required` | `step skip` | `--reason` is missing or empty. | `Next: flint shard step skip <step> --reason '<why>'`. |
| `step-settled` | `step done`, `step skip` | The step is already done or skipped. | Settle the current step: the `Next:` commands. |
| `steps-open` | `invocations close --outcome done` | A step is not done or skipped. | `Next:` settles the first open step (`flint shard step done <step> --invocation <id> …`), `Or:` skips it, or `Or:` closes with `--outcome abandoned --reason '<why>'`. |
| `outputs-missing` | `invocations close --outcome done` | A required output is not set, or it is empty. | `Next: flint shard invocations set-output <id> <name>='<…>'`, then close again. Or close with `--outcome abandoned --reason '<why>'`. |
| `children-open` | `invocations close` | The invocation has an open child. | `Next:` gives one command for each open child (its next step, its missing output, or its close). Or close the parent with `--abandon-children '<why>'`. |
| `parent-closed` | `invoke` | The parent is closed, or it closed during the invoke. A closed invocation cannot get a child. | `Next: flint shard invocations` lists the open invocations. Invoke with `--parent <open id>`, or with `--root` for a new chain. |
| `frame-required` | `flint shard step` | No `--invocation`, and no `ORBH_SESSION_ID` or no open frame in the session. | `Next: flint shard invocations stack`, or give `--invocation <id>`. |
| `invocation-id-required` | `set-input`, `set-output`, `close` | No id, and no `ORBH_SESSION_ID` or no open frame in the session. | Give the id. `flint shard invocations` lists them. |
| `invocation-closed` | each write | The invocation is closed. | Nothing to change. `flint shard invocations show <id>` shows the record. |
| `enforced-steps-open` | `flint orbh session return --finish` | An enforced invocation of the session has a step that is not done or skipped. | Settle the step (`flint shard step done|skip … --invocation <id>`), or return with `--no-behaviours`. |
| `unknown-with` | `flint orbh close`, `flint orbh session return` | No open invocation of the session declares that opt-in name for that verb. | Use a name from the `close:` or `return:` line of the Page. |
| `lock-held` | each write | Another process holds the lock of the record, or a stopped process left it. | `Next: flint shard invocations unlock <id>`, then the write again. |
| `depth-cap` | `invoke` | The parent has depth 8. | Close frames of the chain, or invoke with `--root`. |
| `input-not-ready` | `invoke`, `set-input` | An artifact input does not meet the ready condition of the workflow. | Follow the doctrine of [[dev-knw-f-invocations_readiness]]: in an interactive session, tell the person and run the way that the person picks (`Next:`); in a headless session, return the refusal as the blocker. `--not-ready '<why>'` only when the person asks. |
| `input-not-found` | `invoke`, `set-input` | The value of an artifact input names no Mesh file. | Fix the title, or give the path under `Mesh/`. For an artifact that a later stage creates, give no value now, and `set-input` it later. |
| `input-ambiguous` | `invoke`, `set-input` | The value names two Mesh files. | Give the path under `Mesh/`. |
| `input-unreadable` | `invoke`, `set-input` | The Mesh file cannot be read, or its frontmatter cannot be parsed. | Fix the frontmatter of the file, then invoke again. |
| `input-wrong-type` | `invoke`, `set-input` | The `(Type)` prefix of the file name is not the type of the input. | Give an artifact of the type that the workflow takes. `flint shard ready '<artifact>'` lists the workflows that take this one. |
| `continue-open` | `invoke` | The earlier invocation of the same workflow on the same artifact is still open, and its session is live (awaiting counts), or it names no session. | Close that invocation (`flint shard invocations close <id> --outcome abandoned --reason '<why>'`) when its session does not work on it, or invoke with `--fresh`. |
| `invocation-admission-busy` | `invoke` | Another invoke on the same artifact and workflow holds the admission lock for more than 15 s. | Run the same command again when the other invoke ends. |
| `invocation-admission-failed` | `invoke` | The admission lock cannot be taken, for example because a folder of the index is a link. | Read the reason. The folder must be a real folder inside the Flint. |
| `invocation-record-failed` | `invoke`, `step`, `set-input`, `set-output`, `close` | The record was not written. | Read the reason. On `lock-held`, follow its `Next:` command. Then run the command again. |
| `toward-invalid`, `toward-shard-unknown`, `toward-workflow-unknown` | `invoke` | `--toward` is not `'<shard> <workflow>'`, or names no shard of this Flint, or names a workflow with no invocation file. | Fix the target. `flint shard list` and the refusal list the valid names. |
| `mode-invalid` | `invoke` | `--mode` is not `interactive` or `headless`. | Give one valid mode. |
| `headless-flag-removed` | `invoke` | `--headless` is removed. Nothing was written. | Run the `Next:` command: the same command without the flag. The mode comes from the Orbh session; outside a headless Orbh session, use `--mode headless`. |
| `hstart-removed` | `flint shard hstart`, `hstart-dev` | The headless start is removed. | Run the `Next:` command: `flint shard start '<ref>'` (`start-dev`). |
| `assumed-state-invalid`, `assumed-state-unknown`, `reason-required` | `flint shard assumed set`, `withdraw` | The state name is not valid, the artifact has no such state, or `--reason` is empty. | Fix the name or the reason. `flint shard assumed '<artifact>'` lists the states. |

## The Page and Steel

**The Page.** The block `INVOCATIONS` of `flint orbh page` shows the stack of the session:

```
INVOCATIONS  you are in: proj do_task · (Task) 001 Dry Work
  ntpd start · Stack Test · step converse (repeat)          inv-1ca76ca58901 · 3h
  └─ proj do_task · (Task) 001 Dry Work · step 1/4 work ●   inv-a9f1facfa8ea · 40m
       read:  Stage 1: Task Work of Shards/Projects/workflows/wkfl-proj-do_task.md
       next:  Implement '(Task) 001 Dry Work': tick each checkbox, …
              flint shard step done work --evidence '<…>'
       close: --with task-confirm · --with task-defer
       return: --with task-confirm · --with task-defer
```

- `●` marks the top of the stack. The top gets the `read:` and `next:` lines of its hint.
- A frame whose parent is in another session gets a `part of:` line.
- A frame that goes toward another workflow gets a `toward:` line.
- `close:` and `return:` list the opt-in behaviours of the open frames, as `--with <id>`.
- A behaviour that failed gives `✘ <behaviour> failed`.
- With no open frame, the block is `INVOCATIONS  no open frame`.

**After a compaction.** The new context of an Orbh compaction reads the Page first. After a compaction of the harness (for example `/compact` of Claude Code), Orbh sends the Page one time. Its first line is `Context compacted: this is your Page. Read INVOCATIONS to continue where you are.` Then:

1. Read `you are in:`, the step of the top, and the `read:` line.
2. Read that stage of the Markdown workflow again.
3. Run `flint shard step` to see the steps and the hint.
4. Continue with the first `next:` line. Do not invoke the workflow again: the frame is still open.

**Steel.** The page **Invocations** (⌘9) lists the chains of the Flint and shows the story of one frame. The tab **Story** of a session (on the page Sessions) shows each event of the session in one column: the invocations as frames that open and close, their steps, the turns (open a turn to read it), the child sessions, and the compactions, with a detail panel. Both views update live. The story shows a `continues` edge from an invocation to the earlier invocation on the same artifact. The **thread** of an artifact shows its invocations across sessions, oldest first, with its assumed states and the workflows that it is ready for; the detail panel of an invocation lists "ready for". The Flint server gives the data: `GET /api/invocations`, `GET /api/invocations/:id`, `GET /api/invocations/:id/story`, `GET /api/sessions/:id/story`, `GET /api/artifacts/:id/thread` (the id is the Mesh `id` of the artifact), and the SSE channel `invocations`.
