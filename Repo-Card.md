# Repo Card

The repo card shows everything repo-doctor found in one repository: why it has its score, the findings grouped by what to do with them, and a diagnosis of every finding with the steps to fix it.

![Repo card of api: score 32 with its breakdown, findings grouped into Treatment fixes, By hand and To review, and the diagnosis of ci-missing on the right](images/repo-card.png)

## Steps

1. On the [Overview](Basic-Usage), move to `api` and press `Enter`. The card opens with the title `card · api` and the path `~/projekty/api` on the right.
2. The header has two rows:
   - `SCORE 32/100` and **why**: `1 ▲ −25  5 ● −15 → ◆● together −13 (at most −60) · with ▲ the score is 1–39`. Every HIGH finding takes 25 points, MED and LOW findings together take at most 60, and a repo with a HIGH finding always ends between 1 and 39.
   - the branch (`branch main`), the remote (`remote none (no backup)`), the host state, the size and the last commit.
3. The left box **FINDINGS · 6 · by what to do** groups the findings:
   - **✓ TREATMENT FIXES · 4** – the [Treatment](Treatment) fixes them by itself (`f`);
   - **✎ BY HAND · 1** – you must fix it yourself, for example a secret to rotate (`o` opens the file);
   - **⚙ HOSTING SETTINGS** – findings of the hosting category that you change in the settings on the git host (`w` opens the repository on the web); the group appears only when the repo has such findings, e.g. on the card of `shop`;
   - **· TO REVIEW · 1** – decide whether it matters; `a` hides it.
4. Move with `j` / `k`. The right box **DIAGNOSIS** follows the cursor.
5. Move down to `secrets-history`. The diagnosis shows `▲ HIGH  Secrets in commit history`, where the secret is (`.env:1 · commit …`), its type (`GitHub token`) and a masked snippet (`ghp_…(40 characters)`, `cannot be unmasked`), and **WHAT IS LEFT TO YOU** with the steps: revoke the key, remove it from history with `git filter-repo`, force push, add the file to `.gitignore`.

   ![Repo card of api with the secrets-history finding selected and its diagnosis with the masked GitHub token and the manual steps](images/repo-card-secret.png)

6. `Esc` goes back to the overview.

## The diagnosis

| Section | Content |
|---|---|
| headline | severity and title of the check, e.g. `● LOW  No CI` |
| finding / where / type / snippet | what exactly was found and where; secrets are always masked |
| fix | `✓ treat · f` (the treatment fixes it) or `by hand – steps below` |
| WHY IT MATTERS | why the problem is a risk |
| WHAT THE TREATMENT DOES | numbered steps of the automatic fix |
| WHAT IS LEFT TO YOU | what you must do yourself (also after the treatment) |

The same text is available on the command line: `repo-doctor explain <check>` (see [Command Line](Command-Line#explain)).

## Keys

| Key | Action |
|---|---|
| `f` | treatment (fixes) of this repo |
| `a` | hide finding (allowlist) |
| `o` | open in editor (`$VISUAL` / `$EDITOR`) |
| `w` | open on the web |
| `y` | copy path |
| `b` | export SBOM (CycloneDX) of the repo, see [Export and Reports](Export-and-Reports#sbom) |
| `p` | publishing fixes: push, PR, merge and CI state, see [Publishing Fixes](Publishing-Fixes) |
| `alt+g` | group the findings differently: by action / by category |

## Hiding a finding (allowlist)

1. Select the finding and press `a`. The **Allowlist** dialog asks `Why hide finding <check>? (saved to config.toml)`.
2. Type a reason, for example `test fixture`, and press `Enter`. The status line shows `<check> added to the allowlist.` and the finding disappears from the card. An empty reason (or `Esc`) hides nothing.

Hidden findings are stored in the configuration under `[[allowlist]]` by a fingerprint of the finding (not by its text). You see and remove them on the [Settings](Settings) screen (key `4`, then `d`). A repository can also hide findings in its own `.repo-doctor.toml` (see [Configuration](Configuration#per-repository-file-repo-doctortoml)).

## Related

- [Checks](Checks) – all checks
- [Security](Security) – how secrets are masked
