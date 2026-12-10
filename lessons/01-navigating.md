# Lesson 01: Where am I? Navigating folders

## The big idea

Your files live in folders inside folders, like a tree. (In the terminal, folders are also called **directories**. It's the same thing.)
The terminal is always "standing" in exactly one folder, called your **current directory** or **working directory**. Commands act on that folder unless you say otherwise.

So you need to know three things:
1. **Where am I?**
2. **What's here?**
3. **How do I go somewhere else?**

---

## 🐧 Linux (bash)

### 1. Where am I? `pwd`
```bash
pwd
```
**p**rint **w**orking **d**irectory. Output: `/home/johnathan`

That's a **path**, the address of a folder. Read it left to right:
- `/` is the **root**, the very top of the whole tree. Everything lives under it.
- `home` is a folder inside root.
- `johnathan` is a folder inside `home`.

### 2. What's here? `ls`
```bash
ls
```
**l**i**s**t. It shows what's in the current folder.

Commands can take **flags** (also called **options**). Flags are extra switches that start with `-` and change how the command behaves:
```bash
ls -l       # long format: size, date, permissions
ls -a       # all: also show hidden files (their names start with a dot, like .bashrc)
ls -la      # combine both flags
ls lessons  # list a different folder (here "lessons" is an argument)
```
Anything after a `#` is a **comment**. The shell ignores it, so it's only for humans to read.

### 3. Go somewhere: `cd`
```bash
cd terminal-learning-space   # go into a folder
cd lessons                   # go one deeper
cd ..                        # go UP one level (.. means "the parent folder")
cd ~                         # go home (just "cd" on its own does the same)
cd -                         # go back to the folder you were just in
cd /                         # go to the root of the whole system
```
**c**hange **d**irectory.

---

## 🪟 Windows (PowerShell)

### 1. Where am I? `pwd`
```powershell
pwd
```
Output: `C:\Users\Johnathan`
- `C:` is the **drive** (your main hard drive). It plays the role of the top of the tree.
- `Users` is a folder on that drive, and `Johnathan` is a folder inside `Users`.

(`pwd` is an alias. The full PowerShell name is `Get-Location`.)

### 2. What's here? `ls`
```powershell
ls
```
In PowerShell `ls` is an alias for `Get-ChildItem`. `dir` works too. You'll see a table with `Mode`, `LastWriteTime`, `Length` (size), and `Name`. An entry with a `d` in the Mode column is a folder.

```powershell
ls -Force     # also show hidden files
ls lessons    # list a different folder
```
PowerShell flags are whole words (`-Force`) rather than single letters. That's another big difference from Linux.

### 3. Go somewhere: `cd`
```powershell
cd terminal-learning-space
cd lessons
cd ..          # up one level
cd ~           # go home
cd -           # go back to the previous folder (PowerShell 7+)
cd C:\         # go to the top of the C: drive
```
(`cd` is an alias for `Set-Location`.)

---

## Absolute vs. relative paths (works in both)
- An **absolute path** starts from the top: `/home/johnathan/terminal-learning-space` or `C:\Users\Johnathan\terminal-learning-space`. It works from anywhere.
- A **relative path** starts from where you're standing right now: `lessons` or `../playground`. It's shorter, but it depends on your current folder.

Special shortcuts:
| Symbol | Meaning |
|--------|---------|
| `.` | The folder I'm in right now |
| `..` | The folder above me (the parent) |
| `~` | My home folder |

## Exercises
Use the commands for your computer. Use **Tab** to auto-complete folder names!
1. Open the terminal and run `pwd`. Where does the terminal start?
2. `cd` into `terminal-learning-space`, then run `ls`. Do you see `lessons`, `playground`, and `README.md`?
3. Go into `lessons`, then get to `playground` **in one command** using `..`. (Hint: up one level, then down into playground.)
4. Run `pwd` to confirm you're in playground.
5. Show the hidden files in `terminal-learning-space`. You should spot a hidden folder called `.git`. That's where Git keeps its records.
6. Go to the very top of the system (`/` or `C:\`), look around with `ls`, then get home in one short command.

## Recap
| What | 🐧 Linux | 🪟 Windows |
|------|----------|-----------|
| Where am I? | `pwd` | `pwd` (`Get-Location`) |
| What's here? | `ls` | `ls` / `dir` (`Get-ChildItem`) |
| Show hidden files | `ls -a` | `ls -Force` |
| Detailed list | `ls -l` | `ls` (already detailed) |
| Go into a folder | `cd name` | `cd name` |
| Go up one level | `cd ..` | `cd ..` |
| Go home | `cd` or `cd ~` | `cd ~` |
| Folder separator | `/` | `\` |

➡️ Next: **Lesson 02, Making and removing files and folders**
