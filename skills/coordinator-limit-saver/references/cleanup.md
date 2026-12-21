# Freeing disk space, with permission

For the coordinator. Nothing is ever deleted, archived or moved without the user's explicit permission for that exact list.

## When
- After every closed step.
- When free space is low, or the check in `references/starting.md` finds a folder over its limit.

If there is nothing worth freeing, say so in one line and show no list.

## 1. Check each candidate first

| Check | If it fails |
|---|---|
| All its commits are in main | Not a candidate. Say which commits exist only there. |
| No uncommitted changes | Not a candidate. Say which files. |
| Its session is not working and not waiting for an answer | Not a candidate. |
| Files outside git (ignored or untracked) that exist only there | List them by name. They are lost for good unless they are moved first. |
| It is not on the profile's keep-list | Not a candidate. |

Check it yourself, with git and the session list, not from a report. If main has not been pushed to its remote, say so clearly: the only copy of that work is on this machine.

If a check cannot be done, treat it as failed.

## 2. Prefer the gentlest way

1. **Archive the session.** It can be opened again. In the desktop app archiving also takes its worktree away, and files that git ignores (results, a local database) can be lost for good with it, so the checks above come first.
2. **Move** old scratch out of `.claude/`, to a folder the user names.
3. **Delete**, only when the first two do not help. First what can be rebuilt (dependencies, build output, test copies).

## 3. Show the list

| # | Name | Size | What I suggest | Lost for good | What stays |
|---|---|---|---|---|---|
| 1 | <step or folder> | <N GB> | <archive, move or delete> | <files, or "nothing"> | <commits in main, notes, the conversation> |

## 4. Ask, then do only that

- Ask with a question card (`templates/question.md`), several choices allowed, one option per item with its size. With more than three items, group them, and name each item in the list above the card. The safe choice, "Nothing now", is always there.
- A click on the card is the permission, for the items it names and nothing else. An unanswered or unclear reply means no.
- Check each approved item again just before you act. If anything changed, leave it and say so.
- Act only on the approved items, one by one, by exact path, never with a pattern.
- Then report: what was done, how much space came back, what was left and why. Write the list and the user's words in `log.md`.

Permission for one list never covers the next one.

End of cleanup.md
