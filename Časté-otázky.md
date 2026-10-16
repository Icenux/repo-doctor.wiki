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

Jednou denně se zeptá GitHub Releases (ne v offline režimu). Balíčky `.deb`/`.rpm` se
aktualizují se systémem, tarball příkazem `repo-doctor update`. Viz [[Instalace|Instalace]].

### Kde nahlásit chybu nebo navrhnout vylepšení?

V [issues na GitHubu](https://github.com/Luquas95/repo-doctor/issues).
