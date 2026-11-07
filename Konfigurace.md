Většinu věcí nastavíš v aplikaci ([[Složky|Složky-a-hostingy]], [[Hostingy|Složky-a-hostingy]],
[[Nastavení|Nastavení-a-export]]). Všechno se ukládá do jednoho souboru, který můžeš upravovat
i ručně. Komentáře a ruční úpravy aplikace zachová.

| co | kde |
|---|---|
| konfigurace | `~/.config/repo-doctor/config.toml` (resp. `$XDG_CONFIG_HOME`) |
| cache (poslední sken, odpovědi API) | `~/.cache/repo-doctor/` |
| historie skenů | `~/.local/share/repo-doctor/history/` |
| stažené nástroje (gitleaks) | `~/.local/share/repo-doctor/tools/` |
| notifikace léčby (`inbox.json`, posledních 100) | `~/.local/share/repo-doctor/` |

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
disabled = ["deps-outdated"]  # vypnuté kontroly (id podle `repo-doctor checks`)
fail_on = "high"              # práh exit kódu CLI

[limits]
large_file_mb = 5
binary_file_kb = 1024         # binárka mimo LFS (kontrola lfs-not-applied)
stale_branch_days = 90
stash_days = 30
no_pulse_days = 90            # dní bez commitu = „bez tepu“ (souhrny reportů)
stale_pr_days = 30
history_timeout_s = 60        # pak nález scan-incomplete
history_size = 30             # kolik skenů držet v historii
git_timeout_s = 30            # limit jednoho příkazu git
http_cache_minutes = 15       # cache odpovědí API hostingů
registry_cache_hours = 24     # cache registrů balíčků a OSV
max_file_kb = 1024            # větší soubory skener tajemství přeskočí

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
# dirs = ["node_modules", ".venv", "target", …]   # regenerovatelné složky (jen názvy, ne cesty)

[publish]                     # odeslání oprav (push, PR/MR, merge); jen v globální konfiguraci
merge_method = "auto"         # auto | merge | squash | rebase; auto = první povolená v repu
# remote = "origin"           # jinak remote výchozí větve, pak origin, pak jediný remote

[notify]                      # upozornění plánovaného skenu (jen na změny)
desktop = true
# ntfy_url = "https://ntfy.sh/moje-tema"
# email = "ja@example.com"    # přes lokální sendmail

[schedule]
fetch = false                 # plánovaný sken nejdřív stáhne novinky

[mcp]
network = false               # true = MCP sken smí i síťové kontroly (OSV, hostingy)
restrict_to_roots = true      # false = nástroje smí i repa mimo sledované složky
writes = []                   # povolené zápisy: "fix_branch" | "allowlist" | "sync" | "publish"

[updates]
check = true                  # upozornění na novou verzi

[ui]
scan_on_start = false         # true = po spuštění aplikace rovnou skenovat
language = "auto"             # auto (podle LANG) | cs | en
group_by = "triage"           # seskupení přehledu: triage | root | forge | remote
editor = "nvim"

[keys]                        # vlastní klávesové zkratky
scan_all = "F5"
```

## Nastavení pro jedno repo

Soubor `.repo-doctor.toml` v kořeni repozitáře může pro dané repo přepsat `checks`, `limits`,
`allowlist`, `ignore_paths` a `license`. Bezpečnostní volby (např. `allow_http_hosts`, `publish`,
`mcp`) si cizí repo nastavit nemůže.

## Změněné a zrušené volby

- `ui.theme` a `ui.show_sidebar` byly zrušeny (aplikace má jediné téma, levý panel se na úzkém
  terminálu schová sám). Ve starých konfiguracích se tiše ignorují.
- Dřívější chování MCP „vidí jakoukoli cestu“ vrátíš volbou `[mcp] restrict_to_roots = false`.
- Staré názvy akcí v `[keys]` (`screen_fix`, `screen_detail`, `dash_fix`, `detail_fix`) dál fungují.
