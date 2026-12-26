# Git Bash Shortcuts & Commands

Useful keyboard shortcuts and commands for Git Bash on Windows.

## Terminal Navigation

| Action | Shortcut |
|---|---|
| Move to Line Start | `Ctrl + A` |
| Move to Line End | `Ctrl + E` |
| Move Back One Character | `Ctrl + B` |
| Move Forward One Character | `Ctrl + F` |
| Move Back One Word | `Alt + B` |
| Move Forward One Word | `Alt + F` |
| Clear Current Line | `Ctrl + U` |
| Delete to Line End | `Ctrl + K` |
| Delete Previous Word | `Ctrl + W` |
| Delete Previous Character | `Backspace` |
| Delete Next Character | `Ctrl + D` |
| Clear Terminal | `Ctrl + L` |
| Cancel Current Command | `Ctrl + C` |
| Suspend Current Process | `Ctrl + Z` |
| Search Command History | `Ctrl + R` |
| Previous Command | `Up Arrow` |
| Next Command | `Down Arrow` |
| Exit Terminal | `exit` |

## Directory Navigation

| Action | Command |
|---|---|
| Current Directory | `pwd` |
| List Files | `ls` |
| List Hidden Files | `ls -la` |
| Change Directory | `cd folder` |
| Go to Parent Directory | `cd ..` |
| Go to Home Directory | `cd ~` |
| Return to Previous Directory | `cd -` |
| Go to Root Directory | `cd /` |
| Create Directory | `mkdir folder` |
| Create Nested Directories | `mkdir -p parent/child` |

## File Operations

| Action | Command |
|---|---|
| Create Empty File | `touch file.txt` |
| Copy File | `cp source.txt destination.txt` |
| Copy Directory | `cp -r source destination` |
| Move File | `mv source.txt destination.txt` |
| Rename File | `mv old.txt new.txt` |
| Remove File | `rm file.txt` |
| Remove Empty Directory | `rmdir folder` |
| Display File Content | `cat file.txt` |
| Read File Page by Page | `less file.txt` |
| Find Text in File | `grep "text" file.txt` |
| Find Files by Name | `find . -name "*.py"` |

## Command History

| Action | Command / Shortcut |
|---|---|
| Show Command History | `history` |
| Search History | `Ctrl + R` |
| Previous Command | `!!` |
| Repeat Command by Number | `!number` |
| Clear History List | `history -c` |
| Run Previous Command with sudo | `sudo !!` |

## Git Commands

| Action | Command |
|---|---|
| Initialize Repository | `git init` |
| Clone Repository | `git clone URL` |
| Check Status | `git status` |
| Add All Changes | `git add .` |
| Add Specific File | `git add file.py` |
| Commit Changes | `git commit -m "message"` |
| View Commit History | `git log --oneline` |
| List Branches | `git branch` |
| Create Branch | `git branch branch-name` |
| Switch Branch | `git switch branch-name` |
| Create and Switch Branch | `git switch -c branch-name` |
| Pull Changes | `git pull` |
| Push Changes | `git push` |
| Fetch Changes | `git fetch` |
| Show Differences | `git diff` |
| Show Staged Differences | `git diff --staged` |
| Show Remotes | `git remote -v` |

## Environment & System

| Action | Command |
|---|---|
| Show Username | `whoami` |
| Show Current Shell | `echo "$SHELL"` |
| Show PATH | `echo "$PATH"` |
| Show Environment Variables | `env` |
| Set Environment Variable | `export NAME=value` |
| Unset Environment Variable | `unset NAME` |
| Show Command Location | `which python` |
| Check Command Type | `type python` |
| Show System Information | `uname -a` |
| Show Git Version | `git --version` |
| Show Bash Version | `bash --version` |

## Useful Bash Operators

| Operator | Purpose |
|---|---|
| `&&` | Run next command if previous succeeds |
| `||` | Run next command if previous fails |
| `;` | Run commands sequentially |
| `|` | Pipe output to another command |
| `>` | Redirect output (overwrite) |
| `>>` | Redirect output (append) |
| `<` | Redirect input |
| `2>` | Redirect errors |
| `&` | Run process in background |

## Useful References

- [Git Bash](https://gitforwindows.org/)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [Git Documentation](https://git-scm.com/doc)
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)

---

**Note:** Git Bash provides a Bash environment on Windows through Git for Windows. Some Linux commands and system utilities may not be available or may behave differently.
