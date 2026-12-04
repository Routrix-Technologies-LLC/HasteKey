# Troubleshooting

Find what's going wrong below and try the fix. Still stuck? [Ask us](#get-help). Some things Hastekey simply can't do, and those are in [Known limitations](Known-limitations.md).

## Snippets don't expand anywhere

1. Check the footer. If it says **Paused**, press Ctrl+Alt+H or choose **Resume**.
2. Check **Edit** > **Settings** > **License**. Snippets don't expand before the trial has been registered, after it ends, or with a key that couldn't be confirmed. The section says which. See [Licensing and the trial](Licensing-and-the-trial.md).
3. Check how snippets are triggered in **Edit** > **Settings**. By default you must type the prefix `//` first, as in `//sig`. If you chose the mode without a prefix, you must press Space, Enter or a punctuation mark after the abbreviation.
4. Check that the snippet isn't turned off (it shows **Off**) and not marked **Blocked**. See [Importing and exporting](Importing-and-exporting.md) and [Writing snippets](Writing-snippets.md).
5. Check that your keyboard layout isn't one of the limits in [Keyboard layouts and languages](Keyboard-layouts-and-languages.md).
6. Check the status badge, below.

## Snippets don't expand in one program

Cause: Windows doesn't let a normal program send keys to, or watch keys in, a program that runs as administrator. Hastekey can't expand snippets in an elevated window, for example an installer, Task Manager or a terminal started with **Run as administrator**, unless Hastekey also runs as administrator.

Fix: close the elevated program and start it normally, or start Hastekey as administrator too. Confirm by typing `//` and an abbreviation in that program.

## The status badge

The footer and the notification area icon show a status word.

| Badge | What to do |
|---|---|
| **Active** | Nothing. Hastekey is working. |
| **Active** with a small mark | Typing works, but Hastekey can't see mouse clicks. Expansion still works, but clicks no longer clear the characters Hastekey remembers. |
| **Starting** | Wait a moment. |
| **Recovering** | Hastekey is reconnecting to the keyboard. This usually takes a few seconds. Wait. |
| **Failed** | Hastekey lost its connection to the keyboard. Choose Pause, then Resume, or restart Hastekey. A **Try again** action may be offered. |
| **Paused** | Press Ctrl+Alt+H or choose **Resume**. |
| **Connecting** | Hastekey is waiting for the license server. Check your internet connection. See [The license server can't be reached](#the-license-server-cant-be-reached). |
| **Locked** | Open **Edit** > **Settings** > **License** and read the message. |
| **Trial ended** | Enter a license key in **Edit** > **Settings** > **License**. |

## The license server can't be reached

Symptom: the badge says **Connecting** or **Locked**, or **Edit** > **Settings** > **License** shows a message with a code that starts with `HK-LIC-`.

Cause: Hastekey has to reach our license server to start the trial and to confirm a license. Your internet may be down, or a firewall or antivirus program may be in the way.

Fix: check your connection. On a work computer, send your IT team [our network page](it/network.md). Hastekey tries again by itself. The codes are explained in [Licensing and the trial](Licensing-and-the-trial.md#error-codes). Your snippets are safe, and you can still view, edit, import and export them.

## A snippet is marked Blocked

In prefix mode, an abbreviation that begins with another abbreviation can't be reached, because the shorter one expands first. Rename or remove one of the two.

## A snippet shows Off

The snippet is turned off. Open it, read its text, tick **Enabled** and choose **Save**. A **Turned off** entry lists them all. See [Importing and exporting](Importing-and-exporting.md).

## Hastekey couldn't read your snippet file

If `snippets.json` is damaged, Hastekey opens read-only and shows a banner with the title "Hastekey couldn't read your snippet file". The banner says changes won't be saved so your original file stays safe, and that a copy was kept as `snippets.json.broken`.

Choose one of the actions in the banner:

- **Open folder** opens the data folder so you can look at the files. It doesn't clear the banner.
- **Start with an empty list** starts fresh. Your old file is kept as `snippets.json.broken`. If Hastekey couldn't make a copy, it asks you to confirm first, because starting with an empty list replaces the file.

To recover, you can also restore `snippets.json.bak` or an export you made earlier. Quit Hastekey first.

## Snippets type too fast, or characters are lost

Some programs drop or garble fast input. Raise the delays in **Edit** > **Settings** > **Typing speed** a little at a time. See the [Settings reference](Settings-reference.md).

## The window jumps or resizes between monitors

The default display mode uses one scale factor everywhere, which can make text slightly softer on a screen with different scaling. **Edit** > **Settings** > **Display** has a switch for sharp text. Restart Hastekey after you change it.

## Ctrl+Up stopped working in another program

While Hastekey runs, Ctrl+Up opens the Hastekey window, so other programs no longer receive it. Change the shortcut or turn it off in **Edit** > **Settings**.

## Pictures aren't pasted

Check that the file exists and is a PNG, JPEG, GIF or BMP on a drive in your computer. Network paths and web addresses are refused. See [Dynamic text and actions](Dynamic-text-and-actions.md).

## Hastekey closed unexpectedly

If Hastekey stops because of a serious fault, it writes one small line to `native-crash.log` in `%APPDATA%\Hastekey`. A line holds the time, the Hastekey version, a build code, your Windows version, the type of fault, the name of the program file where it happened (no folder), a position number inside it and which part of Hastekey was running. It never holds your snippets, what you typed, your clipboard or a copy of memory.

Errors in Hastekey's own code go to `crash.log` in the same folder, with text that could contain your typing replaced by `<redacted>`.

Hastekey never sends these files by itself. You can open them in Notepad. Use **Help** > **Copy diagnostics...** to include the last lines in a report, or **Help** > **Feedback and bug report...** to send one (you see the exact text first). See [Sending feedback and bug reports](Sending-feedback-and-bug-reports.md).

## Feedback and bug report is turned off

Symptom: you can't use **Help** > **Feedback and bug report...** on a work computer.

Cause: your IT team may have turned it off. See [For IT administrators](ADMIN.md).

Fix: Ask your administrator. Use **Help** > **Copy diagnostics...**, or the support page, instead. Confirm by opening the **Help** menu and checking the message.

## The report couldn't be sent

Symptom: the window says it couldn't send your report. Your text is saved, and you can choose **Try again** or **Copy report**.

Cause: your internet may be down, or a firewall may be blocking it.

Fix: Check your connection and choose **Try again**. If it still fails, choose **Copy report**. See [Sending feedback and bug reports](Sending-feedback-and-bug-reports.md#if-the-report-cant-be-sent).

## Get help

The quickest way is **Help** > **Feedback and bug report...** (see [Sending feedback and bug reports](Sending-feedback-and-bug-reports.md)). To collect a report yourself instead:

1. Choose **Help** > **Copy diagnostics...**. Hastekey shows you the exact report first: versions, your Windows version, the state of the keyboard watcher, short log excerpts and recent crash notes. Nothing is copied until you choose **Copy**.

2. Choose **Help** > **Contact support...**, or [open an issue](https://github.com/Routrix-Technologies-LLC/HasteKey/issues/new/choose) directly.
3. Describe what you did and what you expected. Paste the report if you wish.

Anything you post in a GitHub issue is public. Read the report before you paste it, or describe the problem in your own words.
