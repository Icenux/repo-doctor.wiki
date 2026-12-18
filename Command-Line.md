# Command Line

Without a command, `repo-doctor` starts the TUI. The commands below work without the TUI, for scripts and CI. Every command that changes something shows a **preview by default** and writes only with `--apply`.

In the example outputs on this page, your home folder is shortened to `~`; repo-doctor prints the full path.

## Global options

| Option | Meaning |
|---|---|
| `--version` | prints the version, e.g. `repo-doctor 0.4.9` |
| `--help` | help for the program or for a command (`repo-doctor scan --help`) |
| `--lang cs` / `--lang en` | language of the output and the TUI for this run (otherwise `REPO_DOCTOR_LANG`, `[ui] language` or the system language) |

```sh
repo-doctor                    # TUI over the folders from the configuration
repo-doctor ~/other-folder     # TUI over other folders, just this once: it scans them right away; config.toml, the saved last scan and the history stay unchanged
repo-doctor --lang cs --help   # Czech help
```

Without a terminal (TTY), `repo-doctor` with no arguments doesn't start the TUI but prints the help.

```
Usage: repo-doctor [OPTIONS] COMMAND [ARGS]...

  Audit and maintenance of git repositories. Without a command it starts the
  TUI (terminal only). Language: --lang cs|en (otherwise from the system).

Options:
  --version  Prints the version.
  --help     Show this message and exit.

Commands:
  scan          Scans repositories and prints a report.
  explain       Explains a check and prints the manual fix steps.
  clean         Disk cleanup: regenerable folders ignored by git...
  sync          Repo status against the remote and “fast-forward” – only...
  fix           Treatment from the command line: scans the repo...
  guard         Checks commits about to be pushed for secrets – for the...
  verify-token  Asks the provider whether the token from one secret...
  sbom          Repository SBOM (CycloneDX 1.5) from lockfiles.
  mcp           Starts the MCP server (stdio) – for Claude Code, Claude...
  update        Checks for a new version; a tarball installation is also...
  tools         Optional tools (gitleaks, wl-clipboard, xdg-utils,...
  checks        Lists all checks (ID, category, severity, automatic fix).
  forges        Connected git hostings.
  config        Configuration.
  publish       Sending fixes: push a branch, PR/MR and merge.
  schedule      Scheduled scan (user systemd timer).
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | done; for `scan`: no findings at or above the threshold |
| `1` | for `scan`: findings at or above the `--fail-on` threshold; for other commands: something was not possible or was skipped |
| `2` | error or invalid input |

The `--fail-on` threshold is `high` by default (`[checks] fail_on` in [Configuration](Configuration)).

## scan

`repo-doctor scan`. Scans repositories and prints a report (see [Export and Reports](Export-and-Reports)).

| Argument / option | Default | Meaning |
|---|---|---|
| `PATH` … | folders from the configuration | folders to scan |
| `--report` (`-r`) | `md` | `md`, `json` or `html` |
| `--output` (`-o`) | stdout | report file |
| `--offline` | off | skip all network checks |
| `--no-forges` | off | don't connect to hosts |
| `--local-only` | off | only local clones, not repos that exist only on the host |
| `--only` | all | only these checks (comma-separated) |
| `--skip` | none | skip these checks (comma-separated) |
| `--jobs` (`-j`) | automatic | repos scanned in parallel |
| `--fail-on` | `high` | exit code threshold: `high`, `medium`, `low` |
| `--depth` | 3 | depth for the given paths (0–12) |
| `--fetch` | off | `git fetch` before the scan (changes remote-tracking refs only) |
| `--scheduled` | off | scheduled run: saves the result, notifies about changes, prints no report, exits 0. Together with `--output`, or with `--report` other than the default `md`, it is refused with exit code 2. Release 0.4.9 (`repo-doctor --version` prints `repo-doctor 0.4.9`) prints the message in Czech even with `--lang en`: `--scheduled nejde kombinovat s --report ani --output.`; builds newer than 0.4.9 print `--scheduled cannot be combined with --report or --output.` |

```
Usage: repo-doctor scan [OPTIONS] [path]...

  Scans repositories and prints a report. Exit: 0 no findings above the
  threshold, 1 findings, 2 error.

  With --scheduled no report is printed (--report/--output cannot be combined)
  and the exit code is 0.

