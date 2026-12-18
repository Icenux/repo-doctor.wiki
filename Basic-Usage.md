# Basic Usage

Everyday work starts and ends on the **Overview** (key `0`): scan, see which repository needs attention most, open it, fix it and publish the fix. This page explains the screen layout and how to move around. The screenshots use the sample data from [Getting Started](Getting-Started), right after its last step.

![Overview with the tab bar at the top, summary, Running and waiting block, triage list and preview of the selected repo api](images/overview.png)

## Screen layout

Every screen has the same frame:

| Part | Where | What it shows |
|---|---|---|
| Tab bar | top line | `repo-doctor` and the numbered tabs `0 Overview`, `1 Folders`, `2 Host.`, `3 Remote`, `6 Cleanup`, `7 Sync`, `5 Exp.`, `4 Sett.`, `8 Tools`; the active one is highlighted. This is the Overview at 120 columns: when the names do not fit, the tabs are shortened (`2 Host.`, `5 Exp.`, `4 Sett.`), but the active tab always keeps its full name, so on Settings the bar reads `0 Overv. … 4 Settings` and on Hostings `0 Overv. … 2 Hostings`. On the right the connection state: `● online`, or `○ offline` in offline mode (`O`); in a wide terminal also the time of the last scan and the number of connected hosts, e.g. `● online · scan 00:13 · 1 hosting`. |
| Breadcrumbs | second line | where you are, e.g. `Overview › api`. On a repo it ends with its progress `✓ scan ── ● treatment ── ○ local merge` (or `… ── ○ push ── ○ PR ── ○ CI ── ○ merge` for a repo with a host). |
| What now | second line, right | the most urgent things across all repos, e.g. `What now: 1 repo with a secret · 1 fix waiting for merge` |
| Status line | second line from the bottom | the result of the last action, e.g. `i Scan finished: 5 repositories, 39 findings.`; on the overview without any newer message it shows the last scan, see below |
| Key bar | bottom line | the keys of the current screen; the main action is highlighted. `esc back  ? help  ctrl+p commands` are always on the right. |

## The overview

**Summary** (top box): number of repositories, findings by severity (`▲ HIGH`, `◆ MED`, `● LOW`), the overall `health` (0–100), `active 3/5` (repos with commits in the last 30 days) and `no pulse` (repos without commits for a long time), and when the last scan ran and how long it took.

**Left panel:**

- **RUNNING AND WAITING** – fixes in progress, failed CI and fix branches waiting for the next step. Each item has a mark and a short text: `⟳` a workflow is running or the PR waits for CI, `!` CI failed, `↑` the fix branch waits for a push, `✓` the fix branch is ready for your next step (`branch is on the remote, create a PR`, or `PR #12 ready to merge` once the state of the PR is known, i.e. after you opened its Publishing Fixes page). Unread events of the treatment workflows (e.g. of **Finish automatically**) are listed too, with the mark of their level: `✗` an error (e.g. `✗ proj` with `There is no PR for…`), `!` a warning, `·` information (e.g. `· proj` with `PR #13 created, wa…`), `✓` success. `Enter` on such an item marks the event read and opens the Publishing Fixes page of its repo. They count in the number in the heading (e.g. `RUNNING AND WAITING 4`) until they are read; the row `N mark all read` under them (or the key `N`) marks all of them read at once. `✓ shop` in the sample data is the pushed fix branch of `shop`. To open an item, see **Using the left panel** below.
- **FOLDERS** – watched folders and the number of repos in each (see [Folders and Hosts](Folders-and-Hosts)); `Enter` on a folder shows only its repos.
- **HOSTINGS** – connected hosts with their number of repos; `○ no remote` counts repos without a remote. `Enter` on a row shows only those repos.
- **FILTER** – the filters and their keys: `alt+1` HIGH, `alt+2` MED, `alt+3` LOW, `P` problems only, `alt+g` grouping and `alt+4` category. `■` marks a filter that is on, `□` one that is off. `Enter` on a row does the same as its key.

**Using the left panel:** `Tab` moves the focus between the repo list and the left panel (the panel with the focus has a bright frame). In the panel, `j` / `k` move the selected row: an item of RUNNING AND WAITING is highlighted, a folder or host row gets `▸` in front. The panel remembers its selected row, also after you come back with `Esc`, so check which row is selected before you press `Enter`:

