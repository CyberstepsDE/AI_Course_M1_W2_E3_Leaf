---
name: improve
description: Fixes the assistant after a bad answer, one change at a time, and saves the lesson. Use when I type /improve and describe what went wrong.
---

What went wrong: $ARGUMENTS

1. **Find the cause.** Read the answer that went wrong (from this chat or the file in `.ai/drafts/`) and say in one sentence why it happened: a missing rule, an unclear fact, or a rule the assistant did not follow.
2. **Find the one file.** Name the single file that should hold the fix: `AGENTS.md` for a rule that applies to every email, a file in `facts/` for a fact, `style/how-we-write.md` for tone. If the rule comes from a decision in `.ai/decisions/`, read that decision first. Never copy a rule into a second file.
3. **Propose the smallest change.** Show the old text and the new text. Change one thing only. If the fix is a fact about the shop, ask me for it: never invent a fact.
4. **Wait for my yes.** Change nothing before it. If I say no, ask what I would change instead.
5. **Apply it.** Change the file.
6. **Save the lesson.** Create `.ai/lessons/short-name.md` from the template below, and add its line at the top of the list in `.ai/lessons.md`. If a lesson on the same topic exists, update it instead.
7. **Log it.** Add one line at the top of `CHANGELOG.md`: the date, the file you changed, what changed and why.
8. **Say how to re-test.** Tell me which test questions in `.ai/tests/test-questions.md` to run again, each in a new chat.

## Lesson template

```markdown
# <The rule in one sentence>

Date: YYYY-MM-DD
Source: <the test question or the email that went wrong>

## What happened
Two or three sentences: the question, the wrong answer, why it was wrong.

## Rule
What the assistant does from now on: "When X, do Y" or "Never Z".

## What changed
The file and the line that now holds the rule.
```
