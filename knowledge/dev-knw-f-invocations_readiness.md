---
description: "The readiness checks of invoke: the ready condition, the verdicts, input-not-ready and the doctrine for each mode, the make-ready ways, toward, and assumed states"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Invocations — Readiness Gates

A leaf of the invocations reference. The map is [[dev-knw-f-invocations]]. Read this leaf before you open a workflow on an artifact, and at once when `invoke` or `set-input` refuses with `input-not-ready`.

## Readiness: when an artifact is not ready

In a 0.3 file, an artifact input can declare **ready**: the state that the workflow needs before it starts. An artifact **qualifies** for the workflow when its state meets that condition. `invoke` checks each artifact input that has a value, before any write:

1. The value names one Mesh file (a title, a wikilink, or a path under `Mesh/`). Else `input-not-found`, `input-ambiguous` (two files), or `input-unreadable`.
2. The `(Type)` prefix of the file name equals the `type` of the input. Else `input-wrong-type`.
3. The state of the artifact meets `ready`. Else `input-not-ready`.

**The verdicts.** The output of `invoke` prints one verdict for each artifact input:

| Verdict | Meaning |
|---|---|
| `ready` | The frontmatter meets the condition: `- task: (Task) 006 Todo Task · ready`. |
| `ready (assumed)` | The condition passes through an **assumed state**, and the line names its source: `- task: (Task) 003 In Review · ready (assumed verified by f (assumption) inv-61043394aeab (the person says it is verified))`. See [Assumed states](#assumed-states). |
| `not ready` | A part of the condition fails. `invoke` refuses. With `--not-ready`, the line is `not ready, opened with --not-ready (status is in-progress, not review)`. |

The verdicts are under `Readiness:` in the output of `invoke`.

**The refusal.** `input-not-ready` writes nothing. It gives the state now, the state that the workflow needs, and the **ways** to make the artifact ready:

```
$ flint shard invoke proj review_task --input task='(Task) 001 Review Me'
✘ (Task) 001 Review Me is status in-progress. proj review_task needs: status review.
  Tell the person what (Task) 001 Review Me needs, and ask before you make it ready.
  Next: flint shard invoke proj do_task --input task='(Task) 001 Review Me' --toward 'proj review_task'
  Or:   flint shard invoke proj review_task --input 'task=(Task) 001 Review Me' --not-ready '<why>'
```

- The first line is the reason: the state of the artifact now, and the condition of the workflow in words.
- A `say` way is a line after the reason, for example `(Task) 002 Done Task is done. For more work, make a new task that continues it with sk-proj-supersede_task.` A `run` way is a line too: `Run by hand: flint shard <sh> <script>`. The CLI never runs it.
- The next line depends on the mode. Interactive: `Tell the person what <title> needs, and ask before you make it ready.` Headless: `Do not choose. Return this refusal as the blocker, or use flint orbh approval request.` It prints before the commands.
- `Next:` and `Or:` give the commands: each `invoke` way, with `--toward`, then the override with `--not-ready '<why>'`. In the headless mode, each command has `--mode headless`. With `--json`, the commands are in `next`, and the lines are in `lines`.
- `--not-ready '<why>'` passes only `input-not-ready`. It does not pass an input that is not found, ambiguous, unreadable, or of the wrong type.

**The doctrine.** Follow these rules when `invoke` or `set-input` refuses an artifact:

1. **Do not edit the artifact to pass the check.** Do not change a status, a field, or an assumed state so that the condition is true. The condition says that the work of an earlier stage is missing. A changed field hides that.
2. **In an interactive session, explain and ask.** Tell the person three things: the state of the artifact now, the state that the workflow needs, and each way (with what it does). Ask which way to take. Then run the way that the person picks. When the way is a workflow, run its command as printed: `--toward` makes its close continue to the first workflow.
3. **In a headless session, do not choose.** No person can pick a way. Return the refusal as the blocker: a subagent puts the reason and the ways in its return to its dispatcher. A headless root can also use `flint orbh approval request "<title>" --body "<the reason and the ways>"`, and continue with the way of the verdict.
4. **`--not-ready '<why>'` only when the person asks.** Pass it only when the person asks for it in the current message, as for `--with task-confirm`. Write the words of the person as the reason.

The other refusals of an input say that the value is wrong, not the artifact: a title with a typo (`input-not-found`), a title of two files (`input-ambiguous`: give the path), an artifact of another type (`input-wrong-type`: the `(Type)` prefix of the file name decides), or a file whose frontmatter cannot be parsed (`input-unreadable`). Fix the value, or tell the person about the file, and invoke again.

## Toward

`--toward '<shard> <workflow>'` names the workflow that this invocation makes the artifact ready for. The `invoke` way of a refusal adds it for you. The record keeps the target. While the frame is open, its hint ends with the line `toward:  proj review_task (after this frame closes done)`: the output of `invoke`, `flint shard step`, `invocations show`, and the Page show it. When the frame closes `done`, the close checks the target first: `ready:   (Task) 001 Review Me is review. It qualifies for proj review_task, the target of --toward.`, then `next:` with the command. A `--toward` with a wrong form refuses before any write: `toward-invalid` (not `<shard> <workflow>`), `toward-shard-unknown`, or `toward-workflow-unknown` (the shard has no invocation file of that name).

A workflow can do less when it goes toward a target. For example, `do_task` toward `proj review_task` does not ask for the confirm of the person: it sets the task to `review`, skips its step `close`, and closes `done`, so that a reviewer takes the task. Read the `# Invocation` section of the workflow when you see a `toward:` line.

## Assumed states

An **assumed state** is a state that the record gives, not the frontmatter. A task in `todo` can be a stub, or a task that `scope_task` researched and specified. The status is the same, but only the second task is ready for work. When `scope_task` closes `done`, the record writes that the task is assumed `scoped`, while it is `todo`.

An assumed state holds while all of these are true:

- its guard (`while`) is true on the frontmatter now: when the task goes to `in-progress`, `scoped` stops by itself;
- no later invocation gave the same state again (the later one replaces it);
- nobody withdrew it.

```bash
flint shard assumed '<artifact>'                                    # Each state, its source, and why it holds or not
flint shard assumed set '<artifact>' <state> --reason '<why>'       # Set a state by hand (an assumption record)
flint shard assumed withdraw '<artifact>' <state> --reason '<why>'  # Withdraw a state (an assumption record)
```

The output of `flint shard assumed '<artifact>'`:

```
(Task) 007 Continue Me · id b53a4ecf-… · Mesh/Types/Tasks/(Task) 007 Continue Me.md
✗ scoped by proj scope_task inv-85828887d8a0, while status todo · does not hold: its guard is false now: status is in-progress, not todo (2026-10-18T07:27:54.514Z)
```

- `✓ … · holds` or `✗ … · does not hold: <why>`. The reason is the guard, a later state, or the withdrawal (`it was withdrawn by inv-…: <reason>`).
- The guard reads the file with the identity of the artifact (its Mesh `id`), not another file with the title.
- A state that was set before the file had an `id` still holds after the `id` is added: the reader takes the key of the `id` and the key of the title now.
- `set` and `withdraw` refuse before any write: `assumed-state-invalid` (the name is not a lower-case name of at most 32 characters), `assumed-state-unknown` (the artifact has no such state to withdraw), `reason-required` (an empty `--reason`).

A `ready` condition can name an assumed state. Then the verdict is `ready (assumed)`, and the line names the invocation that gave the state. When no state of the list holds, the refusal says `<title> has no assumed state. <shard> <workflow> needs: assumed <states>.`

**When to set one by hand.** Set an assumed state only when the person says that the artifact is in that state, and no workflow gave it: for example, an old task that the person knows is scoped. Write the words of the person as the reason. Do not set a state to pass a readiness check on your own: that is an edit of the artifact to pass the check.

**When to withdraw one.** Withdraw a state when it is no longer true and its guard does not see it: for example, the person says that the scope of a `todo` task is wrong. Write why.
