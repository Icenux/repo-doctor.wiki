# Export and Reports

repo-doctor writes the results of the last scan as a report in **Markdown**, **JSON** or **HTML**, and an **SBOM** (CycloneDX) of one repository. Secrets are always masked in every report.

## Export a report in the TUI

![Export report screen with the format choice Markdown, JSON or HTML, the path ~/repo-doctor-report-2026-12-17.md and the Export button](images/export.png)

1. Press `5`. The **export report** screen opens.
2. Choose the **Format**: move with the arrow keys and press `Enter` (or `space`) on the format you want. Markdown is selected by default.

   | Format | Use |
   |---|---|
   | `Markdown (.md) – for issues or notes` | default |
   | `JSON (.json) – stable schema for scripts` | the schema is `docs/report-schema.json` in the repository |
   | `HTML (.html) – standalone page with filters` | one file that opens in a browser, no network needed |

3. Check the **Path**. The default is `~/repo-doctor-report-<date>.<format>`; when you pick another format, the extension changes with it (unless you edited the path yourself). If you enter a folder, the file `repo-doctor-report.<format>` is written into it.
4. Press `e`, or press `Enter` in the **Path** field, or select the **Export** button. Below the button you see `✓ Saved: ~/repo-doctor-report-<date>.md` (with the full path of your home folder instead of `~`) and the status line shows `Report saved: …`.

If the file already exists, the **Overwrite file** dialog asks first. Without a scan there is nothing to export, and the screen tells you to run a scan (`R`).

## Export a report from the command line

```sh
repo-doctor scan --offline --report md                       # Markdown to stdout
repo-doctor scan --report html -o ~/report.html              # HTML file
repo-doctor scan --report json -o ~/report.json --fail-on high
```

`scan` runs a new scan (it does not reuse the last one). See [Command Line](Command-Line#scan) for all options and the exit codes. The beginning of a Markdown report of the sample data:

```
# repo-doctor – report

Scan 2026-12-17 20:40 CET (offline).

| repositories | ▲ HIGH | ◆ MED | ● LOW | health |
|---:|---:|---:|---:|---:|
| 5 | 3 | 4 | 24 | 68/100 |
```

(The numbers are those of the sample data after the steps on [Remote Repos](Remote-Repos) and [Cleanup and Sync](Cleanup-and-Sync); an offline scan skips the host checks, so it finds fewer findings than the TUI.)

Every repo then has a table of findings with **severity**, **check**, **finding** and **where**, and a list of the checks that were skipped and why (for example `deps-vulnerable (offline mode)`). `✓` after a check means it can be fixed automatically.

### Groups and confidence in the reports

- **Markdown and HTML:** identical findings of one check and one rule are one row with the number of places and a collapsible list, e.g. the row of `api`: `▲ HIGH | secrets-history | Secrets in commit history · 2 places | <details><summary>2 places</summary>…`. The severity column shows the confidence when it is not certain, e.g. `▲ HIGH · guess`; the legend at the end explains it.
- **HTML on a narrow screen** (below 640 px, e.g. a phone): the **where** column moves under the text of the finding instead of disappearing, including the list of places of a group, which you can open there too. The report stays one file without JavaScript dependencies or external resources.
- **JSON:** every single finding is still listed under `repos[].findings[]`, with `confidence` (`certain`, `likely`, `guess`) and, where the check has rules, `kind`. In addition `repos[].groups[]` lists the groups: `id` (the check), `kind` (the rule), `title`, `severity` (the most severe of the group), `count` and `fingerprints`. `schema_version` is `3`; the schema `docs/report-schema.json` has the identifier (`$id`) `urn:repo-doctor:report-schema:v3`.

For example, `repo-doctor scan --offline --report json -o ~/r.json`, then `jq '.repos[] | select(.name=="api") | .groups' ~/r.json` prints one group with `"id": "secrets-history"`, `"kind": "GitHub token"`, `"count": 2` and the two fingerprints `84b252630ffd633d` and `8e6a5acc9dc989b7`.

## SBOM

An SBOM (Software Bill of Materials) lists the dependencies of a repository in the CycloneDX 1.5 JSON format. It is built from the lockfiles in the repo, offline; licenses come only from the cache of earlier online scans.

### In the TUI

1. On the overview, select `shop` and press `Enter` to open its [Repo Card](Repo-Card).
2. Press `b`. The **Export SBOM** dialog offers the path `~/sbom/shop.cdx.json`.
3. Press `Enter`. The status line shows `SBOM saved: ~/sbom/shop.cdx.json` (with the full path of your home folder instead of `~`). `Esc` cancels.

### From the command line

```sh
repo-doctor sbom ~/projekty/shop -o ~/shop.cdx.json
```

Without `-o` the SBOM goes to stdout. An existing file is never overwritten. `--format` accepts only `cyclonedx-json` for now.

## Related

- [Scheduled Scan and Notifications](Scheduled-Scan-and-Notifications) – reports of the scheduled scan
- [Command Line](Command-Line#use-in-ci) – reports in CI
