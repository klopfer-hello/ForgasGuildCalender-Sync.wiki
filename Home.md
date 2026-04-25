# FGC Sync Wiki

> ## Disclaimer
> This is an independent, community-made tool. It is **not affiliated with, endorsed by, or related to** the developers or maintainers of the [Forga's Guild Calendar](https://github.com/ForgaNet/ForgasGuildCalendar) addon. All trademarks and product names belong to their respective owners.

Welcome! **FGC Sync** is a companion tool for the [Forga's Guild Calendar](https://github.com/ForgaNet/ForgasGuildCalendar) WoW addon. It reads raid/event data from the addon's SavedVariables and syncs it to **Google Calendar** and/or **Discord** (per-event channels with rendered roster images and member pings).

## Guides

- **[Windows Tray App Guide](Windows-Tray-App-Guide)** — download, install, and use the system tray app on Windows. Covers the setup wizard, tray menu, Discord bot setup, Google Calendar setup, and troubleshooting.
- **[Linux CLI Guide](Linux-CLI-Guide)** — install the headless CLI via pip, run with cron or systemd timers. No GUI or PySide6 needed.

## Quick links

- [Latest release](https://github.com/klopfer-hello/ForgasGuildCalender-Sync/releases/latest)
- [Source on GitHub](https://github.com/klopfer-hello/ForgasGuildCalender-Sync)
- [Report an issue](https://github.com/klopfer-hello/ForgasGuildCalender-Sync/issues)
- [README](https://github.com/klopfer-hello/ForgasGuildCalender-Sync#readme) — installation for Windows (exe / pip) and Linux (headless CLI)

## What it does

- **Discord Bot** — creates per-event channels, posts roster images (groups, roles, class icons), pings confirmed members, retries late joiners, auto-deletes channels 24 h after the raid.
- **Google Calendar** — syncs raids you're signed up for to your personal calendar with title, time, duration, location, and roster.

Both features are independent — configure either or both.

**Languages:** English (`en-UK`) and Deutsch (`de-DE`). The first prompt of the setup wizard (CLI and GUI) lets you pick — you can change it later in Settings. CLI `--help` is also localized.
