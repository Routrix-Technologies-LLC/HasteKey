# Snippet file format

Hastekey stores snippets as JSON in `%APPDATA%\Hastekey\snippets.json`. Export, Import and **Bulk Edit** use the same format, so a script can generate a file and Hastekey can load it as is.

```json
{
  "version": 1,
  "snippets": [
    { "shortkey": "sig", "text": "Best regards,\nAlex Rivera" },
    { "shortkey": "addr", "text": "123 Main St\nSpringfield" }
  ]
}
```

## Fields

The `shortkey` key holds the abbreviation. The key name stays the same so existing files keep working.

| Field | Type | Notes |
|---|---|---|
| `version` | number | Optional. Currently `1`. Files with a higher version are refused. |
| `snippets` | array | The snippets, in display order. |
| `shortkey` | string | Required, must not be blank. The abbreviation: what you type, without the prefix. Surrounding spaces are removed. |
| `text` | string | What gets typed. Optional, defaults to empty. Use `\n` for line breaks. |
| `category` | string | Optional, defaults to empty (uncategorized). Used only for the category filter. |
| `notes` | string | Optional, defaults to empty. Free text for you, shown when you point at the snippet. Never typed. Search finds it. |
| `enabled` | boolean | Optional, `true` when absent. `false` turns the snippet off: it stays in the list but never matches or types. Any other value type is read as `false`, so a malformed value never switches a snippet on. |

Unknown fields are ignored on reading. Hastekey rewrites the file in its own format when it saves, which drops unknown keys. Empty `category` and `notes` are left out of the written file.

## Also accepted on import

- A bare top-level array: `[ { "shortkey": "a", "text": "b" } ]`.
- The ShortKeys plain-text export, a `.txt` file (not ShortKeys' own `.shk` file, which Hastekey can't read): `<ITEM NAME>shortkey` on its own line, followed by the text on the next lines. Rich-text items are skipped.

## Generate a file with a script

```python
import json
snippets = [{"shortkey": f"n{i}", "text": f"Note {i}"} for i in range(50)]
json.dump({"version": 1, "snippets": snippets}, open("snippets.json", "w"), indent=2)
```

Then choose **File** > **Import Snippets...**. Snippets that press keys, wait, or paste links or pictures go through the review described in [Importing and exporting](Importing-and-exporting.md).

## Safety

- Hastekey writes through a temporary file, so a crash can't leave a half-written `snippets.json`.
- If `snippets.json` can't be read at start, Hastekey keeps a copy as `snippets.json.broken` before it changes anything, and opens read-only. See [Troubleshooting](Troubleshooting.md#hastekey-couldnt-read-your-snippet-file).
- The first save of each session copies the file to `snippets.json.bak`.
- **Bulk Edit** won't save while the JSON has errors.
- `snippets.seal` is Hastekey's own bookkeeping. Don't edit it. See [Importing and exporting](Importing-and-exporting.md#when-the-snippet-file-changes-outside-hastekey).
- An older build of Hastekey ignores `enabled`, so a snippet you turned off is on again there.

---

*ShortKeys is a trademark of its owner. Hastekey is not affiliated with or endorsed by it; it only reads the plain-text export that ShortKeys makes.*
