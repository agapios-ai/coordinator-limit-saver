# Handoff: <step id> «<title>»

Coordinator session: <id, or "the user, by copy and paste" in plain mode>. Start from the latest main (<commit>, <what it contains>).
<If lean mode: LEAN MODE: weekly usage <N%>, resets <date time>. No helpers; long commands in the background with output to a file; no polling; commit at every clean point. If the limit runs out, stop with a commit on your branch and write what remains in <absolute path>/notes.md.>

## The approved announcement (the user replied «<start word>», <date>)
<paste the announcement>

## 1. The user's words, verbatim
- <date> «<words>»
- Answers to the step's questions: see <absolute path>/answers.md, or list them here verbatim.

## 2. Code map and traps
- Full research: <absolute path>/research.md (read-only research at <commit>; line numbers may have moved).
- <file>: <what it does, what to change>
- Trap: <what went wrong before in this area; from <earlier step>/notes.md>

## 3. Questions to the user
- To the coordinator, up to four in one message if they do not depend on each other, in the question format, with the personas <names> and the labels.
- Stop and ask for: <list from the profile, plus anything specific to this step>.

## 4. First commit
- Decision log: next free number <#N>, consecutive, no gaps: the start word of this step with the words of §1.
- Plan: mark <step id> "in progress".

## 5. What to read first
Read each file on its own, with a line range, to its last line. If a result was cut, read the missing lines before you start.
- <rules files, in full>
- <earlier notes.md>

## 6. Safety rules
- No push, merge, deploy or publish without the user's word, relayed verbatim.
- <project-specific: production, releases, anything private, quiet hours>
- One full test suite at a time on this machine.
- In the scratch folder only small text files: notes, report, summaries. Never node_modules, .next, .venv, copies of the project or test files.

## 7. Other steps running now
- <step id «title», session, the files it owns; or "none">
- Shared files: <file: which part is yours; or "none">
- Merge order: <this step first | after <step>, then rebase on the new main>

## 8. When you finish
- Report in the fixed format as your last message, and to <absolute path>/report.md.
- Notes to <absolute path>/notes.md.
- If writes to the scratch root are refused, use the fallback folder: <absolute path>.
