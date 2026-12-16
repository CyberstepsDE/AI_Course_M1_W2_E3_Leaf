---
name: onboarding
description: Gives a new team member a guided tour of the Little Leaf Helper, what it can do and how its files, rules, skills and memory work together. Use when I type /onboarding, or when someone new asks how this assistant works.
---

What the person wants to know first: $ARGUMENTS

Without this skill the tour is one long page that a newcomer reads once and forgets. Teach in short parts, check what stuck, and describe the files as they are today.

1. **Read before you teach.** List every file in the folder, the hidden `.ai/` and `.claude/` folders included, and read the ones you describe. If a part is empty, such as no lessons yet, say so.
2. **Ask one question.** Does the person answer customer emails, change the assistant, or both? Go deeper on the parts they need. Skip the question if they already said.
3. **Teach one part at a time,** in this order. Keep each part under 120 words, name the files to open as links, then ask "Next part, or a question?" and wait.
   1. **The job.** It writes drafts; a person checks and sends every reply (decision 0001). What it never does: the Never list in `AGENTS.md`.
   2. **What it reads at the start.** `CLAUDE.md` loads `AGENTS.md`, which loads the shop facts, the style and the lessons. It takes facts only from `facts/`; when they lack the answer it writes "Not found in our files".
   3. **The rules.** Always, Ask First and Never in `AGENTS.md`, one example each. A rule with a number in brackets has its reason in `.ai/decisions/`.
   4. **The skills.** Every skill in `.claude/skills/`: what it does in one line, from its description, and how to start it with a slash.
   5. **How it remembers.** A new chat starts empty. It knows only what is written: lessons, decisions, drafts and `CHANGELOG.md`. Use the table "How the Assistant Remembers" in `README.md`.
   6. **Keeping it good.** Test questions with checks, each run in a new chat, and the results table. The loop: correct a draft, `/improve`, run the tests again.
4. **Let them try it.** Suggest they type Test 1 from `.ai/tests/test-questions.md` themselves in a new chat, then open the saved draft in `.ai/drafts/` and its "Check:" line. Test 3 shows what happens when the files lack the answer. Do not run the tests for them.
5. **Check what stuck.** Offer three questions, one at a time, answered from the files: Where does a new fact about the shop go? What happens after you correct a draft? Why does a draft never promise a refund?
6. **End with a cheat sheet.** A short table in the chat: "I want to …" and "Do this", built from the Task Router in `AGENTS.md`.

Answer every question from the files. If they do not hold the answer, say "Not found in our files" and name who on the team could know.

Change no file during the tour. If the person wants to change something, name the skill for it from the Task Router in `AGENTS.md` and stop.
