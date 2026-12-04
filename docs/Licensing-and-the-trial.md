# Licensing and the trial

You can try all of Hastekey free for 14 days. After that you buy it once. You don't need an account, but a free Routrix account is an easy way to keep track of your license.

## The free trial

- The trial lasts 14 days. Hastekey registers it with the Routrix license server for this computer when it first starts, so it needs an internet connection once. Until then snippets don't expand, and **Edit** > **Settings** > **License** says why.
- After that the trial counts down without a connection. It starts once per computer.
- The footer shows how many days are left, and so does the tooltip of the Hastekey icon in the notification area.
- Hastekey shows a notification once when 3 days are left and once when the trial ends. Windows can hold notifications back (for example under Focus Assist), so the footer and the tooltip are the reliable place to look.
- When the trial ends, snippets stop expanding. You can still open Hastekey and view, edit, import and export your snippets. Nothing is deleted, encrypted or held back.

## Buy a license

The store isn't open yet, so Hastekey is trial only for now. Check [hastekey.routrix.tech](https://hastekey.routrix.tech) for news and prices. Hastekey will be a one-time purchase, sold through our reseller Paddle.

## What a license gives you

These points summarize the [license agreement](https://routrix.tech/hastekey/eula/). The agreement itself is the document that applies.

- A permanent license for Hastekey 1, which means every 1.x release, on up to 2 computers at a time, at home or at work.
- Updates within Hastekey 1 are included for as long as we publish them.
- A later major version may be sold separately. The version you bought keeps working.
- A license is for one person. A business buying for several people needs one license per person.

## Enter a license key

1. Choose **Edit** > **Settings**.
2. In **License**, type or paste your key into the **License key** box. A key is 25 letters and numbers, like `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`. The dashes, spaces and upper or lower case don't matter.
3. Choose **Activate**.

Hastekey checks the key for typos at once, then confirms it with the license server. Snippets expand as soon as the server answers.

## How the license is checked

- Hastekey checks the license about every 12 hours while it runs, and when the computer wakes, signs in or reconnects if a check is due.
- Each successful check lasts 14 days, so Hastekey keeps working for up to 14 days without a connection. It warns you when 7, 3 and 1 day are left. After that snippets stop expanding until one check succeeds.
- **Check Now** in **Edit** > **Settings** > **License** checks at once.
- What a check sends is listed in [PRIVACY.md](../PRIVACY.md#when-hastekey-goes-online). It never includes the key itself, your name, what you type or your snippets.

## Move to another computer

1. On the old computer, choose **Edit** > **Settings** > **License** > **Remove License**. This forgets the key there and frees its place.
2. On the new computer, enter the key as above.

A computer you can no longer reach frees its place by itself 14 days after its last check.

Your action snippets arrive turned off on a new computer. See [Importing and exporting](Importing-and-exporting.md).

## If a key isn't accepted

The message says what is wrong: a typo, a key for another version of Hastekey, a key already in use on every computer it allows, or a key the server refused.

### Error codes

| Code | Meaning | What to do |
|---|---|---|
| `HK-LIC-101` to `HK-LIC-103` | The license server couldn't be found, refused the connection or didn't answer in time | Check your internet connection and firewall. Hastekey tries again by itself |
| `HK-LIC-104` | The secure connection was changed on the way | A proxy, firewall or antivirus that inspects web traffic is the usual cause. Allow `license.routrix.tech` |
| `HK-LIC-105`, `HK-LIC-106`, `HK-LIC-108`, `HK-LIC-109` | The answer was an error, wasn't signed by Routrix, or couldn't be used | Try again later. If it stays, contact support |
| `HK-LIC-107` | This computer's clock is behind | Check the date, time and time zone |
| `HK-LIC-121` | The key was refunded | Contact support if you think this is a mistake |
| `HK-LIC-122` | The key was withdrawn | Contact support if you think this is a mistake |
| `HK-LIC-123` | Routrix has no record of this key | Check it for typos, or paste it again |
| `HK-LIC-131` | The key is already in use on every computer it allows | Choose **Show Computers**, remove it from one of them, then choose **Check Now** |
| `HK-LIC-141`, `HK-LIC-142` | The key is for another major version of Hastekey | Use the version the key is for |
| `HK-LIC-151` | Too many requests from your network | Wait. Hastekey tries again by itself |

If the message stays, write to support@routrix.tech and quote the message and the code, but don't post your key in a public issue.

## Refunds

You can ask for your money back within 30 days of your order. See the [refund policy](https://routrix.tech/refunds/).