| Selected row | `Enter` |
|---|---|
| an item of RUNNING AND WAITING, e.g. `✓ shop` | opens its [Publishing Fixes](Publishing-Fixes) page (`Esc` returns to the overview, the focus stays in the panel) |
| a folder, e.g. `▸ projekty` | shows only repos in that folder; the list says `1 repo hidden by the filter folder “projekty”` (`notes`, which is only on the host, is not in the folder) |
| `▸ ◆ Forgejo` | shows only repos on that host: `2 repos hidden by the filter hosting “forgejo”` |
| `▸ ○ no remote` | shows only repos without a remote: `3 repos hidden by the filter hosting “-”` |
| a FILTER row | turns that filter on or off, e.g. `▲ HIGH` gives `■ ▲ HIGH` and `4 repos hidden by the filter “HIGH and above”` |

`Enter` on the same row again turns its filter off. With the sample data, the steps from the overview right after start are: `Tab`, `j` (selects `✓ shop`), `Enter`. Pressing `j` once more instead selects `▸ projekty`.

**Status line on the overview:** as long as there is no newer message, it shows the result of the last scan, e.g. `✓ Scan finished 04:44 · 5 repositories · since yesterday: +1 ● LOW`: the time of the last scan (`HH:MM`), the number of repositories and, when the numbers changed, the difference against the previous saved scan, per severity (`+` more findings, `−` fewer; `▲ HIGH`, `◆ MED`, `● LOW`). The part `since yesterday: …` is missing when nothing changed or when there is only one saved scan. Any action that writes a message (e.g. a new scan: `i Scan finished: 5 repositories, 39 findings.`) replaces it.

**TRIAGE** (the list): repos grouped by their most severe finding (a guess does not count as HIGH) into **HIGH**, **MED**, **LOW** and **NO FINDINGS**. Inside a group they are sorted by score; the box title shows `sorted: score ↑`. Columns:

