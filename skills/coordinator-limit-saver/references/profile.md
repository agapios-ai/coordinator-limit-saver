# Project profile

The profile holds everything project-specific, so the skill itself stays generic. Both roles read it first.

- Default path: `.limit-saver/profile.md` in the project. A different path is fine if the project's own instructions name it.
- Keep it short (one or two screens). Details belong in the project's own docs; the profile points at them.
- The scratch root it names must not be inside `.claude/` (see `references/starting.md`).
- It may be private (kept out of git) or committed; the user decides.

## Creating one

With no profile, ask the user these questions, up to four on the same question card (`templates/question.md`), each with a short example and a recommended default; ask for names, paths and other free text in plain sentences, then fill `templates/profile.md` and show it for approval:

1. **Language and tone.** Which language do you want for questions, reports and docs? (Default: the language the user writes in; code and commits in English.)
2. **Signal words.** Which words start, approve and reopen a step? (Default: `GO`, `APPROVED`, `FIX`.)
3. **Plan and decision log.** Where is the step plan, and is there a numbered decision log? (Default: `docs/PLAN.md` with a step table; `docs/DECISIONS.md` numbered without gaps.)
4. **Example personas.** Two or three named people from the product's world for examples in questions (an admin, a staff member, an end user).
5. **Checks and limits.** How the project runs its tests, quick checks and generators; what is always left to the user (releases, deploys to production, anything private or account-related); quiet hours for servers.
6. **Housekeeping.** Typical worktree size, the free space to keep, and the keep-list of sessions never to suggest for cleanup. (Nothing is deleted, archived or moved without the user's permission for the exact list.) Folder limits: 5,000 files or 500 MB, unless the user wants others.
7. **CI**, only if the project is on GitHub (or a similar host) and has CI: should it run after each finished piece of work, at every step, or only on request? (Default: after each finished piece of work; local checks run at every step anyway.)

Optional: a **status line name**. The name that opens every message about a step session (default: `CLS`, short for Coordinator Limit Saver).

Optional: a **source label**. If the user follows an external spec, consultant or client brief, questions mark the option that source supports (for example "(per the spec)") or say the source is silent.

## Example: a fictional project

    # coordinator-limit-saver profile: Shelfwise (library lending app)

    ## Language
    - Questions, reports, docs: English. Code, names, commits: English.

    ## Signal words
    - Start: GO · Approve: APPROVED · Reopen: FIX

    ## Labels
    - Recommended option: "(Recommended)"
    - Source label: "(per the library board brief)" or "The brief is silent"
    - Status line name: "CLS"

    ## Personas for examples
    - Ana, head librarian (admin)
    - Ben, desk staff at the Riverside branch
    - Chloe, a member who borrows e-books

    ## Plan and logs
    - Plan: docs/PLAN.md, table in section 4; one row per step.
    - Decisions: docs/DECISIONS.md, numbered, consecutive, no gaps (a test checks this).
    - Scratch root: .limit-saver/scratch/ (kept out of git by the user)
    - Fallback notes folder: a folder outside the repository, chosen by the user

    ## Checks
    - Full test suite: about 12 minutes; in the background, output to a file.
    - Docs-only changes: only the quick docs check.
    - After API changes: regenerate the API client.
    - CI: after each finished piece of work (reminders, then e-books, then reports).
    - Always left to the user: production deploys, app store releases, anything private or account-related.

    ## Rules
    - The user decides: data model, who may see or change what, new dependencies, anything a member sees that the plan does not define, anything that costs money or cannot be undone.
    - No deploys between 01:00 and 06:00 server time.
    - One test suite at a time on this machine (shared database).

    ## Housekeeping
    - Worktree size: about 6 GB. Keep free: 20 GB.
    - Folder limits: 5,000 files or 500 MB.
    - Keep-list: the "mobile beta" session.

End of profile.md
