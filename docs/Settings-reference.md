# Settings reference

Open settings with **Edit** > **Settings...**, or with **Settings** at the bottom of the rail in the Hastekey look. Changes apply at once, except where noted. This page lists every section in the order it appears.

## License

Shows whether you are on the free trial or licensed, and holds the controls to enter or remove a key. See [Licensing and the trial](Licensing-and-the-trial.md).

| Control | What it does |
|---|---|
| **License key** box | Type or paste your key here. A key is 25 letters and numbers, like `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`. |
| **Activate** | Checks the key for typos, then confirms it with the Routrix license server. |
| **Remove License** | Shown when licensed. Forgets the key on this computer and frees its place for another one. |
| **Check Now** | Shown when licensed. Asks the license server about your key now. You can use it once a minute. |
| **Show Computers** | Shown when the key is already in use on every computer it allows. Lists those computers. |

## How snippets are triggered

| Setting | Default (new install) | Effect |
|---|---|---|
| **After the abbreviation: press Space, Enter or punctuation** | Off | Snippets fire after you type the abbreviation and then Space, Enter or punctuation. |
| **After a prefix: type the prefix, then the abbreviation** | On, with the prefix `//` | Snippets fire the moment the last character of the abbreviation is typed. Uses the **Prefix (up to 2 characters)** box. |
| **Punctuation (. , : ; ? ! -) also triggers** | On | Applies in the first mode, dimmed in the other. |
| **Type the Space or punctuation again after the text** | On | Applies in the first mode, dimmed in the other. When off, the Space or punctuation you typed is erased and not replaced. |
| **Only trigger at the start of a word** | On | Applies when you don't use a prefix. The abbreviation must stand alone, so `hte` doesn't fire inside `fighter`. |

## Capital letters

| Choice | Effect |
|---|---|
| **Ignore case; insert the text exactly as written** (default) | Match any case. Insert the text unchanged. |
| **Match: typing "Sig" capitalizes the first letter of the text** | Match any case. Follow the capital of the first typed letter. |
| **Exact: the abbreviation must be typed with the same capitals** | Match only the exact case. |
| **Never lowercase the first letter of the text** | Off by default. Applies with the Match choice, dimmed otherwise. |

## Appearance

**Hastekey** (with **Match Windows**, **Light** and **Dark**), **Modern**, **Classic**, **Messenger** and **Chat**. See [Looks and themes](Looks-and-themes.md).

## Running in the background

- **Closing the window keeps Hastekey running in the notification area**
- **Minimizing the window hides Hastekey to the notification area**: off to start with. When it's on, minimizing takes Hastekey off the taskbar; click the icon or press the show-window shortcut to bring it back.
- **Start Hastekey when I sign in (in the notification area)**

See [Pause, the notification area and the show-window shortcut](Pause-tray-and-show-window.md).

## Updates

Shows your version and, when there is one, the newer version. See [Update](Install-and-first-run.md#update).

| Control | What it does |
|---|---|
| **Check for Updates** | Asks the license server, which also knows the newest version. Available once you have entered a license key. |
| **Update Now** | Shown when a newer version is out. Downloads it and checks it is the signed file we published; choose **Restart now** to install it. A copy that wasn't installed with the installer opens the download in your browser instead. |

Your IT team can turn update offers off.

## Pause shortcut

Shows the current shortcut (default Ctrl+Alt+H). Buttons: **Change...**, **Turn off**, **Use Ctrl+Alt+H**. While you record a new shortcut, Esc cancels.

## Show Hastekey shortcut

Opens the Hastekey window from any program, even while Hastekey is paused. Default Ctrl+Up. Buttons: **Change...**, **Turn off**, **Use Ctrl+Up**. While you record a new shortcut, Esc cancels. It can't be the same as the pause shortcut. Other programs don't receive this shortcut while Hastekey runs. See [Pause, the notification area and the show-window shortcut](Pause-tray-and-show-window.md).

## Display

**Sharp text on every monitor (the window may jump or resize when dragged between screens with different scaling)**. Off by default and recommended: the window drags smoothly everywhere, and screens with different scaling look slightly softer. Changing it shows "Restart Hastekey to apply the display change".

## Typing speed

Slow Hastekey down for a program that drops or garbles fast input. 0 means as fast as possible.

| Setting | Meaning |
|---|---|
| **Pause before erasing the abbreviation** | Wait before Hastekey erases what you typed. |
| **Delay between each typed character** | Wait between typed characters. |
| **Delay between each backspace** | Wait between erasing characters. |

Values are in milliseconds. The defaults are 15 ms before erasing, 0 ms between characters and 0 ms between backspaces. Raise them a little at a time.

## Files

Shows the folder where your snippets are saved. See [Privacy and your data](Privacy-and-your-data.md).