Arguments:
  path... <list[Path]>  Folders to scan (without them, folders from the
                        configuration).

Options:
  -r, --report <str>      Format: md | json | html.  [default: md]
  -o, --output <path>     Report file (otherwise stdout).
  --offline               Skips all network checks.
  --no-forges             Do not connect to hostings.
  --local-only            Local clones only, without repos that exist only on
                          the hosting (scan_remote).
  --only <list[str]>      Only these checks (comma-separated).
  --skip <list[str]>      Skip checks (comma-separated).
  -j, --jobs <int range>  Number of repos scanned in parallel.  [x>=1]
  --fail-on <str>         Exit code threshold: high | medium | low.
  --depth <int range>     Depth for the given paths.  [default: 3; 0<=x<=12]
  --fetch                 Run `git fetch` before the scan (changes remote-
                          tracking refs only).
  --scheduled             Scheduled run: saves the result, compares it with
                          the previous one and notifies only about changes.
                          Prints no report and exits 0 (except on error).
  --help                  Show this message and exit.
```

Example:

```
$ repo-doctor scan --offline --report md
# repo-doctor – report

Scan 2026-12-17 20:40 CET (offline).

| repositories | ▲ HIGH | ◆ MED | ● LOW | health |
|---:|---:|---:|---:|---:|
| 5 | 3 | 4 | 24 | 68/100 |

## Overview

| score | repository | band | findings | hosting |
|---:|---|---|---|---|
| 19 █░░░░ | `api` | HIGH | ▲3 ◆0 ●5 | — |
| 78 ████░ | `website` | MED | ▲0 ◆1 ●6 | — |
| 80 ████░ | `proj` | MED | ▲0 ◆1 ●5 | forgejo |
…
```

(The sample data after all steps of the other pages; your numbers can differ.) Identical findings are one row with `· 2 places` and a collapsible list; a finding that is not certain has its confidence next to the severity, e.g. `▲ HIGH · guess` (see [Export and Reports](Export-and-Reports#groups-and-confidence-in-the-reports)).

## explain

`repo-doctor explain`. Explains a check and prints the manual steps. `CHECK_ID` is the ID of a check, e.g. `secrets-history` (see [Checks](Checks)).

```
Usage: repo-doctor explain [OPTIONS] {check_id}

  Explains a check and prints the manual fix steps.

Arguments:
  check_id <str>  Check ID, e.g. secrets-history.  [required]

Options:
  --help  Show this message and exit.
```

Example:

```
$ repo-doctor explain gitignore-missing
# gitignore-missing – No .gitignore

**Category:** Maintenance · **Severity:** MED · **Automatic fix:** yes

## What the check looks for

The repository has no `.gitignore`.

## Why it matters

Without it, `.env`, virtual environments, `node_modules` or build output are easily committed.

```

## clean

`repo-doctor clean`. Disk cleanup, see [Cleanup and Sync](Cleanup-and-Sync#cleanup). `PATH` … are folders with repos (default: from the configuration). `--dry-run` (default) only previews; `--apply` moves the folders to the trash. `--all` includes active repos, `--include-dirty` repos with uncommitted changes and `--duplicates` whole duplicate clones without changes.

```
Usage: repo-doctor clean [OPTIONS] [path]...

  Disk cleanup: regenerable folders ignored by git (node_modules, .venv,
  target…).

  The default is a preview. With --apply folders are moved to the trash
  (freedesktop Trash) – never permanently, never anything tracked by git or
  outside the repo, never a repo of another owner.

  Exit: 0 = done, 1 = something was skipped, 2 = invalid input.

Arguments:
  path... <list[Path]>  Folders with repos (without them, folders from the
                        configuration).

Options:
  --dry-run / --apply  Preview (default), or really move to trash.  [default:
                       dry-run]
  --all                Include active repos too (otherwise only inactive ones
                       per configuration).
  --include-dirty      Include repos with uncommitted changes.
  --duplicates         Include whole duplicate clones without changes (from
                       the last scan).
  --depth <int range>  Repo search depth in the given folders.  [default: 3;
                       0<=x<=12]
  --help               Show this message and exit.
