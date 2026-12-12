---
description: "What an invocation is, how to see the records, how to open a workflow, settle its steps, set inputs and outputs, the id, the lock, the modes, and the stack"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Invocations — Records, Steps, and Modes

A leaf of the invocations reference. The map is [[dev-knw-f-invocations]]. Read this leaf before you open a workflow invocation and settle its steps.

## What an invocation is

An invocation is the durable record of one use of a shard. Each record is one folder, `.flint/invocations/<id>/`, with one append-only file, `events.jsonl`. The id is `inv-` and 12 hex characters. `invocations show`, `set-input`, `set-output`, `close`, `unlock`, and `step --invocation` also take a prefix of 7 or more characters; `invoke --parent` needs the full id. Git ignores `.flint/`, so the records stay on this machine. Each state comes from the events of the record. Do not edit a record by hand.

There are three kinds:

| Kind | Made by | The record |
|---|---|---|
| `load` | `flint shard start <ref>`, `flint shard invoke <ref>` | It opens and closes at once, with the outcome `loaded`. It has no steps and no parent. |
| `workflow` | `flint shard invoke <ref> <workflow>` | It stays open until it closes. It holds the inputs, the steps, the outputs, the parent, the children, the behaviours that ran, and (format 0.3) the mode, the identity and the readiness of each artifact, the link to an earlier invocation, and the assumed states. |
| `assumption` | `flint shard assumed set`, `flint shard assumed withdraw` | It opens and closes at once. It holds one assumed state that a person set or withdrew. |

