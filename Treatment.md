# Treatment

The treatment fixes the findings that can be fixed automatically. It never touches your current branch: it creates a new branch `repo-doctor/fixes-<date>` with one commit per fix and pushes nothing. You review the branch and publish it yourself on the [Publishing Fixes](Publishing-Fixes) page.

![Treatment of proj: the prescription with the selected fixes prepush-guard and ci-missing on the left and the diff of ci-missing on the right](images/treatment.png)

## Steps

1. On the [Overview](Basic-Usage), move to `proj` (its next step is `f treatment · 7 fixes`) and press `f`. The page `treatment · proj` opens; the top right says how many findings are fixable, e.g. `8 fixable findings`. The status line keeps the last message of the session, e.g. `Scan finished: 5 repositories, 39 findings.` after the scan in [Getting Started](Getting-Started) Only in a session without any message yet does it say `Nothing changes until you confirm. The working tree and branch main stay untouched, nothing is pushed.` (as in the screenshot).
2. The left box **PRESCRIPTION** has one item per check. Each item shows:
   - `[x]` (selected) or `[ ]`, the severity and the check, e.g. `[x] ◆ gitignore-missing`;
   - what the fix does, e.g. `+ .env, .env.*, __pycache__/, .venv/`;
   - the commit and files, e.g. `1 commit · .gitignore`;
   - other variants, e.g. `variant 1 of 2 · v switches to “local only (.git/hooks)”`;
   - what stays for you, e.g. `by hand: Check the lint and test commands – CI runs after the branch is pushed.`
   - a fix that changes only the local `.git/config` and commits nothing, e.g. `[x] ◆ email-exposure` with `user.email in this repo → nekdo@noreply.example.com (.git/config only, history does not change)` and `local only, nothing is committed · .git/config`. `proj` gets it because it is public on the host and its commits carry a personal e-mail; the address comes from the host account.
3. The right box **PREVIEW** shows the diff of the fix under the cursor (`--- /dev/null`, `+++ b/.gitignore` …). Move with `j` / `k`; the screenshot shows the list moved down to `ci-missing` (`+++ b/.github/workflows/ci.yml`).
4. Choose what to fix:
   - `space` selects or deselects the fix under the cursor,
   - `A` selects all or none,
   - `v` switches to another variant of the fix (when the item offers one).
5. The bottom of the prescription, **WHAT HAPPENS**, sums it up: `branch repo-doctor/fixes-<date> · 6 commits`, the files (`.gitignore · .git/config · .pre-commit-config.yaml · +3 more`), and `then ⏎ branch only, you send it yourself on the next page`.
6. Press `Enter`. The **Confirm treatment** dialog says `A new branch will be created repo-doctor/fixes-<date>` and `Commits: 6. Nothing is pushed, main stays unchanged and uncommitted files are left alone.` and under `Local only in .git/ (nothing is committed):` the line `git config --local user.email nekdo@noreply.example.com`. The default button is **Cancel**.

   When you deselect a fix that changes only `.git/config` (here `email-exposure`, with `space`), the dialog has no `Local only in .git/` part and the files no longer include `.git/config`; the number of commits stays 6, because that fix commits nothing. The screenshot shows this case, with the cursor moved to the last fix (`G`, `precommit-missing`) before `Enter`.

   ![Confirm treatment dialog with email-exposure deselected: the branch name, Commits 6 and the Cancel and Apply buttons](images/treatment-confirm.png)

7. Press `Tab` to select **Apply** and then `Enter`. The [Publishing Fixes](Publishing-Fixes) page of `proj` opens, and for 15 seconds the window **Treatment done** covers its lower right part (and the right end of the status line): `Created branch repo-doctor/fixes-<date> (6 commits). Nothing was pushed – review and send it here on the Publishing fixes page, Esc to go back.` A line starting with `✓` confirms the local change (`✓ git config --local user.email nekdo@noreply.example.com`). Notes starting with `!` say what you still have to do, for example `Everyone activates it with: pre-commit install --hook-type pre-push`.

   ![Publishing fixes page of proj right after the treatment with all fixes selected: Push is the current step, and the Treatment done window on the lower right says Created branch repo-doctor/fixes-2026-12-18 (6 commits), confirms git config --local user.email with a check mark and lists the notes marked with an exclamation mark](images/treatment-done.png)

If the repository has uncommitted changes, they are left alone: the fix branch is built separately and your working tree does not change.

## Heal and carry through (`D`)

Instead of `Enter` in step 6, press `D` (**carry through to merge**). After a confirmation in the **Heal and carry through to merge** dialog (the default is **Cancel**, the other button is **Start workflow**) a workflow starts in the background, and you can work with other repos in the meantime:

1. a new branch `repo-doctor/fixes-<date>` with one commit per fix,
2. push of that branch only (never force),
3. a pull/merge request into the default branch,
4. waiting for CI (checked every 15 s, at most 45 minutes),
5. **merge on the host only after green CI**, with the same checks as the manual `M` step.

The host is checked before the branch is created, so a missing token never leaves a stray branch. The workflow stops and tells you when CI fails (with the names of the failed checks), when no CI starts within 90 seconds (it never merges blindly), when the PR cannot be merged, when the host refuses a step, or when you quit the application. The branch and the PR stay; press `D` on the Publishing Fixes page to continue from where it stopped.

The progress is in **RUNNING AND WAITING** on the overview.

**With the sample demo server** from [Getting Started](Getting-Started) the workflow cannot get past the PR: the server confirms the new PR (`PR #13 created, waiting for CI.`) but does not list it afterwards and runs no CI. The workflow therefore stops and **RUNNING AND WAITING** shows `✗ proj` with `There is no PR for branch repo-doctor/fixes-<date> – create it first.` On a real host the workflow waits for CI and merges after it is green.

A failure also raises a desktop notification when `[notify] desktop` is on (see [Configuration](Configuration)). One workflow runs per repo at a time. It needs the host, so it is not available in offline mode.

## Treatment from the command line

```sh
repo-doctor fix ~/projekty/proj            # preview only (nothing is written)
repo-doctor fix ~/projekty/proj --apply    # creates the fix branch
```

`--only` limits the fixes to some checks and `--variant` picks a variant; see [Command Line](Command-Line#fix).

## What a fix never does

- rewrite history (a secret in history is always fixed by hand, see [Repo Card](Repo-Card)),
- damage a file it changes: an existing file keeps its mode in git (an executable stays executable), its bytes outside UTF-8 and its line endings (CRLF stays CRLF), and a symlink is never replaced by a regular file,
- change the current branch or uncommitted files,
- push anything.

## Related

- [Checks](Checks) – which checks have an automatic fix (`yes` in the **Fix** column)
- [Keyboard Shortcuts](Keyboard-Shortcuts#treatment)
