# coordinator-limit-saver profile: <project name>

## Language
- Questions, reports, docs: <language>. Code, names, commits: <language>.

## Signal words
- Start: <GO> · Approve: <APPROVED> · Reopen: <FIX>

## Labels
- Recommended option: "<(Recommended)>"
- Source label (optional): "<(per the spec)>" or "<The spec is silent>"
- Status line name: "<CLS>"

## Personas for examples
- <Name>, <role: admin>
- <Name>, <role: staff>
- <Name>, <role: end user>

## Plan and logs
- Plan: <path and section of the step table>
- Decisions: <path>, <numbered without gaps | not numbered | none>
- Scratch root: <.limit-saver/scratch/> (never inside .claude/)
- Fallback notes folder: <absolute path outside the repo, for sandboxed step sessions>

## Commands
- Full tests: <command> (<duration>; background, output to file)
- Quick checks: <command> (<when it is enough>)
- Generators: <command> (<when to run>)
- CI: <after each finished piece of work: list them | every step | only on request | none>
- Always left to the user: <production deploys, releases, anything private or account-related, ...>

## Rules
- The user decides: <list>
- Claude decides alone and records: <names, code layout, internal screens>
- <server quiet hours, shared resources, other rules>

## Housekeeping
- Worktree size: <about N GB>. Keep free: <N GB>
- Folder limits before a start: <5,000> files or <500 MB>, for the scratch root and for .claude/
- Keep-list: <sessions never suggested for cleanup>