```

Example with the sample data before the cleanup on the [Cleanup and Sync](Cleanup-and-Sync) page (after it, the command prints only `Nothing to clean up.`):

```
$ repo-doctor clean
~/projekty/api  1.9 MB
    node_modules                       1.9 MB

Total to free: 1.9 MB. Nothing was deleted – use --apply.
```

## sync

`repo-doctor sync`. Fast-forward of repos that are behind, see [Cleanup and Sync](Cleanup-and-Sync#sync). `PATH` … are folders with repos (default: from the configuration). `--dry-run` (default) only previews, `--fetch` fetches news first, `--apply` catches up.

```
Usage: repo-doctor sync [OPTIONS] [path]...

  Repo status against the remote and “fast-forward” – only `git merge --ff-
  only`.

  Only clean repos on a tracked branch that are behind (not diverged). Never a
  merge commit, rebase, reset or push. The default is an offline preview;
  --fetch fetches news, --apply catches up.

  Exit: 0 = done, 1 = fetch failed or something was skipped, 2 = invalid
  input.

Arguments:
  path... <list[Path]>  Folders with repos (without them, folders from the
                        configuration).

Options:
  --dry-run / --apply   Preview (default), or really fast-forward.  [default:
                        dry-run]
  --fetch / --no-fetch  Run git fetch first (updates remote-tracking refs
                        only; off by default).  [default: no-fetch]
  --depth <int range>   Repo search depth in the given folders.  [default: 3;
                        0<=x<=12]
  --help                Show this message and exit.
```

Example with the sample data before `proj` was caught up on the [Cleanup and Sync](Cleanup-and-Sync) page (after it, `proj` is `up to date`, a repo cloned from the host in the meantime, such as `notes`, has its own row, and the summary says `Can fast-forward 0 repos.`):

```
$ repo-doctor sync
~/projekty/api  no tracked branch · the branch does not track any remote branch
~/projekty/proj  behind (↓1 ↑0) → catches up 1 commit, changes 1 file
~/projekty/shop  up to date
~/projekty/website  no tracked branch · the branch does not track any remote branch

Can fast-forward 1 repo. Nothing was changed – use --apply. Without --fetch it compares with the last fetched state.
```

## fix

`repo-doctor fix`. Treatment from the command line, see [Treatment](Treatment). `PATH` is the repo folder (default: the current folder). `--only` limits the fixes to some checks, `--variant` picks another variant (`check:variant`; today only `prepush-guard` has variants: `precommit`, the default, and `local`, e.g. `--variant prepush-guard:local`. The preview names the other variants, e.g. `✓ prepush-guard: in the repo via pre-commit  (other variants: local)`, and an unknown name is refused with `prepush-guard has no variant x. Variants: precommit, local` and exit code `2`), `--dry-run` (default) only previews and `--apply` creates the fix branch.

```
Usage: repo-doctor fix [OPTIONS] [path]

  Treatment from the command line: scans the repo (offline), prints a preview
  of the fixes and with --apply writes them to a new branch repo-
  doctor/fixes-<date>. Neither the working tree nor the current branch
  changes, nothing is pushed.

  Exit: 0 = done (or preview), 1 = no fix can be made, 2 = invalid input.

Arguments:
  path <path>  Repo folder (default: current).  [default: .]

Options:
  --only <list[str]>     Only fixes of these checks (comma-separated).
  --variant <list[str]>  Another fix variant: check:variant (the first variant
                         is the default).
  --dry-run / --apply    Preview (default), or actually do it.  [default: dry-
                         run]
  --help                 Show this message and exit.
```

Example:

```
$ repo-doctor fix ~/projekty/website
✓ gitignore-missing: New .gitignore
✓ ci-missing: GitHub Actions CI
✓ license-missing: Licence MIT
✓ precommit-missing: Basic pre-commit
  ! After checking out the branch, run `pre-commit install`.
✓ readme-missing: README skeleton

