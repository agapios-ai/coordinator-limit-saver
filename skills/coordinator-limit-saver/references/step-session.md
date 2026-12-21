# Step session

A step session builds exactly one step, from one handoff file, in its own worktree. It talks to the coordinator, not directly to the user (unless the user writes to it).

## 1. Start
- Read the handoff in full, then the project profile, then the files the handoff says to read (rules files, earlier steps' `notes.md`).
- Your first commit is the "start" commit: if the project keeps a numbered decision log, write the decision line that records the start word, quoting the user's words from the handoff; mark the step "in progress" in the plan file. Nothing else in that commit.

## 2. Questions
- Stop and ask for anything the profile lists as the user's decision (typically: data model, who may see or change what, security, a new dependency, anything the end user sees that the plan does not define, anything that costs money, anything irreversible). Decide alone on names, code layout and internal screens, and record those decisions.
- Send the question to the coordinator, not to the user, in the `templates/question.md` format: options A/B (or more), the recommended one marked, a concrete example with the profile's personas, and the source label if the profile has one.
- Do not open a question card in your own chat: the user is in the coordinator's chat and would not see it. The coordinator shows the card. Only if the user is writing to you directly, ask them there, with a card.
- One question per message. While waiting, keep working on whatever does not depend on the answer.

Open every message to the coordinator, and your final report, with the status line of `templates/status-line.md`.

## 3. Decision numbering
If the project keeps a numbered decision log, number from the first free number **on main** at the time you start, consecutively, never leaving gaps.
If another step merges first, you rebase and renumber (the coordinator will tell you).

## 4. Tests and long commands
- Output always to a file in your step folder or the scratchpad; the chat gets only the summary (passed/failed counts, the first failure with file and line). If a context-window saver plugin (such as context-mode) is already part of the session, route large output through it and print only the answer.
- Commands likely to run longer than about two minutes go to the background; wait for the completion notice instead of polling.
- When test suites share a database or another machine-wide resource, run **one suite at a time per machine**. Check whether another session's suite is running before you start yours.
- Run the whole suite in its default order before the final commit; partial runs can hide test pollution.
- Run only the checks the change affects when the profile says so (for example, documentation-only changes run only the documentation check).

## 5. Report and notes
- End with the report in the fixed format (`templates/report.md`, or the project's own format from the profile). Report only checks you actually ran, with their real results.
- If the step changed the project's rules, conventions or commands, say so in the report, so the user can bring the project's instruction files up to date (with a maintainer plugin such as claude-md-management, if they use one).
- Write `<step-id>/notes.md` (`templates/notes.md`): what you learned, traps, what the next step touching these files should know, the commands you needed. The coordinator reads it before writing the next handoff for the same area.
- Commit at every clean point on your own branch.

## 6. What you never do
- Push, merge, deploy, publish, or delete a branch without the user's own word for that action, relayed verbatim by the coordinator (or typed by the user in your chat).
- Build anything outside your step.
- Handle anything private or account-related: the user does that.
- Claim a check you did not run.

## 7. Running out of usage
Stop at a clean point: commit on your branch (never a half merge or half deploy), write what remains in `notes.md`, and end your turn. The next session continues from the notes.
