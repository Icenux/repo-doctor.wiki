# Checks

repo-doctor runs 72 checks. Each finding has a severity (**HIGH**, **MED** or **LOW**) and a category. The *Severity* column is the usual severity of the check; a single finding can be rated higher or lower (for example a malicious package is always HIGH). Checks marked **yes** in the *Fix* column can be fixed automatically by the [Treatment](Treatment); the others have manual steps.

## Explanation of a check

Every check has a detailed explanation with the sections *What the check looks for*, *Why it matters*, *What the treatment does* and *Steps*. You see it:

- in the **DIAGNOSIS** box of the [Repo Card](Repo-Card) for a selected finding,
- with `repo-doctor explain <check>` on the command line, for example:

```
$ repo-doctor explain gitignore-missing
# gitignore-missing – No .gitignore

**Category:** Maintenance · **Severity:** MED · **Automatic fix:** yes

## What the check looks for

The repository has no `.gitignore`.

## Why it matters

Without it, `.env`, virtual environments, `node_modules` or build output are easily committed.

## What the treatment does

1. Creates a `.gitignore` for the languages and tools in the repo.

## Steps

1. The fix (`f`) creates a `.gitignore` for the detected ecosystem (Python, Node, Rust, Go).
```

`repo-doctor checks` lists all checks with their category, severity and `fix` for an automatic fix. Turn a check off in [Settings](Settings#steps-turn-off-a-check) or with `[checks] disabled` in [Configuration](Configuration#checks-checks).

Checks that need the network (vulnerable or outdated dependencies, licenses, host APIs) are skipped in offline mode (`O` in the TUI, `--offline` on the command line) and the report says why. Checks of the host (`forge-*`) need a [connected host](Folders-and-Hosts#hosts).

Every finding has a confidence (`certain`, `likely`, `guess`) besides its severity; a guess, for example a secret in documentation, deducts points but does not put the repo into the HIGH band (see [Repo Card](Repo-Card#confidence)). Checks that report several kinds of problems give each finding a rule (`kind`), shown as the **type** row on the repo card and in the JSON report, e.g. `image-unpinned`, `pipe-to-shell`, `root-user` or `dockerignore` for `docker-hygiene`; findings of the same check and rule are shown as one row with the number of places. The table shows the start of each description; `repo-doctor explain <id>` prints all of it, e.g. how `ci-security` sets the severity by the owner of an action and whether its ref is a version or a branch, or how `deps-vulnerable` marks a dependency as direct or transitive and runtime or development-only (a development-only one is one level lower).

## Security

| Check | Title | Severity | Fix | What it looks for |
|---|---|---|---|---|
| `autorun-files` | Files that run code when the repository is opened | MED | no | Files tracked by git that make an editor, terminal or AI assistant run a command on its own after the repository is opened… |
| `ci-security` | Risky CI workflow settings | MED | yes | Reads `.github/workflows/*.yml`, `.forgejo/workflows/*.yml`, `.gitea/workflows/*.yml`, `.gitlab-ci.yml`, `.woodpecker.yml` / `.woodpecker/` and `.drone.yml` (read only via `yaml.safe_load`, nothing is executed or downloaded). |
| `code-risks` | Risky patterns in PHP, Go, Java, Kotlin, Ruby and C# | MED | no | Reads source files line by line (without tests and vendored code; comments and lines over 1000 characters are skipped) and looks for a few patterns with a low false positive rate… |
| `compose-risks` | Risky Docker Compose settings | MED | yes | Parses `docker-compose*.yml` and `compose*.yaml` files (`yaml.safe_load`) and, for each service, looks for: `privileged: true`, a mounted `docker.sock`, `network_mode: host`, `cap_add: ALL` or `SYS_ADMIN`, and a database or cache port (3306, 5432, 6379,… |
| `deps-install-scripts` | Dependencies running install scripts | LOW | no | In `package-lock.json` and `npm-shrinkwrap.json` it counts packages flagged `hasInstallScript` (they run `preinstall`, `install` or `postinstall`). |
| `deps-lock-drift` | Lockfile out of sync with the manifest | MED | no | Compares the dependencies declared in a manifest with the lockfile in the same folder: `package.json` with `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock` `pnpm-lock.yaml` or `bun.lock`, `pyproject.toml` with `uv.lock`, `poetry.lock` or `pdm.lock`,… |
| `deps-lockfile-missing` | No lockfile | MED | no | A manifest declares dependencies (`pyproject.toml`, `package.json`, an application's `Cargo.toml`, `go.mod`, `Pipfile`, `composer.json` with `"type": "project"`, a `Gemfile` without a `*.gemspec` next to it, `pubspec.yaml` with `publish_to: none`), but… |
| `deps-vulnerable` | Vulnerable dependencies | HIGH | yes | Parses lockfiles (`uv.lock`, `poetry.lock`, `requirements*.txt`, `*-requirements.txt` and files in a `requirements/` folder with `==`, `pyproject.toml` with a pin, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`, `Pipfile.lock`, `pdm.lock`, `Cargo.lock`, `go.sum`, `composer.lock`, `Gemfile.lock`,… |
| `docker-hygiene` | Dockerfile hygiene | MED | yes | Checks Dockerfiles for: `FROM` without a tag or with `:latest`, `FROM` with a tag but no digest (LOW), base images without support (`python:3.8`, `node:16`, `ubuntu:18.04`, `debian:buster`, `alpine:3.18`, `centos:7` … per the bundled table `data/eol.json`,… |
| `email-exposure` | Personal e-mail in a public repo's history | MED | yes | For repositories that are **public** on the hosting (detected the same way as for `public-sensitive`) it goes through author and committer e-mails in the published history (remote-tracking branches, at most 20,000 commits). |
| `env-committed` | Committed sensitive file | HIGH | yes | Looks among versioned files in every repo, public or private, for… |
| `git-config-risks` | Risky local git settings | MED | no | Reads the repository's local configuration (`.git/config`, including files from `include`) and the `.git/hooks` folder… |
| `gitmodules-gitattributes` | Suspicious .gitmodules and .gitattributes | MED | no | **`.gitmodules`** (the version in the index, i.e. what a clone gets)… |
| `iac-risks` | Risky infrastructure settings (Kubernetes, Terraform, Ansible) | MED | no | **Kubernetes and Helm.** A manifest is recognised by its content (`apiVersion` and `kind`), not by its path. |
| `js-risks` | Risky patterns in JavaScript and TypeScript | MED | no | Reads `*.js`, `*.jsx`, `*.mjs`, `*.cjs`, `*.ts`, `*.tsx` line by line (excluding `*.min.js`, `*.d.ts`, tests and `node_modules`; comments and lines over 1000 characters are skipped). |
| `personal-data` | Personal data in files and history | LOW | no | - **Your terms** from the `my_terms` option in the global configuration (name, login, machine and server names, internal domains…) in versioned files and in added lines of the whole history (`git log --all`, within the `limits.history_timeout_s` time limit). |
| `prepush-guard` | No protection against pushing secrets | LOW | yes | A repo with a remote has no `pre-push` hook (neither in `.git/hooks` nor in the `core.hooksPath` folder) and no secret guard (`gitleaks`, `repo-doctor guard`, `detect-secrets`, `trufflehog`…) in `.pre-commit-config.yaml` for the `pre-push` stage. |
| `public-sensitive` | Public repo contains infrastructure configuration | HIGH | no | If the repo is public on the hosting (detected through the connected hosting's API, for GitHub also with an unauthenticated request), it looks in configuration files for private IP addresses (10/8, 172.16/12, 192.168/16), Tailscale addresses (100.64/10), `*.ts.net` hostnames,… |
| `python-risks` | Risky patterns in Python | MED | no | Parses `*.py` files (`ast.parse`, nothing is executed or imported) and looks for: `eval()`/`exec()` with a non-constant argument, `shell=True`, `os.system()`/`os.popen()`, `pickle.load(s)`/`marshal.load(s)`, `yaml.load()` without `SafeLoader`,… |
| `secrets-history` | Secrets in commit history | HIGH | no | Goes through the whole history (`git log --all -p`) and scans added lines with the same rules as `secrets-tree` (including notebooks and HAR recordings). |
| `secrets-tree` | Secrets in current files | HIGH | no | Goes through tracked and untracked (not ignored) files and looks for API keys and tokens (AWS, GitHub, GitLab, Slack including `xapp-`, OpenAI, Anthropic, Stripe, Google API, Azure storage and connection strings, DigitalOcean, npm, PyPI, Discord, Telegram,… |
| `shell-risks` | Risky patterns in shell scripts | MED | no | Reads `*.sh`, `*.bash` and files without an extension that start with an `sh`/`bash`/`zsh`/`dash`/`ksh` shebang (e.g. |
| `supply-chain` | Supply chain risks | MED | no | Ways foreign code can get into the project during installation or a build. |
| `trojan-source` | Hidden Unicode characters in source code | MED | no | Reads source files (`*.py`, `*.js`, `*.ts`, `*.go`, `*.rs`, `*.c`, `*.java`, `*.kt`, `*.rb`, `*.php`, `*.cs`, `*.swift`, `*.sh` and others, tests included; without vendored code) and looks for… |
| `unsigned-commits` | Unsigned commits and tags on the default branch | LOW | no | The last 100 commits of the default branch and all tags, locally and without network. |

## Maintenance

| Check | Title | Severity | Fix | What it looks for |
|---|---|---|---|---|
| `broken-symlinks` | Broken symlinks | LOW | no | Walks the tracked symlinks (mode 120000), reads their target and checks that the target exists among the tracked files. |
| `case-collisions` | Paths that differ only by letter case | MED | no | Compares tracked paths (including directories inside paths) case-insensitively. |
| `ci-missing` | No CI | LOW | yes | Looks for `.github/workflows/`, `.gitlab-ci.yml`, `.forgejo/workflows/`, `.gitea/workflows/`, Woodpecker, Drone, CircleCI, Travis and a Jenkinsfile. |
| `committed-artifacts` | Committed build artifacts and caches | MED | yes | Looks among tracked files for the directories `node_modules`, `__pycache__`, `.venv`, `venv`, `.tox`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.next`, `.nuxt`, `.gradle`, a `target/` directory (only when `Cargo.toml` is in the root) and the files… |
| `conflict-markers` | Leftover merge-conflict markers | MED | no | Scans tracked text files (up to the secret scanner's size limit) for unresolved conflict markers: a line starting with `<<<<<<<`, followed by a `=======` line and then a line starting with `>>>>>>>`. |
| `dependency-bot-missing` | No automated dependency updates | LOW | yes | Applies to repositories that have at least one remote and a dependency manifest (`pyproject.toml`, `requirements*.txt`, `Pipfile`, `package.json`, `Cargo.toml`, `go.mod`, `composer.json`, `Gemfile`, `pom.xml`, `build.gradle(.kts)`, `libs.versions.toml`,… |
| `deps-outdated` | Outdated dependencies | LOW | no | For direct dependencies (Python from `pyproject.toml`/`requirements*.txt`, npm from `package.json`) it looks up the latest version in the PyPI JSON API and the npm registry and tells major / minor / patch apart. |
| `deps-unmaintained` | Abandoned or deprecated packages | MED | no | Uses the PyPI and npm registry responses the scan already downloads for `deps-outdated` (no extra requests), for direct dependencies only. |
| `deps-unpinned` | Unpinned dependency versions | LOW | no | Looks for dependencies whose version nothing fixes: in `package.json` the values `*`, `latest`, empty, git URLs and GitHub `user/repo` shorthands without `#ref`; in `requirements*.txt` lines without a version and `git+` URLs without `@ref`; in… |
| `disk-usage` | Large regenerable folders in an inactive repo | LOW | no | For repositories without a commit for longer than `cleanup.inactive_days` (default 60 days) it adds up the size of typical regenerable folders – `node_modules`, `.venv`/`venv`, `target`, `dist`, `build`, `.next`, `__pycache__`, `.pytest_cache`,… |
| `gitignore-incomplete` | Incomplete .gitignore | MED | yes | Depending on the ecosystem it verifies (`git check-ignore`) that common entries are ignored: `.env`, `.env.*` and also `__pycache__/`, `.venv/`, `dist/` (Python; `dist/` only for a package with `[build-system]` in `pyproject.toml` or a `setup.py`),… |
| `gitignore-missing` | No .gitignore | MED | yes | The repository has no `.gitignore`. |
| `large-files` | Large files outside Git LFS | MED | no | Looks for files over `limits.large_file_mb` (default 5 MB) and binaries over `limits.binary_file_kb` (default 1 MB) in the current tree and in history (`git rev-list --objects --all` + `git cat-file --batch-check`). |
| `lfs-not-applied` | Git LFS files stored directly in git | MED | no | Applies only to repositories whose `.gitattributes` contains `filter=lfs`. |
| `license-compat` | Dependency license may not be compatible | LOW | no | Looks up the licenses of **direct** dependencies in registries – Python from PyPI (`license_expression`, `license`, classifiers), npm from the registry, Rust from crates.io; Go is not checked (pkg.go.dev has no stable API). |
| `license-missing` | No license | LOW | yes | There is no `LICENSE`, `LICENCE`, `COPYING` or `UNLICENSE` in the repository root. |
| `line-endings` | Inconsistent line endings | LOW | yes | Uses `git ls-files --eol` (the index state, i.e. what gets committed). |
| `lint-config-missing` | Linter or formatter configuration missing | LOW | yes | Applies to Python and Node projects with at least 5 source files. |
| `precommit-missing` | No pre-commit | LOW | yes | Checks that `.pre-commit-config.yaml` exists. |
| `project-docs-missing` | Project documents missing | LOW | no | Three independent sub-findings: **changelog** (the repo has tags but no `CHANGELOG*`, `HISTORY*`, `NEWS*`, `CHANGES*` or `RELEASES*` in the root, `.github/`, `docs/` or `.gitlab/`), **security** (a public repository without `SECURITY.md`; only when the… |
| `readme-links-broken` | Broken links in README | LOW | no | Walks the Markdown links and images in `README.md` (outside code blocks) and checks that relative links point to a file or directory that is in the repository (tracked, or untracked and not ignored). |
| `readme-missing` | No README | LOW | yes | There is no `README*` in the repository root. |
| `runtime-unpinned` | Language version not pinned | LOW | yes | Applies to Python and Node projects with at least 5 source files. |
| `scan-incomplete` | Incomplete scan | LOW | no | A history check (secrets, large files) did not finish within the `limits.history_timeout_s` time limit and was stopped cleanly. |
| `tests-missing` | Project without tests | LOW | no | Applies to repositories with at least 5 source files (Python, Node/TypeScript, Rust, Go; excluding `node_modules`, `vendor` and tests). |
| `tests-not-in-ci` | Tests exist but CI does not run them | LOW | no | Applies when the repository has both tests and a CI configuration (`.github/workflows`, `.forgejo/workflows`, `.gitea/workflows`, `.gitlab-ci.yml`, `.woodpecker*`, `.circleci`, `Jenkinsfile`, `.travis.yml`...) but none of the CI files contains a command… |

## Git state

| Check | Title | Severity | Fix | What it looks for |
|---|---|---|---|---|
| `default-branch-behind` | Default branch is behind the remote | LOW | no | Compares the default branch with its upstream as of the last fetch (no network request). |
| `detached-head` | Detached HEAD | LOW | no | HEAD points directly at a commit instead of a branch. |
| `duplicate-clone` | Duplicate clone | LOW | no | Across all watched folders it looks for repositories with the **same remote** – SSH and HTTPS addresses of the same repo, aliases from `~/.ssh/config` (the real `HostName` is compared), without the trailing `.git`, host in lower case – or with the **same… |
| `no-remote` | Repo without a remote (no backup) | MED | no | A repository with at least one commit has no remote. |
| `stale-branches` | Stale local branches | LOW | no | Reports local branches that are merged into the default branch or have had no commit for longer than `limits.stale_branch_days` (default 90). |
| `stashes` | Forgotten stashes | LOW | no | Reports stashes older than `limits.stash_days` (default 30). |
| `submodule-state` | Broken or insecure submodules | MED | no | Compares the submodules in the index (mode 160000) with the entries in `.gitmodules`. |
| `uncommitted` | Uncommitted changes | LOW | no | Reports modified, untracked and conflicted files (`git status`, without writing the index). |
| `unpushed` | Unpushed commits | MED | no | For each local branch it counts commits that are not on the upstream (or on any remote, if it has no upstream). |
| `unsafe-ownership` | Untrusted owner | LOW | no | Git refused to work with the repo because its folder belongs to a different user than the one repo-doctor runs as (`fatal: detected dubious ownership in repository`). |

## Hosting

| Check | Title | Severity | Fix | What it looks for |
|---|---|---|---|---|
| `forge-access` | Repo access: deploy keys, webhooks, collaborators | MED | no | - deploy keys with write (push) access, |
| `forge-actions-settings` | Risky GitHub Actions settings | MED | no | For a repo with workflows in `.github/workflows/` it reads the Actions settings on GitHub… |
| `forge-archived-active` | Archived repo with local activity | MED | no | The repo is archived on the hosting (read only), but locally it has commits newer than the last activity on the hosting, or unpushed commits. |
| `forge-branch-rules` | Weak default branch protection | MED | no | For a protected default branch it finds out what the protection actually enforces – the classic branch protection and ruleset rules together… |
| `forge-ci-failing` | CI fails on the default branch | MED | no | The last CI run on the default branch failed (GitHub Actions, Gitea/Forgejo Actions via commit status, GitLab pipelines). |
| `forge-mirror-drift` | Local default branch differs from the hosting | LOW | no | Compares the default branch name and its last commit locally and on the hosting (API only, no fetch). |
| `forge-no-branch-protection` | Default branch without protection | LOW | no | The default branch has no protection on the hosting (where the API can tell; otherwise the check is skipped). |
| `forge-security-alerts` | Open security alerts | HIGH | no | The number of open Dependabot, secret scanning and code scanning alerts on GitHub (if the token has access to them). |
| `forge-security-features` | Disabled hosting security features | MED | no | On GitHub it finds out whether the repo has enabled… |
| `forge-stale-prs` | Inactive pull requests and issues | LOW | no | Open PRs/MRs and issues without activity for longer than `limits.stale_pr_days` (default 30). |
| `forge-unknown-remote` | Remote points to an unknown repo | MED | no | The remote belongs to a connected hosting, but the API does not know the repo (404) or the token has no access to it (403) – a deleted, renamed or transferred repo. |

## Related

- [Repo Card](Repo-Card) – the diagnosis of a finding
- [Treatment](Treatment) – automatic fixes
