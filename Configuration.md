# Configuration

repo-doctor keeps its configuration in one TOML file, `config.toml`. Everything you set in the TUI ([Folders and Hosts](Folders-and-Hosts), [Settings](Settings), the allowlist on the [Repo Card](Repo-Card)) is written there, and your manual edits, including comments, are kept.

## Files and folders

| What | Where |
|---|---|
| configuration `config.toml` | `$XDG_CONFIG_HOME/repo-doctor/config.toml`, by default `~/.config/repo-doctor/config.toml` |
| host tokens with `token_source = "file"` | `~/.config/repo-doctor/tokens/<name>` (permissions 600) |
| cache (last scan, API responses, mirrors of host-only repos) | `$XDG_CACHE_HOME/repo-doctor/`, by default `~/.cache/repo-doctor/` |
| scan history, notifications (`inbox.json`), downloaded tools | `$XDG_DATA_HOME/repo-doctor/`, by default `~/.local/share/repo-doctor/` |
| per-repository overrides `.repo-doctor.toml` | the root of a repository |

`repo-doctor config path` prints where the file is, and `repo-doctor config validate` checks it (the output shows the full path of your home folder instead of `~`):

```
$ repo-doctor config validate
✓ ~/.config/repo-doctor/config.toml is valid (1 folders, 1 hostings).
```

An invalid value is reported with the key and the reason, both by `config validate` and when the TUI starts.

## Environment variables

