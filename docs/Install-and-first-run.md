# Install and first run

From download to your first snippet takes about five minutes.

## What you need

- Windows 10 version 1607 (build 14393) or later, or Windows 11. 64-bit only. The installer refuses to run on older builds.
- No administrator rights. Hastekey installs for your user account only.
- An internet connection the first time you start Hastekey, to register the free trial. See [Licensing and the trial](Licensing-and-the-trial.md).

To check your Windows version, press the Windows key, type `winver` and press Enter. The window shows the version and build number.

## Download

Hastekey isn't out yet. Leave your email address at [hastekey.routrix.tech](https://hastekey.routrix.tech) to get one email on the day it launches. The download will be there too.

Only download Hastekey from routrix.tech or hastekey.routrix.tech. The installer is named `HastekeySetup-<version>.exe`.

## Install

1. Run the installer.
2. Read the license agreement and accept it to continue. If you don't accept, the installer stops.
3. Choose your options. **Start Hastekey when I sign in** is ticked by default. **Create a desktop shortcut** isn't.
4. Finish the installer. Leave **Start Hastekey now** ticked to start the app.

Hastekey installs to `%LOCALAPPDATA%\Programs\Hastekey` by default, and adds a **Hastekey** entry to the Start menu.

### If Windows warns you

Windows may say "Windows protected your PC", and your antivirus may ask about Hastekey too. Windows does that with programs it hasn't seen often, and some antivirus programs get nervous about any app that watches the keyboard. If a publisher name is shown, check that it's Routrix Technologies LLC. On a work computer, send your IT team [our IT page](ADMIN.md).

## Make your first snippet

1. Start Hastekey. On the first launch a welcome dialog explains how Hastekey works in three lines and asks you to pick a look. It also has a ticked box, **Start Hastekey when I sign in (recommended)**, so your snippets keep working after a restart. Clear it if you would rather start Hastekey yourself. Choose a look and select **Get Started**. You can change the look and this box later in **Edit** > **Settings**. Your 14-day free trial starts when Hastekey first reaches the license server; until then snippets don't expand. If you already use another text expander, **Import your snippets** on this dialog brings its snippets in (see [Importing and exporting](Importing-and-exporting.md)).

2. Choose **New Snippet**, or press Ctrl+N. On an empty list you can also choose **Import from a file**, or **Add examples** to get four ordinary snippets (`sig`, `date`, `addr` and `ty`) that you can change or delete. Examples never replace an abbreviation you already have, and **Undo** in the footer takes them back.
3. In **Abbreviation**, type `sig`.
4. In **Text**, type your sign-off, for example `Best regards, Alex Rivera`.

   ![The Edit Snippet dialog with the abbreviation sig and a sign-off typed in](images/edit-signature.png)

5. Choose **Save**.
6. Click into another program, such as Notepad. Type `//sig`.

`//sig` is replaced with your sign-off as soon as you type the last letter. The `//` in front is the prefix: it tells Hastekey that an abbreviation follows. You don't type it in the **Abbreviation** box. You can change the prefix, or use Space, Enter or punctuation after the abbreviation instead, in **Edit** > **Settings** > **How snippets are triggered**. See [Writing snippets](Writing-snippets.md).

If nothing happens, go to [Troubleshooting](Troubleshooting.md).

## Check the status

The footer of the Hastekey window shows **Active** when Hastekey is watching your typing and **Paused** when it isn't. It also shows the snippet count, how snippets are triggered ("prefix //" with the default prefix, or "after Space" in the other mode) and the last change you can undo. If it shows another word, see [Troubleshooting](Troubleshooting.md#the-status-badge).

## Update

When you have a license, the answer to the regular license check also says whether a newer version is out. Hastekey then tells you. Choose **Update now** (in the notice, or in **Edit** > **Settings** > **Updates**): Hastekey downloads the new version while you work and checks that it is the file we published, signed by Routrix Technologies LLC. Choose **Restart now** to install it; your snippets and settings stay. It never installs an update on its own. During the trial Hastekey has no update news, so look at [hastekey.routrix.tech](https://hastekey.routrix.tech).

Run the new installer over the old version. It closes the running Hastekey and keeps your snippets and settings, including how snippets are triggered: if you were using Space, Enter or punctuation before, you still are. Only a new install starts with the `//` prefix.

## Uninstall

1. If you have a license, choose **Remove License** in **Edit** > **Settings** > **License** first, so its place is free for another computer.
2. Open the Windows Settings app, go to **Apps**, find **Hastekey** in the list of installed apps and choose **Uninstall**.
3. The uninstaller asks **Also delete your snippets and settings?** Choose **No** to keep them for a later reinstall, or **Yes** to remove the `%APPDATA%\Hastekey` folder.

A silent uninstall never asks, and keeps your data. See [Privacy and your data](Privacy-and-your-data.md) for what stays behind after an uninstall.

If you used the standalone program, delete the file. Your data stays in `%APPDATA%\Hastekey` until you delete that folder.
