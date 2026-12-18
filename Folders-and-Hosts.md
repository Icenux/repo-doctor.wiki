# Folders and Hosts

repo-doctor scans the git repositories in your **watched folders** (key `1`) and can connect to the **git hosts** they live on (key `2`). Both are saved to `~/.config/repo-doctor/config.toml`.

## Folders

![Folders screen with the watched folder ~/projekty, depth 1, no exclude patterns, symlinks no and 4 repositories](images/folders.png)

Press `1`. The table lists every watched folder with its **status** (`● on` / off), **path**, **depth**, **exclude patterns**, **symlinks** and the number of **repositories** found.

### Add a folder

1. Press `n`. The **Add folder** dialog opens.

   ![Add folder dialog with the fields Path, Search depth, Exclude patterns and the Follow symlinks and Enabled check boxes](images/folder-dialog.png)

2. Fill in the fields. In **Path**, `Tab` first accepts the folder suggested after your text (e.g. `~/projekty` → `~/projekty/`, then the first subfolder `~/projekty/api/`); it moves to the next field only when nothing is suggested. So type the path and then either save right away (step 3; the depth is filled in from the suggestion) or press `Shift+Tab` seven times to get back to **Search depth** without changing the path. In the other fields `Tab` moves to the next field:

   | Field | Meaning | Default |
   |---|---|---|
   | Path (tab completes the suggestion) | the folder; `Tab` completes a suggested path; the path must exist | – |
   | Search depth (0–12) | how many levels below the folder are searched | 3; after you enter the path, the dialog replaces it with the suggested depth and shows e.g. `found 4 repositories · suggested depth 1` |
   | Exclude patterns (comma-separated, e.g. `**/archive/**`) | glob patterns of folders to skip | none |
   | Follow symlinks | descend into symbolic links | off |
   | Enabled | scan this folder | on |

3. Press `Ctrl+S` (or `Enter`) to save, `Esc` to cancel. The new row appears in the table.

### Other actions

- `e` edits the selected folder (the same dialog).
- `space` enables or disables it temporarily (its repos are not scanned).
- `d` removes it from the configuration (the folder on disk is untouched). The **Remove folder** dialog asks `Stop watching ~/projekty?` and says `Nothing is deleted from disk – it is only removed from config.toml.`; **Cancel** is selected, `Tab` and `Enter` remove it.

### How discovery works

- it walks the folder down to the configured depth, skipping `node_modules`, `.venv`, `target`, `dist` and similar folders,
- it doesn't descend into nested repositories (submodules belong to their parent),
- it doesn't follow symlinks unless the folder allows it (`follow_symlinks = true`),
- the same repo reachable by two paths is counted once (by its real path).

To scan other folders just once without saving them, pass them on the command line: `repo-doctor ~/other-folder` (see [Command Line](Command-Line)). The scan starts right away; the next plain `repo-doctor` shows your usual folders and their last result again.

## Hosts

![Hostings screen with the host forgejo: connection nekdo with 3 repos, type forgejo, TLS verified, token from the FORGEJO_TOKEN variable](images/hosts.png)

Press `2`. The table lists the connected hosts: **name**, **connection**, **type**, **TLS**, **token** (where it comes from, never its value), **URL** and **user / org**. Connecting is optional: the scan only reads from the host; only a PR/MR and a merge from [Publishing Fixes](Publishing-Fixes) write to it, after your confirmation.

### Test the connection

1. Select the host and press `T`.
2. The **connection** column changes from `not tested (T)` to `✓ nekdo · 3 repos` (the account name and the number of repositories the token sees). A token the host rejects shows `✗ error` instead.

`repo-doctor forges test` does the same on the command line.

To see the error with the sample data: besides `git.example.ts.net`, the sample setup has a second Forgejo server, `https://forge.example.com`, that rejects every token (HTTP 401). Add it for a moment:

```sh
cp ~/.config/repo-doctor/config.toml ~/config.toml.bak
printf '\n[[forges]]\nname = "other"\ntype = "forgejo"\nurl = "https://forge.example.com"\ntoken_env = "OTHER_TOKEN"\n' >> ~/.config/repo-doctor/config.toml
OTHER_TOKEN=wrong FORGEJO_TOKEN=test-token repo-doctor forges test
```

It prints `✓ forgejo (forgejo): user nekdo, sees 3 repositories` with a note about the token scope, then `✗ other (forgejo): invalid or expired token (401)`, and exits with `1`. In the TUI (`OTHER_TOKEN=wrong FORGEJO_TOKEN=test-token repo-doctor`, key `2`, select `other`, `T`) the **connection** column of `other` shows `✗ error`. Restore the configuration afterwards: `cp ~/config.toml.bak ~/.config/repo-doctor/config.toml`.

### Add a host

