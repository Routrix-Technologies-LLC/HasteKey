# Importing and exporting

This page explains how to move snippets in and out of Hastekey, and how Hastekey protects you when a snippet file comes from someone else.

## Export your snippets

1. Choose **File** > **Export Snippets...**.
2. Pick what goes in the file. Every snippet is ticked to start with. Tick or untick a whole category, or choose
   **Show** next to a category to pick single snippets in it. **Select all** and **Select none** do what they say.
3. Choose **Export**, then a place and a file name. Hastekey saves a `snippets.json` file with the snippets you picked.

Export always works, including after the free trial ends. The file format is described in [Snippet file format](Snippet-file-format.md).

## Import snippets

1. Choose **File** > **Import Snippets...**. On an empty list you can choose **Import from a file** instead, and the welcome dialog has **Import your snippets**.
2. Pick a Hastekey JSON file or a ShortKeys plain-text export (`.txt`). Rich-text items in a ShortKeys export are skipped.

Hastekey can't open ShortKeys' own `.shk` files. Open ShortKeys, export your shortkeys as plain text, and import that file. In version 1.0.3, picking a `.shk` file imports nothing and shows no message.

An import skips a snippet whose abbreviation is already in your list, or came earlier in the same file, so importing the same file twice doesn't add everything twice. The message after the import says how many snippets were added and how many were skipped.

After an import, the footer offers an undo, for example "Undo import of 12 snippets". **Undo** removes the whole import.

## Why imports are reviewed

A snippet can do more than type text. It can press keys (even Win+R and Enter), pause, wait, paste a link or paste a picture. A snippet file from someone else could use that to run things on your computer. Hastekey calls these "action" snippets and treats them with care.

- A file with only text and dates imports in one step, and the snippets work at once.
- A file with action snippets opens the **Review import** screen first. Nothing is added until you choose **Import**.
- Whatever the file says, action snippets are turned off unless you turn them on in the review.

A turned-off snippet stays in your list, shows an **Off** label and never expands.

## The Review import screen

The screen lists only the snippets that can do more than type. Plain ones are counted at the top and are added as usual.

![The Review import screen listing three action snippets with Turn on checkboxes](images/review-import.png)

Each row shows:

- the abbreviation;
- what the snippet does, in plain words, for example `Presses Win+R, types "powershell", presses Enter`;
- a **Turn on** checkbox, which starts unticked.

How to read a row:

- A link shows its real address, not the words it is labelled with. A file can label a bad address as "Docs", so look at the address.
- A line break shows as `[new line]`. A hidden or text-reversing character shows as a code such as `\u{202E}`, so nothing can hide in the text.
- Long text is cut short. **Show full text** opens it exactly as written.
- A row marked **Careful** presses the Windows key, or Ctrl+Shift+Esc, or Alt+F4. Its **Turn on** checkbox stays grey until you open **Show full text**. Read all of it first.

What you can do:

- Tick **Turn on** only on snippets you trust, then choose **Import**. The ticked ones start working. The rest are added turned off.
- **Turn on all not marked Careful** ticks every row that isn't marked **Careful** in one step, and shows how many that is. You can still untick any row before you choose **Import**.
- Choose **Import** with nothing ticked to add everything turned off.
- Choose **Cancel**, press Esc, or close the window to import nothing. Your list doesn't change.
- With the keyboard: Tab moves between controls, Space ticks a checkbox and Esc cancels. The screen opens with **Import** selected, and importing with nothing ticked turns nothing on.

**Turn on all not marked Careful** never ticks a **Careful** row. A snippet that presses the Windows key, Ctrl+Shift+Esc or Alt+F4 still needs you to open its full text and tick it yourself, so it can't be switched on along with harmless ones.

## Turned-off snippets

After an import, a message tells you how many snippets were left turned off, with a **Show them** link.

- A **Turned off** entry appears in the sidebar or category list while any exist, so you can list them.
- To turn one on, open it, read its text, tick **Enabled** and choose **Save**. Read the text first.
- The message stays until you dismiss it with Esc or open **Turned off**.

## When the snippet file changes outside Hastekey

The same rule applies when `snippets.json` changes without Hastekey: you copy a file over it, restore an old backup, or another program edits it. At the next start, action snippets that Hastekey didn't save itself are turned off, and a message says how many. Snippets that only type text aren't affected.

Hastekey keeps a list of fingerprints (hashes, no readable text) of the action snippets it saved. The list is the file `snippets.seal` in the data folder.

- If that file is **damaged**, Hastekey turns off the action snippets and says the record of approved snippets is damaged. Use **Show them**, read each snippet, tick **Enabled** and save.
- If another program (antivirus or a sync tool) is **holding** the file so Hastekey can't read it, your snippets are left as they were and a message says Hastekey couldn't check them. Restart Hastekey to check again.
- If you **delete** the file, Hastekey trusts the snippets in `snippets.json` once and writes a new file. Deleting it switches the protection off for that moment, so only do it if you trust the snippet file.

## Move your own snippets to another computer

Moving the license is a separate step. See [Licensing and the trial](Licensing-and-the-trial.md#move-to-another-computer).

Copying your own `snippets.json` to another computer counts as a change outside Hastekey. Your action snippets arrive turned off there. Tick **Enabled** on each one you trust.

## Back up your snippets

The first save of each session copies `snippets.json` to `snippets.json.bak`, so a bad edit or import can be recovered even after you close the app. Export a copy now and then for a backup you control. See [Privacy and your data](Privacy-and-your-data.md) for the folder.

---

*ShortKeys is a trademark of its owner. Hastekey is not affiliated with or endorsed by it; it only reads the plain-text export that ShortKeys makes.*