--- /dev/null
+++ b/.gitignore
@@ -0,0 +1,3 @@
+# repo-doctor: created 2026-12-16
+.env
+.env.*
…
```

## guard

`repo-doctor guard`. Checks commits about to be pushed for secrets. It is meant for a `pre-push` hook: git passes `REMOTE` (the remote name) and `URL` (the remote URL) as arguments and the range on stdin. When nothing comes on stdin, as in a hook run by the pre-commit framework, the range is taken from the environment variables `PRE_COMMIT_FROM_REF` and `PRE_COMMIT_TO_REF` that pre-commit sets. See [Security](Security#stop-a-push-that-contains-a-secret).

```
Usage: repo-doctor guard [OPTIONS] [remote] [url]

  Checks commits about to be pushed for secrets – for the pre-push hook (reads
  the range from stdin).

  Exit 0 = OK, 1 = secrets found (the push is stopped). Output is masked.

Arguments:
  remote <str>  Remote name (passed by git).
  url <str>     Remote URL (passed by git).

Options:
  --help  Show this message and exit.
```

## verify-token

`repo-doctor verify-token`. Asks the provider whether the token of one secret finding still works, see [Repo Card](Repo-Card#does-the-token-still-work). `PATH` is the repo folder (default: current). Without `--finding` it only lists the secret findings with their fingerprints and sends nothing.

```
Usage: repo-doctor verify-token [OPTIONS] [path]

  Asks the provider whether the token from one secret finding still works
  (GitHub, GitLab, npm, Slack, Hugging Face, DigitalOcean, Stripe). Without
  --finding it only lists the findings with their fingerprints. Before sending
  it shows where the token will go and waits for confirmation (default no).

  Exit: 0 = verified (verdict in the output), 1 = cancelled or cannot be
  verified, 2 = input error.

Arguments:
  path <path>  Repo folder (default: current).  [default: .]

Options:
  --finding <str>  Finding fingerprint (from the listing or the JSON report).
  --offline        Offline mode – nothing is sent.
  --help           Show this message and exit.
```

Example in `~/projekty/api` of the sample data:

```
$ repo-doctor verify-token
84b252630ffd633d  GitHub token · .env:1 · commit 1181184 · 1. 9. 2026  ghp_…(40 characters)
8e6a5acc9dc989b7  GitHub token · .env:2 · commit 1181184 · 1. 9. 2026  ghp_…(40 characters)
0d7088b1997b5e3a  GitLab token · .env:3 · commit 1181184 · 1. 9. 2026  glpa…(26 characters)

To check one: repo-doctor verify-token . --finding <fingerprint>
```

![Terminal with repo-doctor verify-token --offline saying nothing was sent, and the listing of the three token findings of api with their fingerprints](images/cli-verify-token-offline.png)

- `repo-doctor verify-token --finding 84b252630ffd633d` prints where the token will go (`Token ghp_…(40 characters) (GitHub token) will leave this machine: it will be sent to https://api.github.com/user.`), what the request does and does not do, and asks `Send the token? [y/N]:`. `Enter` or `n` prints `Cancelled – nothing was sent.` (exit `1`); `y` sends it and prints the verdict line, e.g. `Token ghp_…(40 characters): cannot verify – api.github.com is not reachable (ConnectError).`; after any verdict, `cannot verify` included, the exit code is `0`. After a `live` or `not live` verdict (only possible with an answer from the real provider, not with the sample data) a second line asks you to rotate the token. Exit `1` means cancelled, offline or refused before sending.
- With `--offline`: `Offline mode: checking the token needs the network, nothing was sent.` (exit `1`).
- `--finding 0d7088b1997b5e3a` (the GitLab token, `api` has no remote): `Cannot tell which GitLab instance the token is from (repo remotes: none) – nothing was sent. Check it by hand on your instance.` (exit `1`).
- An unknown fingerprint: `No finding with fingerprint 0000000000000000 in the repo (list them without --finding).` (exit `2`).

## sbom