1. Press `n`. The **Add hosting** dialog opens with the type `GitHub`. The picture shows it after choosing `Forgejo` and filling in the name and the address:

   ![Add hosting dialog filled in for Forgejo: name home-forgejo, instance URL https://git.example.ts.net, then the two fields user and organization / group, Token source, Verify the TLS certificate, custom CA and Clone protocol](images/host-dialog.png)

2. Fill in the fields:

   | Field | Meaning |
   |---|---|
   | Type | `GitHub` (default), `Forgejo`, `Gitea` or `GitLab` |
   | Name (unique, e.g. github or home-forgejo) | the name used in the configuration and in the overview |
   | Instance URL (empty = github.com / gitlab.com) | the address of a self-hosted server, e.g. `https://git.example.ts.net` |
   | User / organization (optional) | two fields, **user** and **organization / group**; they limit the repositories to one account |
   | Token source | `system keyring (recommended)` (default), `file with 600 permissions (server without a keyring)`, `environment variable`, `command (e.g. pass)` or `no token (public data only)`. With the keyring or a file you paste the token into the field below it; with a variable you enter its name (e.g. `FORGEJO_TOKEN`), with a command the command (e.g. `pass show git/forgejo`). |
   | Verify the TLS certificate | on by default; turning it off shows a warning, prefer a custom CA |
   | custom CA (path to .pem) – for self-signed | a CA bundle for a self-signed certificate |
   | Clone protocol | `SSH` (default) or `HTTPS`, used for cloning [remote repos](Remote-Repos) |

   The grey texts in empty fields (`github`, an example server address, `user`) are only examples.

3. Select **Save** (or press `Ctrl+S`) to save, `Esc` to cancel. Then test the connection with `T`.

`e` edits the selected host, `d` removes it. The first-run wizard offers the same dialog with **Add hosting… (ctrl+n)**.

### Where the token comes from

The token is never shown in the UI and is **never stored in `config.toml`**. The source is one of:

| Source | Configuration |
|---|---|
| system keyring (Secret Service, the default in the dialog) | `token_source = "keyring"` |
| file with 600 permissions in `~/.config/repo-doctor/tokens/<name>` (servers without a keyring; the token is pasted in the dialog) | `token_source = "file"` |
| environment variable | `token_env = "FORGEJO_TOKEN"` |
| command (its output is trimmed and never logged) | `token_cmd = "pass show git/forgejo"` |

#### Try the sources with the sample data

The sample host from [Getting Started](Getting-Started) accepts the token `test-token`. Make a copy of the configuration first and check each source with `repo-doctor forges test` (without `FORGEJO_TOKEN` in the environment):

```sh
cp ~/.config/repo-doctor/config.toml ~/config.toml.bak
repo-doctor forges test
```

prints `✗ forgejo: environment variable FORGEJO_TOKEN is not set` (exit code `1`). Then:

1. **Command:** in the `[[forges]]` table of `forgejo`, replace the line `token_env = "FORGEJO_TOKEN"` with `token_cmd = "printf test-token"`. `repo-doctor forges test` prints `✓ forgejo (forgejo): user nekdo, sees 3 repositories` and a note about the token scope (exit code `0`).
2. **File:** replace that line with `token_source = "file"`. `repo-doctor forges test` prints `✗ forgejo: the token file of hosting forgejo does not exist`. Create the file:

   ```sh
   mkdir -p ~/.config/repo-doctor/tokens
   printf test-token > ~/.config/repo-doctor/tokens/forgejo
   chmod 644 ~/.config/repo-doctor/tokens/forgejo
   ```

   With these permissions the test refuses it: `✗ forgejo: the token file has too broad permissions (600 required): …/tokens/forgejo` (with the full path). After `chmod 600 ~/.config/repo-doctor/tokens/forgejo` it prints `✓ forgejo (forgejo): user nekdo, sees 3 repositories`.
3. **Keyring:** replace the line with `token_source = "keyring"`. Without a running Secret Service (check on the [Tools](Tools) screen: `✗ keyring`) the test prints `✗ forgejo: the keyring is not available: NoKeyringError`. (With a running keyring, in a desktop session, the token comes from there.)
4. **Saved from the dialog:** put the line back to `token_env = "FORGEJO_TOKEN"`, then start `repo-doctor`, press `2` and `n`, and fill in the **Add hosting** dialog: type `Forgejo`, name `home-forgejo`, address `https://git.example.ts.net`, keep the token source `system keyring (recommended)` and paste `test-token` into the field below it. `Ctrl+S` saves it. Without a keyring the status line says `Hosting home-forgejo saved. T tests the connection.` and a notice says `Keyring unavailable – token saved to a file with 600 permissions` (with the path `…/tokens/home-forgejo`); the **token** column shows `file`, and the configuration gets a `[[forges]]` table with `token_source = "file"`, but no token. Select `home-forgejo` and press `T`: the **connection** column shows `✓ nekdo · 3 repos`. With a running keyring the dialog saves the token there instead.
5. Quit with `Ctrl+Q`, restore the configuration and remove the token files:

   ```sh
   cp ~/config.toml.bak ~/.config/repo-doctor/config.toml
   rm -r ~/.config/repo-doctor/tokens
   ```

### Token permissions

The scan, the repo card and the reports only **read** from the host, so a read-only token is enough. Only PR/MR and merge in Publishing Fixes write; if you don't use them, keep the token read-only.

| Host | Scan only (read) | Also for PR/MR and merge |
|---|---|---|
| GitHub | fine-grained token, read-only: *Metadata*, *Contents*, *Actions*, *Commit statuses*, *Dependabot alerts*, *Secret scanning alerts*, *Code scanning alerts* | *Contents* and *Pull requests*: read & write (classic token: `repo`) |
| Gitea / Forgejo | scopes `read:repository`, `read:user`, `read:issue` | `write:repository` and `write:issue` |
| GitLab | `read_api` (+ `read_repository` for HTTPS clone) | `api` |

On GitHub a fine-grained token can't read the check-runs API, so repo-doctor reads the CI state of a PR from the Actions runs (*Actions*: read-only) and from commit statuses (*Commit statuses*: read-only). Without *Actions* the CI state stays unknown and no merge is offered; `repo-doctor forges test` warns about it.

The repo security settings (checks `forge-branch-rules`, `forge-security-features`, `forge-actions-settings`, `forge-access`) are visible only to a repo admin. Without admin rights these checks are skipped with a reason; nothing else breaks.

| Host | Extra for the security settings (read) | What stays unknown without it |
|---|---|---|
| GitHub | admin of the repo; fine-grained token also *Administration*, *Webhooks*: read-only (classic token: `repo`, `read:repo_hook`) | – |
| Gitea / Forgejo | admin of the repo (`read:repository` is enough) | security features, Actions settings, collaborators, webhook secrets |
| GitLab | Maintainer role (`read_api` is enough) | required approvals and signatures, webhook secrets |

The push itself goes through your SSH key or git credential helper, not through the token.

### Repos that exist only on the host

A scan covers every repo the token sees, not just your local clones. A repo without a local clone is cloned into a cache owned by repo-doctor (`~/.cache/repo-doctor/mirrors/<hosting>/<owner>/<repo>`); the next scan only fetches what is new. It goes through the same checks as a local clone, except those about local work (uncommitted changes, unpushed commits, branches, stashes, hooks). It is marked `hosting only`. Fixes, sync, cleanup and push are not offered for it; clone it first on [Remote Repos](Remote-Repos).

```toml
[[forges]]
name = "github"
type = "github"
scan_remote = true    # default; false = only local clones
scan_forks = false    # forks are skipped by default
scan_max_mb = 500     # bigger repos are skipped with a warning
```

`ignore_repos` skips repos by `owner/repo` or `hosting:owner/repo`. `repo-doctor scan --local-only`, a scan of explicit paths, `--offline` and `--no-forges` skip these repos.

### Self-hosted Forgejo behind Tailscale

```toml
[[forges]]
name = "home-forgejo"
type = "forgejo"
url = "https://git.example.ts.net:3000"
user = "nekdo"
token_cmd = "pass show git/forgejo"
ca_bundle = "~/.local/share/certs/homelab-ca.pem"  # for a self-signed certificate
clone_protocol = "ssh"
```

If the server runs only on `http://` (Tailscale encrypts the traffic), allow its host explicitly; otherwise repo-doctor refuses `http` for fetch, clone and API:

```toml
allow_http_hosts = ["git.example.ts.net"]   # or "*.ts.net", "192.0.2.0/24"
```

An entry is an exact host name, `*.domain` (subdomains only), an IP address or a CIDR network, without a port. A repository's own `.repo-doctor.toml` can't set it. On the Hostings screen such a host is marked as an unencrypted connection allowed in `allow_http_hosts`; the wizard and the host dialog offer to add the host, with an explanation of the risk. You can also edit it in [Settings](Settings).

A remote such as `ssh://git.example.ts.net:2222/nekdo/proj.git` is matched to a host by host name (the SSH port may differ from the web one). Aliases from `~/.ssh/config` work too. The SSH command comes from `GIT_SSH_COMMAND`, otherwise from the global or system `core.sshCommand`. A host outage (Tailscale off) blocks nothing: host checks are marked unavailable.

## Related

- [Configuration](Configuration) – `[[roots]]` and `[[forges]]` keys
- [Keyboard Shortcuts](Keyboard-Shortcuts#folders)
