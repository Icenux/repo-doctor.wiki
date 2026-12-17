# Treatment

The treatment fixes the findings that can be fixed automatically. It never touches your current branch: it creates a new branch `repo-doctor/fixes-<date>` with one commit per fix and pushes nothing. You review the branch and publish it yourself on the [Publishing Fixes](Publishing-Fixes) page.

![Treatment of proj: the prescription with the selected fixes on the left and the diff of gitignore-missing on the right](images/treatment.png)

## Steps

1. On the [Overview](Basic-Usage), move to `proj` (its next step is `f treatment · 6 fixes`) and press `f`. The page `treatment · proj` opens; the top right says how many findings are fixable, e.g. `7 fixable findings`. The status line keeps the last message of the session, e.g. `Scan finished: 5 repositories, 35 findings.` after the scan in [Getting Started](Getting-Started). Only in a session without any message yet does it say `Nothing changes until you confirm. The working tree and branch main stay untouched, nothing is pushed.` (as in the screenshot).
2. The left box **PRESCRIPTION** has one item per check. Each item shows:
   - `[x]` (selected) or `[ ]`, the severity and the check, e.g. `[x] ◆ gitignore-missing`;
   - what the fix does, e.g. `+ .env, .env.*, __pycache__/, .venv/`;
   - the commit and files, e.g. `1 commit · .gitignore`;
   - other variants, e.g. `variant 1 of 2 · v switches to “local only (.git/hooks)”`;
   - what stays for you, e.g. `by hand: Check the lint and test commands – CI runs after the branch is pushed.`
3. The right box **PREVIEW** shows the diff of the selected fix (`--- /dev/null`, `+++ b/.gitignore` …).
4. Choose what to fix:
   - `space` selects or deselects the fix under the cursor,
   - `A` selects all or none,
   - `v` switches to another variant of the fix (when the item offers one).
5. The bottom of the prescription, **WHAT HAPPENS**, sums it up: `branch repo-doctor/fixes-<date> · 6 commits`, the files, and `then ⏎ branch only, you send it yourself on the next page`.
6. Press `Enter`. The **Confirm treatment** dialog says `A new branch will be created repo-doctor/fixes-<date>` and `Commits: 6. Nothing is pushed, main stays unchanged and uncommitted files are left alone.` The default button is **Cancel**.

   ![Confirm treatment dialog with the branch name, the number of commits and the Cancel and Apply buttons](images/treatment-confirm.png)

7. Press `Tab` to select **Apply** and then `Enter`. The [Publishing Fixes](Publishing-Fixes) page of `proj` opens with the message **Treatment done**: `Created branch repo-doctor/fixes-<date> (6 commits). Nothing was pushed – review and send it here on the Publishing fixes page, Esc to go back.` Notes starting with `!` say what you still have to do, for example `Everyone activates it with: pre-commit install --hook-type pre-push`.

   ![Publishing fixes page of proj right after the treatment with the Treatment done message](images/treatment-done.png)

If the repository has uncommitted changes, they are left alone: the fix branch is built separately and your working tree does not change.

## Heal and carry through (`D`)

Instead of `Enter` in step 6, press `D` (**carry through to merge**). After a confirmation (the default is **Cancel**) a workflow starts in the background, and you can work with other repos in the meantime:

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
- change the current branch or uncommitted files,
- push anything.

## Related

- [Checks](Checks) – which checks have an automatic fix (`yes` in the **Fix** column)
- [Keyboard Shortcuts](Keyboard-Shortcuts#treatment)
