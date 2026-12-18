# Settings

The **Settings** screen (key `4`) edits the most common options of `~/.config/repo-doctor/config.toml`. Changes are saved immediately, and comments and manual edits in the file are kept. Everything here can also be set in the file; see [Configuration](Configuration) for all keys.

![Settings screen with the Scheduled scan, Scan on application start, Language, Editor, CLI exit code threshold, License and Custom fix templates fields](images/settings.png)

## Moving around

- `Tab` moves to the next field, `Shift+Tab` back. The screen scrolls when the focus moves below the edge.
- `space` toggles a check box (for example in **Active checks**).
- A drop-down (`▼`) opens with `Enter`; choose with the arrow keys and `Enter`.
- `d` removes the selected entry from the **Finding allowlist** table.

## Fields

| Field | Values | Default | Config key |
|---|---|---|---|
| Scheduled scan | `weekly (Monday)` or `daily` and a time (e.g. `08:00`); the buttons **Enable**, **Disable** and **Test notification** | off | `[schedule]`, see [Scheduled Scan and Notifications](Scheduled-Scan-and-Notifications) |
| Scan on application start | `off – show the last result`, `on` | off | `[ui] scan_on_start` |
| Language / Jazyk | `automatic (system language)`, `čeština`, `English` | automatic | `[ui] language` |
| Editor | `automatic ($VISUAL / $EDITOR)`, the installed editors repo-doctor knows, `custom command…`; the line below says what will run, e.g. `Will run: vi (from: default)` | automatic | `[ui] editor` |
| CLI exit code threshold (fail-on) | `▲ HIGH`, `◆ MEDIUM`, `● LOW` | HIGH | `[checks] fail_on` |
| License for the license-missing fix | `MIT`, `ISC`, `BSD-2-Clause`, `Unlicense` | MIT | `license` |
| Custom fix templates (folder, optional) | a folder, e.g. `~/.config/repo-doctor/templates`; file names and variables are in [Configuration](Configuration#custom-fix-templates) | none | `templates_dir` |
| Active checks (space toggles) | one check box per check, `▐X▌` = on | all on | `[checks] disabled` |
| Limits | numbers, see the table below | | `[limits]` |
| Ignored paths in repos (glob, comma-separated) | e.g. `vendor/**, docs/examples/**` | none | `ignore_paths` |
| Ignored repositories (name or glob, comma-separated) | e.g. `*-fork` | none | `ignore_repos` |
| Hosts with unencrypted http allowed (allow_http_hosts, comma-separated) | host names, `*.domain`, IP addresses or CIDR networks | none | `allow_http_hosts` |
| Your terms for the personal data check (my_terms, comma-separated) | your name, login, machine names | none | `my_terms` |
| MCP server for AI assistants | network: `offline only (default)` / `network checks too (OSV, hosts)`; scope: `only repos in watched folders (default)` / `other repos by path too`; buttons **Copy command for Claude Code** and **Copy JSON for Claude Desktop** | offline, watched folders | `[mcp]`, see [MCP Server](MCP-Server) |
| MCP writes (check boxes under the MCP options) | `fix branch (fix_branch) – nothing is pushed`, `allowlist exception (allowlist_add)`, `fast-forward a repo (sync_ff)`, `push the fix branch and PR/MR (publish_fix) – uses the network` | all off | `[mcp] writes`, see [MCP Server](MCP-Server#writes-off-by-default) |
| Optional tools | no fields, only the line `Manage gitleaks, clipboard, browser and notifications on the Tools screen (key 8).`; the state of the tools is on the [Tools](Tools) screen | | – |
| Finding allowlist (d removes the selected one) | hidden findings: columns **hash**, **check**, **repo**, **type** (false positive, accepted risk, test data, or empty for an own reason) and **reason**; an empty table says `empty (hide a finding with key a in the repo card)`. A line under the table names the checks you hide most often as false positives, e.g. `Most often hidden as false positives: no-remote 1× (counted from config.toml only, nothing is sent anywhere)`, or says `No finding is hidden as a false positive.` | empty | `[[allowlist]]` (`kind` is the type) |

The **Editor** is used by `o` on the [Repo Card](Repo-Card): it opens the file of the finding. An editor repo-doctor knows (vi, vim, nvim, nano, micro, kak, hx/helix, emacs, emacsclient, gedit, code, codium, subl, zed, kate) opens it at the line of the finding; any other command gets only the path of the file. If the chosen editor is not installed, the line below the field warns `⚠ not installed, choose another`.

### Limits

| Field | Default | Config key |
|---|---|---|
| large file (MB) | 5.0 | `[limits] large_file_mb` |
| binary outside LFS (KB) | 1024 | `[limits] binary_file_kb` |
| stale branch (days) | 90 | `[limits] stale_branch_days` |
| forgotten stash (days) | 30 | `[limits] stash_days` |
| no pulse (days) | 90 | `[limits] no_pulse_days` |
| inactive PR (days) | 30 | `[limits] stale_pr_days` |
| history scan limit (s) | 60.0 | `[limits] history_timeout_s` |
| git command limit (s) | 30.0 | `[limits] git_timeout_s` |
| scan history (count) | 30 | `[limits] history_size` |
| hosting API cache (min) | 15 | `[limits] http_cache_minutes` |
| registry and OSV cache (h) | 24 | `[limits] registry_cache_hours` |
| max. file for secret scan (KB) | 1024 | `[limits] max_file_kb` |

## Steps: turn off a check

1. Press `4`.
2. Press `Tab` five times. The focus is now in **Active checks (space toggles)**: the list has a frame and its first item, `autorun-files`, is highlighted.
3. Press `space`. The `X` of `autorun-files` turns dim: the check is now off (a bright `X` means on, a dim one off; the `X` itself stays). (Move with the arrow keys to turn off another check.)
4. The change is saved at once: `config.toml` now ends with

   ```toml
   [checks]
   disabled = ["autorun-files"]
   ```

   and the next scan skips the check. `space` again turns it back on.

## Steps: remove a hidden finding

1. Hide a finding on the [Repo Card](Repo-Card#hiding-a-finding-allowlist) first (`a`).
2. On Settings, press `Tab` until the focus is in the **Finding allowlist** table (it is the last part of the page) and select the entry. `d` removes an entry only in this table. Elsewhere on the page it says `Move to the allowlist table first (tab).`, and in a text field (for example **Ignored paths**) it is typed into the field and saved like any other letter, so press it only when the table has the focus.
3. Press `d`. The **Remove from allowlist** dialog asks `Remove exception <hash> (<check>)?` and shows the reason. **Cancel** is selected.
4. Press `Tab` to select **Remove** and press `Enter`. The status line says `Removed from the allowlist – the finding shows again after the next scan (<check>).`

## Related

- [Configuration](Configuration) – every key with its type and default
- [Keyboard Shortcuts](Keyboard-Shortcuts#settings)
