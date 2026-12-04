# Privacy

The [Routrix Privacy Policy](https://routrix.tech/privacy/) covers Hastekey, and it is the document that applies. This page sums up what the app sends, and lists what a feedback report contains.

## What Hastekey never sends

Hastekey watches what you type, in every program, only to notice your abbreviations. It keeps the last 32 characters in memory, never writes them to disk and never sends them anywhere. Your snippets stay in files on your computer.

## When Hastekey goes online

| What | When | What is sent |
|---|---|---|
| The trial and the license, to `license.routrix.tech` | On the first start, when you activate or remove a key, about every 12 hours, and when the computer wakes, signs in or reconnects if a check is due | The product, the Hastekey version, a hash of your key (not the key), one-way ids for the computer and a one-time number. Never your name, your computer's name, what you type or your snippets |
| The time, from `time.cloudflare.com` | Only when the license server can't be reached | A standard time request |
| Feedback and bug reports, to `feedback.routrix.tech` | Only when you choose **Send** | The report described below |

The license check can't be turned off, because it is how the trial and the license work. Its answer also says whether a newer version is out. Hastekey has no analytics, no tracking and no ads.

## Feedback and privacy

When you choose to send feedback or a bug report, Hastekey sends it over HTTPS to our feedback relay, a small service we run on Cloudflare. The relay posts it as a public issue on [Hastekey's GitHub page](https://github.com/Routrix-Technologies-LLC/HasteKey/issues), where we track work on Hastekey, and doesn't keep a copy. Feedback is never sent in the background or without you pressing Send.

### What a report contains

A report contains exactly these fields. **See what is sent** shows the complete report before you send it.

| Field | What it is | When it is sent |
|---|---|---|
| App name, version, build | Hastekey, its version number and its build code | Always |
| Windows version and architecture | For example "Windows 10.0.26200 x64" (x64 or arm64) | Always |
| Display language | Your language setting, for example en-US. It helps us reproduce layout and keyboard problems. | Always |
| Report type | Bug, Feedback, Question or Crash | Always |
| Title, description, steps | What you typed | Title and description always. Steps only for a bug or crash, if you fill them in. |
| Diagnostics | See below | Only if you leave **Include diagnostics** ticked |
| Crash record | The error code, the program file and position where Hastekey failed, which part of Hastekey was running, and the build | Only for crash reports you choose to send |
| Technical details | The time of the report, how often a crash was seen, the release channel, and that you saw the public notice | Always, except the crash count |

**Never in a report:** your name or account, your computer's name, your files or file paths, anything you type into other programs, your snippet text or abbreviations, your clipboard contents, your license key, your contacts, your location, advertising or device identifiers, and screenshots.

### Diagnostics

Diagnostics contain the Hastekey version and build, your Windows version, the graphics mode, the state of the keyboard watcher and how often it restarted, whether the data folder can be written, up to 5 recent crash notes, and the last 20 lines of each of Hastekey's own logs (`crash.log`, `hastekey.log` and `window.log`).

### Context keys

None. Hastekey sends no extra context fields.

### What happens to a report

- It becomes a **public issue** on GitHub. Anyone can read it. We may use AI tools to group and sort reports. Don't include passwords or personal information, and if you use Hastekey at work, check your organization's policy first.
- The relay removes email addresses, phone numbers and obvious secrets such as access tokens. It can't catch everything, so read your report before you send it.
- We don't ask for your email address. After you send, Hastekey shows a link to your issue. Follow it for answers. You don't need a GitHub account to send a report or to read the issue.
- The relay sees your internet address only to stop abuse. It keeps a salted hash of it for at most one day, and never writes the address to its logs or to the issue.
- If GitHub is unavailable, the relay holds the report only until it can be posted, for 72 hours at most.
- To have an issue edited or removed, write to support@routrix.tech and say which one. We can't recall copies others already made.

Organizations can turn feedback off or send it to their own relay. See [For IT administrators](docs/ADMIN.md).

This product implements Feedback Standard v1.

## Questions

Write to support@routrix.tech. Please don't use a public issue for privacy or deletion requests, because anyone can read it.
