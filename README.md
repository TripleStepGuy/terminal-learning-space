# Terminal Learning Space

A self-paced course for learning the terminal (command line) from zero.
It works on both **Linux** (bash) and **Windows** (PowerShell), so you can learn on whichever computer you have.

## How to use this

1. Open `PROGRESS.md` to see where you left off.
2. Open the next lesson in `lessons/`.
3. Every lesson has a 🐧 **Linux** section and a 🪟 **Windows** section. Follow the one for the computer you're on.
4. Do the exercises in the `playground/` folder. Breaking things in there is fine.
5. Before you stop, tick off what you finished in `PROGRESS.md` and save it to GitHub (see "Switching computers" below).

Stuck? Open Claude Code in this folder and ask. It knows this is a learning repo and will coach you instead of just giving you the answer.

## Roadmap

| # | Lesson | Status |
|---|--------|--------|
| 00 | What is the terminal? Opening it and reading the prompt | ✅ written |
| 01 | Where am I? Navigating folders (`pwd`, `ls`, `cd`) | ✅ written |
| 02 | Making and removing files and folders | coming |
| 03 | Copying, moving, renaming | coming |
| 04 | Reading files and getting help | coming |
| 05 | Paths, wildcards, and shortcuts that save time | coming |
| 06 | Searching for files and for text inside them | coming |
| 07 | Pipes and redirection (connecting commands) | coming |
| 08 | Git basics: saving your work to GitHub from the terminal | coming |
| 09 | Permissions, admin rights, and installing software | coming |
| 10 | Your first script | coming |

New lessons are written as you reach them, so later ones can be adjusted to what you find easy or hard.

## Switching computers

You'll learn exactly what these commands mean in lesson 08. Until then, treat them as a recipe.

**When you sit down** (get the latest version from GitHub):
```
cd terminal-learning-space
git pull
```

**Before you leave** (save to GitHub):
```
git add .
git commit -m "Progress update"
git push
```

**First time on a new computer** (download the repo):
```
git clone https://github.com/TripleStepGuy/terminal-learning-space.git
```
On Windows, install [Git for Windows](https://git-scm.com/download/win) first.
