Většinu věcí nastavíš v aplikaci ([[Složky|Složky-a-hostingy]], [[Hostingy|Složky-a-hostingy]],
[[Nastavení|Nastavení-a-export]]). Všechno se ukládá do jednoho souboru, který můžeš upravovat
i ručně. Komentáře a ruční úpravy aplikace zachová.

| co | kde |
|---|---|
| konfigurace | `~/.config/repo-doctor/config.toml` (resp. `$XDG_CONFIG_HOME`) |
| cache (poslední sken, odpovědi API) | `~/.cache/repo-doctor/` |
| historie skenů | `~/.local/share/repo-doctor/history/` |
| stažené nástroje (gitleaks) | `~/.local/share/repo-doctor/tools/` |

```sh
repo-doctor config path       # kde je konfigurace
repo-doctor config validate   # ověří ji (včetně klávesových zkratek)
```

## Ukázka s komentáři

```toml
[[roots]]                     # sledovaná složka (může jich být víc)
path = "~/projekty"
depth = 3                     # jak hluboko hledat repa
exclude = ["**/archiv/**"]    # vylučující vzory
enabled = true
follow_symlinks = false

[[forges]]                    # připojený hosting (jen pro čtení)
name = "github"
type = "github"               # github | gitea | forgejo | gitlab
user = "nekdo"
token_source = "keyring"      # keyring | env (token_env) | cmd (token_cmd)

[checks]
disabled = ["deps-outdated"]  # vypnuté kontroly
fail_on = "high"              # práh exit kódu CLI

[limits]
large_file_mb = 5
stale_branch_days = 90
stash_days = 30
no_pulse_days = 90            # pásmo BEZ TEPU
stale_pr_days = 30
history_timeout_s = 60        # pak nález scan-incomplete
history_size = 30             # kolik skenů držet v historii

[[allowlist]]                 # skrytý nález (v kartě repa klávesa a)
hash = "0123456789abcdef"
reason = "testovací fixtura"

ignore_paths = ["vendor/**"]  # cesty v repech, které se nekontrolují
ignore_repos = ["*-fork"]     # repa, která se nekontrolují
license = "MIT"               # licence pro opravu license-missing
templates_dir = "~/.config/repo-doctor/templates"   # vlastní šablony oprav

# Hosty, kam smí jít nešifrovaný http (jen důvěryhodná síť, např. Forgejo za Tailscale)
allow_http_hosts = ["git.tailnet-name.ts.net"]

my_emails = ["ja@example.com"]   # tvoje další adresy pro kontrolu email-exposure
ssh_batch_mode = true         # false = vlastní SSH wrapper, který nepředá -o BatchMode

[ci]
trusted_action_owners = ["ja"]   # akce z vlastního účtu nemusí být připnuté na SHA

[cleanup]
inactive_days = 60            # předvýběr v Úklidu jen u rep bez commitu tak dlouho
min_mb = 200

[notify]                      # upozornění plánovaného skenu (jen na změny)
desktop = true
# ntfy_url = "https://ntfy.sh/moje-tema"
# email = "ja@example.com"    # přes lokální sendmail

[schedule]
fetch = false                 # plánovaný sken nejdřív stáhne novinky

[mcp]
network = false               # MCP server smí i síťové kontroly

[updates]
check = true                  # upozornění na novou verzi

[ui]
theme = "dark"                # dark | light
scan_on_start = false         # true = po spuštění aplikace rovnou skenovat
editor = "nvim"

[keys]                        # vlastní klávesové zkratky
scan_all = "F5"
```

## Nastavení pro jedno repo

Soubor `.repo-doctor.toml` v kořeni repozitáře může pro dané repo přepsat `checks`, `limits`,
`allowlist`, `ignore_paths` a `license`. Bezpečnostní volby (např. `allow_http_hosts`) si
cizí repo nastavit nemůže.
