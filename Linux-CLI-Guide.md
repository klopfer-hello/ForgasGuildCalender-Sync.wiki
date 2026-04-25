# Linux CLI — Setup & Usage Guide

This guide walks you through installing and running **FGC Sync** as a headless CLI tool on Linux. The CLI runs a single sync cycle and exits — designed for cron or systemd timers.

> **Looking for the Windows tray app?** See the [Windows Tray App Guide](Windows-Tray-App-Guide) instead.

---

## 1. Install

Requires **Python 3.12+**. PySide6 is **not needed** — the CLI has no GUI dependency.

```bash
mkdir -p ~/projects/fgc-sync
cd ~/projects/fgc-sync
python -m venv venv
source venv/bin/activate          # bash/zsh
# source venv/bin/activate.fish   # fish
pip install "fgc-sync @ git+https://github.com/klopfer-hello/ForgasGuildCalender-Sync.git"
```

Verify:

```bash
pip show fgc-sync
fgc-sync-cli --version
```

> **Important:** The CLI entry point is `fgc-sync-cli`, not `fgc-sync`. The latter is the Windows GUI app and requires PySide6.

### Make it available system-wide (optional)

```bash
mkdir -p ~/.local/bin
ln -s ~/projects/fgc-sync/venv/bin/fgc-sync-cli ~/.local/bin/
```

Make sure `~/.local/bin` is in your `$PATH`.

---

## 2. First run — Interactive setup

Run `fgc-sync-cli` once interactively to configure it:

```bash
fgc-sync-cli
```

The setup wizard will ask you for:

1. **Language** — pick **English** (`en-UK`) or **Deutsch** (`de-DE`). Subsequent prompts (and CLI output thereafter) use the chosen language. Change it later by editing `language` in `config.json` or re-running `--setup`.
2. **WoW installation directory** — the folder containing `WTF/`, `Interface/`, etc.
3. **Account** — which WTF account folder to read
4. **Guild** — which guild's calendar to sync
5. **Discord** (optional) — paste a **setup code** from a guildmate, or enter bot token, server ID, and forum channel ID manually
6. **Google Calendar** (optional) — requires a `client_secrets.json` file

Config is saved to `~/.config/ForgasGuildCalendar-Sync/config.json` (XDG).

> **Tip:** `fgc-sync-cli --help` is rendered in your configured language. Set `language` in `config.json` (or pick it during `--setup`) to see argparse output and error messages translated.

To re-run setup later:

```bash
fgc-sync-cli --setup
```

---

## 3. Manual sync

After setup, each invocation runs a single sync cycle and exits:

```bash
fgc-sync-cli                # sync Google Calendar + Discord
fgc-sync-cli --discord-only # skip Google Calendar
```

Use `--dry-run` to preview what would happen without making changes:

```bash
fgc-sync-cli --dry-run
```

Use `--force` to delete all tracked Discord threads and recreate them from scratch (useful for recovering from inconsistent state):

```bash
fgc-sync-cli --discord-only --force
```

To run **only** the weekly raid overview thread (skip per-event threads and Google Calendar):

```bash
fgc-sync-cli --weekly-only
```

Combine with `--dry-run` to write a `weekly_preview.png` to your config directory without touching Discord — useful for previewing the rendered image before deploying:

```bash
fgc-sync-cli --weekly-only --dry-run
```

To generate a **setup code** for sharing your Discord config with guildmates:

```bash
fgc-sync-cli --export-code
```

### Weekly raid overview

