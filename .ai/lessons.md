# Lessons

What the assistant learned from its mistakes. `AGENTS.md` loads this file at the start of every chat, so each lesson applies from the next chat on.

`/improve` writes each lesson in its own file, `.ai/lessons/<short-name>.md`, and adds one line here. If a lesson on the same topic exists, it updates that lesson instead of adding a second one. Each line has the form:

- YYYY-MM-DD [Short name](lessons/short-name.md): the rule in one sentence.

## Lessons

- 2026-12-16 [Ask for a missing order number](lessons/ask-for-order-number.md): when a return or refund needs an order number that the email does not give, ask for it in the draft and never guess it.
