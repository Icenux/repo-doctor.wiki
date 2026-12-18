# Security

repo-doctor looks into many repositories, some of them possibly foreign. This page lists what it never does, what it changes only after your confirmation, and how it handles secrets and tokens.

## What repo-doctor never does

- push without your explicit instruction (only the [Publishing Fixes](Publishing-Fixes) steps and the [carry-through workflow](Treatment#heal-and-carry-through-d) you start yourself),
- use force, rewrite history, delete branches or stashes, or touch uncommitted changes,
- write anything to a host that you didn't ask for (the API scan only reads),
- **print a secret.** In the TUI, reports, logs, JSON, MCP and notifications you only see the masked form, e.g. `ghp_…(40 characters)` or `AKIA…(20 characters)`; the same goes for host tokens and e-mail addresses (`u***@user.abc`). Unmasking is impossible; `o` on the [Repo Card](Repo-Card) opens the file in your editor.

## Read only

- the scan (TUI, `repo-doctor scan`, scheduled scan), the repo card, reports, `repo-doctor sbom` (writes only the SBOM file you ask for), `repo-doctor guard`, the `clean` / `sync` previews and the [MCP Server](MCP-Server) (writes are opt-in);
- `--fetch`, `F` and `f` in Sync update only remote-tracking refs, and only on request;
- tool installation runs only through your distribution's package manager, visibly in the terminal and after confirmation; a downloaded `gitleaks` is accepted only with the SHA-256 recorded in repo-doctor;
- the new-version check talks only to repo-doctor's GitHub Releases and sends nothing about your repos.

## Changes only after a preview and confirmation (the default button is Cancel)

Each of these shows a confirmation dialog first. **Cancel** is selected by default, so `Enter` alone never changes anything; `Tab` selects the confirm button.


- **Treatment** – commits on a new branch `repo-doctor/fixes-<date>` built in a temporary index; the working tree, the index and the current branch stay unchanged. Local variants (`user.email` in `.git/config`, a `pre-push` hook) commit nothing and don't overwrite an existing foreign hook.
- **Cleanup** (`6`, `repo-doctor clean --apply`) – only git-ignored folders and whole duplicate clones without changes, always through the trash; permanent deletion only after a double confirmation.
- **Sync** (`7`, `repo-doctor sync --apply`) – the only feature that changes the working tree, and only by fast-forward on clean repos on a tracked branch; the state is checked again right before.
- **Publishing fixes** (`P`, `C`, `M`, `L`, `U`, `repo-doctor publish … --apply`) – the only thing that writes to a remote and a host: one fix branch (without force and tags, after the secret check), a PR/MR, the merge after green CI and a local fast-forward. Each step is separate, with a preview and confirmation.
- **Cloning** on [Remote Repos](Remote-Repos) and the [scheduled scan](Scheduled-Scan-and-Notifications) (a user systemd timer).
- **Checking whether a found token still works** (`t` on the [Repo Card](Repo-Card#does-the-token-still-work), `repo-doctor verify-token`) – the only case in which a found secret leaves your computer, and only to its own provider's official address (for example `https://api.github.com/user`), which the dialog names before sending. One read-only request, one finding at a time, never by itself (not in a scan, the scheduled scan, `repo-doctor guard` or the MCP server) and never in offline mode. When repo-doctor cannot tell where the token belongs (for example a GitLab token in a repo without a remote), it refuses and sends nothing. The token value is never saved or printed; only the verdict is kept.

## A foreign repo runs nothing

A repository can't run a program through its configuration or the contents of `.git/`, not during a scan, fetch, treatment, cleanup or sync. For every git call repo-doctor neutralizes:

- **hooks** (`core.hooksPath=/dev/null`), from `.git/hooks` and from the local and also the global `core.hooksPath`. Your own global hooks therefore don't run while repo-doctor runs (on purpose);
- filters (`clean` / `smudge` / `process`), `textconv`, external diff and merge drivers, `fsmonitor`, `core.sshCommand`, `core.editor`, `core.pager`, `core.askPass`, `core.alternateRefsCommand`;
- `remote.*.uploadpack` (fetch, ls-remote and clone pass `--upload-pack=git-upload-pack`);
- `credential.helper` from the local configuration (only helpers from your global and system configuration are used);
- `core.gitProxy`, `remote.*.proxy`, `http.proxy` and `http.sslVerify` (a local disabling of TLS verification has no effect);
- submodules are not fetched (they have their own configuration).

**Network only over `https` and `ssh`.** A remote using `git://`, `http://`, `file://`, a local path or `ext::` is neither fetched nor cloned, and repo-doctor tells you why. The exception is `http://` to hosts you explicitly allow in `allow_http_hosts` in your global configuration (see [Folders and Hosts](Folders-and-Hosts#self-hosted-forgejo-behind-tailscale)); a repository's `.repo-doctor.toml` can't allow it.

## Tokens

- A host token is never stored in `config.toml`: it comes from the keyring, a file with 600 permissions, an environment variable or a command (see [Folders and Hosts](Folders-and-Hosts#where-the-token-comes-from)).
- It is never shown in the UI and never handed to git; pushes and clones use your SSH key or credential helper.
- Keep it read-only unless you use PR/MR and merge from Publishing Fixes.

## Stop a push that contains a secret

`repo-doctor guard` checks the commits about to be pushed for secrets. Use it as a `pre-push` hook; the [Treatment](Treatment) fix `prepush-guard` adds it to `.pre-commit-config.yaml` for you:

```yaml
  - repo: local
    hooks:
      - id: repo-doctor-guard
        name: repo-doctor guard (secrets before push)
        entry: repo-doctor guard
        language: system
        pass_filenames: false
        always_run: true
        stages: [pre-push]
```

Then everyone using the repo runs `pre-commit install --hook-type pre-push` (the hook needs `repo-doctor` in `PATH`). See [Command Line](Command-Line#guard).
