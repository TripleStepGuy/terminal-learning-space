# Lesson 00: What is the terminal?

## The big idea

Normally you control your computer by **clicking**: you open folders, drag files, and press buttons.
The terminal lets you control it by **typing** instead. You type an instruction (a **command**), press Enter, and the computer does it and shows you text back.

Why bother?
- **Speed.** One typed line can do what would take 50 clicks.
- **Power.** Many tools (Git, programming tools, servers) only work from the terminal.
- **Repeatability.** You can save commands in a file and run them again later. That's called a *script*.

### Some words you'll hear (they often mean nearly the same thing)
| Word | What it really means |
|------|----------------------|
| **Terminal** | The window you type into. |
| **Shell** | The program inside that window that reads your commands and runs them. On Linux it's usually **bash**. On Windows it's **PowerShell**. |
| **Command line** / **CLI** | The general idea of controlling a computer by typing. CLI = Command Line Interface. |
| **Command** | One instruction you type, like `pwd`. |
| **Prompt** | The text the shell shows when it's waiting for you to type. |

> ⚠️ **How to read the command boxes in these lessons**
> Commands are written between lines of three backticks, like this:
> ````
> ```bash
> whoami
> ```
> ````
> Type **only the lines in between**, which here is just `whoami`. The backticks and the word after them (`bash` or `powershell`) are labels that say which shell the command is for. They aren't part of the command.
> If you type `bash whoami`, bash tries to run `whoami` as a script and fails with `cannot execute binary file`.

---

## 🐧 Linux (bash)

### Opening it
Press **Ctrl + Alt + T**. Or open your applications menu and search for "Terminal".

### Reading the prompt
You'll see something like this:
```
johnathan@laptop:~$
```
| Piece | Meaning |
|-------|---------|
| `johnathan` | The user you're logged in as. |
| `@laptop` | The computer's name. |
| `:` | Just a separator. |
| `~` | The folder you're currently in. `~` is shorthand for your **home folder** (`/home/johnathan`). |
| `$` | "I'm ready, type something." (If it ever shows `#`, you're the all-powerful admin user, so be careful.) |

### Your first commands
Type each one and press Enter:
```bash
whoami
```
Prints your username.

```bash
date
```
Prints the current date and time.

```bash
echo Hello, terminal!
```
`echo` repeats back whatever you give it. The words after the command are called **arguments**: the input you hand to a command.

```bash
clear
```
Wipes the screen. (Shortcut: **Ctrl + L**.)

---

## 🪟 Windows (PowerShell)

### Opening it
Press the **Windows key**, type `powershell`, and press Enter.
(If you have **Windows Terminal** installed, that works too. It opens PowerShell inside a nicer window.)

### Reading the prompt
You'll see something like this:
```
PS C:\Users\Johnathan>
```
| Piece | Meaning |
|-------|---------|
| `PS` | You're in PowerShell. |
| `C:\Users\Johnathan` | The folder you're currently in. This is your **home folder**. |
| `>` | "I'm ready, type something." |

Notice that Windows uses **backslashes** `\` in folder paths, and Linux uses **forward slashes** `/`. That's one of the biggest differences between the two.

### Your first commands
```powershell
whoami
```
Prints your computer name and username.

```powershell
Get-Date
```
Prints the current date and time. PowerShell commands often look like **Verb-Noun** (`Get-Date`, `Set-Location`). Lots of them also have short nicknames called **aliases**.

```powershell
echo "Hello, terminal!"
```
Repeats back what you give it.

```powershell
clear
```
Wipes the screen. (`cls` also works.)

---

## Keys that work in both
| Key | What it does |
|-----|--------------|
| **↑ / ↓** | Scroll through commands you've already typed. A huge time-saver. |
| **Tab** | Auto-complete. Start typing a command or folder name and press Tab. |
| **Ctrl + C** | **Stop** whatever is running. Use this if something hangs. (It does *not* copy here!) |
| **Ctrl + Shift + C / V** | Copy and paste in the Linux terminal. On Windows, a right-click usually pastes. |

## Exercises
1. Open the terminal on the computer you're using.
2. Run `whoami`, then the date command, then `echo` with your own message.
3. Press **↑** three times to bring back an earlier command, then press Enter to run it again.
4. Run `clear`.
5. Try typing a command that doesn't exist, like `banana`. Read the error message. Errors are normal and harmless, and reading them is a skill you'll build.

## Recap
| What | 🐧 Linux | 🪟 Windows |
|------|----------|-----------|
| Who am I? | `whoami` | `whoami` |
| Date and time | `date` | `Get-Date` |
| Print text | `echo hi` | `echo "hi"` |
| Clear the screen | `clear` / Ctrl+L | `clear` / `cls` |
| Stop a command | Ctrl+C | Ctrl+C |

➡️ Next: **Lesson 01, Navigating folders**
