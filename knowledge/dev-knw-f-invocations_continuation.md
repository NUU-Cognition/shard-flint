---
description: "How to close an invocation, continuation of an earlier invocation, the next workflow, the hint lines (now, read, next, part of), and behaviours with --with"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Invocations — Close, Continuation, and Hints

A leaf of the invocations reference. The map is [[dev-knw-f-invocations]]. Read this leaf before you close an invocation, continue an earlier one, or follow a next workflow.

## Close

- `--outcome done` refuses while a step is not done or skipped (`steps-open`), and while a required output is not set (`outputs-missing`).
- `--outcome abandoned` closes with open steps. Give `--reason '<why>'`.
- A parent cannot close while a child is open (`children-open`). Close each child first. Or give `--abandon-children '<why>'`: each open child closes first, the deepest first, with the outcome `abandoned` and this reason.
- A closed invocation does not change: its steps, inputs, and outputs are fixed (`invocation-closed`).
- When a session closes (`flint orbh close`) or finishes a turn (`flint orbh session return --finish`), Flint closes each open frame of the session, from the top of the stack down, with the outcome `session-closed` or `session-returned`. A child in another session stays open, with a warning. `return --await` closes no frame.
- Only a `done` close writes the assumed states of the file and prints the next workflow. When the workflow is finished, close it with `--outcome done` yourself, before the session close or the return.

## Continuation

At the open, `invoke` finds the newest invocation, of any session, open or closed, that took or made the same artifact. The link uses the Mesh `id` of the artifact, so a rename does not break it. The record keeps the link (`opened.continues`), and the output of `invoke` names it:

```
$ flint shard invoke proj do_task --input task='(Task) 008 Fresh Me'
…
Continues: inv-0f619aa485fc (proj do_task · (Task) 008 Fresh Me, abandoned) via task
Copied: 1 settled step (work), via: continued
…
now:     step 2/4 report
```

**What `invoke` copies, and why.** When the earlier invocation is of the same workflow and it did not close `done` (for example, its session closed in the middle of the work), `invoke` copies its settled steps, in order from the first, and its outputs (`via: continued`). The earlier session did that work, and the record proves it. Thus a new session continues from the first open step, and it does not do the work again. The output says what it copied. Read the stages of the copied steps when you need their context: the work is in the artifact and in the outputs, not in your context.

- **`--fresh`** copies no settled step or output from the earlier invocation. The state entry and the mode skips still apply, so the new invocation can start after step 1. The link stays. Use it when the person wants a new pass, or when the earlier work is wrong.
- **`continue-open`.** When the earlier invocation of the same workflow is still open and its session is live, `invoke` refuses: two sessions must not work on one artifact at the same time. A session is live when its work state is not terminal: an awaiting session counts as live, and so does your own session. An open invocation with no Orbh session counts as live too: nothing proves that it ended. Find the invocation (`flint shard invocations --artifact '<artifact>'`). When its session still works on the artifact, stop, and tell the person. When it does not, close the invocation (the `Next:` command: `flint shard invocations close <id> --outcome abandoned --reason '<why>'`), or invoke with `--fresh` (the `Or:` command).
- **An ended session.** When the earlier invocation is open in a session that is not live (it ended), `invoke` copies it and prints a note with the command that closes it.
- A step that the earlier invocation skipped by its mode is not copied, and the copy stops there: the mode of the new invocation decides that step again.
- **Parallel invokes.** Two invokes on the same artifact and workflow take one admission lock. The second waits up to 15 s, then refuses with `invocation-admission-busy`: run it again when the first one ends.
- An earlier invocation that closed `done`, or of another workflow, gives only the link: nothing is copied.

**The state entry.** After the copy, `invoke` settles each leading step whose `done-when` the state of the artifact meets (`via: state`, with the evidence, for example `task.status = review`). The output says `settled by the state: work, report (task.status = review)`. Thus `do_task` on a task in `review` starts at the step `review`, also when a person did the work by hand. Check that the state is true before you continue: read the artifact, and when the work is not there, tell the person.

**The thread of an artifact.** `flint shard invocations --artifact '<artifact>'` lists the invocations that took or made the artifact, oldest first, with the `continues` links: for example `scope_task` (session A), `do_task` (session B), `review_task` (session C). The list reads an index by the Mesh `id` (and by the title for a file with no `id`). The index is a cache. When a key cannot be trusted, `flint shard invocations` warns: `The index of the artifacts has <n> key(s) whose readers scan all records (…). Repair: flint shard invocations reindex`. Run that command. It prints `Rebuilt the index of the artifacts in .flint/invocations/.index/artifacts: <n> records read, <m> lines written.`

## The next workflow

When a frame closes `done`, the close checks the workflows that come next, and it prints one or two lines for each:

