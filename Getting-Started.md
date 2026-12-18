# Getting Started

This page takes you from the first start to the first useful result: a scanned overview of your repositories. It uses a small set of sample repositories so that you see the same screens as the screenshots in this wiki.

## Before you start

- repo-doctor is installed (see [Installation](Installation)) and `repo-doctor --version` works.
- git knows your name and e-mail, otherwise `git commit` in step 1 fails with `Author identity unknown`. If `git config --global user.email` prints nothing, set them, e.g.:

  ```sh
  git config --global user.name "User"
  git config --global user.email "user@user.abc"
  ```

- Your terminal is at least 120 columns wide and 35 rows high (the screenshots use 120×35).

## Step 1: create sample repositories (optional)

You can use your own repositories instead; then skip to step 2 and enter your own folder. The sample uses the folder `~/projekty` and the Forgejo server `git.example.ts.net` as a stand-in for your own git host. The server needs a token, and the sample uses the value `test-token`. With your own host, use its address and your own token.

Paste this into a terminal:

```sh
mkdir -p ~/projekty && cd ~/projekty
git clone -q https://git.example.ts.net/nekdo/proj.git proj
git -C proj reset -q --hard HEAD~1
git clone -q https://git.example.ts.net/nekdo/shop.git shop
git -C shop branch -q --track repo-doctor/fixes-2026-12-01 origin/repo-doctor/fixes-2026-12-01
export GIT_AUTHOR_DATE=2026-09-01T10:00:00 GIT_COMMITTER_DATE=2026-09-01T10:00:00
git init -q -b main api && cd api
printf '# api\n' > README.md
printf 'GITHUB_TOKEN=ghp_%s\n' "$(printf sample | sha256sum | cut -c1-36)" > .env
printf 'DEPLOY_TOKEN=ghp_%s\n' "$(printf deploy | sha256sum | cut -c1-36)" >> .env
printf 'GITLAB_TOKEN=glpat-%s\n' "$(printf gitlab | sha256sum | cut -c1-20)" >> .env
git add -A && git commit -qm "Initial commit"
git rm -q --cached .env && printf '.env\nnode_modules/\n' > .gitignore
git add -A && git commit -qm "Stop tracking .env"
mkdir -p node_modules/left-pad && head -c 2000000 /dev/zero > node_modules/left-pad/index.js
unset GIT_AUTHOR_DATE GIT_COMMITTER_DATE
cd ~/projekty
git init -q -b main website && cd website
printf '<h1>Hello</h1>\n' > index.html && git add -A && git commit -qm "First page"
printf '<p>Draft</p>\n' >> index.html
cd ~
```

You now have four repositories in `~/projekty`:

| Repository | What it shows |
|---|---|
| `proj` | a clone from the host, one commit behind its remote (for [Sync](Cleanup-and-Sync#sync)) |
| `shop` | a clone with an existing fix branch and an open PR on the host (for [Publishing Fixes](Publishing-Fixes)) |
| `api` | two fake GitHub tokens and a fake GitLab token that were committed and later removed (they stay in history), old commits and a `node_modules` folder (for [Cleanup](Cleanup-and-Sync#cleanup)) |
| `website` | a repository without a remote and with an uncommitted change |

The tokens in `api` are not real tokens: they are made of SHA-256 hashes, so they only look like ones. The host has a fifth repository, `nekdo/notes`, that has no local clone yet (see [Remote Repos](Remote-Repos)).

## Step 2: start repo-doctor and go through the wizard

```sh
repo-doctor
```

Without a configuration file, the first-run wizard opens (title `repo-doctor · first run`).

1. In the field **1 · Folders with repositories**, type `~/projekty` and press `Enter`. (`Tab` completes a path while you type.) The table below gets a row: folder `~/projekty`, repositories `4`, suggested depth `1`.

   ![First run wizard with the folder ~/projekty added: 4 repositories found and suggested depth 1](images/wizard.png)

2. **2 · Search depth** is filled in from the repositories found. Leave it.
3. **3 · Git hosting (optional)** has the button **Add hosting… (ctrl+n)**. Skip it for now; step 3 connects the host.
4. Press `Ctrl+S` (**Save and scan**). The wizard writes `~/.config/repo-doctor/config.toml`, closes and the first scan starts. **Skip (esc)** would close the wizard without adding any folder (`Wizard skipped. Add folders on the Folders screen (1).`). It still creates an empty `config.toml`, so the wizard does not open again; add folders later on the [Folders](Folders-and-Hosts) screen.

After a few seconds the **Overview** shows the four repositories, sorted by score, with the status line `Scan finished: 4 repositories, …`. `api` is at the top in the **HIGH** group because of the secrets in its history.

From now on, repo-doctor opens immediately with the results of the last scan; it does not scan again by itself. Press `R` to scan, or turn on **Scan on application start** in [Settings](Settings) (`[ui] scan_on_start = true`).

## Step 3: connect the git host

1. Press `Ctrl+Q` to quit.
2. Add the host to the configuration (the token is read from the `FORGEJO_TOKEN` environment variable and is never stored in the file):

   ```sh
   cat >> ~/.config/repo-doctor/config.toml <<'EOF'

   [[forges]]
   name = "forgejo"
   type = "forgejo"
   url = "https://git.example.ts.net"
   token_env = "FORGEJO_TOKEN"
   clone_protocol = "https"
   EOF
   ```

3. Check the file:

   ```sh
   repo-doctor config validate
   ```

   prints `✓ <your home>/.config/repo-doctor/config.toml is valid (1 folders, 1 hostings).` (with the full path of your home folder).

4. Start repo-doctor with the token:

   ```sh
   FORGEJO_TOKEN=test-token repo-doctor
   ```

5. Press `R` to scan all repositories. The status line shows `Scan finished: 5 repositories, 39 findings.`

![Overview after connecting the host: five repositories with api selected at the top, notes marked hosting only, and shop in the Running and waiting block](images/overview.png)

The overview now also shows:

- `notes` with git state `hosting only`: it exists only on the host, and its next step is `3 clone (remote repos)`.
- **RUNNING AND WAITING 1** on the left with `✓ shop`: its fix branch is pushed and waits for your next step (see [Publishing Fixes](Publishing-Fixes)).
- **HOSTINGS** on the left: `◆ Forgejo 3` and `○ no remote 2`.

You can also add a host in the TUI on the **Hostings** screen (key `2`), see [Folders and Hosts](Folders-and-Hosts#hosts).

## Next steps

- [Basic Usage](Basic-Usage): what every part of the overview means and how to move around.
- [Repo Card](Repo-Card): press `Enter` on `api` to see why it scores 19.
- [Treatment](Treatment): press `f` on `proj` to fix its findings on a new branch.