If Discord is configured, every sync also maintains a single permanent forum thread (`Wöchentliche Raid Übersicht` / `Weekly Raid Overview`) with a school-timetable image of the current ISO week. Unlike per-event threads, this overview includes **every** planned raid in the week regardless of roster status. The thread persists forever — only the starter message and image are updated in place. See the [Windows guide's weekly overview section](Windows-Tray-App-Guide#weekly-raid-overview) for the visual layout.

---

## 4. Automatic sync with cron

The simplest approach — add a cron job that runs every 10 minutes:

### Wrapper script

Create `~/projects/fgc-sync/run.sh`:

```bash
#!/bin/bash
set -euo pipefail

LOCKFILE="$HOME/projects/fgc-sync/fgc-sync.lock"
CMD="$HOME/projects/fgc-sync/venv/bin/fgc-sync-cli"

# Prevent overlapping runs
exec 9>"$LOCKFILE"
if ! flock -n 9; then
  echo "$(date '+%F %T') another instance is already running, skipping"
  exit 0
fi

echo "$(date '+%F %T') starting fgc-sync-cli --discord-only"
"$CMD" --discord-only
echo "$(date '+%F %T') finished"
```

```bash
chmod +x ~/projects/fgc-sync/run.sh
```

### Cron entry

```bash
crontab -e
```

Add:

```
*/10 * * * * /home/<your-username>/projects/fgc-sync/run.sh >> /home/<your-username>/projects/fgc-sync/fgc-sync.log 2>&1
```

To keep the log from growing forever, you can trim it periodically:

```
0 4 * * * tail -n 1000 /home/<your-username>/projects/fgc-sync/fgc-sync.log > /home/<your-username>/projects/fgc-sync/fgc-sync.log.tmp && mv /home/<your-username>/projects/fgc-sync/fgc-sync.log.tmp /home/<your-username>/projects/fgc-sync/fgc-sync.log
```

---

## 5. Automatic sync with systemd (recommended)

Systemd timers are more robust than cron: they handle logging via journald, support boot delays, and show status via `systemctl`.

### Service unit

Create `~/.config/systemd/user/fgc-sync.service`:

```ini
[Unit]
Description=FGC Sync CLI

[Service]
Type=oneshot
ExecStart=/home/<your-username>/projects/fgc-sync/run.sh
WorkingDirectory=/home/<your-username>/projects/fgc-sync
```

### Timer unit

Create `~/.config/systemd/user/fgc-sync.timer`:

```ini
[Unit]
Description=Run FGC Sync every 10 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=10min
Persistent=true

[Install]
WantedBy=timers.target
```

### Enable

```bash
systemctl --user daemon-reload
systemctl --user enable --now fgc-sync.timer
```

### Check status

```bash
systemctl --user list-timers
systemctl --user status fgc-sync.service
journalctl --user -u fgc-sync.service --since today
```

---

## 6. CLI reference

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview what sync would do without making changes (also writes `weekly_preview.png` to the config dir for local review) |
| `--discord-only` | Only sync to Discord, skip Google Calendar |
| `--weekly-only` | Only sync the weekly overview thread (skip per-event threads and Google Calendar) |
| `--force` | Delete all tracked Discord threads and recreate from scratch |
| `--export-code` | Print a setup code encoding the Discord config for sharing |
| `--setup` | Re-run interactive setup |
| `--config-dir DIR` | Use a custom config directory |
| `--check-update` | Check if a newer version is available |
| `--update` | Download and install the latest version |
| `--version` | Print version and exit |
| `--about` | Show version and license information |

---

## 7. Configuration files

Config lives in `~/.config/ForgasGuildCalendar-Sync/` (XDG):

| File | Purpose |
|------|---------|
| `config.json` | All settings (WoW path, guild, Discord/Google credentials, mappings) |
| `sync.log` | Rolling log file |
| `token.json` | Cached Google OAuth token (auto-refreshed) |
| `client_secrets.json` | Your Google OAuth client ID (place it here) |

---

## 8. Updating

```bash
cd ~/projects/fgc-sync
source venv/bin/activate
fgc-sync-cli --update
```

Or manually:

```bash
pip install --upgrade "fgc-sync @ git+https://github.com/klopfer-hello/ForgasGuildCalender-Sync.git"
```

---

## 9. Troubleshooting

| Symptom | Check |
|---------|-------|
| `ModuleNotFoundError: PySide6` | You ran `fgc-sync` (GUI) instead of `fgc-sync-cli` |
| Discord "401 Unauthorized" | Bot token is wrong or regenerated — re-run `--setup` |
| Discord "403" / "404" | Bot not in server, or forum channel ID wrong, or missing permissions |
| Google Calendar not syncing | Check `sync.log` for OAuth errors; delete `token.json` to force re-auth |
| Two clients flapping / double-pinging | Update both to latest — newer clients use mtime guards and scan thread history to avoid duplicate pings |
| `fgc-sync-cli: command not found` | Activate the venv first, or create the symlink in `~/.local/bin` |
