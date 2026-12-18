# Repo Card

The repo card shows everything repo-doctor found in one repository: why it has its score, the findings grouped by what to do with them, and a diagnosis of every finding with its confidence and the steps to fix it. From here you can also hide a finding and, for a secret, ask the provider whether the token still works.

![Repo card of api: score 19 with its breakdown, findings grouped into Treatment fixes, By hand and To review, and the diagnosis of ci-missing with the confidence row on the right](images/repo-card.png)

## Steps

1. On the [Overview](Basic-Usage), move to `api` and press `Enter`. The card opens with the title `card · api` and the path `~/projekty/api` on the right.
2. The header has three rows:
   - `SCORE 19/100` and **why**: `3 ▲ −50  5 ● −15 · one check at most ▲−50 → ◆● together −13 (at most −60)` and below it `with ▲ the score is 1–39`. Every HIGH finding takes 25 points, but one check takes at most a fixed amount set by its most severe finding (▲ 50, ◆ 18, ● 6); here the three secrets of `secrets-history` together take 50. MED and LOW findings together take at most 60, and a repo with a HIGH finding that is certain or likely always ends between 1 and 39.
   - the branch (`branch main`), the remote (`remote none (no backup)`), the host state, the size and the last commit.
3. The left box **FINDINGS · 8 · by what to do** groups the findings:
   - **✓ TREATMENT FIXES · 4** – the [Treatment](Treatment) fixes them by itself (`f`);
   - **✎ BY HAND · 3** – you must fix them yourself, for example a secret to rotate (`o` opens the file);
   - **⚙ HOSTING SETTINGS** – findings of the hosting category that you change in the settings on the git host (`w` opens the repository on the web); the group appears only when the repo has such findings, e.g. on the card of `shop`;
   - **· TO REVIEW · 1** – decide whether it matters; `a` hides it.
