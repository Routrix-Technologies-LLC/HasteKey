# Pause, the notification area and the show-window shortcut

This page covers three things: pausing Hastekey, keeping it running in the notification area, and opening its window from any program with a shortcut.

## Pause Hastekey

While paused, nothing expands. Use any of these:

- Press Ctrl+Alt+H from any program. Press it again to resume. Hastekey keeps the shortcut to itself, so the program you are in never sees it.
- Choose **Pause** in the footer of the main window.
- Choose **View** > **Pause**. The item reads **Resume** while paused.
- Right-click the Hastekey icon in the notification area and choose **Pause**.

The footer shows **Active** or **Paused**.

### Change the pause shortcut

1. Choose **Edit** > **Settings**.
2. Find **Pause shortcut**.
3. Choose **Change...**, then press the new keys. Esc cancels.

Other buttons in that section: **Turn off** removes the shortcut, and **Use Ctrl+Alt+H** restores the default.

## Open the window with a shortcut

Press Ctrl+Up from any program to open the Hastekey window.

- Ctrl+Up is the default. It works even while Hastekey is paused.
- To change it, go to **Edit** > **Settings** > **Show Hastekey shortcut**, choose **Change...** and press the new keys (Esc cancels). **Turn off** removes it, and **Use Ctrl+Up** restores the default. It can't be the same as the pause shortcut.
- While Hastekey runs with this shortcut on, other programs no longer receive Ctrl+Up. If a program you use needs Ctrl+Up, change the shortcut or turn it off.

## Keep running in the notification area

By default, closing the window doesn't quit Hastekey. It keeps running in the notification area (the system tray, next to the clock), and your snippets keep working.

- Click the icon, or right-click it and choose **Open Hastekey**, to show the window.
- Right-click the icon and choose **Exit**, or choose **File** > **Exit**, to quit completely.
- Windows may hide the icon under the up arrow in the notification area. Drag it out to keep it visible.

**Edit** > **Settings** > **Running in the background** has three options:

- **Closing the window keeps Hastekey running in the notification area**
- **Minimizing the window hides Hastekey to the notification area**: off to start with. When it's on, minimizing takes Hastekey off the taskbar; click the icon or press the show-window shortcut to bring it back.
- **Start Hastekey when I sign in (in the notification area)**

When Hastekey starts at sign-in it starts hidden, in the notification area.

Only one copy runs at a time. Starting Hastekey again brings the running window to the front.

## Check that Hastekey is listening

The footer and the notification area icon show a status word:

| Word | Meaning |
|---|---|
| **Active** | Hastekey is watching your typing and snippets expand. |
| **Paused** | You paused it. Nothing expands. |
| **Starting** | Hastekey is starting. |
| **Recovering** | Hastekey is reconnecting to the keyboard. This usually takes a few seconds. |
| **Failed** | Hastekey lost its connection to the keyboard. Pause then Resume, or restart Hastekey. |
| **Connecting** | Hastekey is waiting for the first answer of the license server. Snippets start expanding when it answers. |
| **Locked** | The license was refused or couldn't be confirmed. **Edit** > **Settings** > **License** says why. |
| **Trial ended** | The free trial is over. See [Licensing and the trial](Licensing-and-the-trial.md). |

**Active** with a small mark after it means typing works, but Hastekey can't see mouse clicks. See [Troubleshooting](Troubleshooting.md#the-status-badge).
