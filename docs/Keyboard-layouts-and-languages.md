# Keyboard layouts and languages

Hastekey reads the keyboard layout of the window you are typing in on every key. This page lists what works and what doesn't on other languages and layouts.

## What works

- Abbreviations made of ordinary letters, digits and symbols on any layout that isn't listed under the limits below.
- Letters typed with AltGr on layouts that use it, for example German. These work as usual.

## Dead keys

A dead key is an accent key that waits for the next letter, for example `^` then `e` to make an accented e on a French keyboard.

- Abbreviations that contain accented characters typed with a dead key don't fire.
- Prefix characters that are dead keys on your layout don't work as a prefix. Examples on many layouts: `` ` ``, `~`, `^`, `'` and `"`.
- Typing a dead key makes Hastekey forget what it has seen so far. The key typed right after it isn't recorded. A snippet never fires with the wrong text.

Fix: use abbreviations and prefixes made of characters that need no dead key.

## Chinese, Japanese and Korean input

Expansion is turned off on Chinese, Japanese and Korean keyboard layouts, and on any input method editor (IME) layout, including when the IME is in direct-input mode. Pause stays available.

Switch to a plain keyboard layout, for example English, to expand snippets. Hastekey starts again with an empty typed buffer when you switch back.

## See also

- [Troubleshooting](Troubleshooting.md)
- [Settings reference](Settings-reference.md)
