Bez argumentů (nebo jen se složkami) spustí `repo-doctor` aplikaci v terminálu. Podpříkazy
fungují bez TUI, takže se hodí pro skripty a CI. **Sken a reporty repozitáře nikdy nemění**,
opravy se připravují jen v aplikaci. Změnu provedou jen příkazy, o které výslovně požádáš:
`clean --apply` (přesun do koše), `sync --apply` (fast-forward) a `publish … --apply` (push opravné
větve, PR/MR, merge). Bez `--apply` je to vždy jen náhled.

## Přehled příkazů

```sh
repo-doctor [SLOŽKA…]               # aplikace (TUI); se složkami jednorázově, nic se neukládá
repo-doctor scan [SLOŽKA…] --report md|json|html [--output SOUBOR] [--offline] [--no-forges] \
    [--only/--skip KONTROLY] [--jobs N] [--depth N] [--fail-on high|medium|low] [--fetch]
repo-doctor explain ID_KONTROLY     # celý popis kontroly
repo-doctor checks                  # seznam kontrol
repo-doctor clean [SLOŽKA…] [--apply] [--all] [--include-dirty] [--duplicates] [--depth N]
repo-doctor sync [SLOŽKA…] [--fetch] [--apply] [--depth N]
repo-doctor publish push|pr|merge|merge-local [REPO] [--branch B] [--apply]   # odeslání oprav
repo-doctor guard                   # pro hook pre-push: zastaví push s tajemstvím
repo-doctor sbom REPO [--format cyclonedx-json] [-o SOUBOR]
repo-doctor mcp                     # MCP server (stdio), ve výchozím stavu jen pro čtení
repo-doctor schedule install|status|remove|test
repo-doctor forges test [NÁZEV]     # otestuje připojení k hostingu, token nikdy nevypíše
repo-doctor config path|validate
repo-doctor tools [--install] [--yes] [--update] [--remove NÁSTROJ]
repo-doctor update [--check]
repo-doctor --lang cs|en …          # jazyk rozhraní jednorázově (nebo REPO_DOCTOR_LANG)
repo-doctor --version
```

## Sken a reporty

```sh
repo-doctor scan ~/projekty --offline --report md
repo-doctor scan ~/projekty --report html -o ~/report.html
repo-doctor scan . --only secrets-tree,secrets-history
repo-doctor scan . --skip deps-outdated,license-compat
```

- `--offline` přeskočí všechny síťové kontroly, `--no-forges` se nepřipojí k hostingům.
- `--fetch` nejdřív stáhne novinky z remotů (jen remote-tracking větve).
- `--depth N` je hloubka hledání rep v zadaných složkách (výchozí 3).
- `--scheduled` je režim plánovaného skenu: uloží výsledek, porovná ho s minulým a upozorní jen
  na změny. Nevypisuje report a končí kódem 0 (viz [[Plánovaný sken|Plánovaný-sken-a-upozornění]]).
- Formáty: **md** (Markdown), **json** (verzované schéma `schema_version`, aktuálně 2), **html**
  (samostatná stránka s filtry). Tajemství jsou v reportech vždy maskovaná. V JSON reportu má
  `repos[].band` hodnoty `high`, `medium`, `low`, `none` a `unchecked` (shodné s triážními
  skupinami v aplikaci); schéma je v repozitáři jako `docs/report-schema.json`.

**Exit kódy:** `0` = žádný nález nad prahem, `1` = nálezy nad prahem (`--fail-on`, výchozí
`high`), `2` = chyba.

## Použití v CI

GitHub Actions (stejně tak Forgejo/Gitea Actions):

```yaml
- name: repo-doctor
  run: |
    curl -fsSL https://github.com/Icenux/repo-doctor/releases/latest/download/repo-doctor-linux-x86_64.tar.gz | tar xz
    ./repo-doctor/repo-doctor scan . --offline --fail-on high
```

## Hlídač tajemství před pushem

`repo-doctor guard` je určený pro hook `pre-push`: zkontroluje commity, které se chystáš
pushnout, a když v nich najde tajemství, push zastaví. Nejjednodušší je nechat hook přidat
léčbu nálezu `prepush-guard` (do pre-commitu nebo lokálně do `.git/hooks/pre-push`).

## SBOM

`repo-doctor sbom ~/projekty/web -o web.cdx.json` vytvoří SBOM (CycloneDX 1.5) z lockfilů
repa, bez sítě. V aplikaci totéž klávesou `b` na kartě repa.
