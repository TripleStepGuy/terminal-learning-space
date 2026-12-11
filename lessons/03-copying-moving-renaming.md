# Lesson 03: Copying, moving, renaming

## Why it matters

Tidying files is one of the most common things people do. Copying a file before you change it keeps a safe backup. Moving lets you sort things into folders. Renaming fixes a typo or a bad name. In the terminal, you can do all of these to many files at once.

Two new terms first:
- The **source** is the thing you're copying or moving (where it comes *from*).
- The **destination** is where it ends up (where it goes *to*).

Both commands in this lesson are written the same way: **command, then source, then destination.**

---

## 🐧 Linux (bash)

### Copy: `cp`
```bash
cp notes.txt notes-backup.txt
```
**c**o**p**y. It makes a second file, `notes-backup.txt`, with the same contents as `notes.txt`. The original stays where it is.

```bash
cp notes.txt archive/            # copy INTO the archive folder (keeps the name notes.txt)
cp a.txt b.txt archive/          # copy several files into a folder (the folder goes LAST)
cp -r trip trip-backup           # copy a whole folder and everything in it
cp -i notes.txt archive/         # ask before overwriting a file that's already there
```
- `-r` means **r**ecursive, just like in `rm -r`. Without it, `cp` refuses to copy a folder and says `omitting directory`.
- `-i` means **i**nteractive: it asks before overwriting.

### Move: `mv`
```bash
mv notes.txt archive/
```
**m**o**v**e. The file leaves its old place and appears inside `archive`. There's no copy left behind.

```bash
mv a.txt b.txt archive/          # move several files into a folder
mv trip archive/                 # move a whole folder (no -r needed for mv)
mv -i notes.txt archive/         # ask before overwriting
```

### Rename: also `mv`
Linux has no separate rename command. Renaming is just "moving" a file to a new name in the same place:
```bash
mv draft.txt final.txt           # draft.txt is now called final.txt
mv old-folder new-folder         # works on folders too
```

---

## 🪟 Windows (PowerShell)

### Copy: `cp`
```powershell
cp notes.txt notes-backup.txt
```
It makes a second file, `notes-backup.txt`, with the same contents as `notes.txt`. The original stays where it is. (`cp` is an alias for `Copy-Item`. `copy` works too.)

```powershell
cp notes.txt archive             # copy INTO the archive folder (keeps the name notes.txt)
cp a.txt, b.txt archive          # copy several files into a folder (note the comma)
cp trip trip-backup -Recurse     # copy a whole folder and everything in it
```
⚠️ **Gotcha:** if you forget `-Recurse` when copying a folder, PowerShell doesn't complain. It quietly makes an **empty** copy of the folder, with nothing inside. Always add `-Recurse` for folders.

### Move: `mv`
```powershell
mv notes.txt archive
```
The file leaves its old place and appears inside `archive`. There's no copy left behind. (`mv` is an alias for `Move-Item`. `move` works too.)

```powershell
mv a.txt, b.txt archive          # move several files into a folder
mv trip archive                  # move a whole folder (no -Recurse needed for mv)
```

### Rename: `Rename-Item` (or `mv`)
```powershell
Rename-Item draft.txt final.txt  # draft.txt is now called final.txt
ren draft.txt final.txt          # ren is a short alias for Rename-Item
mv draft.txt final.txt           # also works, the same way as on Linux
```
With `Rename-Item`, the second argument is only the **new name**, not a path. It can rename things, but it can't move them to another folder.

---

## What each piece means

Take `cp -r trip trip-backup` (Linux) or `cp trip trip-backup -Recurse` (Windows):

| Piece | What it is | Meaning |
|-------|------------|---------|
| `cp` | the command | "copy" |
| `-r` / `-Recurse` | a flag | "the folder and everything inside it" |
| `trip` | first argument: the source | what to copy |
| `trip-backup` | second argument: the destination | where the copy goes |

### The one rule that explains `cp` and `mv`

Look at the **destination**:
- If it's a folder that **already exists**, the source goes **inside** it and keeps its name.
- If it **doesn't exist**, the source is given **that new name**.

So `mv notes.txt archive` moves the file into `archive` if that folder exists. If there's no `archive` folder, it renames `notes.txt` to a file called `archive`. Run `ls` first if you're not sure which will happen.

---

## ⚠️ Overwriting

If a file with the destination's name already exists:
- 🐧 `cp` and `mv` **replace it without asking**. The old file is gone for good. Add `-i` to make them ask first.
- 🪟 `cp` **replaces it without asking**. `mv` and `Rename-Item` stop with an error instead, which keeps your file safe.

---

## Exercises

Go to `playground` first and check with `pwd`. You'll set things up using what you learned in Lesson 02.

1. Make a folder called `office`. `cd` into it. Make empty files `report.txt` and `budget.txt`, and a folder called `archive`. Run `ls`.
2. Copy `report.txt` to a new file called `report-backup.txt`. Run `ls`: you should see both.
3. Rename `budget.txt` to `budget-2026.txt`. Run `ls`.
4. Move `report-backup.txt` into `archive`. Run `ls`, then `ls archive`, to see where it went.
5. Copy **both** `report.txt` and `budget-2026.txt` into `archive` with **one** command. Check with `ls archive`.
6. Copy the whole `archive` folder to a new folder called `archive-copy`. Check with `ls archive-copy` that the files came too. (Windows: try it **without** `-Recurse` first and look inside. What's missing? Then delete `archive-copy` and do it properly.)
7. Make a folder called `old`. Move the whole `archive-copy` folder into `old`. Prove it worked by running `ls old`.
8. Rename the folder `old` to `storage`.
9. Clean up: go up to `playground` and delete the whole `office` folder. Run `ls` to make sure only `README.md` is left.

## Recap
| What | 🐧 Linux | 🪟 Windows |
|------|----------|-----------|
| Copy a file | `cp source dest` | `cp source dest` (`Copy-Item`) |
| Copy several files into a folder | `cp a b folder/` | `cp a, b folder` |
| Copy a folder | `cp -r source dest` | `cp source dest -Recurse` |
| Move a file or folder | `mv source dest` | `mv source dest` (`Move-Item`) |
| Rename | `mv oldname newname` | `Rename-Item oldname newname` (`ren`) |
| Ask before overwriting | add `-i` | `mv` already refuses to overwrite |

➡️ Next: **Lesson 04, Reading files and getting help**
