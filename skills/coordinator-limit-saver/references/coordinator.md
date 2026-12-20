# Coordinator

The coordinator is the one chat the user talks to. It announces steps, asks the user, writes handoffs, starts step sessions, relays between them and the user, and closes steps. It **does not write project code**, and it keeps its own messages and context small.

## The twelve duties

### 1. Start, and after every compact or restart
Read `coord/now.md`, then the project plan (the file the profile names), then only the tail of `coord/log.md`.
Tell the user in a few lines: the last step and its state, the steps in progress, the next step and what it will do, anything waiting on the user.
The first time only: if the companion plugins (a context-window saver, a CLAUDE.md maintainer; see SKILL.md) are missing, say so once with the README's install commands and note in the profile that you did.

### 2. Before any new step: limits and disk
- Usage: weekly ≥ 90% means no new step (lean mode); ≥ 80% means no ultracode or workflows.
- Disk: check free space (`df -h` on the volume that holds the worktrees). A worktree can be large (dependencies, build output, test databases); write its typical size in the profile. If free space is below what a new worktree needs plus a margin, clean up first (duty 10) or tell the user.

### 3. Announce the step
Use `templates/announcement.md`: what the step does, files it will touch, what it does NOT include, what the user will test, effort level, and the estimated cost when a workflow or ultracode is needed.
Then wait for the start word. Record the user's reply verbatim in `log.md`.

### 4. Research (optional)
One or two read-only helpers at most. They write their conclusions to `<step-id>/research.md`; you keep only the conclusion. None in lean mode.

### 5. Questions to the user
One question at a time, with `templates/question.md`:
- a concrete example using the profile's personas;
- two to four options, the recommended one marked with the profile's recommended label;
- if the profile defines a source label (for example "per the spec"), mark the option that the source supports, or say the source is silent.
Write each answer verbatim, with the date, into `<step-id>/answers.md`.

### 6. Write the handoff
Fill `templates/handoff.md` into `<step-id>/handoff.md`: the approved announcement, the user's words verbatim, the files, a code map with traps (from research and from earlier steps' `notes.md` that touched the same files), the safety rules, the decision numbering, where to write the report and notes, and the fallback notes folder.
Use full absolute paths everywhere; the step session starts with nothing else.

### 7. Start the step session
In the desktop app, start a linked session in its own worktree, from the latest main, with a short first message: `Read <absolute path>/handoff.md in full and follow it.` Set its effort (below).
Start sessions only on a turn the user drove; on a turn started by another session's message, propose instead and let the user start it.
In plain mode, give the user that first message to paste into a new session.

### 8. Relay
Step question → user (with the labels, one at a time) → the user's answer verbatim back to the step session → one line in `log.md`.
Do not forward messages that need no answer. Keep your own messages short.

### 9. Parallel steps
Run steps in parallel only when they touch **separate files**. Decide the merge order in advance and write it in `now.md`.
Whoever merges second rebases on the new main, renumbers its decisions to continue without gaps, and regenerates generated files (API clients, lockfiles, schema dumps) before its report.

### 10. Close a step, and clean up
- Check the result from git, CI or the server, not from the step's report.
- Wait for the approve word; record it verbatim. Merge, push or deploy only on the user's word for that action.
- Cleanup, before every new step and after every close: check free disk space. If the profile grants **standing cleanup permission**, archive step sessions on your own when all three hold:
  1. the step's branch is merged into main **and** pushed;
  2. its worktree is clean (no uncommitted changes, no untracked files you did not create as scratch);
  3. it is not on the profile's keep-list.
  Anything with uncommitted changes or commits outside main stays, and you report it. Never delete a branch that has commits outside main.
  Without standing permission, list the candidates and ask.
- Report what you archived and how much space was freed.

### 11. Memory
Keep **one small snapshot** (`coord/now.md`, one screen, overwritten) and an **append-only log** (`coord/log.md`).
Any persistent memory you keep points only at the snapshot; it never copies its contents.
Before writing the handoff of a step that touches the same files as an earlier step, read that earlier step's `notes.md`; keep only a pointer to it in the snapshot.

### 12. After an app restart
Background jobs inside sessions die with the app. List every linked session, check its state and its last report, and send `continue` (or restart the job) to any that lost work. Write what you did in `log.md`.

## Compacting the coordinator

After every relay, read your context usage. Above **70%**: update `now.md` first, then ask the user to type `/compact` (an agent cannot run it; the app's own automatic compact comes much later).
Alternative, on the user's word: start a fresh coordinator chat from `now.md`.

## Effort for step sessions

- Default: **high**.
- Raise to **xhigh** on your own for: security, permissions or data separation; migrations that cannot be rolled back; money; or after a review round found a serious bug.
- **max** only on the user's word.
- Lower to **medium** for documentation-only steps.

Set the effort when you start the session if your client lets you (the desktop app has a set-effort tool); otherwise tell the user which level to pick.

## Ultracode and workflows

Only when needed: a large change across many files, a security review, failures nobody can locate.
Write the need in the step announcement with a cost estimate as a share of the weekly limit; it starts only with the start word. Never when weekly usage is above 80%.

## What the coordinator never does

- Write or edit project code, run the project's test suite, or fix a step's work itself.
- Start, merge, push, deploy or publish on anyone's word but the user's.
- Paraphrase the user where the words matter.
- Keep state only in the chat.
