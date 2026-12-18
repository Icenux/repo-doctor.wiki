# Keyboard Shortcuts

repo-doctor is fully keyboard-driven; the mouse is optional. `?` shows the keys of the current screen, `H` the full help with all keys, and `Ctrl+P` opens the command palette where you can search for any action. The key bar at the bottom of every screen shows the keys that make sense right now.

`⏎` means `Enter`. Keys are case-sensitive: `r` and `R` are different actions.

## Global

Work on every screen (except inside a dialog or a text field). `Esc` also goes back, like `q`.

| Key | Action | Action ID |
|---|---|---|
| `?` | help | `help` |
| `H` | full help (everything) | `help_all` |
| `ctrl+p` | command palette | `command_palette` |
| `0` | overview (triage) | `screen_overview` |
| `1` | repo folders | `screen_folders` |
| `2` | hostings (GitHub, Forgejo…) | `screen_forges` |
| `3` | remote repos | `screen_remote` |
| `4` | settings | `screen_settings` |
| `5` | export | `screen_export` |
| `6` | disk cleanup | `screen_cleanup` |
| `7` | sync | `screen_sync` |
| `8` | tools | `screen_tools` |
| `/` | search repo | `search` |
| `R` | scan all repos | `scan_all` |
| `r` | scan selected repo | `scan_repo` |
| `F` | scan all + git fetch (news from remotes) | `scan_fetch` |
| `x` | cancel running scan | `cancel_scan` |
| `O` | offline mode (no network checks) | `toggle_offline` |
| `q` | back | `back` |
| `ctrl+q` | quit (also stops a running scan) | `quit` |

## Movement

In lists and tables. The arrow keys work too.

| Key | Action | Action ID |
|---|---|---|
| `j` | down | `cursor_down` |
| `k` | up | `cursor_up` |
| `g` | start of list | `cursor_top` |
| `G` | end of list | `cursor_bottom` |
| `ctrl+d` | half page down | `half_page_down` |
| `ctrl+u` | half page up | `half_page_up` |
| `tab` | next panel | `focus_next` |
| `shift+tab` | previous panel | `focus_previous` |

## Overview

The [Overview](Basic-Usage) (key `0`).

| Key | Action | Action ID |
|---|---|---|
| `⏎` | repo card | `open_card` |
| `f` | treatment (fixes) | `open_fix` |
| `p` | publishing fixes: push, PR, merge and CI state | `publish_open` |
| `z` | collapse / expand group | `collapse_band` |
| `S` | sort by column | `sort_cycle` |
| `s` | reverse sorting | `sort_reverse` |
| `alt+1` | filter ▲ HIGH | `filter_high` |
| `alt+2` | filter ◆ MED | `filter_medium` |
| `alt+3` | filter ● LOW | `filter_low` |
| `alt+4` | category filter (cycles) | `filter_category` |
| `P` | problem repos only | `problems_only` |
| `alt+g` | group: triage / folder / hosting / remote; on the repo card by action / category | `group_cycle` |
| `N` | notifications: mark all as read | `inbox_read` |

## Repo card

The [Repo Card](Repo-Card).

| Key | Action | Action ID |
|---|---|---|
| `f` | treatment (fixes) | `open_fix` |
| `alt+g` | group findings: by action / by category | `group_cycle` |
| `a` | hide finding (allowlist) | `allowlist` |
| `o` | open in editor | `open_editor` |
| `w` | open on the web | `open_web` |
| `y` | copy path | `copy_path` |
| `b` | export SBOM (CycloneDX) | `export_sbom` |
| `t` | ask the provider whether the token still works (on a `secrets-tree` / `secrets-history` finding) | `verify_token` |
| `p` | publishing fixes: push, PR, merge and CI state | `publish_open` |

## Hiding a finding

