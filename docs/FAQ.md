# FAQ

## Getting Hastekey

### Can I get it now?

Not yet. Leave your email address at [hastekey.routrix.tech](https://hastekey.routrix.tech) and we'll send you one email on the day it launches.

### What does it cost?

You pay once, after a 14-day free trial. There's no subscription. The price is on [hastekey.routrix.tech](https://hastekey.routrix.tech). The store isn't open yet.

### Do I need an account?

No. You install it and start typing. But a free Routrix account is an easy way to keep track of your license.

### Which computers does it work on?

Windows 11, and Windows 10 from version 1607 (that's from 2016, so nearly all of them). It has to be 64-bit. There's no version for Mac or Linux.

### Do I need to be an administrator to install it?

No. It installs just for you.

### Can I use it on two computers?

Yes, one license works on up to 2 of your computers at a time. If you get a new one, choose **Remove License** on the old one first. [Here's how to move it](Licensing-and-the-trial.md#move-to-another-computer).

## Privacy

### Can you see what I type?

No. To spot your abbreviations, Hastekey has to watch what you type, but that happens on your own computer. It remembers the last 32 characters and forgets them again within moments. It never saves them and never sends them to us.

### Can you see my snippets?

No. They're in a file on your computer. If you send us a bug report, they're not in it, unless you type one in yourself.

### Does it go online?

Yes, but not for your snippets. It checks your trial or license about twice a day. If you send us a bug report, that goes online too. What you type stays on your computer.

### Does it work without internet?

Yes, once it's up and running. You need a connection to start the trial and to enter a license key. After that a license keeps working for 14 days without one.

### Are bug reports public? Who reads them?

Yes, they're public. Each one becomes a page on GitHub that anyone can read, including us. We may use AI tools to group and sort them. Hastekey shows you the whole report before you send it, so leave out anything private. [More about bug reports](Sending-feedback-and-bug-reports.md).

### Can I keep a password in a snippet?

Please don't. Snippets are saved as ordinary text, so anyone who can open your files can read them. A password manager is the right place for passwords.

## At work

### I'm on a work computer. What do I show my IT team?

Send them [our IT page](ADMIN.md). It says what Hastekey installs, what it connects to and how they can manage it.

### Why does my antivirus complain about Hastekey?

To spot your abbreviations, Hastekey has to watch what you type. Some antivirus programs get nervous about any app that does that. If it's a work computer, ask your IT team and send them [our IT page](ADMIN.md).

### Can my company turn off bug reports?

Yes. Your IT team can find out how on [their page](it/deploy.md).

## Using it

### What happens when the trial ends?

Your snippets stop expanding. They're all still there, though. You can open, change and export them, and nothing gets deleted.

### What happens to my snippets if I stop using Hastekey?

They're yours. Choose **File** > **Export Snippets...** to save them all in one file. That works after the trial ends too. If you uninstall Hastekey, it asks whether to delete them or leave them on your computer.

### What happens if Routrix closes?

Your snippets stay yours either way, because they're on your computer. We'd also do our best to release a final version of Hastekey that no longer checks its license, so it keeps working. We can't guarantee that, but it's what we'd try to do. It's in the [license agreement](https://routrix.tech/hastekey/eula/) too.

### Does it work in every program?

Nearly. It can't type into a program that runs as administrator, because Windows blocks that. It's also turned off on Chinese, Japanese and Korean keyboards. [Everything it can't do is listed here](Known-limitations.md).

### Can I bring my snippets from another text expander?

Yes, if it's ShortKeys: export your shortkeys as plain text there, then import that `.txt` file. Hastekey can't open ShortKeys' own `.shk` files, so the export step is needed. For other programs you'd have to [turn them into our file format](Snippet-file-format.md) first, which takes a small script.

### Why are some of my imported snippets turned off?

For safety. A snippet can press keys, so one from a stranger could do something you don't want. Hastekey leaves those off until you've looked at them and turned them on. [Here's how](Importing-and-exporting.md).

### Does it keep bold and italic?

Not by itself. It types plain text. A snippet can press Ctrl+B for you, though, which turns on bold in most programs. It can also paste links and pictures. [See what snippets can do](Dynamic-text-and-actions.md).

### How do I stop it for a moment?

Press Ctrl+Alt+H. Press it again when you want it back.

### Why did Ctrl+Up stop working in my other program?

Hastekey uses it to open its own window. You can pick another shortcut in **Edit** > **Settings** > **Show Hastekey shortcut**, or turn it off there.

### I found a bug, or I have an idea. Where do I tell you?

In Hastekey, choose **Help** > **Feedback and bug report...**. You can also [write to us on GitHub](https://github.com/Routrix-Technologies-LLC/HasteKey/issues/new/choose). Both are public. For anything private, email support@routrix.tech.

---

*ShortKeys is a trademark of its owner. Hastekey is not affiliated with or endorsed by it; it only reads the plain-text export that ShortKeys makes.*