| Variable | Meaning | Default |
|---|---|---|
| `REPO_DOCTOR_LANG` | language of the interface: `cs` or `en`; overrides `[ui] language` | `auto`: the first of `LC_ALL`, `LC_MESSAGES`, `LANG` that is set; `cs_*` or `sk_*` → Czech, otherwise English |
| `XDG_CONFIG_HOME` | base folder of the configuration | `~/.config` |
| `XDG_CACHE_HOME` | base folder of the cache | `~/.cache` |
| `XDG_DATA_HOME` | base folder of the data | `~/.local/share` |
| a variable named in `token_env` | a host token, e.g. `FORGEJO_TOKEN` | – |
| `VISUAL`, `EDITOR` | the editor for `o` when `[ui] editor` is not set | `vi` |
| `GIT_SSH_COMMAND` | the SSH command for git (otherwise `core.sshCommand`) | – |
| `PRE_COMMIT_FROM_REF`, `PRE_COMMIT_TO_REF` | the range of commits for `repo-doctor guard` when it runs from the pre-commit framework (set by pre-commit, see [Command Line](Command-Line#guard)) | – |
| `DISPLAY`, `WAYLAND_DISPLAY` | a graphical session: desktop notifications of the scheduled scan are sent only when one of them is set | – |

The language can also be set once with `--lang cs` or `--lang en` (see [Command Line](Command-Line)).

## Example

```toml
[[roots]]
path = "~/projekty"
depth = 3
exclude = ["**/archive/**"]
enabled = true
follow_symlinks = false

[[forges]]
name = "forgejo"
type = "forgejo"
url = "https://git.example.ts.net"
token_env = "FORGEJO_TOKEN"
clone_protocol = "https"

[checks]
disabled = ["deps-outdated"]
fail_on = "high"

[limits]
large_file_mb = 5

[ui]
language = "auto"
```

A relative `path` in `[[roots]]` is relative to your home folder, not to the folder repo-doctor is started from.

## Watched folders: `[[roots]]`

`roots` is a list of tables, one `[[roots]]` per folder (default: none; the wizard creates the first one).

| Key | Type | Default | Meaning |
|---|---|---|---|
| `roots[].path` | string | required | the folder, e.g. `"~/projekty"` |
| `roots[].depth` | integer 0–12 | 3 | how many levels below the folder are searched |
| `roots[].exclude` | list of globs | `[]` | folders to skip, e.g. `["**/archive/**"]` |
| `roots[].enabled` | boolean | true | `false` = not scanned |
| `roots[].follow_symlinks` | boolean | false | descend into symbolic links |

## Hosts: `[[forges]]`

`forges` is a list of tables, one `[[forges]]` per host (default: none).

| Key | Type | Default | Meaning |
|---|---|---|---|
| `forges[].name` | string | required | unique name (letters, digits, `_ . -`), e.g. `"github"` |
| `forges[].type` | `github` / `gitlab` / `gitea` / `forgejo` | required | the kind of host |
| `forges[].url` | string | github.com / gitlab.com | address of a self-hosted server, e.g. `"https://git.example.ts.net"` |
| `forges[].user` | string | – | limit to one user's repos |
| `forges[].org` | string | – | limit to one organization / group |
| `forges[].token_source` | `keyring` / `file` / `env` / `cmd` / `none` | – | where the token comes from |
| `forges[].token_env` | string | – | the environment variable with the token, e.g. `"FORGEJO_TOKEN"` |
| `forges[].token_cmd` | string | – | a command that prints the token, e.g. `"pass show git/forgejo"` |
| `forges[].verify_tls` | boolean | true | verify the TLS certificate (the UI warns before turning it off) |
| `forges[].ca_bundle` | path | – | a CA bundle for a self-signed certificate |
| `forges[].clone_protocol` | `ssh` / `https` | ssh | protocol for cloning [remote repos](Remote-Repos) |
| `forges[].enabled` | boolean | true | `false` = the host is not used |
| `forges[].scan_remote` | boolean | true | also scan repos that exist only on the host |
| `forges[].scan_forks` | boolean | false | also scan forks |
| `forges[].scan_max_mb` | integer | 500 | bigger host-only repos are skipped with a warning |

The token itself never belongs in `config.toml`. See [Folders and Hosts](Folders-and-Hosts#where-the-token-comes-from).

## Checks: `[checks]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `checks.disabled` | list of check IDs | `[]` | checks that are not run, e.g. `["deps-outdated"]` |
| `checks.fail_on` | `high` / `medium` / `low` | `high` | exit code threshold of `repo-doctor scan` (findings at or above it → exit 1) |

## Limits: `[limits]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `limits.large_file_mb` | number | 5.0 | a file above this size is a large file (`large-files`) |
| `limits.binary_file_kb` | integer | 1024 | a binary above this size should be in Git LFS |
| `limits.stale_branch_days` | integer | 90 | a branch without commits this long is stale |
| `limits.stash_days` | integer | 30 | a stash this old is forgotten |
| `limits.no_pulse_days` | integer | 90 | a repo without a commit this long has no pulse |
| `limits.stale_pr_days` | integer | 30 | a PR or issue without activity this long is inactive |
| `limits.history_timeout_s` | number | 60.0 | time limit of the history scan, then a `scan-incomplete` finding |
| `limits.git_timeout_s` | number | 30.0 | time limit of one git command |
| `limits.history_size` | integer 1–1000 | 30 | how many scans are kept in the history |
| `limits.http_cache_minutes` | integer | 15 | cache of host API responses |
| `limits.registry_cache_hours` | integer | 24 | cache of package registry and OSV responses |
| `limits.max_file_kb` | integer | 1024 | bigger files are skipped by the secret scanner |

## Hidden findings: `[[allowlist]]`

`allowlist` is a list of tables (default: none). The repo card adds entries for you (`a`).

| Key | Type | Meaning |
|---|---|---|
| `allowlist[].hash` | 16 hex digits | fingerprint of the finding (independent of the language) |
| `allowlist[].reason` | string | why it is hidden, required |
| `allowlist[].check` | string | the check ID (informative) |
| `allowlist[].repo` | string | the repo name (informative) |
| `allowlist[].kind` | `"false_positive"`, `"accepted_risk"` or `"test_data"` | the kind of reason chosen in the **Hide finding** dialog; missing for an own reason and in entries from older versions (they hide the same way) |

```toml
[[allowlist]]
hash = "0123456789abcdef"
reason = "false positive"
check = "secrets-history"
repo = "api"
kind = "false_positive"
```

`repo-doctor config allowlist` counts the entries by kind and lists the checks hidden most often as false positives (see [Command Line](Command-Line#config-allowlist)).

Findings that only gitleaks used to report (for example tokens of Discord, Mailgun, PyPI, Tailscale or Telegram while gitleaks was installed) now come from the built-in scanner and have a new key. An older allowlist entry for such a finding no longer matches: hide the finding again.

## Top-level keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `ignore_paths` | list of globs | `[]` | paths inside repos that checks ignore, e.g. `["vendor/**"]` |
| `ignore_repos` | list of names or globs | `[]` | repos that are not scanned, e.g. `["*-fork"]`; for host repos `owner/repo` or `hosting:owner/repo` |
| `license` | `MIT` / `ISC` / `BSD-2-Clause` / `Unlicense` | `MIT` | the license the `license-missing` fix adds |
| `templates_dir` | path | – | a folder with your own fix templates, e.g. `"~/.config/repo-doctor/templates"` (see [Custom fix templates](#custom-fix-templates)) |
| `ssh_batch_mode` | boolean | true | `false` = don't add `-o BatchMode=yes` to SSH (for a custom SSH wrapper) |
| `hide_fake_secrets` | boolean | true | `false` = also report obviously made-up values (`abcdef…`, `123456…`) found by gitleaks |
| `allow_http_hosts` | list | `[]` | hosts where unencrypted `http` is allowed (host name, `*.domain`, IP, CIDR) |
| `my_emails` | list | `[]` | your other e-mail addresses for the `email-exposure` check |
| `my_terms` | list | `[]` | your name, login and machine names for the `personal-data` check (global configuration only) |

### Custom fix templates

Some fixes create a file from a built-in template. To use your own text, put a file with the exact name below into the `templates_dir` folder; a file that is not there falls back to the built-in template.

| File in `templates_dir` | Fix that uses it | Variables |
|---|---|---|
| `README.md` | `readme-missing` | `$name` (repo name), `$install` (install command for the detected ecosystem), `$ecosystem` (`python`, `node`, `rust`, `go` or empty) |
| `LICENSE-MIT`, `LICENSE-ISC`, `LICENSE-BSD-2-Clause`, `LICENSE-Unlicense` (the one matching `license`) | `license-missing` | `$year`, `$author` (git `user.name`) |
| `ci-python.yml`, `ci-node.yml`, `ci-rust.yml`, `ci-go.yml`, `ci-generic.yml` (by the detected ecosystem) | `ci-missing` | none |
| `pre-commit-config.yaml` | `precommit-missing` | none |
| `dockerignore` | `docker-hygiene` (missing `.dockerignore`) | none |

Variables are written as `$name` or `${name}`. A literal dollar sign is `$$`; an unknown `$word` is left as it is. For example `templates/README.md`:

```markdown
# $name

## Installation

$install
```

## Interface: `[ui]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `ui.editor` | string | – | the command for `o` on the repo card, e.g. `"nvim"`; unset = `$VISUAL`, `$EDITOR`, `vi`. Only known editors open the file at the line of the finding (see [Settings](Settings)); another command gets just the file path |
| `ui.group_by` | `triage` / `root` / `forge` / `remote` | `triage` | grouping of the overview (`alt+g` changes it) |
| `ui.scan_on_start` | boolean | false | `true` = scan right after the TUI starts |
| `ui.language` | `auto` / `cs` / `en` | `auto` | language of the interface |

## Keys: `[keys]`

`keys` remaps keyboard shortcuts (default: no changes). The name on the left is an action ID; the list of IDs is on [Keyboard Shortcuts](Keyboard-Shortcuts#remapping-keys). Old action names are still accepted and converted: `dash_fix`, `detail_fix`, `screen_fix` → `open_fix` and `screen_detail` → `open_card`; when both the old and the new name are set, the new one wins.

```toml
[keys]
scan_all = "F5"
open_fix = "ctrl+f"
```

## MCP server: `[mcp]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mcp.network` | boolean | false | `true` = the MCP scan may also run network checks |
| `mcp.restrict_to_roots` | boolean | true | `false` = tools may also scan repos outside the watched folders |
| `mcp.writes` | list of `fix_branch` / `allowlist` / `sync` / `publish` | `[]` | enabled write tools, see [MCP Server](MCP-Server#writes-off-by-default) |

## CI security: `[ci]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `ci.trusted_action_owners` | list | `[]` | owners whose GitHub Actions need not be pinned to a SHA (`ci-security`), e.g. `["nekdo"]` |

## Cleanup: `[cleanup]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `cleanup.dirs` | list | `node_modules`, `.venv`, `venv`, `target`, `dist`, `build`, `.next`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.gradle`, `.terraform` | folders that count as recreatable |
| `cleanup.inactive_days` | integer | 60 | `disk-usage` and the Cleanup preselection only for repos without a commit this long |
| `cleanup.min_mb` | integer | 200 | `disk-usage` reports a repo only when its recreatable folders take at least this many MB together |

## Publishing fixes: `[publish]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `publish.merge_method` | `auto` / `merge` / `squash` / `rebase` | `auto` | `auto` = the first method the repo allows |
| `publish.remote` | string | – | the remote to push to; otherwise the default branch's remote, then `origin`, then the only remote |

## Notifications: `[notify]`

| Key | Type | Default | Meaning |
|---|---|---|---|
| `notify.desktop` | boolean | true | desktop notification through `notify-send` |
| `notify.ntfy_url` | string | – | an ntfy topic, e.g. `"https://ntfy.sh/my-topic"` |
| `notify.token_source` | `none` / `env` / `cmd` / `keyring` / `file` | `none` (without `token_env` and `token_cmd`) | where the ntfy token comes from; `none` = no token |
| `notify.token_env` | string | – | the variable with the ntfy token |
| `notify.token_cmd` | string | – | the command that prints the ntfy token |
| `notify.email` | string | – | e-mail through the local `sendmail`, e.g. `"user@user.abc"` |

## Scheduled scan and updates

| Key | Type | Default | Meaning |
|---|---|---|---|
| `schedule.fetch` | boolean | false | `true` = the scheduled scan runs `git fetch` first |
| `updates.check` | boolean | true | once a day the TUI checks GitHub Releases for a new version |

## Per-repository file `.repo-doctor.toml`

A `.repo-doctor.toml` in the root of a repository overrides `checks`, `limits`, `allowlist`, `ignore_paths` and `license` for that repository:

```toml
ignore_paths = ["fixtures/**"]

[checks]
disabled = ["tests-missing"]
```

Top-level keys such as `ignore_paths` and `license` go **before** the first `[table]`; after `[checks]` TOML would read them as `checks.ignore_paths` and the whole file is rejected with `Extra inputs are not permitted`.

It can't set anything that would weaken security for itself, such as `allow_http_hosts`, hosts or tokens.
