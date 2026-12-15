# Security overview

This page answers the questions a security team asks before it approves Hastekey. It is for security reviewers and risk assessors.

**Applies to:** Hastekey 1.0.5
**Last checked:** December 15, 2026

## At a glance

| Question | Answer |
|---|---|
| What is it? | A text expander: a desktop program that replaces abbreviations with saved text |
| Who makes it? | Routrix Technologies LLC, Fargo, North Dakota, USA |
| What rights does it need? | Those of the signed-in user. No administrator rights |
| Services, drivers or scheduled tasks? | None |
| Does it listen for connections? | No |
| Where does it connect? | Four addresses. See [Network requirements](network.md) |
| Telemetry, analytics or advertising? | None |
| Does it need an account? | No. A Routrix account is optional, to keep track of a license |
| Where are snippets stored? | On the computer, in the user's profile, as plain text |
| Does it read keystrokes? | Yes, in every program. See [Keyboard access](#keyboard-access) |
| Does it update itself? | Only when a person chooses Update now, then Restart now. It installs only a file signed by Routrix Technologies LLC that matches our signed license answer. Your IT team can turn update offers off |
| Is it open source? | No |
| Certifications, such as SOC 2 or ISO 27001? | None |
| Independent audit or penetration test? | None |
| Contact | support@routrix.tech |

## How it works

```mermaid
flowchart LR
    K[Keyboard] --> H[hastekey.exe]
    S[Snippets in the user's profile] --> H
    H -->|Typed text| P[The program in use]
    H -->|License check, HTTPS| L[license.routrix.tech]
    H -->|Only when the server can't be reached, NTP| T[time.cloudflare.com]
    H -->|Only when a person chooses Send, HTTPS| F[feedback.routrix.tech]
    F --> G[Public GitHub issue]
```

1. Hastekey compares recent keystrokes with the user's abbreviations.
2. When one matches, it erases the abbreviation and types the saved text in the program in use.
3. Snippets can also press keys, pause, or paste a link or picture.

## Keyboard access

A text expander has to see every key to find an abbreviation. This is what Hastekey does with that access.

| Topic | Detail |
|---|---|
| What it reads | Key presses and mouse button presses in programs with the same rights as Hastekey |
| How | The Windows low-level hooks `WH_KEYBOARD_LL` and `WH_MOUSE_LL` |
| What it keeps | The last 32 characters, in memory |
| When that is cleared | On Enter, Space, a mouse click, a switch to another window, Esc, arrow keys, keyboard shortcuts, and when the user pauses Hastekey |
| What reaches the disk | Nothing that was typed |
| What reaches the network | Nothing that was typed |
| How it types | The Windows function `SendInput` |

A second watcher (Windows Raw Input) counts key presses, so Hastekey notices when Windows has dropped its hook. It doesn't look at which key was pressed.

Windows doesn't let Hastekey see or type into programs that run as administrator, unless Hastekey also runs as administrator.

**Why security software may flag it.** Keyloggers use the same Windows functions. Detection tools often judge a program by the functions it uses, so a text expander can look suspicious.

## What runs on the computer

| Item | Detail |
|---|---|
| Process | `hastekey.exe`, in `%LOCALAPPDATA%\Programs\Hastekey`. One copy runs for each Windows session |
| Start at sign-in | Optional. A value named `Hastekey` under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| Installer | Made with Inno Setup. It runs `taskkill.exe` to close Hastekey before it replaces or removes it |
| Programs Hastekey opens | The default browser for links, the default text viewer for the license texts, and File Explorer for the data folder |
| Libraries | Hastekey loads Windows libraries from System32 only, so a planted DLL beside the program isn't picked up |

Every file and registry value is listed in [Files, registry and data](data.md).

## Data

The [Routrix Privacy Policy](https://routrix.tech/privacy/) is the document that applies. This table sums up the parts that concern the app.

| Data | Where it is | Encrypted at rest | Who receives it | How long it's kept |
|---|---|---|---|---|
| Typed characters | Memory of `hastekey.exe` | No | Nobody | Until cleared, as described above |
| Snippets and settings | The user's profile | No, plain text | Nobody | Until the user deletes them |
| License key | The user's profile | No, plain text | Nobody. Only a hash of it is sent | Until the user removes it |
| One-way computer ids for a license | Routrix license server, on Cloudflare | Yes, by Cloudflare | Routrix, Cloudflare | While the license exists. A freed computer is kept 90 days |
| One-way computer ids for a trial | Routrix license server, on Cloudflare | Yes, by Cloudflare | Routrix, Cloudflare | 2 years after we last heard from the computer |
| Scrambled IP address from a license check | Routrix license server, on Cloudflare | Yes, by Cloudflare | Routrix, Cloudflare | 90 days |
| Feedback and bug reports | Public GitHub issues | No, public | Anyone | Until we're asked to remove them |
| Technical logs of requests to our services, which can include the IP address | Cloudflare | Yes, by Cloudflare | Routrix, Cloudflare | Up to 7 days |
| A report that GitHub couldn't take yet | Routrix feedback relay, on Cloudflare | Yes, by Cloudflare | Routrix, Cloudflare | Until it's posted, 72 hours at most |
| Scrambled IP address from a feedback report | Routrix feedback relay, on Cloudflare | Yes, by Cloudflare | Routrix, Cloudflare | At most one day |

We treat the computer ids as personal data.

## Companies involved

| Company | What it does | What it gets |
|---|---|---|
| Cloudflare | Runs our license server, feedback relay and website. Also runs the public time server | The requests described above, and the IP address they come from |
| GitHub | Hosts the public issues | The reports people choose to send |

## Risks that remain

| Risk | What you can do |
|---|---|
| Snippets and the license key are plain text files. Any program that runs as the user can read them | Tell people not to store passwords in snippets. Use disk encryption |
| The data folder is in the roaming profile, so it may be copied to a server or backup | Include `%APPDATA%\Hastekey` in your data handling rules |
| An imported snippet can press keys, including Win+R | Hastekey shows a review screen and keeps such snippets turned off until the user turns them on. Tell people to import only files they trust |
| Bug reports are public. The relay removes email addresses, phone numbers and obvious secrets, but can't catch everything | Turn feedback off with the [`DisableFeedback` policy](deploy.md#policy-values) |
| The license check can't be turned off | Allow `license.routrix.tech`. The request has no names, typed text or snippets |
| The time request isn't encrypted | Block UDP 123 to `time.cloudflare.com` if you need to. Hastekey works without it |
| A snippet with a long pause types into whichever window is in front when the pause ends | Tell people to keep pauses short |

## Report a security problem

Don't open a public issue. Follow the [security policy](../../SECURITY.md).

## Related pages

- [Network requirements](network.md)
- [Files, registry and data](data.md)
- [Deploy and manage](deploy.md)
