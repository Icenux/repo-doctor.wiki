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

It needs a running **user** systemd: check it with `systemctl --user show-environment`, which must succeed (exit code `0`). In a normal desktop or SSH login session it does; in a container, a sandbox or a `su` shell it usually doesn't.

- **With user systemd** (a normal desktop login) the command installs a user timer, without root, that runs `repo-doctor scan --scheduled` at the chosen time; `schedule status` and `schedule remove` below then work with it. The sample data runs without user systemd, so it shows the next case.
- **Without user systemd** it installs nothing, exits with `2` and prints a line for `crontab -e` instead (with the path of your `repo-doctor`):

```
User systemd is not available here – scheduling will not be installed. You can add this to crontab -e:
  0 8 * * 1 /usr/bin/repo-doctor scan --scheduled
```

  `repo-doctor schedule status` then prints `The scheduled scan is not installed (repo-doctor schedule install).` (exit `0`).

Other commands:

```sh
repo-doctor schedule status    # is it installed, when did it last run
repo-doctor schedule remove    # remove the timer
repo-doctor schedule test      # send a test notification
```

Without a schedule, `repo-doctor schedule status` prints `The scheduled scan is not installed (repo-doctor schedule install).` and `repo-doctor schedule remove` prints `The scheduled scan was not installed.` (exit `0` for both).

## Notification channels

Set in `[notify]` (see [Configuration](Configuration)):

| Channel | Key | Notes |
|---|---|---|
| desktop | `desktop = true` (default) | through `notify-send` (package `libnotify`), only when a graphical session is running |
| ntfy | `ntfy_url = "https://ntfy.sh/my-topic"` | the token for ntfy uses `token_source` like a host token (`none` – the default, `env`, `cmd`, `keyring`, `file`) |
| e-mail | `email = "user@user.abc"` | through the local `sendmail` |

`repo-doctor schedule test` sends a test notification to every configured channel and reports each on its own line with `✓` or `✗`; the exit code is `1` when one of them failed. With the sample configuration only the desktop channel is on; without a desktop session it prints `✗ desktop notify-send or a graphical session is not available`.

To try the other two channels with the sample data, add them for a moment (the sample setup has an ntfy server at `https://ntfy.example.com`):

```sh
cp ~/.config/repo-doctor/config.toml ~/config.toml.bak
printf '\n[notify]\nntfy_url = "https://ntfy.example.com/my-topic"\nemail = "user@user.abc"\n' >> ~/.config/repo-doctor/config.toml
repo-doctor schedule test
cp ~/config.toml.bak ~/.config/repo-doctor/config.toml
```

It prints `✗ desktop notify-send or a graphical session is not available`, `✓ ntfy HTTP 200` and `✗ email sendmail is not installed` (exit `1`). With a working local `sendmail` the e-mail line gets `✓` too.

The text of a notification contains only repo names and counts, never secrets or file paths. `[schedule] fetch = true` makes the scheduled scan run `git fetch` first. The last scheduled run is shown in the TUI. Results of workflows and treatments that you haven't seen yet are kept in `inbox.json` in the data folder (`~/.local/share/repo-doctor/`, the last 100) and shown in **RUNNING AND WAITING** on the overview; `N` marks them all as read.

## Related

- [Command Line](Command-Line#schedule)
- [Settings](Settings)
