# Files, registry and data

This page lists every file and registry value Hastekey creates. It is for administrators and security reviewers.

**Applies to:** Hastekey 1.0.5
**Last checked:** December 15, 2026

## Program files

| Path | What it is | Created by |
|---|---|---|
| `%LOCALAPPDATA%\Programs\Hastekey` | The program, the license agreement, third-party notices and the uninstaller | The installer |
| Start menu entry **Hastekey** | A shortcut | The installer |
| Desktop shortcut | A shortcut, if chosen | The installer |

## Files in `%APPDATA%\Hastekey`

This folder is in the roaming profile.

| File | What it holds | Created when |
|---|---|---|
| `snippets.json` | The snippets, as plain text | Snippets are saved |
| `snippets.json.bak` | A copy of the snippets | The first save of each session |
| `snippets.json.broken` | A copy of a snippet file Hastekey couldn't read | Such a file is found |
| `snippets.seal` | Hashes of the snippets that can press keys, wait, or paste. No readable text | Snippets are saved |
| `settings.txt`, `theme.txt`, `theme-mode.txt`, `display.txt`, `timing.txt`, `tray.txt`, `hotkey.txt`, `show_hotkey.txt`, `updates.txt`, `hints.txt`, `effects.txt` | Settings, and which tips and update notices were shown | A setting changes or a tip is shown |
| `license.txt` | The license key, as plain text | A key is activated |
| `state.dat` | The signed answer from the license server and its times, encoded | The license server is first asked |
| `trial.dat` | When the trial started | The trial starts |
| `feedback-draft.json` | A feedback report that wasn't sent | Someone writes a report without sending it |
| `panic-notice-seen` | Which crash the user was already asked about | After a crash |
| `hastekey.log`, `window.log` | Event and window-size logs. At most 64 KB each, plus one older copy with the ending `.1` | Hastekey runs |
| `crash.log`, `native-crash.log` | Crash logs. At most 256 KB and 64 KB, plus one older copy with the ending `.1` | Hastekey crashes |

The logs never hold snippets or typed text.

## Files in other folders

| Path | What it holds | Created when |
|---|---|---|
| `%LOCALAPPDATA%\Hastekey\state-<tag>.dat` | A second copy of `state.dat` | With `state.dat` |
| `%LOCALAPPDATA%\Hastekey\machine.id` | A random computer id | Only if the Windows MachineGuid can't be read |
| `%TEMP%\Hastekey` | The user guide and license texts, for viewing | Someone opens them from Hastekey |
| `%LOCALAPPDATA%\Hastekey\updates` | Hastekey 1.0.4 and later: a downloaded installer (`HastekeySetup-<version>.exe`), a partial download while it runs (`.part`), the installer's `install.log` and `tries.txt` (how often the install was tried). The folder is removed once the new version runs | Someone chooses **Update now** |

## Registry

| Key | Value | What it holds | Created when |
|---|---|---|---|
| `HKCU\Software\Hastekey` | `State-<tag>` | A third copy of `state.dat` | With `state.dat` |
| `HKCU\Software\Hastekey` | `Trial-<tag>` | When the trial started | The trial starts |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | `Hastekey` | The command that starts Hastekey at sign-in, with `--background` | **Start Hastekey when I sign in** is on |

Hastekey reads, and never writes, the values under `Software\Policies\Routrix\Hastekey` and the Windows MachineGuid under `HKLM\SOFTWARE\Microsoft\Cryptography`. The installer adds the usual entry to the Windows list of installed apps.

## What an uninstall removes

| Item | Removed |
|---|---|
| The program, its shortcuts and the sign-in value | Yes |
| `%APPDATA%\Hastekey` | Only if the person answers **Yes** to **Also delete your snippets and settings?** |
| `%LOCALAPPDATA%\Hastekey` and `HKCU\Software\Hastekey` | No. Delete them by hand if you want them gone |

The license server keeps its record of the trial. [Security overview](security.md#data) says for how long.

## Related pages

- [Security overview](security.md)
- [Privacy Policy](https://routrix.tech/privacy/)