1. the `toward` target of the frame ([[dev-knw-f-invocations_readiness#Toward|Toward]]), then
2. each `then` workflow of the invocation file whose condition is true (for example, `do_task` has `then: review_task` only in the headless mode).

```
$ flint shard invocations close inv-786b9a102a31 --outcome done
proj scope_task (inv-786b9a102a31): closed (done) · outputs: task = (Task) 006 Todo Task
assumed: scoped of (Task) 006 Todo Task, while status todo

ready:   (Task) 006 Todo Task is todo. It is assumed scoped by proj scope_task inv-786b9a102a31, while status todo. It qualifies for proj do_task.
next:    flint shard invoke proj do_task --root --input task='(Task) 006 Todo Task'
```

- `assumed:` names each assumed state that the close wrote.
- A workflow that qualifies gets `ready:` and `next:` (the `invoke` command). A workflow that does not qualify gets `not ready:` with the reason, and `ways:` with the commands of its ways. A next-workflow verdict has no mode line ("Tell the person …"): the close is not a refusal.
- Each `next:` command names its parent: `--parent <id>` of the open ancestor, else `--root`. Run it as printed.
- A frame with an open parent prints `back in:` first, and these lines after it.
- A close with another outcome (`abandoned`, `session-closed`, `session-returned`) prints no next workflow.
- **Do not run the next workflow by yourself.** In an interactive session, give the `next:` command to the person, and run it when the person asks. In a headless session, put it in the result: the dispatcher or the person starts it.

**What can come next.** `flint shard ready '<artifact>'` answers "what can I do with this artifact". It reads the invocation files of the installed shards, finds each workflow with an artifact input of the type of the artifact, and prints its verdict and the step where it starts (after the state entry):

```
$ flint shard ready '(Task) 745 Fix Stale Context % in Shell Chrome'
(Task) 745 … · Task · status review
  ✓ proj review_task     ready
  ✓ proj do_task         ready · it starts at step 3/4 review
```

- Each line gives the verdict, the start step, the earlier invocation that it continues, and the steps that the mode skips (`· skipped by the mode: close`). Then the `next:` command, or the reason and the `way:` commands of a workflow that is not ready.
- `· proj scope_task  makes a Task (output task), takes no Task` names a workflow that makes the type and does not take it.
- `Assumed states that hold:` and `Invocation files that cannot be read:` follow the list.
- `--mode headless` checks for the headless mode (and its commands get `--mode headless`). `--dev` reads the invocation files of the sources. A shard bound by reference is read in its place. The command writes nothing.
- `--json` gives `{ ok, artifact, workflows, makes, assumed, problems, mode, next }`.

## Follow the hints

Each write ends with hint lines: `invoke`, `step done`, `step skip`, `invocations set-input`, `set-output`, and `close`. `flint shard step`, `invocations show`, and `invocations stack` print them too. With `--json`, the commands are in `next` (an array). The close of a frame with no open parent prints no hint, unless the close is `done` and a next workflow applies: then it prints the lines of [The next workflow](#the-next-workflow).

```
$ flint shard step done work --evidence 'commit 3f2a1c9'
✓ proj do_task · (Task) 001 Dry Work · step 1/4 work done
now:     step 2/4 report
read:    Stage 2: Report of Shards/Projects/workflows/wkfl-proj-do_task.md
next:    flint shard invoke rpt create --input source='(Task) 001 Dry Work'
         Make a report when '(Task) 001 Dry Work' asks for one, … Else skip this step: …
         flint shard step done report
part of: ntpd start · Dry Chain · step converse
```

| Line | What it says |
|---|---|
| `now:` | The current step of the frame (`step <n>/<total> <id>`), or `all steps settled`. |
| `read:` | The stage of the Markdown workflow for the current step: `<stage> of <path>`. |
| `next:` | The next actions, one on each line. The first line is the primary action. |
| `part of:` | The parent frame and its current step. A root has no `part of:` line. |
| `back in:` | After a child closes: the open parent frame and its step. Its `read:`, `next:`, and `part of:` lines follow. |
| `toward:` | The workflow that this frame makes the artifact ready for (`--toward`). |
| `ready:` / `not ready:` | After a `done` close: the verdict of a next workflow. `next:` gives its command, or the ways follow. |

The order of the `next:` lines: each child invocation that the step calls and that is not open yet (`flint shard invoke …`), then the instruction of the step, then the command that settles the step (`flint shard step done …`). When each step is settled: a `set-output` command for each required output that is not set, then `flint shard invocations close <id> --outcome done`.

The rules:

1. **Do the first `next:` line first.** It is the primary action. A later line is the action after it, or the other way.
2. **Run a command as printed.** Each value is in POSIX single quotes, so the shell expands nothing in it. Replace only a placeholder: `'<…>'` (a value, for example the evidence) and `'<why>'` (a reason). Keep the single quotes.
3. **Keep the frame flags.** A frame that is not the top of its stack, or a frame with no session, names itself: `--invocation <id>` on `flint shard step`, and `--parent <id>` on `flint shard invoke`. With no flag, the verb acts on the top of the stack.
4. **Read the stage.** Read the stage that `read:` names before you work on the step. After a compaction, read it again: the context is gone, but the record stays.
5. **A token with no value.** A `{{…}}` token in a `next:` line has no value yet, for example `{{output.notepad}}` before you set the output. Set the value; the next hint fills it.
6. **A step that does not apply.** A `calls` command is what the workflow expects at that step. When the work does not need the child (for example, the task needs no report), skip the step with a reason.

## Behaviours and `--with`

An invocation file can declare **behaviours**: reactions that run at a place (`invocation.open`, `step.done:<step>`, `session.close`, `session.return`). They do part of the work of the workflow for you, for example a status change of a task. When the invocation is open, do not do that work by hand.

- An **opt-in** behaviour runs only when the verb names it: `flint orbh close --with <id>[=<value>]`, or `flint orbh session return --finish|--await --with <id>[=<value>]`. The output of `invoke` lists them under `Opt-in behaviours:`, and the Page lists them on the `close:` and `return:` lines.
- An unknown `--with` name stops the verb (`unknown-with`). A name whose condition is false prints `<id>: … Nothing done.`, and the verb continues.
- A behaviour marked `by a person` (for example `task-confirm` of Projects): pass it only when the person asks for it in the current message.
- `--no-behaviours` skips the behaviours of the verb. The record keeps the skip.
- A file with `enforced: true`: `flint orbh session return --finish` refuses (`enforced-steps-open`) while a step of that invocation is not done or skipped. Settle the steps, or pass `--no-behaviours`.
