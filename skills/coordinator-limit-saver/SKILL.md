---
name: coordinator-limit-saver
description: Build big projects in small, coordinated Claude Code sessions - one lean coordinator chat that announces steps, asks the user and writes handoff files, and one fresh session per step that builds it. Use when the user wants to run a multi-step build across sessions, plan or announce the next step, write a step handoff, start, relay to or close a step session, check usage or disk before new work, compact the coordinator, or work lean near a usage limit. Also use inside a session that was started from a coordinator-limit-saver handoff file.
---

# coordinator-limit-saver

Build big projects in small, coordinated Claude Code sessions: one lean coordinator chat, one fresh session per step.

## Why it saves usage

In a long single chat every turn re-reads everything said before. Most of the cost is not the fixed instructions: in one measured step session about a third went to command output (tests, git, lint), about a quarter to helper agents, and the rest to file reads and conversation, with only about an eighth for fixed instructions.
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
| Not set up yet | No project profile exists | `references/profile.md`, then come back |

Read the reference for your role in full before acting. Read `references/lean-mode.md` whenever the weekly usage is at or above 90%, or the user asks for lean mode.

## Rules for both roles

1. **Profile first.** Read the project profile (default `.claude/coordinator-limit-saver/profile.md`, or the path the project's `CLAUDE.md` names). It holds the language, signal words, labels, example personas, logs, commands, forbidden actions and keep-list. With no profile, set one up (`references/profile.md`) before anything else.
2. **State lives in the scratch root** (default `.claude/scratch/`, inside the project; suggest that the user keep it out of git, for example with a line in `.gitignore` or `.git/info/exclude`). Never in `/tmp` or a scratchpad that the system may wipe. If a step session's sandbox refuses writes there, it writes to the fallback notes folder named in its handoff.
3. **The user's words go verbatim** into answers, handoffs and logs, in quotes, with the date. Your paraphrase may follow, marked as yours.
4. **Signal words** come from the profile (defaults: `GO` to start a step, `APPROVED` to close it, `FIX` to reopen it). Nothing starts without the start word, unless the user has said in words to go ahead without it; record those words.
5. **Never push, merge, deploy, publish, delete a branch, or run anything irreversible** without the user's own word for that exact action, relayed verbatim. Approval of one action does not cover the next.
6. **Usage gates** (check with the client's usage readout before any new step and after every relay; in the desktop app that is the session-management `get_usage` tool):

   | Reading | Effect |
   |---|---|
   | Weekly < 80% | Normal work |
   | Weekly ≥ 80% | No ultracode or workflows |
   | Weekly ≥ 90% | Lean mode (`references/lean-mode.md`), no new steps |
   | Coordinator context ≥ 70% | Update the snapshot, then ask the user to run `/compact` |

   If no readout is available, ask the user for the weekly percentage once per day and write it in the snapshot.
7. **Command output to files.** Tests, builds, lint and long git output run with output redirected to a file; the chat gets a short summary (counts, first failure). Commands likely to exceed about two minutes run in the background. Never poll in a loop; wait for the completion notice.
8. **Helpers are expensive.** At most one or two helper agents per step, read-only for research, the cheapest suitable model for review. None in lean mode.
9. **Verify, don't trust reports.** Before telling the user a step is done, check git, CI or the server yourself.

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

Templates for each are in `templates/`: `profile.md`, `now.md`, `announcement.md`, `question.md`, `handoff.md`, `notes.md`, `report.md`.

## Companion plugins (optional)

The method works without them; with them it saves more.

- **A context-window saver** such as context-mode. When one is installed, large output (test runs, logs, big files, long diffs) goes through its tools instead of plain shell or file reads: for example its sandboxed execute tool that returns only what the code prints, and its search over indexed output. Use it above all in step sessions and in lean mode. It replaces rule 7's "output to a file" only where it keeps the raw output out of the context just as well.
- **A CLAUDE.md maintainer** such as claude-md-management. When one is installed, at the end of every step that changed the project's rules, conventions or commands, run its audit or revise skill on `CLAUDE.md` before the report, and list what it changed under the report's decisions.
- **If either is missing**, work exactly as described elsewhere in this skill. Do not suggest, request or run the installation of any plugin.

Use them only if they are already installed: check by the tools and skills your session lists, never by their names alone.

## Client support

The full method needs the **Claude desktop app** (Code tab): linked sessions that the coordinator starts and messages, a usage readout and worktrees.
Elsewhere use **plain mode**: one step at a time; the coordinator writes the handoff and tells the user to open a new session with `Read <path>/handoff.md and follow it`; the user carries questions and answers between the two chats by copy and paste, and the step session writes its report into `<step-id>/report.md` for the coordinator to read.

## References

- `references/coordinator.md`: the coordinator's twelve duties, the disk report, compacting, effort and ultracode, parallel steps.
- `references/step-session.md`: how a step session starts, asks, numbers decisions, tests, reports and stops.
- `references/lean-mode.md`: what changes near the weekly limit, for both roles.
- `references/profile.md`: setting up a project profile, with the setup questions and a complete example for a fictional project.