A workflow run needs an invocation file beside its Markdown workflow: `workflows/wkfl-<sh>-<name>.invocation.json`. One file serves both modes ([Modes](#modes)). The section `## Invocations` of the manifest of `flint shard start <ref>` lists each workflow that has one, with its `invoke` command.

An invocation file of format `shard-invocation/0.3` adds the sequence over time. One invocation leaves an artifact in a state, and that state makes the artifact ready for the next workflow, maybe in another session. The artifact carries the link: the **ready** condition of each input, the **next workflow** after a `done` close, the **state entry** at the open, the **continuation** of an earlier invocation on the same artifact, and the **assumed states**.

A workflow invocation is a function call of a shard. The inputs are the arguments. The steps are the body. The outputs are the return value. The parent is the caller. The open workflow invocations of one Orbh session are a call stack, and each one is a **frame**. The **top of the stack** is the frame that the session opened last.

The invocation file does not replace the Markdown workflow. Read the workflow and follow its stages. The record tells you where you are in it.

## See the invocations

```bash
flint shard invocations                          # The open invocations of this Flint (--open is the default)
flint shard invocations --all                    # Open and closed, the loads too
flint shard invocations --mine                   # Only the invocations of this Orbh session (ORBH_SESSION_ID)
flint shard invocations --session <id>           # Only the invocations of one Orbh session
flint shard invocations show <id>                # The summary, the steps, the outputs, the children, the events, and the hint
flint shard invocations stack [--session <id>]   # The frames of one session, the root first; "← top" marks the top
flint shard step [--invocation <id>]             # Where am I: the steps of one frame (default: the top of the stack) and the hint
flint shard invocations --artifact '<artifact>'  # The invocations that took or made an artifact, oldest first, with the continues links
flint shard ready '<artifact>'                   # The workflows of the installed shards that take the artifact, with each verdict
flint shard assumed '<artifact>'                 # The assumed states of the artifact, with the source and why each holds or not
flint shard invocations reindex                  # Rebuild the index of the artifacts (a cache)
```

Each command takes `--json` and `-p <dir>`.

```
$ flint shard invocations stack
Stack of the session 7fc4b42c-…: 2 frames, the root first.
ntpd start · Stack Test · step 3/4 converse (repeat)  inv-1ca76ca58901 · depth 0
└─ proj do_task · (Task) 001 Dry Work · step 1/4 work  inv-a9f1facfa8ea · depth 1  ← top
```

A frame has a label: `<shorthand> <workflow> · <the first input>`, for example `proj do_task · (Task) 744 …`.

## Run a workflow

```bash
flint shard invoke <ref> <workflow> --input <name>=<value>     # Open the invocation (repeat --input)
                 [--toward '<shard> <workflow>'] [--fresh]     # The target of a make-ready way; copy no earlier step
                 [--not-ready '<why>'] [--mode <mode>]         # Open on an artifact that is not ready (the person asks); the mode for a test
flint shard step                                               # The current step and the hint
flint shard step done <step> --evidence '<what proves it>'     # Settle the current step as done
flint shard step skip <step> --reason '<why>'                  # Settle the current step as skipped
flint shard invocations set-input [<id>] <name>=<value>        # Set or replace an input
flint shard invocations set-output [<id>] <name>=<value>       # Set an output (a return value)
flint shard invocations close [<id>] --outcome done            # Close it; or --outcome abandoned --reason '<why>'
```

### Open

`flint shard invoke <ref> <workflow>` opens a workflow invocation. The workflow is the short name (`do_task`) or the stem (`wkfl-proj-do_task`). `--dev` loads the source. The mode comes from the Orbh session ([Modes](#modes)).

For a 0.3 file, the open does these things in order, before the agent starts:

1. **Readiness.** It checks each artifact input that has a value. When one is not ready, it refuses, and it writes nothing ([[dev-knw-f-invocations_readiness|Readiness]]).
2. **Continuation.** It links to the newest invocation that took or made the same artifact, and it can copy the settled steps of that invocation ([[dev-knw-f-invocations_continuation#Continuation|Continuation]]).
3. **The state entry.** It settles each leading step that the state of the artifact proves done.
4. **The mode.** It skips each step that is not for the mode of the invocation.

- The output is the manifest of the shard, then `## Workflow invocation`: the id, the workflow, the file, the parent, the depth and the root, the mode, the link and the copy, the inputs with the verdict of each artifact input, the steps with the steps that the state and the mode settled, the outputs, the opt-in behaviours, and the hint lines.
- An input that the file does not declare refuses (`input-unknown`). A required input that is missing does not refuse: the output names `flint shard invocations set-input <id> <name>='<…>'`.
- A workflow with no invocation file refuses (`invocation-file-missing`). The refusal lists the workflows that have one.
- The behaviours of `invocation.open` run. For example, `task-open` of Projects sets a `todo` task to `in-progress`.
- `invoke` opens no Orbh procedure. Use `flint shard step`, not `flint orbh procedure step`.
- In an Orbh session, run `invoke` in the Flint of the session. An invoke that writes to another Flint refuses (`invocation-flint-mismatch`), because the behaviours of the session read only the Flint of the session.
- A 0.1 or 0.2 file has no readiness check, no artifact identity, no continuation, no state entry, and no next workflow. Each workflow invocation, of each format, records its mode: the output has a `Mode:` line, for example `Mode: interactive (no Orbh session mode is known)` or `Mode: headless (--mode)`.
- A step that `invoke` settles (the copy, the state entry, or the mode) runs no `step.done:<step>` behaviour. Only `flint shard step done` runs it.

### Steps

- **In order.** Only the current step can settle: the first step that is not done or skipped. Each step before it must be done or skipped.
- **Evidence.** A step with `evidence required` needs `--evidence`. Write what proves the step: a commit, a file, a test result. A step with `evidence optional` takes it when you have it.
- **Skip.** `step skip` needs `--reason`. When a step does not apply, skip it with a reason. Do not mark it done with no work.
- **Repeat.** A `repeat` step (for example `converse` of a notepad) stays current until you mark it done. Do each turn of the loop inside it. Mark it done only when the loop ends.
- **Behaviours.** `step done` runs the behaviours of the place `step.done:<step>`. A `before` behaviour can refuse the step, and then nothing is written. An `after` behaviour that fails gives a warning; the step stays done. `step skip` runs no behaviour.
- **Fixed.** A settled step does not change (`step-settled`).

### Inputs and outputs

- `set-input` sets or replaces an input of an open invocation. The name must be an input of the file (`input-unknown`). For an artifact input of a 0.3 file, `set-input` checks the artifact as `invoke` does, before any write. `--not-ready '<why>'` sets it anyway (only when the person asks).
- `set-output` sets a return value. A second `set-output` of the same name replaces the value. An empty value counts as not set. The name must be an output of the file (`output-unknown`).
- A child output does not go into the parent output by itself. The parent record gets the outputs of the child in its `child.closed` event: `flint shard invocations show <parent id>` lists them under `Children:`. When the parent declares the same output, set it with `set-output`.

### The id

In an Orbh session, `step`, `set-input`, `set-output`, and `close` act on the top of the stack of `ORBH_SESSION_ID` when you give no id. To act on another frame, name it: `--invocation <id>` for `flint shard step`, and the id for `set-input`, `set-output`, and `close`.

Outside an Orbh session (no `ORBH_SESSION_ID`), there is no stack. Give `--invocation <id>` to `flint shard step`, and the id to `set-input`, `set-output`, and `close`. `invoke` with no `--parent` starts a new chain; give `--parent <id>` to open a child. The hints print these flags for you.

### The lock

Each write takes the lock of the record for a short time. When a stopped process leaves its lock, the write refuses with `lock-held`, and the next command is `flint shard invocations unlock <id>`. Run `unlock` only after that refusal, and only when no other process writes to that invocation. Then run the write again.

## Modes

An invocation runs in one of two **modes**: `interactive` or `headless`. The mode comes from the Orbh session: an interactive session gives `interactive`; a headless, subagent, or ping session gives `headless`. With no Orbh session, the mode is `interactive`. `--mode interactive|headless` sets the mode, for a test. The record keeps it (`opened.mode`) for each workflow invocation, and the output of `invoke` prints it on the `Mode:` line. A wrong value refuses with `mode-invalid`.

One workflow file serves both modes:

- **The callouts.** A stage that differs in a headless session has a `> [!headless]` callout inside that stage. In a headless session, do the normal text of the stage and follow its callout; when they conflict, the callout wins. An interactive session ignores the callouts. After a compaction, read the stage in `read:` again, with its callout.
- **The skipped steps.** A step only for a person (for example the confirm of a task) is skipped at the open in the headless mode (`via: mode`). The output of `invoke` says `Skipped (mode): close (interactive only)`, and `flint shard step` shows the skip. Do not settle it by hand.
- **The hints.** A step can have one `next:` text for each mode. The hint prints the text of the mode of the frame.
- **The conditions.** A behaviour, a next workflow, or a ready condition can depend on the mode. For example, `do_task` hands the task to `review_task` only in the headless mode.
- **A child** takes the mode of the session. Its command names the mode only when the mode of the frame differs from the mode of the session. The Page knows the mode of the session too, so its child commands are the same as the CLI hint.

**Removed.** The headless files (`hwkfl-<sh>-<name>.md`, its invocation file, and `hinit-<sh>.md`), `flint shard hstart`, `hstart-dev`, and `--headless` are removed (NUU Orbh Task 748):

- `invoke --headless` refuses with `headless-flag-removed` before any write: `✘ --headless is removed. The mode comes from the Orbh session. Outside a headless Orbh session, use --mode headless.` The `Next:` command is the same command without the flag. A load (`flint shard invoke <ref> --headless`) refuses the same way.
- `hstart` and `hstart-dev` refuse with `hstart-removed`: `✘ flint shard hstart is removed. One workflow serves each mode, and the mode comes from the Orbh session.`, with `Next: flint shard start '<ref>'` (`start-dev` for `hstart-dev`).
- The CLI reads no headless file. `--mode headless` reads `wkfl-<sh>-<name>.invocation.json`, also when the shard still has an `hwkfl-` file. `invoke <ref> hwkfl-<sh>-<name>` refuses with `invocation-file-missing`.
- The health check gives a problem for each `hinit-`, `hwkfl-`, and `hwkfl-*.invocation.json` file: `removed: merge into <target> with wkfl-knap-migrate_headless_to_modes`.
- An old record of an `hwkfl-` workflow with no recorded mode still reads as a headless frame: `invocations show` and `close --outcome abandoned` work on it. A step write on such an open frame refuses, because its invocation file is gone. Close it with `--outcome abandoned`, and open the `wkfl-` workflow again. It is another workflow, so nothing is copied; the state entry settles the steps that the state proves. When a session close or return stops on such a frame, `--no-behaviours` is the way out.

A headless session runs `flint shard start <ref>` and follows the callouts.

## The stack

Each workflow invocation has a parent, a root (the first frame of its chain), and a depth (0 for a root). `invoke` chooses the parent in this order:

1. `--root`: no parent. The invocation starts a new chain.
2. `--parent <id>`: that invocation, in any session. It must be an open workflow invocation (`parent-not-found`, `parent-not-workflow`, `parent-closed`).
3. The top of the stack of the session. Thus an invoke inside an open notepad opens a child of the notepad, with no flag.
4. The parent of a child session. When a session with an open frame launches a child session (a dispatch, a fleet member), Flint gives the child `FLINT_PARENT_INVOCATION` (the top of the stack of the launcher) and writes `.flint/invocation-launches/<session id>.json`. The first invoke of the child takes that frame as its parent, also after a resume or a compaction.
5. Else, no parent.

- `--root` and `--parent` together refuse (`parent-conflict`). A load has no parent: `--parent` or `--root` with no workflow refuses (`parent-without-workflow`).
- The deepest frame has depth 8, so a chain has at most 9 frames (`depth-cap`). A loop of invocations can cause this.
- The parent record gets a copy of each child: `child.opened` (with the step of the parent at that time) and `child.closed` (with the outcome and the outputs). The child record is the truth.
- When a child closes, its parent is the current frame again. The hint of the close starts with `back in:`.
