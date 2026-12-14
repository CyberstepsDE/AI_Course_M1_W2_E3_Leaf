---
name: decision
description: Saves a decision about how the shop or the assistant works, with its reason, in .ai/decisions/. Use when I type /decision, or when we agree on something that would surprise someone later without the reason.
---

The decision: $ARGUMENTS

1. **Check what exists.** Read `.ai/decisions/README.md`. If an earlier decision covers the same topic, tell me, and ask whether the new one replaces it.
2. **Ask what is missing.** A decision needs three things: the situation (Context), what we decided (Decision), and what follows from it (Consequences). Ask me one question at a time for any of them you do not know. Do not invent a reason.
3. **Show the draft.** Write the decision with the template below and show it to me. Wait for my yes.
4. **Save it.** Use the next free number: `.ai/decisions/NNNN-short-name.md`. Add one row to the table in `.ai/decisions/README.md`. If it replaces an older decision, set that one's status to "Replaced by NNNN".
5. **Update the rule.** If the decision changes what the assistant does, propose the one line in `AGENTS.md` that follows from it, with the decision number in brackets, and wait for my yes.
6. **Log it.** Add one line at the top of `CHANGELOG.md`.

## Decision template

```markdown
# NNNN: <The decision in a few words>

- Date: YYYY-MM-DD
- Status: Accepted

## Context
The situation and why a choice was needed.

## Decision
What we decided, in one or two sentences.

## Consequences
What follows from it, the good and the bad.
```
