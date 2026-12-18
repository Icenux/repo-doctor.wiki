# Publishing Fixes

The **Publishing fixes** page takes a fix branch made by the [Treatment](Treatment) out into the world, one step at a time: push the branch, open a PR/MR, wait for CI, merge, and sync your local copy. Every step that writes to a remote or a host shows a confirmation dialog whose default button is **Cancel**.

Open it with `p` on the overview or on the repo card. It opens by itself after a treatment.

![Publishing fixes page of proj: five step cards Push, PR, CI, Merge and Sync with Push highlighted, and the Next step panel](images/publishing-push.png)

## The page

- **Header:** the repo, `BRANCH PATH · repo-doctor/fixes-<date> · 6 commits → origin`.
- **Five cards:** **1 PUSH**, **2 PR**, **3 CI**, **4 MERGE** and **5 SYNC**. Each has a state (`✓` done, `◌` current step, `○` waiting, `✗` failed), a detail line (`not on origin yet`, `#12 open`, `passed (3 checks)`, `can be merged, CI is green`) and the key of its action (`P push`, `C create`, `v job graph`, `M merge`, `7 sync`).
- **CI CHECKS** (once a PR exists): a table with **STATE**, **CHECK**, **DURATION** and **NOTE**; its title sums it up, e.g. `CI CHECKS · 3 done · 0 running · 0 failed`.
- **Right panel:** **NEXT STEP** (what to do now), **IF CI FAILS**, **DON'T WANT TO WAIT** (`D` and `L`) and **WHAT HAS HAPPENED** (a timeline).
- The breadcrumbs show the progress: `✓ scan ── ✓ treatment ── ● push ── ○ PR ── ○ CI ── ○ merge`.

While CI is running the page refreshes itself every 20 s. `ctrl+r` reloads the PR and CI state at once. In offline mode the PR and CI are not loaded.

## Steps: push and PR (repo `proj`)

Start with the fix branch of `proj` from [Treatment](Treatment).

1. The **1 PUSH** card says `not on origin yet · with a secrets check · P push`. Press `P`. The **Push branch** dialog lists what will be sent: `Pushes branch repo-doctor/fixes-<date> to origin (https://git.example.ts.net/nekdo/proj.git), 6 commits:` with the commits, and `Only this one branch, never force or tags. The new commits have been checked for secrets.`

   ![Push branch dialog with the target remote, the six commits and the Cancel and Push buttons](images/push-confirm.png)

2. Press `Tab` (to **Push**) and `Enter`. The card changes to `✓ 1 PUSH · pushed to origin · no force`, and **2 PR** to `◌ 2 PR · no PR/MR yet · C create`.

   ![Publishing fixes of proj after the push: Push done and PR is the current step](images/publishing-pushed.png)

3. Press `C`. The dialog shows the PR that will be created: `PR on forgejo (nekdo/proj): repo-doctor/fixes-<date> → main`, the title `chore(repo-doctor): automatic fixes (6)` and a description built from the commits.

   ![Create PR dialog with the target repository, the title and the description listing the fix commits](images/pr-confirm.png)

4. Press `Tab` (to **Create**) and `Enter`. The status line shows `Created PR #13: https://git.example.ts.net/nekdo/proj/pulls/13`. The host now runs CI on the PR; the **3 CI** card follows it, and the next part shows a PR whose CI has finished.

   The sample host is a fixed demo server: it confirms the new PR but does not list it afterwards, so the **2 PR** card of `proj` keeps showing `no PR/MR yet`. On a real host the card shows the PR number.

## Steps: CI and merge (repo `shop`)

The sample repo `shop` already has a pushed fix branch `repo-doctor/fixes-2026-12-01` with PR `#12` whose CI passed. On the overview it is in **RUNNING AND WAITING** with `✓ shop` and its next step is `p publishing`.

1. Move to `shop` and press `p`. The cards show `✓ 1 PUSH`, `✓ 2 PR · #12 open`, `✓ 3 CI · passed (3 checks)` and `◌ 4 MERGE · can be merged, CI is green · M merge`. The table lists `lint (pull_request)`, `test (pull_request)` and `build (pull_request)`, all `✓ passed`.

   ![Publishing fixes of shop: PR 12 open, CI passed with three checks and Merge as the current step](images/publishing-ready.png)

