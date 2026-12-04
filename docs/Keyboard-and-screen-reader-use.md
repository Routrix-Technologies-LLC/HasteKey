# Keyboard and screen reader use

This page lists the keyboard shortcuts and says honestly where accessibility stands today.

## Keyboard shortcuts in the main window

| Keys | Action |
|---|---|
| Ctrl+N | New snippet |
| Ctrl+F | Jump to search |
| Up, Down | Move through the list (also from the search box) |
| Enter | Edit the selected snippet |
| Delete | Delete the selected snippet, after you confirm |
| Esc | Clear the search |
| Ctrl+Enter | Save, in the **Edit snippet** dialog |

## Shortcuts that work from any program

| Keys | Action |
|---|---|
| Ctrl+Alt+H | Pause or resume Hastekey (default; you can change it or turn it off) |
| Ctrl+Up | Open the Hastekey window (default; you can change it or turn it off) |

See [Pause, the notification area and the show-window shortcut](Pause-tray-and-show-window.md).

## In dialogs

- The **Review import** screen works by keyboard. Tab moves between controls, Space ticks a checkbox and Esc cancels. The screen opens with **Import** selected. See [Importing and exporting](Importing-and-exporting.md).
- In the Hastekey, Messenger and Chat looks, a focus ring shows which control has keyboard focus after you use Tab or the arrow keys.

## Screen readers

Hastekey draws most of its own controls. We label them for screen readers through Windows UI Automation, with a name, a role and a state such as checked or selected. Screen reader support isn't complete yet, and we haven't tested every screen with every screen reader. If a control isn't read correctly, please [open an issue](https://github.com/Routrix-Technologies-LLC/HasteKey/issues/new/choose) and say which screen reader and which look you use.

## Colors

In the Hastekey look, light and dark, we measured text and control colors against the WCAG AA contrast levels (4.5 to 1 for text, 3 to 1 for controls) and strengthened the ones that fell short. Messenger, Classic and Chat are deliberate recreations of older styles and keep their original colors.
