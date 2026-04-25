# Windows Tray App — Setup & Usage Guide

This guide walks you through downloading, installing, configuring, and using **FGC Sync** as a Windows system tray application. The tray app runs in the background, watches your WoW SavedVariables file, and automatically syncs raid events to Google Calendar and/or Discord.

> **Looking for the headless Linux/cron version?** See the [README](https://github.com/klopfer-hello/ForgasGuildCalender-Sync#linux--pip-install-headless-cli) instead.

---

## 1. Download

1. Open the [latest release page](https://github.com/klopfer-hello/ForgasGuildCalender-Sync/releases/latest).
2. Under **Assets**, download **`FGC-Sync.exe`**.
3. Save it somewhere permanent — e.g. `C:\Tools\FGC-Sync\FGC-Sync.exe`. The tool stores its config in `%APPDATA%\ForgasGuildCalendar-Sync\`, so the `.exe` location itself doesn't matter.

> **Windows SmartScreen warning?** The executable is unsigned. Click **More info → Run anyway** the first time. You can verify integrity by comparing against the GitHub Actions build log linked from the release.

![GitHub release page](screenshots/01-github-release.png)

---

## 2. First launch — Setup Wizard

Double-click `FGC-Sync.exe`. On first launch, a **Setup Wizard** opens automatically. It walks you through five steps:

### Step 1 — Language

Pick the language used by the application — currently **English** (`en-UK`) or **Deutsch** (`de-DE`). The choice takes effect immediately, so the rest of the wizard appears in your selected language. You can change it later in **Settings**.

### Step 2 — WoW directory

Pick your World of Warcraft installation folder (the one that contains `WTF\`, `Interface\`, etc.).

![Setup wizard: WoW directory](screenshots/02-wizard-wow-path.png)

### Step 3 — Account & Guild

The wizard scans `WTF\Account\` and lets you pick which account and guild to sync. The character list is detected automatically from `FGC_DB.profileKeys`.

![Setup wizard: account and guild](screenshots/03-wizard-account-guild.png)

### Step 4 — Discord (optional)

If you want per-event Discord forum threads with roster images and member pings, enable Discord here. There are two ways to configure it:

**Option A — Setup code** (easiest): if someone in your guild already has FGC Sync configured, they can generate a setup code with `fgc-sync-cli --export-code`. Paste the code into the **Setup code** field and click **Import** — the bot token, server ID, and forum channel ID are filled in automatically.

**Option B — Manual**: enter the three fields yourself:

- **Bot Token** — from [Discord Developer Portal](https://discord.com/developers/applications)
- **Server (Guild) ID** — right-click your server icon → Copy Server ID (Developer Mode required)
- **Forum Channel ID** — right-click the forum channel → Copy Channel ID

See the [Discord Bot Setup](#6-discord-bot-setup) section below for the full bot creation walkthrough. You can also skip this step and configure it later in **Settings**.

![Setup wizard: Discord](screenshots/04-wizard-discord.png)

### Step 5 — Google Calendar (optional)

If you want raids you're signed up for to appear in your personal Google Calendar:

1. Provide a `client_secrets.json` from a Google Cloud OAuth client (see [Google Calendar Setup](#7-google-calendar-setup) below).
2. Pick a target calendar from the dropdown (the wizard fetches your calendar list after you authenticate).

You can skip this step and configure it later in **Settings**.

![Setup wizard: Google Calendar](screenshots/05-wizard-google.png)

After finishing the wizard, the tray icon appears in the system tray (bottom-right of the taskbar).

---

## 3. Tray Icon & Menu

Right-click the purple **G** icon in the system tray to open the menu:

![Tray menu](screenshots/06-tray-menu.png)

| Menu entry | What it does |
|------------|--------------|
| **Last sync: HH:MM — status** | Read-only status line showing the last sync result |
| **Preview Sync...** | Opens a dialog showing what the next sync would change in Google Calendar (create/update/delete) without applying anything |
| **Sync Now** | Trigger a sync immediately |
| **Settings...** | Reconfigure WoW path, guild, Discord, Google Calendar, timezone, default duration |
| **Open Log File** | Opens `%APPDATA%\ForgasGuildCalendar-Sync\sync.log` in the OS default viewer (handy for troubleshooting) |
| **Start with Windows** | Toggle: creates/removes a Startup shortcut so the tray app launches at login |
| **Update to vX.Y.Z...** | Visible only when a newer release is available — click to download and install |
| **About...** | Version, license, GitHub link |
| **Quit** | Stop the tray app |

---

## 4. How automatic sync works

Once running, the tray app syncs in three ways:

1. **File watcher** — watches the `WTF\Account\<id>\SavedVariables\` folder. Whenever you `/reload`, log out, or switch characters, WoW rewrites `ForgasGuildCalendar.lua`, and a sync triggers ~2 seconds later.
2. **Poll timer** — runs a sync every 5 minutes regardless, as a fallback.
3. **Manual** — **Sync Now** from the tray menu.

After every sync the tray icon shows a brief notification with the result (e.g. _"Synced 3 events"_).

---

## 5. Settings dialog

Open via **right-click → Settings...**. You can change:

- **Language** — switch between English and Deutsch on the fly
- **WoW directory** and account folder
- **Guild** (dropdown of guilds present in your SavedVariables)
- **Timezone** (default `Europe/Berlin`)
- **Default event duration** (in hours)
- **Google Calendar** target
- **Discord** bot token, server ID, forum channel ID

> **Note:** changing `discord_guild_id` or `discord_forum_id` automatically wipes the local `discord_message_mapping`, so the next sync will recreate threads under the new server/forum.

![Settings dialog](screenshots/07-settings-dialog.png)

---

## 6. Discord Bot Setup

If you enabled Discord during the wizard, you need a Discord bot. Steps:

1. Go to [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**.
2. **Bot** tab → **Add Bot** → **Reset Token** and copy it. Enable **Server Members Intent** (required so the bot can resolve WoW character names to Discord members).
3. **OAuth2 → URL Generator** → scope **`bot`**, permissions: **Send Messages**, **Manage Threads**, **Read Message History**.
4. Open the generated URL and invite the bot to your server.
5. In Discord, create a **forum channel** for raid threads (e.g. "Raids").
6. Right-click the forum channel → **Edit Channel → Permissions** → add the bot's role with **Manage Threads** and **Send Messages in Threads** (scoped to this channel only).
7. (Recommended) Set the forum's **"Hide After Inactivity"** to **1 Week** so old threads don't clutter the view.
8. Right-click the forum channel → **Copy Channel ID** (requires User Settings → Advanced → **Developer Mode** enabled).
9. Right-click the server icon → **Copy Server ID**.
10. Paste **Bot Token**, **Server ID**, and **Forum Channel ID** into the Settings dialog.

![Discord developer portal: Bot tab with Server Members Intent](screenshots/08-discord-bot-intent.png)
![Discord bot permissions](screenshots/09-discord-category-permissions.png)
![Discord forum: Hide After Inactivity setting](screenshots/10-discord-threads-hide-after-inactivity.png)

### Weekly raid overview

In addition to the per-event threads, the bot maintains a single **permanent** forum thread named `Wöchentliche Raid Übersicht` (de-DE) or `Weekly Raid Overview` (en-UK) that shows the current ISO week's schedule as a school-timetable-style image:

- 7 day columns (Mon–Sun) × hourly rows. The visible hour range is dynamic — it shrinks/grows to fit your week's actual raid times.
- Each raid cell shows the short raid name, time range (`20:00–22:30`), raid leader (`RL: <name>`), `Bestätigt` (= confirmed), and `Angemeldet` (= confirmed + signed). Labels are translated for English.
- Parallel raids on the same day sit side-by-side in equal-width lanes.
- The thread itself persists forever — every sync edits the **starter message in place** with a fresh image and a text summary like:

  ```
  **Raid Übersicht — KW 16 / 2026**
  13.04.2026 – 19.04.2026
  3 Raid(s) geplant
  ```

  (English: `Raid Overview — CW 16 / 2026` / `3 raid(s) scheduled`.)

- Unlike per-event threads, the weekly overview **includes every planned raid in the week regardless of roster status** — not just those with a confirmed group.
- A thread created under one language is adopted (not duplicated) after switching the application language.

### How forum threads, pings & roster images work

For each raid in the next 7 days that has a **confirmed roster** (group assignments):

- A **forum thread** is created, named with weekday, date, time, and short raid name. Format depends on your selected language: `Do 03.04. 20:00 — Gruul mit Forga` (de-DE) or `Thu 03.04. 20:00 — Gruul with Forga` (en-UK). Threads created under one language stay discoverable after switching to the other — no orphaned duplicates.
- A **roster image** is rendered (groups, roles, class icons, footer counts) and posted as the thread's starter message. Image labels (Confirmed/Bestätigt, Signed/Angemeldet, day names, etc.) follow the selected language.
- A ping message is posted listing every confirmed member that the bot can match to a Discord member (case-insensitive substring match against nickname / display name / username). The label is `Confirmed:` (en-UK) or `Bestätigt:` (de-DE).
- When the roster changes, the image is updated in place and a `Newly confirmed:` / `Neu bestätigt:` message pings only the people added since the last sync.
- Members who weren't yet in the Discord server when the thread was created are **retried on every sync** — once they join, the next sync will ping them.
- The bot's ping-history scan recognizes prior pings in **either language**, so switching language does not cause re-pings.
- Threads are auto-deleted **24 hours after the raid** ends.

---

## 7. Google Calendar Setup

If you enabled Google Calendar:

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a project.
2. **APIs & Services → Library** → enable **Google Calendar API**.
3. **APIs & Services → Credentials** → **Create credentials → OAuth client ID** → **Desktop app**.
4. Download the JSON file and save it as **`client_secrets.json`** in:
   - `%APPDATA%\ForgasGuildCalendar-Sync\client_secrets.json`
5. Restart the tray app. The first sync will open a browser window for you to grant calendar access. After approval, the token is cached so you won't be asked again.
6. In the Settings dialog, pick the calendar you want events to land in.

### What gets synced

For each upcoming event where one of your characters is **Signed** or **Confirmed**:

- **Summary**: `[Raid] Event Title (CharacterName)`
- **Start**: server date + `serverTimeMinutes`, in `Europe/Berlin` (or your configured timezone)
- **Duration**: configurable, default 3 hours
- **Description**: comment + participant counts + roster
- **Location**: raid name

Events you decline or that get deleted in the addon are removed from Google Calendar automatically.

---

## 8. Auto-update

The tray app checks GitHub Releases at startup and every 6 hours. When a newer version is available, an **"Update to vX.Y.Z..."** entry appears in the menu. Click it to download and install — the app will close and a small `.cmd` script swaps the executable, then you can launch it again.

---

## 9. Configuration files

All state lives in `%APPDATA%\ForgasGuildCalendar-Sync\`:

| File | Purpose |
|------|---------|
| `config.json` | All settings (WoW path, guild, Discord/Google credentials, mappings) |
| `sync.log` | Rolling log file — open via **Open Log File** in the tray menu |
| `token.json` | Cached Google OAuth token (auto-refreshed) |
| `client_secrets.json` | Your Google OAuth client ID (you put this here) |

Back up `config.json` if you want to preserve your event mappings across reinstalls.

---

## 10. Troubleshooting

| Symptom | Check |
|---------|-------|
| Tray icon doesn't appear | Run from a terminal to see startup errors, or check `sync.log` |
| "401 Unauthorized" in Discord errors | Bot token is wrong or was regenerated — re-paste it in Settings |
| Discord errors with "403" or "404" | Bot is not in the server, or forum channel ID is wrong, or bot lacks Manage Threads / Send Messages in Threads on the forum channel |
| Google Calendar events not appearing | Check `sync.log` for OAuth errors; delete `token.json` to force re-auth |
| Two clients are flapping channels / double-pinging | Update both clients to the latest version — newer clients embed the SavedVariables mtime in image filenames, skip syncing if their data is older, and scan thread history to avoid duplicate pings |
| No sync happening at all | Check that **Sync Now** works manually; if yes, the file watcher may need a `/reload` in WoW to retrigger |

If you're stuck, open the log file (**Open Log File** menu entry) and grep for `ERROR` or `WARNING` lines. For bug reports, attach the relevant log excerpt to a [GitHub issue](https://github.com/klopfer-hello/ForgasGuildCalender-Sync/issues).
