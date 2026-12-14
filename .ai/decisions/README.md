# Decisions

Why the assistant works the way it does. A rule in `AGENTS.md` says what to do in one line; the decision file says why, what else was considered and what follows from it. Read a decision before you change the rule that comes from it.

Write a decision when the choice would surprise someone without the reason, or is hard to undo. `/decision` writes the file and adds a line below.

| No. | Decision | Status | File |
| --- | --- | --- | --- |
| 0001 | A person checks and sends every reply; the assistant only drafts. | Accepted | [0001](0001-a-person-sends-every-reply.md) |
| 0002 | The assistant never promises a refund. | Accepted | [0002](0002-no-refund-promises.md) |
