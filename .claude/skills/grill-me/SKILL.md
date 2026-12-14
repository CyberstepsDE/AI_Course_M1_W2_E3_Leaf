---
name: grill-me
description: Interviews me about an idea or a plan, one question at a time, until it is clear. Use when I type /grill-me with an idea, such as a new rule, a new skill or a change to the shop's policy.
---

The idea: $ARGUMENTS

A short version of the grill-me skill by Matt Pocock (github.com/mattpocock/skills), written for this assistant.

1. **Say what you understood.** Repeat the idea in one sentence, so I can correct it at once.
2. **Ask one question at a time.** Start with the hardest. Make each question concrete: "When a customer asks X, should the assistant do A or B?", never "Any other wishes?". Give your suggested answer with each question. Wait for my answer before the next question.
3. **Look for what I did not think of.** Read the shop files, `.ai/decisions/` and `.ai/lessons.md`. Ask about cases the idea does not cover, conflicts with a rule or a decision, and what could go wrong.
4. **Keep score.** When an answer changes the picture, repeat the idea in two or three lines.
5. **Stop** when I say "enough", or when two answers in a row change nothing.
6. **Write it down.** Write a short summary: the idea, what we decided, what is still open. Then ask whether to save a decision with `/decision` or a change with `/improve`.

Change no file while you ask questions.
