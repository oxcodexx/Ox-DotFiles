# PowerShell Shortcuts & Commands

Useful keyboard shortcuts and commands for Windows PowerShell and PowerShell 7.

## Command Line Editing

| Action | Shortcut |
|---|---|
| Move to Line Start | `Home` |
| Move to Line End | `End` |
| Move Back One Character | `Left Arrow` |
| Move Forward One Character | `Right Arrow` |
| Move Back One Word | `Ctrl + Left` |
| Move Forward One Word | `Ctrl + Right` |
| Delete Previous Character | `Backspace` |
| Delete Next Character | `Delete` |
| Delete Previous Word | `Ctrl + Backspace` |
| Delete to Line End | `Ctrl + End` |
| Clear Current Line | `Esc` |
| Select All Input | `Ctrl + A` |
| Cancel Current Command | `Ctrl + C` |

## Command History

| Action | Shortcut |
|---|---|
| Previous Command | `Up Arrow` |
| Next Command | `Down Arrow` |
| Search History Backward | `Ctrl + R` |
| Search History Forward | `Ctrl + S` |
| Open PSReadLine History Search | `F7` |
| Clear Screen | `Ctrl + L` |

## Useful PowerShell Commands

| Action | Command |
|---|---|
| Show Current Directory | `Get-Location` |
| List Files | `Get-ChildItem` |
| Change Directory | `Set-Location` |
| Create Directory | `New-Item -ItemType Directory` |
| Create File | `New-Item -ItemType File` |
| Copy Files | `Copy-Item` |
| Move Files | `Move-Item` |
| Rename Files | `Rename-Item` |
| Remove Files | `Remove-Item` |
| Read File | `Get-Content` |
| Write to File | `Set-Content` |
| Append to File | `Add-Content` |
| Search Text | `Select-String` |
| Find Command | `Get-Command` |
| Get Command Help | `Get-Help` |
| Show Running Processes | `Get-Process` |
| Show Services | `Get-Service` |
| Show Environment Variables | `Get-ChildItem Env:` |
| Clear Terminal | `Clear-Host` |
| Show PowerShell Version | `$PSVersionTable` |

## Pipeline & Objects

| Action | Command |
|---|---|
| Filter Objects | `Where-Object` |
| Select Properties | `Select-Object` |
| Sort Objects | `Sort-Object` |
| Group Objects | `Group-Object` |
| Measure Objects | `Measure-Object` |
| Format as Table | `Format-Table` |
| Format as List | `Format-List` |
| Export to CSV | `Export-Csv` |
| Import CSV | `Import-Csv` |
| Convert to JSON | `ConvertTo-Json` |
| Convert from JSON | `ConvertFrom-Json` |

## PowerShell Profiles

| Action | Command |
|---|---|
| Show Profile Path | `$PROFILE` |
| Open Profile in Notepad | `notepad $PROFILE` |
| Check Profile Exists | `Test-Path $PROFILE` |
| Create Profile Directory | `New-Item -ItemType Directory -Force (Split-Path $PROFILE)` |
| Create Profile File | `New-Item -ItemType File -Force $PROFILE` |
| Reload Profile | `. $PROFILE` |

## Execution & Scripts

| Action | Command |
|---|---|
| Run Script | `.\script.ps1` |
| Run Command | `powershell -Command "Get-Location"` |
| Check Execution Policy | `Get-ExecutionPolicy` |
| List Available Policies | `Get-ExecutionPolicy -List` |
| Stop Current Script | `Ctrl + C` |
| Exit PowerShell | `exit` |

## Useful References

- [Microsoft PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [PowerShell 7 Documentation](https://learn.microsoft.com/en-us/powershell/scripting/overview)
- [PSReadLine Documentation](https://learn.microsoft.com/en-us/powershell/module/psreadline/)

---

**Note:** Some editing shortcuts depend on the PSReadLine version and configured editing mode. PowerShell commands are generally case-insensitive.
