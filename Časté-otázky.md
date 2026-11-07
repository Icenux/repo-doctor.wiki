### Příkaz `repo-doctor` se nenašel

Instalace z tarballu dává příkaz do `~/.local/bin`. Přidej tuto složku do `PATH`, např. do
`~/.profile`: `export PATH="$HOME/.local/bin:$PATH"`, a otevři nový terminál. Balíčky
`.deb`/`.rpm` instalují příkaz do `/usr/bin`.

### Bez argumentů se vypíše jen nápověda místo aplikace

Aplikace (TUI) běží jen v interaktivním terminálu. Ve skriptu, přes rouru nebo v CI se
místo ní vypíše nápověda. Tam použij podpříkazy, např. `repo-doctor scan`.

### Sken tajemství hlásí, že by byl přesnější s gitleaks

repo-doctor má vestavěný skener, `gitleaks` je rychlejší a pozná víc typů tajemství.
Doinstaluješ ho v **Nastavení › Volitelné nástroje** nebo příkazem
`repo-doctor tools --install`, viz [[Instalace|Instalace]].

### Nález je falešný poplach (testovací klíč apod.)

Na kartě repa vyber nález a stiskni `a`: přidá se do **allowlistu** s důvodem a přestane se
zobrazovat. Odebrat ho jde v [[Nastavení|Nastavení-a-export]] (`d`). Pro jedno repo můžeš použít
`.repo-doctor.toml`. V souborech funguje i komentář `repo-doctor:allow` (nebo `gitleaks:allow`)
na řádku.

### Kontroly hostingu jsou „nedostupné“

Hosting není dosažitelný (vypnutá VPN/Tailscale, výpadek), nebo token nemá oprávnění.
`T` na obrazovce Hostingy (nebo `repo-doctor forges test`) připojení ověří a řekne proč.
Zbytek skenu tím není ovlivněný.

### Můj Forgejo běží jen na http://

Ve výchozím stavu repo-doctor nešifrované spojení odmítne. Pokud je síť důvěryhodná (VPN),
povol host v **Nastavení › Hosty s povoleným nešifrovaným http** nebo v `allow_http_hosts`.
Viz [[Složky a hostingy|Složky-a-hostingy]].

### Repo je v pásmu „NELZE ZKONTROLOVAT“

Git ho odmítl otevřít, nejčastěji proto, že složka patří jinému uživateli
(`dubious ownership`). Viz kontrola [`unsafe-ownership`](Kontroly#unsafe-ownership).

### Sken historie skončil nálezem `scan-incomplete`

Velké repo nestihlo projít historii v časovém limitu. Zvyš `history_timeout_s`
v [[Nastavení|Nastavení-a-export]] (Limity) a spusť sken znovu (`r`).

### Mám vlastní SSH wrapper a fetch nefunguje

Nastav v konfiguraci `ssh_batch_mode = false`. repo-doctor pak nepřidává `-o BatchMode=yes`.
SSH příkaz se bere z `GIT_SSH_COMMAND` nebo z globálního `core.sshCommand`.

### Jak repo-doctor pozná, že je nová verze?

Jednou denně se zeptá GitHub Releases (ne v offline režimu, vypnout jde `[updates] check = false`). Balíčky `.deb`/`.rpm` se
aktualizují se systémem, tarball příkazem `repo-doctor update`. Viz [[Instalace|Instalace]].

### Kde je světlé téma / klávesa `t`?

Zrušily se. Aplikace má jediné téma (černé pozadí, zelené obrysy a texty). Klíče `ui.theme` a
`ui.show_sidebar` ve starých konfiguracích se ignorují. Levý panel přehledu se na úzkém terminálu
(pod 100 sloupců) skryje sám, klávesa `b` ho už nepřepíná (`b` na kartě repa exportuje SBOM).

### Kde jsou skupiny KRITICKÉ / SLEDOVAT / BEZ TEPU / ZDRAVÉ?

Přehled teď seskupuje repa podle nejzávažnějšího nálezu: **HIGH / MED / LOW / BEZ NÁLEZŮ**
(a **NELZE ZKONTROLOVAT**). „Tep“ je jen sloupec a údaj v hlavičce. V JSON reportu má
`repos[].band` nové hodnoty a `schema_version` je 2, viz [[Přehled a triáž|Přehled-a-triáž]].

### Merge se nenabízí / workflow se zastavilo

Merge na hostingu jde jen po doběhnuté **zelené** CI a když hosting hlásí `mergeable`. Důvod, proč
zatím nejde, píše stránka [[Odeslání oprav|Odeslání-oprav]]. Workflow **Vyléčit a dotáhnout** se
zastaví při selhání CI, když se CI do 90 s nespustí (nikdy nemerguje naslepo), při konfliktu nebo
odmítnutí hostingu. Větev i PR zůstanou, na stránce Odeslání naváže `A`. Chybí-li token
s právem zápisu, workflow se zastaví ještě před vytvořením větve.

### Přehled nebo MCP „nevidí“ repo mimo sledované složky

MCP server vidí jen sledované složky (`[mcp] restrict_to_roots = true`). Dřívější chování
vrátíš nastavením `false`, viz [[MCP server|MCP-server]].

### Potřebuju `uv` nebo `npm`, aby opravy fungovaly?

Ne. Opravy píše repo-doctor sám, včetně přepisu zranitelných závislostí v `uv.lock` a
`package-lock.json` z dat PyPI a npm registru. Stačí `git`.

### Jak přepnu jazyk (čeština / angličtina)?

V **Nastavení › Jazyk / Language** (platí po restartu), jednorázově `--lang cs|en` nebo proměnnou
`REPO_DOCTOR_LANG`. Výchozí je podle systému (`cs_*` = česky, jinak anglicky).

### Kde nahlásit chybu nebo navrhnout vylepšení?

V [issues na GitHubu](https://github.com/Icenux/repo-doctor/issues).
