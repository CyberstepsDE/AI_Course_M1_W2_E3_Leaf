---
name: draft-reply
description: Writes a first draft reply to a customer email and saves it in .ai/drafts/. Use when I type /draft-reply with an email, or ask for a reply to a customer.
---

The customer email is: $ARGUMENTS

1. **Find the facts.** Look up every fact the reply needs in the shop files you loaded at the start. If a fact is not there, do not guess: write "Not found in our files" above the draft, as `AGENTS.md` says.
2. **Check the lessons.** Read `.ai/lessons.md` and follow every lesson that fits this email.
3. **Write the draft.** Follow the rules in `AGENTS.md` and the style in `style/how-we-write.md`.
4. **Name your sources.** After the draft, add one line that starts with "Check:" and names the file for each fact you used.
5. **Save it.** Save the draft and the "Check:" line in `.ai/drafts/YYYY-MM-DD-short-topic.md`, with today's date and a two or three word topic. Do not add a `CHANGELOG.md` line for a draft.
6. **Show it.** Show me the draft and the file name.
