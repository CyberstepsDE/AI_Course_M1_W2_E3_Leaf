# Little Leaf Helper

Demo files for the lesson "Building a Reusable Assistant": a small assistant for Little Leaf Tea, an invented online tea shop. Claude reads these files when you open this folder in the Code tab of the Claude app.

## What Is in This Folder

- `CLAUDE.md`: the assistant's role, rules and pointers to the other files.
- `facts/`: the shop's facts (returns, shipping, teas).
- `style/how-we-write.md`: how replies should sound.
- `.claude/skills/draft-reply/SKILL.md`: the skill you start with `/draft-reply`.
- `assistant-changelog.md`: one entry for each change to the assistant.

The `.claude` folder is hidden by default. In File Explorer on Windows, turn on View, Show, Hidden items. In Finder on a Mac, press Cmd+Shift+. (period).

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

You should see `CLAUDE.md`, `facts`, `style`, `.claude` and the other files.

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

You should see `CLAUDE.md`, `facts`, `style`, `.claude` and the other files.

## Step 3: Open It in Claude

1. In the Claude app, open the Code tab.
2. Choose the folder `AI_Course_M1_W2_E3_Leaf` in your Documents folder.
3. Choose Manual mode (Claude asks before it changes a file) and start a new chat.
4. Ask: `Which files have you read, and what are my rules?` The answer should name the shop files and the rules.

## Getting Updates Later

If the files change on GitHub, go into the folder (as in step 2) and run:

```
git pull
```
