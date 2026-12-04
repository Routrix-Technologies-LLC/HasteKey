# Hastekey for IT administrators

These pages help you review, allow and manage Hastekey on company computers. They are for IT, network and security teams.

**Applies to:** Hastekey 1.0.2
**Last checked:** December 3, 2026

## Start here

| If you want to | Read |
|---|---|
| Allow Hastekey through a firewall or proxy | [Network requirements](it/network.md) |
| Do a risk assessment | [Security overview](it/security.md) |
| See every file and registry value | [Files, registry and data](it/data.md) |
| Turn off feedback or updates with policy | [Deploy and manage](it/deploy.md) |

## Summary

- Hastekey is a text expander for Windows. One program, `hastekey.exe`, runs with the rights of the person who starts it.
- It installs for one user and needs no administrator rights. It installs no service, driver or scheduled task.
- It reads keystrokes in every program to find the user's abbreviations. It keeps the last 32 characters in memory, and never writes them to disk or sends them.
- It connects to `license.routrix.tech` to start the trial and confirm the license. This can't be turned off.
- It sends feedback only when a person chooses **Send**. You can turn feedback off with policy.
- It has no telemetry, analytics or advertising, and needs no account. A Routrix account is optional.

## Contact

- Questions: support@routrix.tech, or [open an issue](https://github.com/Routrix-Technologies-LLC/HasteKey/issues/new/choose). Issues are public.
- Security problems: follow the [security policy](../SECURITY.md).