`repo-doctor sbom`. An SBOM of one repository, see [Export and Reports](Export-and-Reports#sbom). `REPO` is the path to the repository; `--format` is `cyclonedx-json` (the only format for now); `--output` (`-o`) is the file (otherwise stdout, never overwritten).

```
Usage: repo-doctor sbom [OPTIONS] {repo}

  Repository SBOM (CycloneDX 1.5) from lockfiles. Offline – licenses only from
  the cache.

Arguments:
  repo <path>  Path to the repository.  [required]

Options:
  --format <str>       Format (only cyclonedx-json for now).  [default:
                       cyclonedx-json]
  -o, --output <path>  File (otherwise stdout). Never overwrites.
  --help               Show this message and exit.
```

## mcp

`repo-doctor mcp`. Starts the MCP server over stdio, see [MCP Server](MCP-Server).

```
Usage: repo-doctor mcp [OPTIONS]

  Starts the MCP server (stdio) – for Claude Code, Claude Desktop etc.

  By default it is read-only: it fixes, fetches and clones nothing and scans
  offline unless `[mcp] network = true`. It only sees repositories in the
  watched folders. Writes (`[mcp] writes`) are enabled one by one in Settings.

Options:
  --help  Show this message and exit.
```

## update

`repo-doctor update`. Checks for a new version (`--check` only checks). A tarball installation is updated in place after verifying the signature; for packages it prints the command of your package manager. See [Installation](Installation#updates).

```
Usage: repo-doctor update [OPTIONS]

  Checks for a new version; a tarball installation is also updated (after
  verifying the signature).

  .deb, .rpm and pacman packages are updated by the system package manager –
  only the command is printed.

Options:
  --check  Only checks whether a new version is out.
  --help   Show this message and exit.
```

## tools

`repo-doctor tools`. Optional tools, see [Tools](Tools): `--install` installs the missing ones (after confirmation, `--yes` / `-y` skips it), `--update` updates downloaded ones, `--remove` deletes a downloaded one (e.g. `--remove gitleaks`).

```
Usage: repo-doctor tools [OPTIONS]

  Optional tools (gitleaks, wl-clipboard, xdg-utils, libnotify) and the
  keyring.

Options:
  --install      Installs missing tools (after confirmation).
  -y, --yes      Do not ask for confirmation.
  --update       Updates downloaded tools to the version pinned in repo-
                 doctor.
  --remove TOOL  Removes a tool downloaded by repo-doctor (e.g. gitleaks).
  --help         Show this message and exit.
```

Example:

```
$ repo-doctor tools
✓ gitleaks      faster and more accurate secret scan  [system] /usr/bin/gitleaks
✓ wl-clipboard  copying the path to the clipboard (Wayland)  [system] /usr/bin/wl-copy
✓ xdg-utils     opening the repo on the web  [system] /usr/bin/xdg-open
✓ libnotify     desktop notifications of the scheduled scan  [system] /usr/bin/notify-send
✗ keyring       no keyring (Secret Service) is running – tokens go through env or cmd
```

## checks

`repo-doctor checks`. Lists all checks with their category, severity and whether they have an automatic fix (`fix`). See [Checks](Checks).

```
Usage: repo-doctor checks [OPTIONS]

  Lists all checks (ID, category, severity, automatic fix).

Options:
  --help  Show this message and exit.
```

Example:

```
$ repo-doctor checks
autorun-files                Security    MED   
ci-security                  Security    MED   fix
code-risks                   Security    MED   
compose-risks                Security    MED   fix
deps-install-scripts         Security    LOW   
deps-lock-drift              Security    MED   
…
```

## forges

`repo-doctor forges`. Connected hosts. `repo-doctor forges test` tests the connection to all hosts, or only to the one named `NAME`. It never prints the token.

```
Usage: repo-doctor forges [OPTIONS] COMMAND [ARGS]...

  Connected git hostings.

Options:
  --help  Show this message and exit.

Commands:
  test  Tests the connection to configured hostings.
```

### forges test

`repo-doctor forges test`

```
Usage: repo-doctor forges test [OPTIONS] [name]

  Tests the connection to configured hostings. Never prints the token.

Arguments:
  name <str>  Hosting name (otherwise all).

Options:
  --help  Show this message and exit.
```

Example:

```
$ repo-doctor forges test
✓ forgejo (forgejo): user nekdo, sees 3 repositories
  ! the Gitea/Forgejo API does not reveal the token scope – read:repository, read:user (and read:issue for PRs) are enough for a scan; PRs and merges from sending fixes need write:repository and write:issue
```

## config

`repo-doctor config`. `repo-doctor config path` prints the path of the configuration, `repo-doctor config validate` checks it, including the key mapping, and `repo-doctor config allowlist` counts the hidden findings. See [Configuration](Configuration).

```
Usage: repo-doctor config [OPTIONS] COMMAND [ARGS]...

  Configuration.

Options:
  --help  Show this message and exit.

Commands:
  path       Prints the configuration path.
  validate   Validates the configuration (including key mapping).
  allowlist  Allowlist statistics: reasons for hiding and the checks most...
```

### config path

`repo-doctor config path`

```
Usage: repo-doctor config path [OPTIONS]

  Prints the configuration path.

Options:
  --help  Show this message and exit.
```

### config validate

`repo-doctor config validate`

```
Usage: repo-doctor config validate [OPTIONS]

  Validates the configuration (including key mapping).

Options:
  --help  Show this message and exit.
```

Example:

```
$ repo-doctor config validate
✓ ~/.config/repo-doctor/config.toml is valid (1 folders, 1 hostings).
```

### config allowlist

`repo-doctor config allowlist`. Counts the findings hidden in `config.toml` by the reason (`kind`, see [Repo Card](Repo-Card#hiding-a-finding-allowlist)) and lists the checks most often hidden as false positives, so you can see which checks are noisy. It reads only `config.toml`, nothing is sent.

```
Usage: repo-doctor config allowlist [OPTIONS]

  Allowlist statistics: reasons for hiding and the checks most often hidden as
  false positives (from config.toml only, nothing is sent).

Options:
  --top <int range>  How many of the noisiest checks to list.  [default: 10;
                     x>=1]
  --help             Show this message and exit.
```

Example after hiding `no-remote` of `api` as an accepted risk:

```
$ repo-doctor config allowlist
Allowlist: 1 exception – false positive 0, accepted risk 1, test data 0, other reason 0
No finding is hidden as a false positive.
Counted from config.toml on this computer only, nothing is sent anywhere.
```

![Terminal with the output of repo-doctor config allowlist: one exception, accepted risk 1, no finding hidden as a false positive](images/cli-config-allowlist.png)

With an empty allowlist it prints `The allowlist is empty.` An entry hidden with an own reason (without `kind`) counts as `other reason`.

## publish

`repo-doctor publish`. Publishing a fix branch, see [Publishing Fixes](Publishing-Fixes). Each subcommand takes `PATH` (the repo folder, default: current) and `--branch` (default: the newest `repo-doctor/fixes-*`); `--dry-run` (default) only previews, `--apply` does it. `publish push --default` pushes the default branch after a local merge.

```
Usage: repo-doctor publish [OPTIONS] COMMAND [ARGS]...

  Sending fixes: push a branch, PR/MR and merge. Preview is the default,
  --apply does it for real.

Options:
  --help  Show this message and exit.

Commands:
  push         Pushes the fix branch to the remote (no force, no tags;...
  pr           Creates a PR/MR from the fix branch (the branch must be on...
  merge        Merges the PR on the host – only when CI is green (or...
  merge-local  Moves the default branch to the fix branch locally...
```

### publish push

`repo-doctor publish push`

```
Usage: repo-doctor publish push [OPTIONS] [path]

  Pushes the fix branch to the remote (no force, no tags; secrets are checked
  first).

  With --default it pushes the default branch after a local merge. Exit: 0 =
  done, 1 = not possible, 2 = input error.

Arguments:
  path <path>  Repo folder (default: current).  [default: .]

Options:
  --branch <str>       Fix branch (default: the newest repo-doctor/fixes-*).
  --dry-run / --apply  Preview (default), or actually do it.  [default: dry-
                       run]
  --default            Push the default branch (after a local merge).
  --help               Show this message and exit.
```

### publish pr

`repo-doctor publish pr`

```
Usage: repo-doctor publish pr [OPTIONS] [path]

  Creates a PR/MR from the fix branch (the branch must be on the remote – run
  `publish push` first).

  The host token needs write permission. Exit: 0 = done, 1 = not possible, 2 =
  input error.

Arguments:
  path <path>  Repo folder (default: current).  [default: .]

Options:
  --branch <str>       Fix branch (default: the newest repo-doctor/fixes-*).
  --dry-run / --apply  Preview (default), or actually do it.  [default: dry-
                       run]
  --help               Show this message and exit.
```

### publish merge

`repo-doctor publish merge`

```
Usage: repo-doctor publish merge [OPTIONS] [path]

  Merges the PR on the host – only when CI is green (or there is none) and it
  can be merged.

  The merge method comes from [publish] merge_method and the repo settings.
  Exit: 0 = done, 1 = not possible, 2 = input error.

Arguments:
  path <path>  Repo folder (default: current).  [default: .]

Options:
  --branch <str>       Fix branch (default: the newest repo-doctor/fixes-*).
  --dry-run / --apply  Preview (default), or actually do it.  [default: dry-
                       run]
  --help               Show this message and exit.
```

### publish merge-local

`repo-doctor publish merge-local`

```
Usage: repo-doctor publish merge-local [OPTIONS] [path]

  Moves the default branch to the fix branch locally (fast-forward only, no
  merge commit).

  Works without a remote too; the working tree changes only when the default
  branch is checked out and the repo is clean. Exit: 0 = done, 1 = not
  possible, 2 = input error.

Arguments:
  path <path>  Repo folder (default: current).  [default: .]

Options:
  --branch <str>       Fix branch (default: the newest repo-doctor/fixes-*).
  --dry-run / --apply  Preview (default), or actually do it.  [default: dry-
                       run]
  --help               Show this message and exit.
```

## schedule

`repo-doctor schedule`. Scheduled scan, see [Scheduled Scan and Notifications](Scheduled-Scan-and-Notifications). `repo-doctor schedule install` takes `--interval` (`daily` or `weekly`, default `weekly`) and `--time` (`HH:MM`, default `08:00`).

```
Usage: repo-doctor schedule [OPTIONS] COMMAND [ARGS]...

  Scheduled scan (user systemd timer).

Options:
  --help  Show this message and exit.

Commands:
  install  Creates ~/.config/systemd/user/repo-doctor.{service,timer} and...
  status   Scheduled scan status and the last run.
  remove   Disables the timer and deletes its files.
  test     Sends a test notification through all configured channels...
```

### schedule install

`repo-doctor schedule install`

```
Usage: repo-doctor schedule install [OPTIONS]

  Creates ~/.config/systemd/user/repo-doctor.{service,timer} and enables the
  timer (nothing as root).

Options:
  --interval <str>  daily | weekly  [default: weekly]
  --time <str>      Start time HH:MM.  [default: 08:00]
  --help            Show this message and exit.
```

### schedule status

`repo-doctor schedule status`

```
Usage: repo-doctor schedule status [OPTIONS]

  Scheduled scan status and the last run.

Options:
  --help  Show this message and exit.
```

### schedule remove

`repo-doctor schedule remove`

```
Usage: repo-doctor schedule remove [OPTIONS]

  Disables the timer and deletes its files.

Options:
  --help  Show this message and exit.
```

### schedule test

`repo-doctor schedule test`

```
Usage: repo-doctor schedule test [OPTIONS]

  Sends a test notification through all configured channels ([notify]).

Options:
  --help  Show this message and exit.
```

Example:

```
$ repo-doctor schedule status
The scheduled scan is not installed (repo-doctor schedule install).
```

## Use in CI

Unpack the application **outside** the scanned repository, e.g. into `$RUNNER_TEMP` (GitHub Actions) or a folder from `mktemp -d`. If you unpack it into the checkout, repo-doctor scans its own files too: the report then shows `uncommitted` (an untracked folder) and `scan-incomplete` (files it skips, such as `repo-doctor/_internal/base_library.zip`), which have nothing to do with your repository.

```yaml
- name: repo-doctor
  run: |
    curl -fsSL https://github.com/Icenux/repo-doctor/releases/latest/download/repo-doctor-linux-x86_64.tar.gz | tar xz -C "$RUNNER_TEMP"
    "$RUNNER_TEMP/repo-doctor/repo-doctor" scan . --offline --fail-on high
```

The job fails (exit code `1`) when the repository has a finding at or above the threshold. `--report json` gives a report with a versioned schema (`schema_version`, `docs/report-schema.json` in the repository).

To check it before you add it to a workflow, run the same two lines in a fresh repository that has only a committed `README.md`, with `RUNNER_TEMP=$(mktemp -d)` set first. The report then lists only findings about the repository itself (`gitignore-missing`, `ci-missing`, `license-missing`, `no-remote`, `precommit-missing`), no `uncommitted` and no `scan-incomplete`, the exit code is `0` and `git status --porcelain` prints nothing.

## Related

- [Configuration](Configuration)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
