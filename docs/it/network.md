# Network requirements

This page lists every connection Hastekey makes. It is for network and security teams that manage firewalls, proxies and DNS filters.

**Applies to:** Hastekey 1.0.5
**Last checked:** December 15, 2026

## Connections Hastekey makes

All connections are outbound, and all come from `hastekey.exe`. Hastekey doesn't listen for connections.

| FQDN | Protocol and port | When | What is sent | Required | If it's blocked |
|---|---|---|---|---|---|
| `license.routrix.tech` | HTTPS, TCP 443 | When Hastekey starts its trial, when someone activates or removes a key, about every 12 hours, and after wake, sign-in or reconnect if a check is due | The license request described below | Yes | The trial can't start and a key can't be activated. A licensed computer stops expanding snippets 14 days after its last successful check |
| `routrix.tech` | HTTPS, TCP 443 | Hastekey 1.0.4 and later, only after a person chooses **Update now** | Nothing but the request for the installer file | No | The update can't download. Hastekey keeps working; the person can download the installer from the website instead |
| `feedback.routrix.tech` | HTTPS, TCP 443 | Only after a person chooses **Send** | The report the person can read before sending | No | The report stays on the computer as a draft. Nothing else changes |
| `time.cloudflare.com` | NTP, UDP 123 | Only when the license server can't be reached | A standard 48-byte time request | No | Nothing. Hastekey uses the times it already has |

DNS lookups for these names go to the DNS servers set in Windows.

Windows can make connections of its own for a program, such as proxy detection and certificate checks. They aren't listed here.

### Allow names, not IP addresses

The Routrix services run on Cloudflare. Their IP addresses are shared with other sites and can change. Allow the names in the table.

## Requests in detail

| Purpose | Method and URL | Size | How often |
|---|---|---|---|
| Start or confirm the trial | `POST https://license.routrix.tech/v2/trial` | Less than 1 KB | When the trial starts, and again until the server has answered |
| Confirm the license | `POST https://license.routrix.tech/v2/lease` | Less than 1 KB | About twice a day |
| Remove a license | `POST https://license.routrix.tech/v2/release` | Less than 1 KB | When someone chooses **Remove License** |
| Download an update | `GET https://routrix.tech/updates/hastekey/HastekeySetup-<version>.exe` | The installer, at most 512 MB | Once, after **Update now**. The address comes from the signed license answer and must start with `https://routrix.tech/updates/hastekey/` |
| Send feedback | `POST https://feedback.routrix.tech/v1/reports` | At most 96 KB | Once per report. If it fails, up to 3 more tries with short pauses |

While a computer has no valid answer from the license server, Hastekey asks again every 5 minutes.

**User agents**

- License server: `Hastekey/<version> (license)`
- Update download: `Hastekey/<version> (update)`
- Feedback: `Hastekey/<version> (Windows <version>)`

**What a license request contains**

- The product name, the major version and the Hastekey version
- A hash of the license key. A trial request has no key
- Up to three one-way ids for the computer, made from the Windows MachineGuid, the SMBIOS system UUID and the serial number of the system disk
- A random one-time number

It never contains the key itself, the user's name, the computer's name, typed text or snippets. A request to remove a license has no version numbers.

The ids are the same each time for the same computer, so they aren't anonymous.

**What the license server answers**

The answer is signed with Ed25519, and Hastekey checks the signature. A changed or fake answer can't turn Hastekey on.

## TLS, certificates and proxies

- Hastekey uses WinHTTP, which is part of Windows. It uses the Windows proxy settings, including automatic ones, and the Windows certificate store.
- It uses HTTPS only and never follows redirects.
- It waits up to 10 seconds for the license server and 15 seconds for feedback.
- If a proxy that inspects TLS traffic breaks the license check, Hastekey shows error `HK-LIC-104`. Exclude `license.routrix.tech` from inspection.

## Links that open in the browser

These addresses open in the person's default browser when they choose a link or button. The traffic comes from the browser, not from `hastekey.exe`.

| Address | What opens it |
|---|---|
| `https://hastekey.routrix.tech/` | The download button for a new version |
| `https://accounts.routrix.tech/` | **Open My Account**, in the list of computers that use a license |
| `https://github.com/Routrix-Technologies-LLC/HasteKey/issues` | **Contact support...** and the link to a sent report |

Snippets can contain links too. Those are the user's own.

## Computers without an internet connection

- **Never connected:** the trial can't start and a key can't be activated, so snippets don't expand.
- **Licensed, then offline:** snippets expand for 14 days after the last successful check. Hastekey warns the user when 7, 3 and 1 day are left.
- **Trial started, then offline:** the trial counts down as usual.
- **After that:** snippets stop expanding. People can still view, edit, import and export them.

There is no offline license today.

## Related pages

- [Security overview](security.md)
- [Deploy and manage](deploy.md)
- [License error codes](../Licensing-and-the-trial.md#error-codes)
