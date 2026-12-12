---
description: "The safe-start map of shard invocations: what a workflow invocation is, the safe sequence, the hard rules, and the leaf for readiness, steps and modes, close and continuation, and recovery"
orbh-sessions:
  - "[[d0c32612-4481-4a28-b4d5-75859b6e590e]]"
  - "[[ec13c5bf-9eab-4982-b35a-cffc13d48950]]"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Knowledge: Shard Invocations

How to use shard invocations. Read this file before you run `flint shard invoke <ref> <workflow>`, when a workflow has an "Invocation" section, and when an invoke refuses because an artifact is not ready. This file is the map. Each leaf holds the full commands, rules, and refusals of one part. To write an invocation file for a shard, load the Knap shard and read [[knw-knap-invocations]]. The lifecycle verbs of a session (`flint orbh close`, `flint orbh session return`) and the delivery of the Page are in the Orbh shard.

## What an Invocation Is

An invocation is the durable record of one use of a shard: one folder `.flint/invocations/<id>/` with an append-only `events.jsonl`. Git ignores it, so it stays on this machine. Do not edit a record by hand. A **workflow** invocation is a function call of a shard: the inputs are the arguments, the steps are the body, the outputs are the return value, and the parent is the caller. The open workflow invocations of one Orbh session are a call stack. Each one is a **frame**, and the frame that the session opened last is the **top of the stack**. A workflow can run as an invocation only when it has an invocation file `workflows/wkfl-<sh>-<name>.invocation.json`. The section `## Invocations` of the manifest of `flint shard start <ref>` lists each one. The full model is in [[dev-knw-f-invocations_steps]].

## Safe Start

1. Run `flint shard ready '<artifact>'` when you do not know which workflow can take the artifact next.
2. Open the invocation: `flint shard invoke <ref> <workflow> --input <name>=<value>`. It checks each artifact input before any write.
3. Read the hint lines at the end of each write. Read the `read:` line first, then do the first `next:` line.
4. Settle the steps in order: `flint shard step done <step> --evidence '<what proves it>'`, or `flint shard step skip <step> --reason '<why>'`.
5. Set each required output: `flint shard invocations set-output <name>=<value>`.
6. Close it yourself when the work is done: `flint shard invocations close --outcome done`. Do this before the session close or the return.

## Hard Rules

- **Do not edit an artifact to pass a readiness check.** When `invoke` refuses with `input-not-ready`: in an interactive session, tell the person the state now, the state that the workflow needs, and each way, and run the way that the person picks. In a headless session, return the refusal as the blocker. See [[dev-knw-f-invocations_readiness]].
- **A refusal writes nothing.** Read the reason, then run the `Next:` command or an `Or:` command. See [[dev-knw-f-invocations_recovery]].
- **Steps settle in order.** A `done` close refuses while a step is open (`steps-open`) or a required output is not set (`outputs-missing`).
- **Close children first.** A parent cannot close while a child is open (`children-open`).
- **Run `unlock` only after a `lock-held` refusal**, and only when no other process writes to that invocation.
- **The mode comes from the Orbh session.** A headless session skips each step that only a person can do. Use `--mode headless` only in a test outside a headless session.

## Routes

| Intent | First command | Leaf |
|---|---|---|
| Check whether an artifact is ready, choose a make-ready way, use an assumed state | `flint shard ready '<artifact>'` | [[dev-knw-f-invocations_readiness]] |
| Open a workflow, settle steps, set inputs and outputs, read the stack, understand modes | `flint shard invoke <ref> <workflow>`, `flint shard step` | [[dev-knw-f-invocations_steps]] |
| Close, continue an earlier invocation, follow the next workflow, read hints, pass `--with` | `flint shard invocations close --outcome done` | [[dev-knw-f-invocations_continuation]] |
| Get out of a refusal, read the invocation block of the Page or Steel | the `Next:` line of the refusal | [[dev-knw-f-invocations_recovery]] |

## See Also

- [[dev-knw-f-cli_shards]] § Shard Invocations: the short command list.
- [[knw-knap-invocations]] (Knap shard): the invocation file, the steps, `calls`, outputs, behaviours, scripts, `ready`, `make-ready`, `then`, `done-when`, `assumes`, and `modes`, for an author.
- The Orbh shard (`Shards/Orbh/init-foh.md`): the lifecycle verbs, `--with`, the Page, and compaction.
- An example of the use side: the section "Invocation" of `wkfl-proj-do_task`, `wkfl-proj-scope_task`, `wkfl-proj-review_task`, `wkfl-ntpd-start`, and `wkfl-rpt-create`.
