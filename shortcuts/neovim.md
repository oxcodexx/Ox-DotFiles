# Neovim Keyboard Shortcuts

A quick reference for Neovim commands, motions, editing, navigation, buffers, windows, and search.

## Modes

| Action | Shortcut |
|---|---|
| Normal Mode | `Esc` |
| Insert Mode | `i` |
| Insert Before Cursor | `I` |
| Insert at Line End | `A` |
| Insert New Line Below | `o` |
| Insert New Line Above | `O` |
| Visual Mode | `v` |
| Visual Line Mode | `V` |
| Visual Block Mode | `Ctrl + V` |
| Command Mode | `:` |
| Replace Mode | `R` |

## Basic Navigation

| Action | Shortcut |
|---|---|
| Move Left | `h` |
| Move Down | `j` |
| Move Up | `k` |
| Move Right | `l` |
| Start of Line | `0` |
| First Non-Blank Character | `^` |
| End of Line | `$` |
| Next Word | `w` |
| Previous Word | `b` |
| End of Word | `e` |
| Beginning of File | `gg` |
| End of File | `G` |
| Go to Line | `:number` |
| Go to Matching Bracket | `%` |
| Half Page Down | `Ctrl + D` |
| Half Page Up | `Ctrl + U` |
| Full Page Down | `Ctrl + F` |
| Full Page Up | `Ctrl + B` |

## Editing

| Action | Shortcut |
|---|---|
| Delete Character | `x` |
| Delete Before Cursor | `X` |
| Delete Line | `dd` |
| Delete Word | `dw` |
| Delete to Line End | `D` |
| Change Word | `cw` |
| Change Line | `cc` |
| Replace Character | `r` |
| Replace Text | `R` |
| Undo | `u` |
| Redo | `Ctrl + R` |
| Repeat Last Change | `.` |
| Join Lines | `J` |
| Copy Line | `yy` |
| Paste After Cursor | `p` |
| Paste Before Cursor | `P` |
| Indent Line | `>>` |
| Unindent Line | `<<` |

## Visual Mode

| Action | Shortcut |
|---|---|
| Select Character | `v` |
| Select Whole Line | `V` |
| Select Block | `Ctrl + V` |
| Copy Selection | `y` |
| Delete Selection | `d` |
| Change Selection | `c` |
| Indent Selection | `>` |
| Unindent Selection | `<` |
| Exit Visual Mode | `Esc` |

## Search & Replace

| Action | Shortcut |
|---|---|
| Search Forward | `/pattern` |
| Search Backward | `?pattern` |
| Next Match | `n` |
| Previous Match | `N` |
| Search Word Under Cursor | `*` |
| Search Previous Word Under Cursor | `#` |
| Replace in Current Line | `:s/old/new/g` |
| Replace in Entire File | `:%s/old/new/g` |
| Replace with Confirmation | `:%s/old/new/gc` |
| Clear Search Highlight | `:nohlsearch` |

## Files & Buffers

| Action | Command |
|---|---|
| Open File | `:e file.txt` |
| Save File | `:w` |
| Save and Quit | `:wq` |
| Quit | `:q` |
| Force Quit | `:q!` |
| Save All Files | `:wa` |
| Quit All | `:qa` |
| Force Quit All | `:qa!` |
| List Buffers | `:ls` |
| Next Buffer | `:bnext` |
| Previous Buffer | `:bprevious` |
| Switch to Buffer | `:buffer number` |
| Delete Buffer | `:bdelete` |

## Windows & Splits

| Action | Command |
|---|---|
| Horizontal Split | `:split` |
| Vertical Split | `:vsplit` |
| Move to Left Window | `Ctrl + W`, `h` |
| Move to Right Window | `Ctrl + W`, `l` |
| Move to Upper Window | `Ctrl + W`, `k` |
| Move to Lower Window | `Ctrl + W`, `j` |
| Close Current Window | `:close` |
| Close Other Windows | `:only` |
| Equalize Window Sizes | `Ctrl + W`, `=` |
| Increase Window Height | `Ctrl + W`, `+` |
| Decrease Window Height | `Ctrl + W`, `-` |

## Tabs

| Action | Command |
|---|---|
| Open New Tab | `:tabnew` |
| Open File in New Tab | `:tabedit file.txt` |
| Next Tab | `gt` |
| Previous Tab | `gT` |
| Go to Tab 1 | `1gt` |
| Close Tab | `:tabclose` |
| List Tabs | `:tabs` |

## Useful Commands

| Action | Command |
|---|---|
| Enable Line Numbers | `:set number` |
| Disable Line Numbers | `:set nonumber` |
| Enable Relative Numbers | `:set relativenumber` |
| Enable Syntax Highlighting | `:syntax on` |
| Show Current File Path | `:echo expand('%:p')` |
| Check Neovim Version | `:version` |
| Open Configuration | `:e $MYVIMRC` |
| Reload Configuration | `:source $MYVIMRC` |
| Open Help | `:help topic` |
| Open Neovim Help | `:help nvim` |

## Useful References

- [Neovim Documentation](https://neovim.io/doc/)
- [Neovim User Manual](https://neovim.io/doc/user/)
- [Vim Cheat Sheet](https://vim.rtorr.com/)

---

**Note:** Most commands listed here work in both Vim and Neovim. Some features may depend on your configuration or installed plugins.