2. Press `v` to switch the table to the **CI progress** view: a job graph with the jobs as boxes. `j` / `k` (or the arrows) select a job and `w` opens it on the web. `v` switches back. The sample host is Forgejo, which reports only the state of each check, so the boxes have no steps and `Enter` changes nothing here; on hosts that report job steps (see [What the CI graph shows on each host](#what-the-ci-graph-shows-on-each-host)) `Enter` expands them.

   ![CI progress view of shop with the jobs lint, test and build as boxes](images/publishing-graph.png)

3. Press `M`. The **Merge PR** dialog shows `PR #12 repo-doctor: fixes 2026-12-01`, its address, `CI: success · method: merge` and a warning: the merge changes the default branch on the host and can only be undone with a revert commit.

   ![Merge PR dialog for PR 12 with CI success, the merge method and the Cancel and Merge buttons](images/merge-confirm.png)

4. `Tab` and `Enter` merge the PR on the host. `Esc` (or **Cancel**) closes the dialog without merging. repo-doctor then reads the PR again to confirm the merge. The sample demo server accepts the merge but keeps reporting the PR as open, so with the sample data the status line says `The host accepted the merge, but the PR is not merged yet: https://git.example.ts.net/nekdo/shop/pulls/12` (on a host that really merges it, the **4 MERGE** card turns to `✓`).
5. After the merge, the **5 SYNC** card offers `7 sync`: pull the default branch and restore the files the fix stopped tracking (see [Cleanup and Sync](Cleanup-and-Sync#sync)).

## The steps in detail

Without a finished green CI, merge is not offered.

| Step | Key | What happens |
|---|---|---|
| Push | `P` | pushes only this branch to the remote, never force or tags; new commits go through the secret check (like `repo-doctor guard`), hooks are not run |
| PR/MR | `C` | creates a pull/merge request on the host with a description built from the commits; the branch must be on the remote first |
| Merge | `M` | merges the PR on the host, **only when CI is green (or there is none)** and the host reports it can be merged; the host gets the head SHA, so the merge fails if the branch changed in the meantime |
| Local merge | `L` | moves the default branch to the fix branch, **fast-forward only** (no merge commit); works without a remote too |
| Push default branch | `U` | after a local merge, pushes the default branch (without force) |
| Carry through | `D` | push, PR and merge after green CI in the background; the **Finish automatically** dialog (buttons **Cancel** and **Start workflow**) confirms it first, see [Treatment](Treatment#heal-and-carry-through-d) |
| Reload | `ctrl+r` | reloads the PR and CI state |
| Web | `w` | opens the PR/MR (in the progress view the job) on the web |
| View | `v` | table of checks ↔ CI progress (job graph) |
| Steps | `⏎` | in the progress view: expands the steps of a job (only on hosts that report steps, not on Gitea/Forgejo) |

Only the fix branch `repo-doctor/fixes-*` can be pushed, and after a local merge the default branch; nothing else. The push uses your SSH key or git credential helper (repo-doctor never hands a token to git). The PR and merge use the host token, which needs write permission (see [Folders and Hosts](Folders-and-Hosts#token-permissions)). The merge method (merge commit, squash, rebase) follows `[publish] merge_method` (see [Configuration](Configuration)).

### Local merge and push of the default branch with the sample data

Try it on a fresh fix branch of `proj` (right after the [Treatment](Treatment), before you push it and before [Sync](Cleanup-and-Sync#sync)):

1. Press `L`. A dialog asks to confirm the fast-forward of `main`; press `Tab` and `Enter`. The status line says `main moved to repo-doctor/fixes-<date>. Want to push it? Key U.`
2. Press `U`. In the sample, `main` of `proj` is one commit behind `origin` (step 1 of [Getting Started](Getting-Started) removed it), so no confirmation dialog opens: repo-doctor refuses right away with **Cannot send** (the status line starts with `!`): `Branch main on origin differs from the local one (it is not an ancestor). Fetch and reconcile it manually – repo-doctor never rewrites history.` (When the default branch is up to date with `origin`, `U` asks for confirmation instead and pushes it; the sample keeps `main` behind, so it shows the refusal.)
3. Return `proj` to the sample state, otherwise [Sync](Cleanup-and-Sync#sync) shows it as `diverged` (`main` is now 1 behind and 6 ahead). Quit repo-doctor (`Ctrl+Q`) and run:

   ```sh
   git -C ~/projekty/proj switch -q main
   git -C ~/projekty/proj reset -q --hard origin/main~1
   ```

   `main` is again one commit behind `origin`, as after step 1 of Getting Started. The fix branch stays.

If `main` moved after the treatment (for example after Sync), `L` refuses the fast-forward because the history diverged.

## What the CI graph shows on each host

With the sample data (a Forgejo host) the graph has one box per commit status, here `lint`, `test` and `build`, grouped by workflow and without steps, because the Gitea/Forgejo API reports nothing more; `Enter` on a box changes nothing.

On GitHub and GitLab the graph is built from the jobs of the CI runs instead (on GitHub with their steps, which `Enter` expands); the sample data has only a Forgejo host.

## From the command line

`repo-doctor publish push|pr|merge|merge-local` does the same steps. A preview is the default; only `--apply` writes. See [Command Line](Command-Line#publish).

## Related

- [Keyboard Shortcuts](Keyboard-Shortcuts#publishing-fixes)
- [Security](Security)
