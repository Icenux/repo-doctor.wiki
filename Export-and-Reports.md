# Export and Reports

repo-doctor writes the results of the last scan as a report in **Markdown**, **JSON** or **HTML**, and an **SBOM** (CycloneDX) of one repository. Secrets are always masked in every report.

## Export a report in the TUI

![Export report screen with the format choice Markdown, JSON or HTML, the path ~/repo-doctor-report-2026-12-16.md and the Export button](images/export.png)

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

Scan 2026-12-16 16:05 CET (offline).

| repositories | ▲ HIGH | ◆ MED | ● LOW | health |
|---:|---:|---:|---:|---:|
| 4 | 1 | 3 | 23 | 66/100 |
```

Every repo then has a table of findings with **severity**, **check**, **finding** and **where**, and a list of the checks that were skipped and why (for example `deps-vulnerable (offline mode)`). `✓` after a check means it can be fixed automatically.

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
