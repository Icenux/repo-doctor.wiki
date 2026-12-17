# FAQ

## Installation and start

### The command `repo-doctor` is not found

The tarball installs the command to `~/.local/bin`. Add the folder to `PATH`, for example in `~/.profile`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

and open a new terminal. The Arch, `.deb` and `.rpm` packages install the command to `/usr/bin`. See [Installation](Installation).

### Without arguments it prints the help instead of the application

The TUI runs only in an interactive terminal. In a script, through a pipe or in CI, the help is printed instead. Use the commands there, for example `repo-doctor scan` (see [Command Line](Command-Line)).

### repo-doctor asks for a wider window

The TUI needs at least 80 columns. Widen the window or make the font smaller; the screen comes back by itself. See [Basic Usage](Basic-Usage#narrow-terminals).

### Do I need `uv`, `npm` or Python for the fixes?

No. repo-doctor writes the fixes itself, including updates of vulnerable dependencies in `uv.lock` and `package-lock.json` from the PyPI and npm registry data. `git` is enough.

### How do I switch the language (English / Czech)?

In **Settings › Language / Jazyk** (applies after a restart), once with `--lang en` or `--lang cs`, or with the variable `REPO_DOCTOR_LANG`. By default it follows the system: the first of `LC_ALL`, `LC_MESSAGES` and `LANG` that is set decides; `cs_*` and `sk_*` mean Czech, anything else (including `C` and `POSIX`) English.

### How does repo-doctor know about a new version?

Once a day it asks GitHub Releases (not in offline mode; turn it off with `[updates] check = false`). `.deb` and `.rpm` packages update with the system, Arch packages with `sudo pacman -U` of the new release, a tarball with `repo-doctor update`. See [Installation](Installation#updates).

## Findings

### The secret scan says it would be more accurate with gitleaks

repo-doctor has a built-in secret scanner; `gitleaks` is faster and knows more kinds of secrets. Install it on the [Tools](Tools) screen (`8`, then `i`) or with `repo-doctor tools --install`.

### A finding is a false positive (a test key and so on)

On the [Repo Card](Repo-Card), select the finding and press `a`: it goes to the **allowlist** with your reason and is no longer shown. Remove it in [Settings](Settings) (`d`). For one repo you can use `.repo-doctor.toml`. In files, a `repo-doctor:allow` (or `gitleaks:allow`) comment on the line works too.

### A repo is in the group CANNOT BE CHECKED

Git refused to open it, most often because the folder belongs to another user (`dubious ownership`). See the check `unsafe-ownership` on [Checks](Checks).

### The history scan ended with a `scan-incomplete` finding

A big repo did not finish the history scan in the time limit. Raise **history scan limit (s)** in [Settings](Settings) (`[limits] history_timeout_s`) and scan again (`r`).

### Where are the groups CRITICAL / WATCH / NO PULSE / HEALTHY?

The overview now groups repos by their most severe finding: **HIGH / MED / LOW / NO FINDINGS** (and **CANNOT BE CHECKED**). The pulse is a column and a number in the summary. In the JSON report `repos[].band` has the new values and `schema_version` is 2.

## Hosts and publishing

### Host checks are "unavailable"

The host can't be reached (VPN or Tailscale off, an outage), or the token lacks permissions. `T` on the Hostings screen (or `repo-doctor forges test`) tests the connection and says why. The rest of the scan is not affected. See [Folders and Hosts](Folders-and-Hosts#test-the-connection).

### My Forgejo runs only on http://

By default repo-doctor refuses unencrypted connections. If the network is trusted (a VPN), allow the host in **Settings › Hosts with unencrypted http allowed** or in `allow_http_hosts`. See [Folders and Hosts](Folders-and-Hosts#self-hosted-forgejo-behind-tailscale).

### Merge is not offered / the workflow stopped

A merge on the host is possible only after a finished **green** CI and when the host reports the PR as mergeable. The **4 MERGE** card on [Publishing Fixes](Publishing-Fixes) says why it isn't possible yet. The **heal and carry through** workflow stops when CI fails, when no CI starts within 90 s (it never merges blindly), on a conflict or when the host refuses a step. The branch and the PR stay; `D` on the Publishing Fixes page continues. Without a token with write permission the workflow stops before it creates the branch.

### I have a custom SSH wrapper and fetch doesn't work

Set `ssh_batch_mode = false` in the configuration. repo-doctor then doesn't add `-o BatchMode=yes`. The SSH command comes from `GIT_SSH_COMMAND` or the global `core.sshCommand`.

### The MCP server doesn't see a repo outside the watched folders

The MCP server sees only the watched folders (`[mcp] restrict_to_roots = true`). Set it to `false` to allow other repos by path. See [MCP Server](MCP-Server).

## Other

### Where is the light theme / the `t` key?

They were removed. repo-doctor has one theme of its own (black background, green frames and text). The command palette (`Ctrl+P`) doesn't offer Textual's **Theme** command either (up to version 0.4.8 it did, and another theme ended the application with a stylesheet error). The keys `ui.theme` and `ui.show_sidebar` in old configurations are ignored. The left panel of the overview hides by itself in a narrow terminal (below 100 columns).

### Where do I report a bug or suggest an improvement?

In the [issues on GitHub](https://github.com/Icenux/repo-doctor/issues).
