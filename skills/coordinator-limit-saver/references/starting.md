# Preparing and starting steps

For the coordinator. Read it before you prepare, start or run steps side by side.

## 1. Prepare ahead

While steps are being built, get the next ones ready, so that when their turn comes they can start almost at once.

- Look at the next two or three steps of the plan that are not blocked by an open decision.
- For each: draft the announcement, find what the plan leaves open, and ask the user those questions **now**, not when the step starts. Write the answers in `<step-id>/answers.md`.
- Draft the handoff as far as the answers allow, and mark the step in `now.md`: `asking`, `ready` or `waits for <step>`.
- Preparing is not starting. A ready step still needs the start word, typed or picked on the card.
- Just before a prepared step starts, bring its handoff up to date: the current main commit, files that changed since, new `notes.md`. If an answer no longer fits, ask again and say why.
- In lean mode prepare only with what you already know: no research helpers.

## 2. Check before every start

Three readings. The whole check ends in under a minute; if a reading takes longer, stop it and report it as "too large to measure quickly", which counts as over the limit.

1. **Free disk space** on the disk that holds the worktrees.
2. **File count and size of the scratch root.** Stop counting at the limit plus one; the exact number above it does not matter.
3. **The same for the project's `.claude/` folder**, without its `worktrees` folder.

Limits, unless the profile says otherwise: **5,000 files** or **500 MB**, for each of the two folders.

Over a limit: warn the user with the numbers and the largest subfolders, and start nothing until the user says how to go on. `references/cleanup.md` says what you may offer.

**Why it matters.** The desktop app copies the git-ignored contents of `.claude/` into every new worktree. In one real project a scratch folder inside `.claude/` had grown to 900,000 files (22 GB); two step sessions stayed at "starting" for about 20 minutes. The default scratch root, `.limit-saver/scratch/`, is not copied, unless the project has a `.worktreeinclude` file that matches it. So:

- the scratch root never lives inside `.claude/`;
- if a profile still points there, tell the user and offer to move it.

## 3. Start one at a time

Start the next session only after the previous one has really begun: the app no longer shows it as starting, **and** it has given its first reply. In the desktop app, `get_session` gives the state, but not whether the session has replied; `list_events` shows its replies and tool calls. After that they all work at the same time.

To find out, look once a minute, at most three times. This is the only exception to the rule against repeated checks.

## 4. If a session stays at "starting" for more than 3 minutes

- Do not start another session.
- Do not create the same step again: when the first one gets going, the step would be built twice.
- Find the cause in the app's own log. On a Mac: `~/Library/Logs/Claude/main.log`, lines with `worktree-copy`, `worktreeOverlay` or `start-timing`. A large `checkout_wait` means that the session is waiting for files to be copied.
- Tell the user the cause in one or two lines, and what they can do. Then wait.
- Never end a process of the app without the user's permission for that exact process.

## 5. Messages to a session that is still starting

They may not arrive. Write the message in `now.md` as "not delivered", send it again once the session has begun, and only then mark it as sent.

## 6. Many steps at the same time

There is no fixed limit on how many sessions run together. Two conditions:

**They do not step on each other.** Compare the file lists of the announcements before each start.
- Separate files: run them together.
- One or two shared files: run them together only if the shared part is small, each handoff names it, and the merge order is decided.
- The same area, or one step needs the result of the other: run them one after the other.

Every handoff names the other running steps, the shared files and which step merges first. When a new step starts while others run, tell the running sessions about it if they share files with it. Only **one full test suite at a time** runs on the machine; the others wait their turn.

**The machine can take it.** Before each start, tell the user in one line how many sessions run, how much disk each takes (measured on the existing worktrees, not guessed) and how much is free. Recommend **not** opening another one, and say which step to wait for, when any of these is true:
- after the new worktree, less free disk would remain than one more worktree needs, or less than the margin in the profile;
- memory is nearly full, or the processor has been fully busy for minutes;
- the last start took more than 3 minutes;
- full test suites are already queuing.

It is a recommendation: the user decides. Use the waiting time to prepare the next steps (section 1).

End of starting.md
