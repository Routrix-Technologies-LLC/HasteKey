# Privacy and your data

This page lists what Hastekey stores on your computer and how to remove it. What it sends, and when, is in [PRIVACY.md](../PRIVACY.md). The full notice is the [Routrix Privacy Policy](https://routrix.tech/privacy/).

## What Hastekey does with your typing

Hastekey watches what you type, in every program, so it can notice an abbreviation. It keeps only the last 32 characters, in memory, and only to compare them with your abbreviations. They are never written to disk, logged or sent anywhere. They are cleared when you click, switch programs, press keys such as Enter, Space or Esc, or pause Hastekey.

## Where your files are

Your snippets and settings are in one folder. To open it, paste `%APPDATA%\Hastekey` into the address bar of File Explorer. You can also see it at the bottom of **Edit** > **Settings**, under **Files**.

Your snippets are in `snippets.json`, with one older copy beside it. The same folder has your settings, your license key if you entered one, and a few small log files. The logs never hold your snippets or what you typed.

Snippets are saved as ordinary text. Please don't keep passwords in them.

Every file and registry value is listed on [a page for IT teams](it/data.md).

## Diagnostics are your choice

**Help** > **Copy diagnostics...** shows you a report first, and nothing is copied until you choose **Copy**. It sends nothing. It never contains your snippets, abbreviations, what you typed, your clipboard or the name of your Windows user folder. Read it before you paste it into a public issue.

## The clipboard

To paste links and pictures, Hastekey puts them on the clipboard for a moment and then restores what you had copied. It marks these items so Windows clipboard history and clipboard sync don't keep them.

## Delete your data

1. If you have a license, choose **Remove License** in **Edit** > **Settings** > **License**, so its place is free for another computer.
2. Uninstall Hastekey and answer **Yes** to **Also delete your snippets and settings?** This removes `%APPDATA%\Hastekey`.
3. Delete the `%LOCALAPPDATA%\Hastekey` folder and the `HKEY_CURRENT_USER\Software\Hastekey` registry key yourself if you want those gone too.

The license server keeps a record that this computer had its trial. The [privacy policy](https://routrix.tech/privacy/) says for how long.

## Start over

Quit Hastekey and rename the `%APPDATA%\Hastekey` folder. Hastekey creates a new one at the next start. Your old snippets stay in the renamed folder. This doesn't restart the trial.
