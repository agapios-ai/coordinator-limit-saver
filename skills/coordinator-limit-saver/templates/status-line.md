# Status line

The first line of every message about a step session, always in the same form:

    🟡 **<status line name> · Step <id> «<title>»** → <state>

- The status line name comes from the profile (default: `CLS`, short for Coordinator Limit Saver) and is never translated. The first time it appears in a conversation, say once what it stands for. Everything else, including the word "Step" and the state, is translated into the profile's language for questions and reports. The states below are given in English only as a reference.
- On its own line, with nothing before it. One per message; when a question card holds questions of several steps, one line for each of those steps.
- Use only a state that is true now:

| State | When |
|---|---|
| starting | the step session was created but has not replied yet |
| started | the step session has given its first reply |
| asks <id>.<n> | a question waits for the user; the question card follows |
| answer sent | the user's answer went to the step session; work continues |
| delivered | the step session sent its report; the coordinator is checking it |
| checked | the coordinator confirmed the result in git, CI or the server; the card for approving it follows |
| closed | the user gave the approve word |
| stopped | the step is waiting or ended early; say why in the next line |

## Example

    🟡 **CLS · Step 4 «Loan reminders»** → delivered

    Members now get an e-mail two days before a loan ends.
    I am checking the branch and the tests. Nothing is needed from you yet.