| Column | Meaning |
|---|---|
| SCORE | 0–100 with a bar. A repo with a HIGH finding scores 1–39, one with only MED/LOW findings 40–100. A HIGH finding that is only a guess (`▲?`, see [Repo Card](Repo-Card#confidence)) counts like MED/LOW findings here. |
| REPOSITORY | folder name of the repo |
| ▲ ◆ ● | number of HIGH, MED and LOW findings |
| GIT | git state: `clean`, `~1` (one uncommitted file), `no remote`, `hosting only` (exists only on the host), ahead/behind |
| HOSTING | where the repo is hosted and its visibility there: `Forgejo · public`, `GitHub · private`, `unknown` when the host did not report the visibility, `no remote` for a repo without a remote, `—` when the remote does not belong to any connected host. The column is shown only when the terminal has room for it. |
| ACTIVITY | when the last commit was made, e.g. `today`, `2w ago`, `3mo ago`. Shown only in a very wide terminal (about 180 columns). |
| LAST MONTH | number of commits in the last 30 days. Shown together with ACTIVITY. |
| NEXT STEP | what moves the repo forward most, with its key: `f treatment · 7 fixes`, `p publishing`, `commit`, `3 clone (remote repos)` |

**PREVIEW** (bottom): for the selected repo, **WHY THE SCORE IS LOW** lists its findings with `✓ treat` (the treatment fixes it) or `manual`; **WHAT TO DO** lists the keys: `f` treatment, `⏎` card, `p` publishing.

## Typical tasks

### Scan

- `R` scans all repositories, `r` only the selected one.
- `F` scans all and runs `git fetch` first, so you see news from the remotes.
- `x` cancels a running scan. `O` switches offline mode (no network checks).

### Open a repo

1. Move with `j` / `k` (or the arrow keys) to `api`.
2. Press `Enter`. The [Repo Card](Repo-Card) opens.
3. `Esc` (or `q`) goes back.

`f` on a repo goes straight to [Treatment](Treatment), `p` to [Publishing Fixes](Publishing-Fixes).

### Search

1. Press `/`. A search field opens above the list.
2. Type `shop`. The list shows only `shop`, and below it `4 repos hidden by the filter search “shop” (Esc clears)`.
3. `Enter` moves the cursor to the list; `Esc` clears the search.

The search also matches the path, so a word contained in the folder name (for example `pro` in `~/projekty`) matches every repo in it.

![Overview with the search field containing shop and the list filtered to the shop repository](images/search.png)

### Filter, group and sort

- `alt+1`, `alt+2`, `alt+3` set a minimum severity: `alt+1` shows only repos with a HIGH finding, `alt+2` repos with a MED **or HIGH** finding, `alt+3` repos with any finding (the list then says e.g. `… hidden by the filter “MED and above”`); pressing the same key again turns the filter off; `P` keeps only problem repos. The FILTER box shows which filters are on (`■`).
- `alt+4` filters by the category of the findings and cycles through **Security** → **Maintenance** → **Git state** → **Hosting** → off. Only repos with a finding of that category stay, the FILTER box shows the category with `■` (e.g. `■ Security  alt+4`) and the list says e.g. `2 repos hidden by the filter “Security”`. With the sample data, **Security** keeps `api`, `proj` and `shop`. The command palette (`Ctrl+P`) can set a category directly, without cycling: **Category filter: all**, **Category filter: Security**, **Category filter: Maintenance**, **Category filter: Git state** and **Category filter: Hosting**.

  ![Overview with the category filter Security: api, proj and shop stay, the list says 2 repos hidden by the filter Security and the FILTER box shows Security with alt+4](images/category-filter.png)

- `alt+g` switches the grouping: triage / folder / hosting / remote.
- `z` collapses the group of the selected repo; `z` or `Enter` on a collapsed header expands it.
- `S` sorts by the next column (score, name, ▲, ◆, ●, git, hosting, activity), also by a column that is hidden in a narrow terminal; `s` reverses the order.
- `N` marks all notifications as read.

### Help and the command palette

- `?` shows help for the current screen (tab **This screen**: what it is for and its keys). `H` opens the full help (tab **All**: workflow, concepts, safety principles and all keys). `Tab`, `Shift+Tab` or the arrow keys `←` / `→` switch the tabs, `j` / `k` or `↓` / `↑` scroll, and `Esc`, `?` or `q` close the window.
- `Ctrl+P` opens the command palette: type part of an action or a repo name and press `Enter`. Besides repo-doctor's own commands (each with its key, e.g. `Help` · `key ?`) it lists the built-in commands of the Textual framework without keys: **Keys**, **Maximize**, **Quit** and **Screenshot**. Their order in the list can vary.
- `Ctrl+Q` quits (and stops a running scan).

![Help window for the overview with the This screen tab selected](images/help-screen.png)

![Full help with the All tab selected, starting with What repo-doctor is and Typical workflow](images/help-all.png)

![Command palette with the search field and the list of commands with their keys](images/command-palette.png)

## Narrow terminals

The layout is designed for about 150 columns and adapts to narrower terminals:

- **when the tabs and the connection state do not fit side by side:** the connection state on the right shrinks first (to `● online`); only when the full tab names still do not fit (in English below 122 columns) the tabs get shorter (`2 Host.`, `5 Exp.`);
- **up to 130 columns:** the Publishing Fixes cards wrap into two rows;
- **whenever the *Next step* column is too narrow** for the whole text (for example at 100 columns, or at 130 columns, where the HOSTING column appears and takes space), it shows only the key and the first word, e.g. `f treatment`;
- **at 100 columns:** the tabs show only their numbers;
- **below 100 columns:** the left panel is hidden, the preview shows only *What to do* and the status line shows the running and waiting items on the right (`RUNNING AND WAITING · 1: ✓ shop`);
- **below 80 columns:** repo-doctor asks for a wider window and comes back by itself once it is wide enough.

![Overview at 100 columns: the tabs show only numbers and the Next step column only the key and first word](images/overview-100.png)

![Overview at 80 columns without the left panel](images/overview-80.png)

![Message at 76 columns: repo-doctor needs a terminal at least 80 columns wide](images/too-narrow.png)

## Related

- [Keyboard Shortcuts](Keyboard-Shortcuts) – all keys
- [Checks](Checks) – what the findings mean
