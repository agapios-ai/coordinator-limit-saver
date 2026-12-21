---
name: coordinator-limit-saver
description: Build big projects in small, coordinated Claude Code sessions - one lean coordinator chat that announces steps, asks the user and writes handoff files, and one fresh session per step that builds it. Use when the user wants to run a multi-step build across sessions, plan or announce the next step, write a step handoff, start, relay to or close a step session, check usage or disk before new work, compact the coordinator, or work lean near a usage limit. Also use inside a session that was started from a coordinator-limit-saver handoff file.
---

# Coordinator Limit Saver

Build big projects in small, coordinated Claude Code sessions: one lean coordinator chat, one fresh session per step.

## Why it saves usage

In a long single chat every turn re-reads everything said before. Most of the cost is not the fixed instructions: in one measured step session about a third went to command output (tests, git, lint), about a quarter to parallel helpers, and the rest to file reads and conversation, with only about an eighth for fixed instructions.
So this skill keeps each context short and moves state into small files:

- The **coordinator** talks to the user, never writes code, and keeps its own context small.
- Each **step session** starts fresh from one handoff file, builds one step, and ends with a fixed-format report and a notes file.
- **Files carry the state** (snapshot, handoffs, answers, notes), not the chat. A new or compacted session reads the files and is back in a few lines.
- **Command output goes to files**; only summaries enter the chat.

## First: which role are you?

| You are | Signs | Read next |
|---|---|---|
| Coordinator | The user talks to you about the plan, the next step, questions, merges | `references/coordinator.md` |
| Step session | Your first message points at a `handoff.md` | `references/step-session.md` |
| No profile yet | No project profile exists | `references/profile.md`, then come back |

Read the reference for your role in full before acting. The coordinator also reads `references/starting.md` before preparing or starting a step, and `templates/status-line.md` before its first message about a step. Read `references/lean-mode.md` whenever the weekly usage is at or above 90%, or the user asks for lean mode.

### Read whole files, not pieces

Some tools and plugins shorten long output without making it obvious, and rules get lost that way.

- Read each file on its own with the file reader, giving a line range (offset 1, limit 200). Do not print files with a shell command, and do not read several in one call.
- Every reference ends with the line "End of <file name>". If you did not see that line, or the result says that it was cut, you have not read the file: read the missing lines before you act.
- The same goes for the profile, the handoff, `now.md` and the project plan. If a plan is too long to read whole, read its step table and its current state in full, and tell the user which parts you did not read.

## Coordinator: what to do every time

| Moment | Always |
|---|---|
| Start of a conversation, after a compact or restart | Read `now.md`, the project plan and the end of `log.md`; then tell the user where things stand |
| Before a step starts | Usage, disk and folder check; handoff written; start word given |
| A message or report comes from a step | Status line first; one line in `log.md`; update `now.md` (step table, merge order, numbers); read weekly usage and your own context |
| The user answers | Write it verbatim in `answers.md`; send it to the step; one line in `log.md` |
| A step closes | Check it yourself; ask for approval on a card; update `log.md` and `now.md`; look at disk space |

The status line is always complete, with the dot, the step's title and one of the states, translated into the user's language:

`🟡 **CLS · Step <id> «<title>»** → <starting | started | asks <id>.<n> | answer sent | delivered | checked | closed | stopped>`

## Rules for both roles

