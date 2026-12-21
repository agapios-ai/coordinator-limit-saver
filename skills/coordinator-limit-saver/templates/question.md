# Question

## 1. From the step session to the coordinator (text)

QUESTION <step id>.<n> — <short title>

<One or two sentences: what has to be decided and why it matters now.>

Example: <persona 1> <does something>. <persona 2> <sees or gets something>. With A, <outcome>; with B, <outcome>.

A. <option> <recommended label, if this is the recommendation> <source label, if the source supports it>
B. <option>
C. <option, only if it is a real alternative>

<If the project uses a source label and the source says nothing: "The <source> is silent.">
While waiting I continue with: <work that does not depend on the answer, or "nothing; this blocks the step">.

## 2. From the coordinator to the user (question card)

Every question that waits goes on the same card, up to four. A question that depends on another's answer goes on the next card. Just before the card, write one status line in the chat for each step that asks.

For each question:

- Header: <step id>.<n>, at most 12 characters
- Question: <the step's name, if the card holds more than one step> <what has to be decided, in one sentence>. Example: <persona 1> <does something>, <persona 2> <sees or gets something>.
- Options: two to four, the recommended one first
  - Label: <option in one to five words> <recommended label>
  - Description: <what happens if the user picks it, in the terms of the example> <source label>
- No option for "something else" when the card already offers free text.

## 3. Asking for permission on a card

For the start word, the approve word, a push, a merge, a deploy, a release or anything that cannot be undone:

- One question for each action. Never put two actions in one option ("merge and push" is two questions).
- The question names the action exactly: what, from where, to where. For example: "Merge `step-4` (3 commits, tests passed) into main?"
- For a deploy, a release or anything that cannot be undone, the question also says what it affects and that it cannot be undone.
- Options: the action itself in full ("Yes, merge step-4 into main"), and "Not now". Add "Fix first" when approving a step.
- Actions that depend on each other (merge, then push) may stand on the same card, in order. If the user says no to one, do not do those that depend on it.
- Only a clear click on the action counts. A closed, skipped or unanswered card means no.
- If something changed after the click (new commits, a failed check, a different target), ask again. A change that the question itself announced, such as the rebase of the step that merges second, needs no new question if the checks pass.
- Record the text of the picked option verbatim, with the date, as the user's word.

## 4. When the client has no question card (one table per question)

**<step id>.<n> — <question in one sentence>**
<Example, one or two sentences.>

| | Option | What happens |
|---|---|---|
| **A** <recommended label> | <option> | <outcome in the example> <source label> |
| **B** | <option> | <outcome in the example> |

Reply with a letter for each question (for example `4.1 A, 5.2 B`), or in your own words.
