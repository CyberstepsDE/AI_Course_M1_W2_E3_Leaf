# Little Leaf Helper

An example assistant for the lesson "Building a Reusable Assistant": it drafts replies to customer emails for Little Leaf Tea, an invented online tea shop. Download it, open the folder in the Code tab of the Claude app, and the assistant is ready: Claude reads its rules and files at the start of every chat.

## What Is in This Folder

- `CLAUDE.md`: one line, `@AGENTS.md`. Claude Code reads `CLAUDE.md`; this line makes it load `AGENTS.md`.
- `AGENTS.md`: the assistant's job, its rules (Always, Ask First, Never), which file to read for which task, and where it saves what.
- `facts/`: the shop's facts (about the shop, returns, shipping, teas).
- `style/how-we-write.md`: how replies sound.
- `CHANGELOG.md`: one line for every change to the assistant: when, what and why.
- `.claude/skills/`: five skills, each started with a slash:
  - `/draft-reply`: writes a draft reply to a customer email and saves it.
  - `/improve`: fixes the assistant after a bad answer, one change at a time, and saves the lesson.
  - `/decision`: saves a decision and its reason.
  - `/grill-me`: asks you questions, one at a time, until an idea is clear.
  - `/onboarding`: a guided tour of the assistant for someone new.
- `.ai/`: the assistant's memory:
  - `lessons.md` and `lessons/`: what it learned from mistakes, loaded at every start;
  - `decisions/`: why it works the way it does;
  - `tests/`: test questions with checks, and a table for the results;
  - `drafts/`: the drafts it wrote.

The `.claude` and `.ai` folders are hidden by default. In File Explorer on Windows, turn on View, Show, Hidden items. In Finder on a Mac, press Cmd+Shift+. (period).

## How the Assistant Remembers

A new chat starts with an empty memory. What the assistant knows next time is only what is written in the files:

| Something happened | The skill writes | Next chat |
| --- | --- | --- |
| You corrected a draft | a lesson in `.ai/lessons/` and a line in `.ai/lessons.md` | loads the lesson at the start |
| You decided something | a decision in `.ai/decisions/` | reads it before the rule changes |
| A file changed | a line in `CHANGELOG.md` | shows what changed and why |

## Step 1: Install Git

Git is a free program that downloads a repository (a project folder stored on GitHub) to your computer and keeps it up to date.

### Windows

1. Open https://git-scm.com/install/windows and click the link to download the latest version of Git for Windows.
2. Run the downloaded file and click Next on every screen. The default options are fine.
3. Open PowerShell (press the Windows key, type `PowerShell`, press Enter) and check that Git works:

```
git --version
```

You should see a line that starts with `git version`. If PowerShell says it does not know `git`, close it, open it again and repeat the command.

### Mac

1. Open Terminal (press Cmd+Space, type `Terminal`, press Enter).
2. Install Apple's command line tools, which include Git:

```
xcode-select --install
```

3. A window opens. Click Install and wait until it finishes. If Terminal says the tools are already installed, Git is already there.
4. Check that Git works:

```
git --version
```

You should see a line that starts with `git version`.

## Step 2: Download This Repository

Type these commands one at a time and press Enter after each one.

### Windows (PowerShell)

Go to your Documents folder:

```
cd $HOME\Documents
```

Download the repository:

```
git clone https://github.com/CyberstepsDE/AI_Course_M1_W2_E3_Leaf.git
```

Go into the new folder and list its files, hidden ones included:

```
cd AI_Course_M1_W2_E3_Leaf
dir -Force
```

You should see `AGENTS.md`, `CLAUDE.md`, `facts`, `style`, `.ai`, `.claude` and the other files.

### Mac (Terminal)

Go to your Documents folder:

```
cd ~/Documents
```

Download the repository:

```
git clone https://github.com/CyberstepsDE/AI_Course_M1_W2_E3_Leaf.git
```

Go into the new folder and list its files, hidden ones included:

```
cd AI_Course_M1_W2_E3_Leaf
ls -a
```

You should see `AGENTS.md`, `CLAUDE.md`, `facts`, `style`, `.ai`, `.claude` and the other files.

## Step 3: Open It in Claude

1. In the Claude app, open the Code tab.
2. Choose the folder `AI_Course_M1_W2_E3_Leaf` in your Documents folder.
3. Choose Manual mode (Claude asks before it changes a file) and start a new chat.
4. Ask: `Which files have you read, and what are your rules?` The answer should name the shop files and the rules from `AGENTS.md`.
5. Try the main skill: type `/draft-reply` followed by a customer email, for example the first test in `.ai/tests/test-questions.md`.

## Getting Updates Later

If the files change on GitHub, go into the folder (as in step 2) and run:

```
git pull
```
