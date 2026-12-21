# Lean mode

Lean mode stretches what is left of the weekly limit until it resets.

## When
- On its own when weekly usage reaches **90%**, until the reset.
- Earlier whenever the user asks for it.

The coordinator states lean mode explicitly, with the current percentage and the reset time, in every message it sends to a step session and at the top of every handoff written while it lasts.

## Step session
- No new parallel helpers.
- No polling or repeated checks; wait for completion notices.
- Long commands in the background, output to a file, only the summary in the chat; through a context-window saver plugin if one is already part of the session.
- Only the checks the change affects (documentation only → only the documentation check).
- Short reports: three or four lines, plus the fixed report at the very end.
- Commit at every clean point.
- If the limit runs out: stop at a clean point (commit on the branch; never a half merge or half deploy) and write in `notes.md` what remains.

## Coordinator
- No new steps, and no research for coming ones; only finishing the ones that run, and only with the user's word.
- No large parallel runs (already off from 80%).
- Do not forward messages that need no answer.
- Keep the status line and the question cards; they cost almost nothing. Under the status line, one or two lines are enough.
- Keep your own messages short; update `now.md` before the limit runs out so the next session can pick up.

End of lean-mode.md
