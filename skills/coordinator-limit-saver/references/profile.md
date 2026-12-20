# Project profile

The profile holds everything project-specific, so the skill itself stays generic. Both roles read it first.

- Default path: `.claude/coordinator-limit-saver/profile.md` in the project. A different path is fine if the project's `CLAUDE.md` names it.
- Keep it short (one or two screens). Details belong in the project's own docs; the profile points at them.
- It may be private (kept out of git) or committed; the user decides.

## Setting one up

With no profile, ask the user these questions **one at a time** (each with a short example and a recommended default), then fill `templates/profile.md` and show it for approval:

1. **Language and tone.** Which language do you want for questions, reports and docs? (Default: the language the user writes in; code and commits in English.)
2. **Signal words.** Which words start, approve and reopen a step? (Default: `GO`, `APPROVED`, `FIX`.)
3. **Plan and decision log.** Where is the step plan, and is there a numbered decision log? (Default: `docs/PLAN.md` with a step table; `docs/DECISIONS.md` numbered without gaps.)
4. **Example personas.** Two or three named people from the product's world for examples in questions (an admin, a staff member, an end user).
5. **Commands and limits.** How to run the tests, the quick checks, the generators; what must never be run by an agent (deploys, releases, production secrets); quiet hours for servers.
6. **Housekeeping.** Typical worktree size, standing permission to archive finished sessions (yes/no), and the keep-list of sessions never to archive.

Optional: a **source label**. If the user follows an external spec, consultant or client brief, questions mark the option that source supports (for example "(per the spec)") or say the source is silent.

## Example: a fictional project

```markdown
# coordinator-limit-saver profile: Shelfwise (library lending app)

## Language
- Questions, reports, docs: English. Code, names, commits: English.

## Signal words
- Start: GO · Approve: APPROVED · Reopen: FIX

## Labels
- Recommended option: "(Recommended)"
- Source label: "(per the library board brief)" or "The brief is silent"

## Personas for examples
- Ana, head librarian (admin)
- Ben, desk staff at the Riverside branch
- Chloe, a member who borrows e-books

## Plan and logs
- Plan: docs/PLAN.md, table in section 4; one row per step.
- Decisions: docs/DECISIONS.md, numbered, consecutive, no gaps (a test checks this).
- Scratch root: .claude/scratch/ (in .git/info/exclude)
- Fallback notes folder: ~/shelfwise-notes/

## Commands
- Full tests: make test (about 12 min; background, output to file)
- Quick docs check: make docs-check (docs-only changes run only this)
- After API changes: make openapi
- Never by an agent: make deploy-prod, reading .env.production, app store releases

## Rules
- The user decides: data model, permissions, new dependencies, anything a member sees that the plan does not define, anything that costs money or cannot be undone.
- No deploys between 01:00 and 06:00 server time.
- One test suite at a time on this machine (shared database).

## Housekeeping
- Worktree size: about 6 GB.
- Standing cleanup permission: yes (merged + pushed + clean + not on keep-list).
- Keep-list: the "mobile beta" session.
```