4. Move with `j` / `k`. The right box **DIAGNOSIS** follows the cursor.
5. Under **BY HAND** the first row is `▶ ▲ secrets-history  2 places · Secrets i…`: two identical findings (the same check and the same rule, here two GitHub tokens) are shown as one row (see [Identical findings in one row](#identical-findings-in-one-row)). Move to it. The diagnosis shows the group (`2 places · same check and rule`), the confidence (`certain`), the type (`GitHub token`) and a list **PLACES** with `.env:1 · commit …` and `.env:2 · commit …`.

   ![Repo card of api with the grouped secrets-history row selected: the diagnosis shows 2 places, the confidence, the type GitHub token and the list of places](images/repo-card-group.png)

6. Press `Enter`. The group expands (`▼`) into its two places. Move down to the first one (`.env:1 · commit …`). The diagnosis now shows that single finding: `▲ HIGH  Secrets in commit history`, the finding, its confidence, where it is (`.env:1 · commit …`), its type (`GitHub token`), a masked snippet (`ghp_…(40 characters)`, `cannot be unmasked`), and **WHAT IS LEFT TO YOU** with the steps: revoke the key, remove it from history with `git filter-repo`, force push, add the file to `.gitignore`.

   ![Repo card of api with the group expanded and the first place selected: the diagnosis with the masked GitHub token and the manual steps](images/repo-card-secret.png)

7. `Esc` goes back to the overview.

## The diagnosis

| Section | Content |
|---|---|
| headline | severity and title of the check, e.g. `● LOW  No CI` |
| finding / where / type / snippet | what exactly was found and where; secrets are always masked. The `type` row shows the rule of the finding (e.g. `GitHub token`, or for `docker-hygiene` a rule such as `pipe-to-shell` or `root-user`) |
| group | on a grouped row: `2 places · same check and rule`, followed by the list **PLACES** |
| confidence | `certain`, `likely` or `guess` (see [Confidence](#confidence)). In release 0.4.9 the English label and the value run together (`confidencecertain`); builds newer than 0.4.9, which the pictures on this page show, put a space between them |
| other rows | details the check stored with the finding; the row name is the key of the finding data, so it stays the same in every language. Examples: `email-exposure` shows `email` (the masked address), `commits` (how many public commits carry it) and `noreply` (the noreply address of your hosting account to use instead); `no-remote` shows `commits` (how many commits exist only on this disk); a `secrets-tree` finding whose secret is also in the history shows `in_history_since` (the oldest commit with it, e.g. `a1b2c3d (2026-11-02)`, see the picture under [Confidence](#confidence)); dependency checks show e.g. `package` or `fixed_in` |
| token | after a token check: `live`, `not live` or `cannot verify` (see [Does the token still work?](#does-the-token-still-work)) |
| fix | `✓ treat · f` (the treatment fixes it) or `by hand – steps below` |
| WHY IT MATTERS | why the problem is a risk |
| WHAT THE TREATMENT DOES | numbered steps of the automatic fix |
| WHAT IS LEFT TO YOU | what you must do yourself (also after the treatment) |

The same text is available on the command line: `repo-doctor explain <check>` (see [Command Line](Command-Line#explain)).

## Identical findings in one row

Findings of the same check and the same rule (for example two GitHub tokens, or many unpinned actions of `ci-security`) are one row with the number of places, e.g. `2 places`. Findings of the same check but a different rule stay separate rows: the GitLab token of `api` has its own row.

- `Enter` on a grouped row expands or collapses it.
- The diagnosis of a group shows the places and the steps once for all of them.
- Opening the file (`o`), hiding (`a`) and checking a token (`t`) work on a single place: expand the group first. On the group row itself `a` says `Select a finding.`, `t` says `Select a finding with a token.`, and `o` opens the repo folder in your editor instead of a file.
- Grouping only changes the display. Every place is still a separate finding with its own fingerprint, it counts in the score, and hidden findings stay hidden.

The Markdown and HTML reports group the same way (see [Export and Reports](Export-and-Reports)).

## Confidence

Every finding has a confidence besides its severity:

| Confidence | Meaning |
|---|---|
| `certain` | the finding is sure, for example a token in a provider's format |
| `likely` | a generic rule or unclear content |
| `guess` | most likely an example or innocent values, for example a secret in `docs/`, `examples/`, tests or a `.md` file (the finding then says `(looks like an example)`), or a `.env` with only placeholder values |

A guess deducts points like any other finding, but a HIGH guess never pulls the repo into the HIGH band (score 1–39) or the HIGH group of the overview; it counts like MED and LOW findings and is marked `▲?`. A `.env` or `terraform.tfvars` in git is judged by its content: with only placeholders, empty, boolean or small numeric values it is a LOW guess, while a value that looks like a secret keeps it HIGH. Private keys, Terraform state, kubeconfig and similar files are reported as before.

To see it, make a small separate repository with a `.env` of innocent values and a connection string in its documentation:

```sh
git init -q -b main ~/confidence-demo && cd ~/confidence-demo
printf 'DEBUG=true\nAPI_KEY=changeme\n' > .env
mkdir -p docs && printf 'Connect with:\n\n    postgres://app:Xk9pLq7vTz3mW8@db.example.com/app\n' > docs/setup.md
printf '# demo\n' > README.md && git add -A && git commit -qm "Add settings"
cd ~ && repo-doctor ~/confidence-demo
```

`repo-doctor <folder>` scans just this folder, once, without changing your saved results. The overview puts `confidence-demo` into the **MED** group with score 67, even though it has a HIGH finding. Press `Enter`: the header says `1 ▲? −25  1 ◆ −9  5 ● −15 → ◆●▲? together −33 (at most −60)` and `▲? guess – does not pull into 1–39`, and the row `▲? secrets-tree` has `confidence  guess · deducts points, does not put the repo into the HIGH band (1–39)` in its diagnosis. Quit with `Ctrl+Q` and delete the folder afterwards (`rm -rf ~/confidence-demo`).

![Repo card of confidence-demo with the secrets-tree finding marked ▲? selected: score 67, the header says guess does not pull into 1–39 and the diagnosis shows confidence guess](images/repo-card-guess.png)

The reports show the confidence too: Markdown and HTML next to the severity (`▲ HIGH · guess`), JSON as `findings[].confidence`, and the MCP server in every finding.

## Keys

| Key | Action |
|---|---|
| `f` | treatment (fixes) of this repo |
| `⏎` | expand or collapse a grouped row; on a group heading (`TREATMENT FIXES`, `BY HAND`, `TO REVIEW`) collapse or expand the whole group, e.g. `▼ ✎ BY HAND · 3` becomes `▶ ✎ BY HAND · 3` and its findings disappear from the list. `j` / `k` move over the headings too, `g` jumps to the first one |
| `a` | hide finding (allowlist), see below |
| `t` | ask the provider whether the token still works (only on a `secrets-tree` or `secrets-history` finding), see below |
| `o` | open in editor (`$VISUAL` / `$EDITOR`) |
| `w` | open on the web |
| `y` | copy path |
| `b` | export SBOM (CycloneDX) of the repo, see [Export and Reports](Export-and-Reports#sbom) |
| `p` | publishing fixes: push, PR, merge and CI state, see [Publishing Fixes](Publishing-Fixes) |
| `alt+g` | group the findings differently: by action / by category |

## Hiding a finding (allowlist)

1. Select a finding (a single place, not a group row), for example `no-remote` at the bottom (`G` jumps to the end of the list), and press `a`. The **Hide finding** dialog asks `Why hide finding no-remote? (saved to config.toml)` and offers one key per reason:

   | Key | Reason | Saved as `kind` |
   |---|---|---|
   | `p` | false positive | `false_positive` |
   | `a` | accepted risk | `accepted_risk` |
   | `t` | test data | `test_data` |
   | `v` | own reason (text) | – |

   ![Hide finding dialog for no-remote: Why hide finding no-remote?, the four reasons false positive, accepted risk, test data and own reason, and the Cancel button](images/hide-finding-dialog.png)

2. Press `a` (accepted risk). The status line shows `no-remote added to the allowlist.`, the finding disappears and the box title changes to `FINDINGS · 7`. `Esc` (or **Cancel**) hides nothing.
3. With `v` instead, the **Allowlist** dialog asks for your own reason (`e.g. test fixture, false positive`); type it and press `Enter`. An empty reason hides nothing.

The entry goes to `config.toml` under `[[allowlist]]` with a fingerprint of the finding (not its text) and the kind of reason:

```toml
[[allowlist]]
hash = "6ed03af8c798a5c1"
reason = "accepted risk"
check = "no-remote"
repo = "api"
kind = "accepted_risk"
```

You see and remove hidden findings on the [Settings](Settings#steps-remove-a-hidden-finding) screen (key `4`, then `d`); the table there has a **type** column with the kind. `repo-doctor config allowlist` prints how many findings are hidden for which reason and which checks are hidden most often as false positives (see [Command Line](Command-Line#config-allowlist)). A repository can also hide findings in its own `.repo-doctor.toml` (see [Configuration](Configuration#per-repository-file-repo-doctortoml)). The keys of the dialog can be remapped in `[keys]` (see [Keyboard Shortcuts](Keyboard-Shortcuts#hiding-a-finding)).

If you follow the other pages with the sample data, remove this entry again on [Settings](Settings#steps-remove-a-hidden-finding); otherwise `api` shows one finding less than described there.

## Does the token still work?

A token that still works is urgent; a revoked one is only history cleanup. repo-doctor can ask the provider, but only when you ask for it, one finding at a time, and only after you confirm. Nothing is ever checked by itself: not by a scan, the scheduled scan, `repo-doctor guard` or the MCP server.

1. On the card of `api`, expand the `secrets-history  2 places` group (`Enter`) and select the first place (`.env:1`).
2. Press `t`. The **Verify token with GitHub** dialog says exactly where the token goes: `Token ghp_…(40 characters) (GitHub token) will leave this machine: it will be sent to https://api.github.com/user.` It is one read-only "who am I" request to the official API, without retries, with a 10 s limit and without following redirects. The token value is never saved or printed; only the verdict is kept. **Cancel** is selected.

   ![Verify token with GitHub dialog showing the masked token, the address https://api.github.com/user and the Cancel and Send token buttons](images/verify-token-confirm.png)

3. Press `Esc` (or `Enter` on **Cancel**) to send nothing. To send it, press `Tab` (to **Send token**) and `Enter`. The status line then shows the verdict in the form `Token <masked token>: <verdict> – <reason>`, and the diagnosis gets a `token` row with the verdict.

   With the sample data the verdict is `cannot verify`: the status line says `! Token ghp_…(40 characters): cannot verify – api.github.com is not reachable (ConnectError).` and the `token` row shows `cannot verify`. repo-doctor accepts only certificates of the public certificate authorities and ignores `SSL_CERT_FILE`, proxy variables and `.netrc`, so it gives this verdict without internet access and also behind a test server or an intercepting proxy; it also gives it for a timeout or an unexpected HTTP status. Nothing else changes.

   Only the real provider can answer `live` (the token works: rotate it now, and the finding becomes `certain`) or `not live` (the provider rejected it: the finding stays as it is, because a rejection can also mean an IP allowlist or a token for another instance).

4. Select the GitLab row (`▲ secrets-history  GitLab token · .env:…`) and press `t`. A GitLab token may come from gitlab.com or from your own GitLab, and `api` has no remote, so repo-doctor refuses without sending anything: the **Token will not be verified** dialog says `Cannot tell which GitLab instance the token is from (repo remotes: none) – nothing was sent. Check it by hand on your instance.` `Enter` or `Esc` closes it.

   ![Token will not be verified dialog: cannot tell which GitLab instance the token is from, nothing was sent](images/verify-token-refused.png)

Where a token may go: a GitHub token only to `https://api.github.com/user` (refused when the repo has a remote on your GitHub Enterprise from the configuration), a GitLab token only to the GitLab instance of the repo's remote (step 4 shows the refusal when it is unknown). Tokens of npm, Slack, Hugging Face, DigitalOcean and Stripe, and GitHub App tokens (`ghs_`), go to the provider's own read-only "who am I" address. In every case the dialog of step 2 names the exact address before anything is sent.

PyPI and AWS offer no read-only request that would check a token, so their tokens are not checked. A token in a stash or a tag annotation is not checked either. In offline mode (`O`) `t` says `Checking the token needs the network – turn off offline mode (O).` Only `https` is used, without proxies from the environment and without `allow_http_hosts`.

The same from the command line: `repo-doctor verify-token`, see [Command Line](Command-Line#verify-token).

## Related

- [Checks](Checks) – all checks
- [Security](Security) – how secrets and tokens are handled
