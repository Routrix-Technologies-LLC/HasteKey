# Dynamic text and actions

A snippet's text can contain `{{...}}` tokens. A token does something other than type letters: it inserts the date, presses a key, pauses, waits for you, or pastes a link or picture. Hastekey works out each token at the moment the snippet is typed.

You can write tokens by hand or let the **Add to the text** list on the left of the **Edit snippet** dialog write them for you. Each entry switches the dialog to a guided picker in place. **Insert** adds the token, and **Back** returns without adding one.

| Entry | What it adds |
|---|---|
| **Date/Time** | A date or time, for example `{{date+3d}}` |
| **Insert Key** | A real key press, for example `{{key:Tab}}` |
| **Delay** | A pause, for example `{{delay:500}}` |
| **Insert Hyperlink** | A clickable link |
| **Insert Image** | A picture from this computer |
| **Symbols** | Characters such as ©, ™ and € |
| **Wait for Keypress** | Stops typing until you press a key |

A `{{...}}` that Hastekey doesn't recognize, or that has no closing `}}`, is typed exactly as you wrote it.

## Dates and times

```
{{date}}
{{date+3d}}
{{date-1w}}
{{date+2m}}
{{time}}
{{time+30n}}
{{datetime+2h}}
{{date+3d:%A, %B %-d}}
```

A date token has up to three parts: a kind, an optional offset and an optional format.

**Kind:** `date`, `time` or `datetime`.

**Offset:** a sign, a number and a unit.

| Unit | Means |
|---|---|
| `d` | days |
| `w` | weeks |
| `m` | calendar months |
| `y` | years |
| `h` | hours |
| `n` | minutes (`m` is already months) |

Month and year offsets stop at the last valid day of the target month. January 31 plus one month is the last day of February.

**Format:** a colon followed by a [strftime-style format](https://docs.rs/chrono/latest/chrono/format/strftime/index.html), for example `%A, %B %-d, %Y`. Without a format, Hastekey uses a readable default:

| Token | Typed result (example) |
|---|---|
| `{{date}}` | Thursday, October 1, 2026 |
| `{{time}}` | 2:30 PM |
| `{{datetime}}` | Thursday, October 1, 2026 at 2:30 PM |

### Example

A snippet `nc` with the text `Next contact: {{date+3d}}` types the date three days after the day you use it, so it stays correct. Make variations such as `nc3`, `nc7` and `nc14` for offsets you use often.

![The Date/Time page of the Edit Snippet dialog](images/edit-datetime.png)

## Key presses

`{{key:...}}` sends a real key combination instead of typing characters. Use it for keys such as Tab and the arrows, and for the formatting shortcut of the program you are typing in.

```
{{key:Tab}}
{{key:Enter}}
{{key:F5}}
{{key:Ctrl+B}}
{{key:Ctrl+Shift+K}}
```

- **Named keys:** `Tab`, `Enter` (or `Return`), `Backspace`, `Delete` (or `Del`), `Esc` (or `Escape`), `Home`, `End`, `PageUp`, `PageDown`, `Left`, `Right`, `Up`, `Down`, `Insert` (or `Ins`) and `F1` to `F24`.
- **A single letter or digit,** meant to be combined with a modifier. A bare `{{key:B}}` sends the B key, which is rarely what you want. Put plain characters in the text instead.
- **Modifiers:** `Ctrl` (or `Control`), `Alt`, `Shift` and `Win` (or `Super`, `Meta`), joined with `+` and ending in the key. Case doesn't matter.

`{{key:Ctrl+B}}`, `{{key:Ctrl+I}}` and `{{key:Ctrl+U}}` press the usual bold, italic and underline shortcuts of the program you are typing in. They only do that where that program uses those shortcuts.

### Place the cursor

Hastekey has no separate cursor token. To leave the cursor inside the text, press Left after typing. For example, the text `()` followed by `{{key:Left}}` types the two brackets and leaves the cursor between them.

![The Insert Key page of the Edit Snippet dialog](images/edit-insertkey.png)

Key presses act on whichever window has focus. Be careful with keys such as Win+R. Hastekey's import review treats those as risky. See [Importing and exporting](Importing-and-exporting.md).

## Pauses

`{{delay:500}}` stops typing for 500 milliseconds. You can add a unit: `{{delay:250ms}}`, `{{delay:2s}}`, `{{delay:1.5s}}`. The longest pause is 60 seconds. Longer values are capped. Use a pause when a program needs a moment, for example after a key press opens a menu.

## Waiting for a key press

`{{wait}}` stops typing until you press a key, then carries on. The key you press to continue isn't typed.

| Token | Waits for |
|---|---|
| `{{wait}}` | Any key |
| `{{wait:Enter}}` | Enter. Any key name from the list above, or a single letter or digit, works |
| `{{wait:30s}}` | Any key, but carries on by itself after 30 seconds |
| `{{wait:Tab,10s}}` | Tab, or 10 seconds, whichever comes first |

- While Hastekey waits for a specific key, every other key types normally, so you can fill something in first.
- Shift, Ctrl, Alt and Win on their own never end a wait.
- Esc cancels the rest of the snippet, unless Esc is the key being waited for.
- Timeouts take a unit (`30s`, `500ms`) and are capped at 10 minutes.
- A wait with no timeout gives up after 60 seconds and drops the rest of the snippet. The rest is never typed later into another window.

## Links

`{{link:https://example.com|Example}}` inserts "Example" as a clickable link to https://example.com. Leave off `|Example` to show the address itself.

- Hastekey pastes links through the clipboard as rich text, so they are clickable in programs that accept it, such as Word, Outlook and most email and chat programs. Plain-text programs receive `Example (https://example.com)`.
- The address can't contain `|`. The **Insert Hyperlink** page writes it as `%7C` for you.

## Pictures

`{{image:C:\Pictures\signature.png}}` pastes that picture.

- PNG, JPEG, GIF and BMP files work.
- The file must exist when the snippet runs. If it is missing or can't be read, nothing is pasted.
- Only pictures on your computer's drives are allowed. Network paths such as `\\server\share\x.png`, in any slash style, and web addresses are refused, and nothing is pasted.
- A mapped network drive (for example `Z:`) looks like a local drive to Windows, so Hastekey can't tell it apart and accepts it. Keep pictures on a drive inside your computer.

## The clipboard

Links and pictures borrow the clipboard for a moment. Hastekey puts back what you had copied about half a second after the paste. It marks what it pastes so Windows clipboard history and clipboard sync don't keep it.

## Symbols

The **Symbols** page inserts characters such as the copyright sign, the trademark sign, the degree sign, the euro sign, a half sign, an arrow and a check mark straight into the text. They are ordinary characters, not tokens.

![The Symbols page of the Edit Snippet dialog](images/edit-symbols.png)

## Troubleshooting a token

If a token is typed as written, check it against the syntax on this page. Make sure it has its closing `}}`.
