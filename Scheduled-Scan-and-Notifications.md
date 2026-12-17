# Scheduled Scan and Notifications

repo-doctor can scan your repositories regularly in the background and tell you only about **changes** since the previous scan: new HIGH findings, a repo that became public with sensitive content, and new vulnerable dependencies.

## Turn it on in the TUI

1. Press `4` (Settings). The first field is **Scheduled scan**; its state line says whether it is installed.
2. The focus starts in the **Language** field further down; `Shift+Tab` moves up. The interval (`weekly (Monday)` or `daily`) and the time (`08:00`) are above the buttons; the defaults are weekly at 08:00. To change them, go up with `Shift+Tab` (six times from **Language** to the interval).
3. From **Language**, press `Shift+Tab` four times (**Scan on application start** → **Test notification** → **Disable** → **Enable**), then `Enter`, and confirm the dialog **Enable the scheduled scan**.
4. **Test notification** sends a test notification through the configured channels; **Disable** removes the schedule.

## Turn it on from the command line

```sh
repo-doctor schedule install --interval weekly --time 08:00
```

This creates a **user** systemd timer `~/.config/systemd/user/repo-doctor.timer` that runs `repo-doctor scan --scheduled`. Nothing is installed as root. Without user systemd (for example in a container), it installs nothing, exits with `2` and prints a line for `crontab -e` instead:

```
User systemd is not available here – scheduling will not be installed. You can add this to crontab -e:
  0 8 * * 1 /usr/bin/repo-doctor scan --scheduled
```

Other commands:

```sh
repo-doctor schedule status    # is it installed, when did it last run
repo-doctor schedule remove    # remove the timer
repo-doctor schedule test      # send a test notification
```

With systemd, `systemctl --user list-timers repo-doctor.timer` shows the next run. Without a schedule, `repo-doctor schedule status` prints `The scheduled scan is not installed (repo-doctor schedule install).`

## Notification channels

Set in `[notify]` (see [Configuration](Configuration)):

| Channel | Key | Notes |
|---|---|---|
| desktop | `desktop = true` (default) | through `notify-send` (package `libnotify`), only when a graphical session is running |
| ntfy | `ntfy_url = "https://ntfy.sh/my-topic"` | the token for ntfy uses `token_source` like a host token (`none` – the default, `env`, `cmd`, `keyring`, `file`) |
| e-mail | `email = "user@user.abc"` | through the local `sendmail` |

`repo-doctor schedule test` reports every channel, e.g. `✗ desktop notify-send or a graphical session is not available` when there is no desktop session (exit code `1`).

The text of a notification contains only repo names and counts, never secrets or file paths. `[schedule] fetch = true` makes the scheduled scan run `git fetch` first. The last scheduled run is shown in the TUI. Results of workflows and treatments that you haven't seen yet are kept in `inbox.json` in the data folder (`~/.local/share/repo-doctor/`, the last 100) and shown in **RUNNING AND WAITING** on the overview; `N` marks them all as read.

## Related

- [Command Line](Command-Line#schedule)
- [Settings](Settings)
