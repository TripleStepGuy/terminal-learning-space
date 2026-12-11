# Lesson 02: Making and removing files and folders

## Why it matters

So far you've only looked around. Now you'll start changing things. Making folders and files from the terminal is quicker than right-clicking, and it's how scripts set things up later on.

Deleting from the terminal is also quick, and it's **permanent**: there's no Recycle Bin or Trash to get things back from. So this lesson also covers how to delete carefully.

**Do every exercise inside `playground/`.** It's a safe place to make a mess.

---

## 🐧 Linux (bash)

### Make a folder: `mkdir`
```bash
mkdir notes
```
**m**a**k**e **dir**ectory. It creates a folder called `notes` inside the folder you're in.

```bash
mkdir notes old-stuff       # make two folders at once (each name is a separate argument)
mkdir -p projects/2026/jan  # make a folder AND any missing folders above it
```
- `-p` stands for **p**arents. Without it, `mkdir projects/2026/jan` fails if `projects` doesn't exist yet. With it, every missing folder along the path gets made.

### Make an empty file: `touch`
```bash
touch todo.txt
```
`touch` makes a new, empty file. (If the file already exists, it just updates its "last changed" time and doesn't harm the contents.)

```bash
touch a.txt b.txt c.txt     # make three files at once
touch notes/idea.txt        # make a file inside another folder
```

### Delete a file: `rm`
```bash
rm todo.txt
```
**r**e**m**ove. The file is deleted at once, with no "are you sure?" question.

```bash
rm -i todo.txt    # -i = interactive: asks "remove todo.txt?" first. Type y and press Enter to confirm.
```

### Delete a folder
```bash
rmdir old-stuff   # only works if the folder is EMPTY
rm -r notes       # deletes the folder AND everything inside it
```
- `rmdir` = **r**e**m**ove **dir**ectory. It's the safe one: it refuses if there's anything inside.
- `-r` stands for **r**ecursive, which means "this folder, everything in it, everything in *those*, and so on, all the way down."

---

## 🪟 Windows (PowerShell)

### Make a folder: `mkdir`
```powershell
mkdir notes
```
This makes a folder called `notes` inside the folder you're in. PowerShell prints a little table showing what it made.

```powershell
mkdir notes, old-stuff        # make two folders at once (note the comma)
mkdir projects\2026\jan       # makes any missing folders along the way automatically
```
PowerShell's `mkdir` already creates missing parent folders. You don't need an extra flag like Linux's `-p`.

(`mkdir` is a shortcut for `New-Item -ItemType Directory`.)

### Make an empty file: `New-Item`
```powershell
New-Item todo.txt
```
This makes a new, empty file. Windows has no `touch` command, so this is the usual way.

```powershell
ni todo.txt                   # ni is a short alias for New-Item
New-Item a.txt, b.txt, c.txt  # make three files at once
New-Item notes\idea.txt       # make a file inside another folder
```
If the file already exists, `New-Item` stops with an error instead of overwriting it. That protects you.

### Delete a file: `rm`
```powershell
rm todo.txt
```
The file is deleted at once. (`rm` is an alias for `Remove-Item`. `del` works too.)

```powershell
rm todo.txt -Confirm          # asks "Are you sure?" first. Type Y and press Enter to confirm.
```

### Delete a folder
```powershell
rm old-stuff                  # empty folder: deleted straight away
rm notes                      # folder with things in it: PowerShell ASKS before deleting
rm notes -Recurse             # deletes the folder and everything inside, no question
```
- `-Recurse` means "this folder, everything in it, everything in *those*, and so on, all the way down."

---

## What each piece means

Take `mkdir -p projects/2026/jan` (Linux) or `mkdir projects\2026\jan` (Windows):

| Piece | What it is | Meaning |
|-------|------------|---------|
| `mkdir` | the command | "make a folder" |
| `-p` | a flag (Linux only) | "also make any missing parent folders" |
| `projects/2026/jan` | the argument | a relative path: the folder to make, starting from where you are |

Take `rm -r notes` (Linux) or `rm notes -Recurse` (Windows):

| Piece | What it is | Meaning |
|-------|------------|---------|
| `rm` | the command | "remove" |
| `-r` / `-Recurse` | a flag | "and everything inside it" |
| `notes` | the argument | what to delete |

---

## ⚠️ Deleting safely

1. Run `pwd` first, so you know where you're standing.
2. Run `ls` on the thing you're about to delete, so you see what's inside.
3. Press **Tab** to finish names instead of typing them. If Tab fills in the name, the thing exists and the spelling is right.
4. Never delete with `-r` / `-Recurse` from your home folder or the top of the drive unless you're completely sure.

---

## Exercises

First, go to `playground`: `cd` into `terminal-learning-space`, then `cd playground`. Check with `pwd`.

1. Make a folder called `practice`. Run `ls` to see it.
2. `cd` into `practice`. Make three empty files called `one.txt`, `two.txt` and `three.txt` with **one** command. Run `ls`.
3. Still inside `practice`, make the folders `trip/day1/photos` (Linux) or `trip\day1\photos` (Windows) with **one** command. Then `cd` down into `photos` and run `pwd` to prove it exists.
4. Go back up to `practice` in one command. (Hint: `..` twice, joined with a separator.)
5. Delete `two.txt`, using the version that asks you to confirm first.
6. Try to delete the `trip` folder **without** `-r` / `-Recurse`. What does the terminal say or ask? (On Windows, answer **N** for "No" if it asks.)
7. Now delete `trip` with `-r` / `-Recurse`. Run `ls` to check it's gone.
8. Go up to `playground` and delete the whole `practice` folder. Run `ls` to make sure `playground` holds only `README.md` again.

## Recap
| What | 🐧 Linux | 🪟 Windows |
|------|----------|-----------|
| Make a folder | `mkdir name` | `mkdir name` |
| Make nested folders | `mkdir -p a/b/c` | `mkdir a\b\c` |
| Make an empty file | `touch name` | `New-Item name` (`ni`) |
| Delete a file | `rm name` | `rm name` (`Remove-Item`) |
| Delete, asking first | `rm -i name` | `rm name -Confirm` |
| Delete an empty folder | `rmdir name` | `rm name` |
| Delete a folder and its contents | `rm -r name` | `rm name -Recurse` |

➡️ Next: **Lesson 03, Copying, moving, renaming**
