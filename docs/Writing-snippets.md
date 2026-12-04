# Writing snippets

A snippet is an abbreviation plus the text it becomes. This page explains how abbreviations are matched, how triggers work, and how to organize and find your snippets. For dates, key presses and links, see [Dynamic text and actions](Dynamic-text-and-actions.md).

## Create, edit and delete a snippet

- **Create:** choose **New Snippet** or press Ctrl+N. Fill in **Abbreviation** and **Text**, then choose **Save** or press Ctrl+Enter.
- **Edit:** select a snippet and press Enter. In the Hastekey look, **Edit** and **Delete** buttons also appear when you point at a snippet, or when you right-click it.
- **Delete:** select a snippet and press Delete. Hastekey asks **Delete this snippet?** before it deletes.
- **Undo:** the footer shows the last change you can undo.

The dialog shows a warning, "Another snippet already uses this abbreviation.", if you repeat an abbreviation. Surrounding spaces in an abbreviation are removed.

![The Edit Snippet dialog](images/edit-signature.png)

## How an abbreviation is matched

- Hastekey keeps only the last 32 characters you typed, in memory. It clears them when you press Enter or Space, click, switch windows, or press keys such as Esc and the arrow keys. Backspace removes the last character it has kept.
- Without a prefix, an abbreviation must stand alone unless you change that. Typing `hte` doesn't fire inside the word `fighter`. To change this, clear **Only trigger at the start of a word** in **Edit** > **Settings** > **How snippets are triggered**.
- Hastekey can't see typing in a program it isn't allowed to reach. See [Troubleshooting](Troubleshooting.md#snippets-dont-expand-in-one-program).

## Choose how snippets are triggered

**Edit** > **Settings** > **How snippets are triggered** has two modes. You use one at a time.

| Mode | How it works |
|---|---|
| **After the abbreviation: press Space, Enter or punctuation** | Type the abbreviation, then press Space or Enter. **Punctuation (. , : ; ? ! -) also triggers** is ticked by default; clear it to allow only Space and Enter. **Type the Space or punctuation again after the text** puts the Space, Enter or punctuation mark you pressed back after your text. |
| **After a prefix: type the prefix, then the abbreviation** (default, with the prefix `//`) | Type `//sig` for the abbreviation `sig`. The snippet fires the moment the last character of the abbreviation is typed. The prefix can be up to 2 characters. The abbreviation you save doesn't include the prefix. |

### Prefix rules

- Only the first 2 characters of a prefix are used.
- A prefix can't contain a space or a character that starts a new word (by default `(`, `[`, `{`, `"` and `<`).
- If you type a prefix that can't work, a message under the box explains why, and prefix mode doesn't work until you fix it.
- An abbreviation that begins with another abbreviation can't be reached, because the shorter one expands first. Hastekey marks the unreachable one **Blocked**. Rename or remove one of the two.

## Capital letters

**Edit** > **Settings** > **Capital letters** has three choices:

| Choice | Effect |
|---|---|
| **Ignore case; insert the text exactly as written** | `sig`, `Sig` and `SIG` all match. The text is inserted unchanged. |
| **Match: typing "Sig" capitalizes the first letter of the text** | The abbreviation matches in any case. If you type the first letter in capitals, the first letter of the text is capitalized. Otherwise it is lowercased. |
| **Exact: the abbreviation must be typed with the same capitals** | The abbreviation only matches when typed exactly as saved. |

With the Match choice you can also tick **Never lowercase the first letter of the text**. Tick it to keep the first letter as you wrote it when you type the abbreviation in lowercase.

## Organize with categories and notes

- Open a snippet, choose **Category & Notes** in the list on the left, and fill in **Category** and **Notes**. Choose **Back** to return to **Abbreviation**. "work" and "Work" are one category.
- In the Hastekey look, a rail on the left lists **All snippets**, **Uncategorized** and each category with its snippet count. In the other looks, a **Category** drop-down in the toolbar does the same job with **All Categories**.
- Notes appear when you point at a snippet. A category and notes are never typed. Search finds them.

![The Category and Notes page of the Edit Snippet dialog](images/edit-category.png)

## Find and sort snippets

- The search box filters by abbreviation, text, category and notes. Press Ctrl+F to jump to it, and Esc to clear it. When nothing matches, **Clear search** and **Show all categories** take you back to the full list.
- In the Hastekey look, a **Sort** menu offers **Your order**, **Abbreviation, A to Z**, **Abbreviation, Z to A**, **Text, A to Z** and **Text, Z to A**. In other looks you can sort with the column headings.
- Up and Down move through the list, Enter edits the selected snippet and Delete deletes it after confirmation.

## Edit many snippets at once

**Bulk Edit** (next to **New Snippet**) opens every snippet as JSON text. It won't save while the JSON has errors. You can undo a bulk edit from the footer. The JSON follows the [Snippet file format](Snippet-file-format.md).

![The Bulk Edit window showing snippets as JSON text](images/bulk-edit.png)

## Limits to know

- Typing a dead key resets what Hastekey has seen. See [Keyboard layouts and languages](Keyboard-layouts-and-languages.md).
- Hastekey can't type into programs that run as administrator unless it also runs as administrator.
- Some programs drop or garble fast typing. Raise the delays in **Edit** > **Settings** > **Typing speed**. See the [Settings reference](Settings-reference.md).
