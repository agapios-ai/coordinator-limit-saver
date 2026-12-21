# coordinator-limit-saver

**Build big projects in small, coordinated Claude Code sessions: one lean coordinator chat, one fresh session per step.**
~15× more work per unit of your usage limit.

coordinator-limit-saver is a Claude Code plugin with one skill. It turns a long project into a sequence of small steps:

- a **coordinator** chat that talks to you, announces each step, asks you questions one at a time, writes a handoff file, and closes the step. It never writes code, so its context stays small;
- one **fresh step session** per step, started from that handoff file, which builds the step, asks through the coordinator, and ends with a fixed-format report and a notes file.

Unlike tools that save usage inside a single chat, it splits the work across a lean coordinator chat and one fresh linked session per step, joined by handoff files and a per-step approval.

State lives in small files (a one-screen snapshot, handoffs, verbatim answers, per-step notes), not in a chat that grows forever. A new or compacted session reads the files and is back in a few lines.

## How it fits together

```text
                     you
                    ▲   │   answers · GO · APPROVED / FIX
                    │   ▼   (kept verbatim)
      ┌──────────────────────────────┐      .limit-saver/scratch/
      │       coordinator chat       │ <──>   coord/now.md   one-screen snapshot
      │   plans · asks · verifies    │        coord/log.md   history
      │         never codes          │
      └──────────────────────────────┘
           │                    ▲
           │ handoff.md         │ report + notes.md
           ▼                    │
      ┌──────────────────────────────┐
      │      fresh step session      │      one new session per step
      │     builds one step only     │
      │  test output → file, only a  │
      │     summary enters chat      │
      └──────────────────────────────┘
```

## What it does for you

- **Usage gates.** Checks usage before each step: no ultracode or workflows above 80% of the weekly limit, lean mode and no new steps from 90%, and asks you to `/compact` the coordinator above 70% context.
- **Lean mode.** Near the limit: no helper agents, no polling, long commands in the background with only a summary in the chat, short reports, commits at every clean point, and a clean stop if the limit runs out.
- **Command output to files.** Test and build output never floods the context; only counts and the first failure come back.
- **Questions one at a time**, with a concrete example from your product's world and the recommended option marked.
- **Your words verbatim.** Answers and approvals are recorded exactly as you wrote them; nothing is pushed, merged, deployed or published without your word for that action.
- **Disk report.** Checks free space before new worktrees and tells you which finished steps look safe to archive or remove (merged, pushed, clean, not on your keep-list). It never deletes or archives anything itself; you decide.
- **Effort.** Step sessions start at high, go to xhigh for security, irreversible migrations, money or after a serious review finding, and drop to medium for docs-only steps.
- **Notes per step.** Each step leaves lessons and traps for the next step that touches the same files.

## Requirements

- Claude Code. The full method uses the **Claude desktop app** (Code tab) for linked sessions the coordinator can start and message, a usage readout and worktrees.
- Elsewhere (terminal, IDE) it runs in **plain mode**: one step at a time, and you carry questions and answers between the two chats by copy and paste.

## Install

This plugin contains only Markdown instructions and templates: it runs no code, sends no data and fetches nothing.

From Claude's plugin directory: [Coordinator Limit Saver](https://claude.ai/plugins/id/f3e1d918-0205-4eeb-8aab-542880e6d874%40anthropic-plugin-directory), then **Add**.

Or in Claude Code:

```
/plugin marketplace add agapios-ai/coordinator-limit-saver
/plugin install coordinator-limit-saver@coordinator-limit-saver
```

From a local clone, use its path instead: `/plugin marketplace add /path/to/coordinator-limit-saver`.

## Works best with

- **[context-mode](https://github.com/mksglu/context-mode)** by Mert Koseoglu, Elastic License 2.0.
- **[claude-md-management](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-md-management)** by Anthropic, Apache License 2.0.

The skill uses them if they are already installed; it never installs anything.

## Quick start

1. In your project, open a chat and say: *"Use coordinator-limit-saver. Set up the project profile."* The skill asks six short questions (language, signal words, plan and decision log, example personas, commands, housekeeping) and writes `.limit-saver/profile.md`.
2. Say: *"Announce the next step."* The coordinator reads the plan and sends an announcement: what, files, what is not included, what you will test, effort.
3. Answer its questions one at a time, then reply with your start word (default `GO`).
4. The coordinator writes `.limit-saver/scratch/<step>/handoff.md` and starts a fresh step session (or, in plain mode, gives you one line to paste into a new session).
5. The step session builds, asks through the coordinator when it must, and ends with a report and `notes.md`.
6. The coordinator checks the result in git or CI, and waits for your approve word (default `APPROVED`) or `FIX`.

## Example flow

```
You:          Announce the next step.
Coordinator:  STEP 4 — Overdue reminders
              WHAT IT DOES   Emails members two days before a loan is due ...
              NOT INCLUDED   SMS reminders (step 7)
              EFFORT         high
              Reply GO to begin.
Coordinator:  QUESTION 4.1 — Who gets the reminder for a family card?
              Example: Chloe borrows on her family card; her father pays ...
              A. The card holder (Recommended)
              B. The borrower
You:          A
You:          GO
Coordinator:  Handoff written; step session "step-4" started at high effort.
  ... later ...
Coordinator:  Step 4 delivered. CI green on its branch. Reply APPROVED or FIX.
You:          APPROVED, merge and push.
```

## Files

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   single-plugin marketplace
skills/coordinator-limit-saver/SKILL.md       the skill: roles, rules, file layout
skills/coordinator-limit-saver/references/    coordinator, step session, lean mode, profile setup
skills/coordinator-limit-saver/templates/     profile, snapshot, announcement, question, handoff, notes, report
```

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
