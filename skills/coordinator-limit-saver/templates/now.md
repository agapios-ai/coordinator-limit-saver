# Coordinator snapshot (<date time, time zone>). Read THIS first; log.md is the history (tail only).

## Main and servers
- main = <commit> (<last decision number>). Next free decision: <#N>.
- <environment>: runs <commit>, <healthy | issue>.

## Usage and disk
- Weekly usage: <N%> at <time>; resets <date time>. Mode: <normal | lean>.
- Free disk: <N GB> (<N%> used). Worktree ≈ <N GB>. Sessions running: <N>. Scratch: <files, MB>. .claude/: <files, MB>.

## Steps in progress
| Step | Session | State | Notes |
|---|---|---|---|
| <id title> | <session id, worktree or branch> | <building / waiting for answer / delivered> | <handoff path; answers given; anything pending> |

Shared files: <file: steps, or "none">. Messages not delivered yet: <session: message, or "none">.
Merge order: <step A first, then B>. Merge, push and deploy only on the user's word.

## Being prepared
- <step id>: <asking | ready | waits for <step>>; <one line>; answers in <step-id>/answers.md; after <dependency>.

## Waiting on the user
- <one line each>

## Pointers
- Notes of closed steps: <step-id>/notes.md, ...
- Rules that apply this week: <one line each, only if not in the profile>