The **Hide finding** dialog that `a` opens on the [Repo Card](Repo-Card#hiding-a-finding-allowlist).

| Key | Action | Action ID |
|---|---|---|
| `p` | false positive | `allow_false_positive` |
| `a` | accepted risk | `allow_accepted_risk` |
| `t` | test data | `allow_test_data` |
| `v` | own reason (text) | `allow_custom` |

## Publishing fixes

The [Publishing Fixes](Publishing-Fixes) page.

| Key | Action | Action ID |
|---|---|---|
| `P` | push the fix branch | `publish_push` |
| `C` | create a PR/MR from the fix branch | `publish_pr` |
| `M` | merge the PR on the host (after green CI) | `publish_merge` |
| `L` | local merge of the fix (fast-forward) | `publish_merge_local` |
| `U` | push the default branch (after a local merge) | `publish_push_default` |
| `ctrl+r` | reload the state (PR, CI) | `publish_refresh` |
| `w` | open the PR/MR (in the progress view the job) on the web | `publish_open_web` |
| `D` | carry through automatically: push, PR, merge after green CI (in the background) | `publish_auto` |
| `v` | switch: table of checks ↔ CI progress (job graph) | `publish_view` |
| `⏎` | in the progress view: expand the steps of a job | `publish_steps` |

## Treatment

The [Treatment](Treatment) page.

| Key | Action | Action ID |
|---|---|---|
| `space` | select fix | `toggle_fix` |
| `A` | select all / none | `select_all` |
| `⏎` | apply selected | `confirm_fix` |
| `v` | another fix variant | `fix_variant` |
| `D` | heal and carry through: push, PR, merge after green CI | `fix_publish` |

## Folders

The Folders screen (key `1`), see [Folders and Hosts](Folders-and-Hosts#folders).

| Key | Action | Action ID |
|---|---|---|
| `n` | add folder | `folder_add` |
| `e` | edit folder | `folder_edit` |
| `d` | remove folder | `folder_delete` |
| `space` | enable / disable | `folder_toggle` |

## Hostings

The Hostings screen (key `2`), see [Folders and Hosts](Folders-and-Hosts#hosts).

| Key | Action | Action ID |
|---|---|---|
| `n` | add hosting | `forge_add` |
| `e` | edit hosting | `forge_edit` |
| `d` | remove hosting | `forge_delete` |
| `T` | test connection | `forge_test` |

## Remote repos

The [Remote Repos](Remote-Repos) screen (key `3`).

| Key | Action | Action ID |
|---|---|---|
| `c` | clone repo | `clone` |
| `v` | switch: missing locally ↔ local only | `remote_view` |
| `ctrl+r` | reload | `remote_refresh` |

## Settings

The [Settings](Settings) screen (key `4`).

| Key | Action | Action ID |
|---|---|---|
| `d` | remove from allowlist | `settings_allow_remove` |

## Export

The Export screen (key `5`), see [Export and Reports](Export-and-Reports).

| Key | Action | Action ID |
|---|---|---|
| `e` | export report | `export` |

## Cleanup

The Disk cleanup screen (key `6`), see [Cleanup and Sync](Cleanup-and-Sync#cleanup).

| Key | Action | Action ID |
|---|---|---|
| `space` | select repo | `cleanup_toggle` |
| `A` | select all / none | `cleanup_all` |
| `⏎` | move to trash | `cleanup_apply` |
| `X` | delete permanently | `cleanup_permanent` |

## Sync

The Sync screen (key `7`), see [Cleanup and Sync](Cleanup-and-Sync#sync).

| Key | Action | Action ID |
|---|---|---|
| `f` | fetch news (fetch) | `sync_fetch` |
| `space` | select repo | `sync_toggle` |
| `⏎` | catch up selected (fast-forward) | `sync_apply` |

## Tools

The [Tools](Tools) screen (key `8`).

| Key | Action | Action ID |
|---|---|---|
| `i` | install selected | `tools_install` |
| `I` | install all | `tools_install_all` |
| `u` | update downloaded | `tools_update` |
| `d` | remove downloaded | `tools_remove` |

## First-run wizard

The wizard of the first start, see [Getting Started](Getting-Started).

| Key | Action | Action ID |
|---|---|---|
| `ctrl+s` | save and scan | `wizard_finish` |
| `ctrl+n` | add hosting | `wizard_add_forge` |

## Form dialogs

Dialogs with fields (Add folder, Add hosting…).

| Key | Action | Action ID |
|---|---|---|
| `ctrl+s` | save / confirm form | `dialog_save` |

## Confirmation dialogs

Every dialog that changes something has the buttons **Cancel** and a confirm button (**Apply**, **Push**, **Create**, **Merge**, **To trash**, **Catch up**…). **Cancel** is selected by default: `Tab` switches the button, `Enter` presses the selected one and `Esc` cancels. In builds newer than release 0.4.9 the arrow keys and `h` / `l` switch the button too (`←` or `h` selects **Cancel**, `→` or `l` the confirm button); in 0.4.9 they do nothing, so there use `Tab`. You can see the difference in the **Remove folder** dialog (`1`, then `d`): `→` and `Enter` keep the folder in 0.4.9 (Cancel is still selected) and remove it in newer builds.

## Old keys (this release only)

Three keys changed in this release. The old keys still work until the next release: they run the same action and the status line (or a pop-up) shows the new key, e.g. `heal and carry through: key P is now D; the old key stops working in the next release.`

| Screen | Old key | New key | Action | Action ID |
|---|---|---|---|---|
| Treatment | `P` | `D` | heal and carry through: push, PR, merge after green CI | `fix_publish` |
| Publishing fixes | `A` | `D` | carry through automatically (in the background) | `publish_auto` |
| Cleanup | `D` | `X` | delete permanently (after confirmation, default **Cancel**) | `cleanup_permanent` |

On Cleanup, `D` therefore still starts **permanent deletion** (with the same confirmations as `X`), not a move to the trash.

## Remapping keys

Every key can be remapped in `config.toml` with the action ID from the tables above:

```toml
[keys]
scan_all = "F5"
open_fix = "ctrl+f"
```

Old action names from earlier versions are still accepted and converted: `dash_fix`, `detail_fix` and `screen_fix` become `open_fix`, `screen_detail` becomes `open_card`. If both the old and the new name are set, the new one wins.

An invalid or conflicting mapping is reported at start with a clear error; `repo-doctor config validate` checks it in advance. The help, the key bar and the command palette show your keys.

## Related

- [Basic Usage](Basic-Usage)
- [Configuration](Configuration#keys-keys)