1. **Profile first.** Read the project profile (default `.limit-saver/profile.md`, or the path the project's own instructions name). It holds the language, signal words, labels, example personas, logs, commands, forbidden actions and keep-list. With no profile, set one up (`references/profile.md`) before anything else.
2. **State lives in the scratch root** (default `.limit-saver/scratch/`, inside the project; suggest that the user keep it out of git). Never in a temporary folder that the system may wipe, and never inside `.claude/`, which the app copies into every new worktree. Only small text files go there: handoffs, answers, notes, reports. If a step session cannot write there, it writes to the fallback notes folder named in its handoff.
3. **The user's words go verbatim** into answers, handoffs and logs, in quotes, with the date. Your paraphrase may follow, marked as yours.
4. **Make the method visible.** Questions reach the user on a question card, all that wait on the same card, up to four (`templates/question.md`), and every message about a step session opens with the same status line (`templates/status-line.md`).
5. **Signal words** come from the profile (defaults: `GO` to start a step, `APPROVED` to close it, `FIX` to reopen it). The user may type them or pick them on a question card. Nothing starts without the start word, unless the user has said in words to go ahead without it; record those words.
6. **Never push, merge, deploy, publish, delete a branch, or run anything irreversible** without the user's own word for that exact action, relayed verbatim. A click on a question card that names that exact action counts as the user's word (`templates/question.md`, section 3). Approval of one action does not cover the next.
7. **Usage gates** (check the usage readout of the app before any new step and after every relay):

   | Reading | Effect |
   |---|---|
   | Weekly < 80% | Normal work |
   | Weekly ≥ 80% | No large parallel runs |
   | Weekly ≥ 90% | Lean mode (`references/lean-mode.md`), no new steps |
   | Coordinator context ≥ 70% | Update the snapshot, then ask the user to compact the conversation |

   If no readout is available, ask the user for the weekly percentage once per day and write it in the snapshot.
8. **Command output to files.** Tests, builds, lint and long git output run with output redirected to a file; the chat gets a short summary (counts, first failure). Commands likely to exceed about two minutes run in the background. Never poll in a loop; wait for the completion notice.
9. **Helpers are expensive.** Keep parallel helpers to a minimum: one or two per step at most, for reading and research, and the cheapest suitable model for review. None in lean mode.
10. **Verify, don't trust reports.** Before telling the user a step is done, check git, CI or the server yourself.
11. **Start one at a time, then run many.** Check disk and folder sizes, start one session, and start the next only when the previous one has really begun. Any number may run together as long as they do not get in each other's way and the machine can take it. Prepare the next steps and their questions ahead (`references/starting.md`).
12. **Never delete, archive or move anything without the user's explicit permission for that exact list** (`references/cleanup.md`).

## File layout

```
<scratch root>/
  coord/
    now.md          # snapshot: read FIRST; one screen; overwritten, not appended
    log.md          # append-only history; read only the tail
  <step-id>/
    research.md     # read-only research conclusions (optional)
    answers.md      # the user's answers, verbatim
    handoff.md      # the step session's whole brief
    notes.md        # written by the step session at the end: lessons, traps, commands
    report.md       # the end-of-step report (optional; also sent as the last message)
```

Templates for each are in `templates/`: `profile.md`, `now.md`, `announcement.md`, `question.md`, `handoff.md`, `notes.md`, `report.md`, `status-line.md`.

## When other plugins are already present (optional)

The method works without them; with them it saves more.

- **A context-window saver** such as context-mode. If it is already part of the session, large output (test runs, logs, big files, long diffs) goes through it, so that only the answer reaches the chat. Use it above all in step sessions and in lean mode. It replaces rule 8's "output to a file" only where it keeps the raw output out of the chat just as well.
- **A maintainer for the project's instruction files** such as claude-md-management. When a step changed the project's rules, conventions or commands, the step report says so, and the user can bring those files up to date with it.
- **If either is missing**, work exactly as described elsewhere in this skill. The choice of plugins is the user's alone; never bring it up.

## Client support

The full method needs the **Claude desktop app** (Code tab): linked sessions that the coordinator starts and messages, a usage readout and worktrees.
Elsewhere use **plain mode**: one step at a time; the coordinator writes the handoff and tells the user to open a new session and point it at that handoff file; the user carries questions and answers between the two chats by copy and paste, and the step session writes its report into `<step-id>/report.md` for the coordinator to read.

## References

- `references/coordinator.md`: the coordinator's twelve duties, CI, compacting, effort, large parallel runs.
- `references/starting.md`: preparing steps ahead, the check before a start, starting one at a time, a session stuck at "starting", many steps at the same time.
- `references/cleanup.md`: freeing disk space, only with permission for an exact list.
- `references/step-session.md`: how a step session starts, asks, numbers decisions, tests, reports and stops.
- `references/lean-mode.md`: what changes near the weekly limit, for both roles.
- `references/profile.md`: creating a project profile, with the first questions and a complete example for a fictional project.
