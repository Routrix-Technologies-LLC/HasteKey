# Deploy and manage

This page covers installation, policy settings and removal. It is for administrators who manage Windows computers.

**Applies to:** Hastekey 1.0.5
**Last checked:** December 15, 2026

## Before you start

- Hastekey needs Windows 10 version 1607 (build 14393) or later, or Windows 11. 64-bit only.
- It installs for one user, in `%LOCALAPPDATA%\Programs\Hastekey`. Each person who uses a shared computer needs their own installation.
- Allow the addresses in [Network requirements](network.md).
- A license is for one person, on up to 2 computers.

## Policy values

Hastekey reads these values from `Software\Policies\Routrix\Hastekey`, under `HKEY_LOCAL_MACHINE` for everyone on the computer or `HKEY_CURRENT_USER` for one person. Standard users can't write there.

| Value | Type | Data | What it does |
|---|---|---|---|
| `DisableFeedback` | REG_DWORD | `1` | Turns off feedback and crash reports |
| `FeedbackUrl` | REG_SZ | An `https://` address | Sends reports to your own relay instead of ours. Other addresses are ignored |
| `DisableUpdateCheck` | REG_DWORD | `1` | Stops Hastekey from offering updates. The license check still runs |

Set each value in one of the two places, not both.

No policy value can deploy a license key, or send the license check through your own server.

### Set a value with Group Policy

1. Open a Group Policy Object in the Group Policy Management Editor.
2. Go to **Computer Configuration** > **Preferences** > **Windows Settings** > **Registry**.
3. Select **New** > **Registry Item**.
4. Set **Hive** to `HKEY_LOCAL_MACHINE` and **Key Path** to `Software\Policies\Routrix\Hastekey`.
5. Enter the value name, type and data from the table.

Hastekey has no ADMX template.

### Set a value by hand

Run this in Command Prompt as an administrator. It turns feedback off for everyone on the computer.

```cmd
reg add "HKLM\Software\Policies\Routrix\Hastekey" /v DisableFeedback /t REG_DWORD /d 1 /f
```

To undo it, delete the value:

```cmd
reg delete "HKLM\Software\Policies\Routrix\Hastekey" /v DisableFeedback /f
```

### Check a value

```cmd
reg query "HKLM\Software\Policies\Routrix\Hastekey" /v DisableFeedback
```

The output includes `DisableFeedback    REG_DWORD    0x1`. Restart Hastekey after you change a value.

## Update

Hastekey doesn't install updates by itself. Run the new installer over the old version. It closes Hastekey first, and keeps snippets and settings.

## Remove

1. If the computer has a license, choose **Edit** > **Settings** > **License** > **Remove License** first. This frees its place for another computer. A place that isn't freed this way becomes free 14 days after the last check.
2. Uninstall Hastekey in Windows Settings, under **Apps**.

The uninstaller asks whether to delete snippets and settings. [Files, registry and data](data.md#what-an-uninstall-removes) lists what stays.

## Related pages

- [Network requirements](network.md)
- [Security overview](security.md)
