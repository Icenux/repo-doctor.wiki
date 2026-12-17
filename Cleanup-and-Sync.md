# Cleanup and Sync

Two maintenance screens: **Disk cleanup** (key `6`) frees disk space by removing folders that can be recreated, and **Sync** (key `7`) brings repos that are behind their remote up to date by fast-forward. Both change files on disk, so both ask for confirmation first, and the default button is **Cancel**.

## Cleanup

![Disk cleanup screen with api/node_modules of 1.9 MB, marked inactive and preselected](images/cleanup.png)

The screen lists folders **ignored by git** that can be recreated: `node_modules`, `.venv`, `venv`, `target`, `dist`, `build` and similar. Nothing tracked by git is ever deleted. Repos inactive for 60+ days without changes are preselected.

### Steps

1. Press `6`. The table has the columns **repo**, **folder**, **size** and **status**. With the sample data it lists `[x]  api  node_modules  1.9 MB  inactive`. The bottom line sums it up: `selected 1 · frees 1.9 MB   (all together 1.9 MB)`.
2. Choose what to remove: `space` selects or deselects the item under the cursor, `A` selects all or none.
3. Press `Enter` (**move to trash**). The **Move to trash** dialog lists the items: `repo-doctor moves to trash 1 item (1.9 MB):` and `• api/node_modules  1.9 MB`.

   ![Move to trash dialog listing api/node_modules with the Cancel and To trash buttons](images/cleanup-confirm.png)

4. Press `Tab` (to **To trash**) and `Enter`. The status line shows `Moved to trash: 1 item, freed 1.9 MB.` and the list says `nothing to clean up`.

The folder goes to the desktop trash (`~/.local/share/Trash`), so you can restore it from there. `X` instead of `Enter` deletes **permanently**, only after a double confirmation.

The same from the command line: `repo-doctor clean` (preview) and `repo-doctor clean --apply` (move to trash), see [Command Line](Command-Line#clean). Folders that count as recreatable, and the inactivity limit, are set in `[cleanup]` (see [Configuration](Configuration)).

## Sync

![Sync screen with proj one commit behind and selected, api and website without a tracked branch and shop up to date](images/sync.png)

Sync is **fast-forward only**: `git merge --ff-only` for clean repos on a tracked branch that are behind their remote. It never makes a merge commit, rebase, reset or push.

### Steps

If you tried the local merge in [Publishing Fixes](Publishing-Fixes#local-merge-and-push-of-the-default-branch-with-the-sample-data), first return `proj` to the sample state as described there (step 3); otherwise `proj` is `diverged` and cannot be selected.

1. Press `7`. The table has the columns **repo**, **branch**, **↓ ↑** (commits behind / ahead) and **status**. With the sample data (the list and the screenshot show the state before you cloned `notes` in [Remote Repos](Remote-Repos); after the clone there is one more row, `notes  main  0 0  up to date`):
   - `[x]  proj  main  1 0  behind → 1 commit, 1 file`
   - `api` and `website`: `no tracked branch · the branch does not track any remote branch`
   - `shop  main  0 0  up to date`
2. Press `f` first if you want to fetch news from the remotes (`git fetch`); the numbers are then up to date.
3. Choose the repos with `space`. Only repos that can be fast-forwarded can be selected.
4. Press `Enter` (**catch up selected**). The **Fast-forward** dialog says what changes: `• proj: main ← origin/main · 1 commit, 1 file` and `No merge commit, rebase, reset or push. Hooks are not run.`

   ![Fast-forward dialog for proj with one commit and one file and the Cancel and Catch up buttons](images/sync-confirm.png)

5. Press `Tab` (to **Catch up**) and `Enter`. The status line shows `Caught up: 1 repo (1 commit). Nothing was pushed.` and `proj` is now `up to date`.

A repo with uncommitted changes, on a detached HEAD or with diverged history is not offered; resolve it by hand. After a merge on the host in [Publishing Fixes](Publishing-Fixes), the **5 SYNC** card sends you here.

The same from the command line: `repo-doctor sync` (preview), `repo-doctor sync --fetch` (fetch first) and `repo-doctor sync --apply` (catch up), see [Command Line](Command-Line#sync).

## Related

- [Keyboard Shortcuts](Keyboard-Shortcuts#cleanup)
- [Configuration](Configuration)
