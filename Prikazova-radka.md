# Příkazová řádka a CI

Bez argumentů (nebo jen se složkami) spustí `repo-doctor` aplikaci v terminálu. Podpříkazy
fungují bez TUI, takže se hodí pro skripty a CI. **CLI repozitáře nikdy nemění**, opravy jsou
jen v aplikaci (výjimkou jsou `clean --apply` a `sync --apply`, které o změnu výslovně žádají).

## Přehled příkazů

```sh
repo-doctor [SLOŽKA…]               # aplikace (TUI); se složkami jednorázově, nic se neukládá
repo-doctor scan [SLOŽKA…] --report md|json|html [--output SOUBOR] [--offline] [--no-forges] \
    [--only/--skip KONTROLY] [--jobs N] [--fail-on high|medium|low] [--fetch]
repo-doctor explain ID_KONTROLY     # celý popis kontroly
repo-doctor checks                  # seznam kontrol
repo-doctor clean [SLOŽKA…] [--apply] [--all] [--include-dirty] [--duplicates]
repo-doctor sync [SLOŽKA…] [--fetch] [--apply]
repo-doctor guard                   # pro hook pre-push: zastaví push s tajemstvím
repo-doctor sbom REPO [--format cyclonedx-json] [-o SOUBOR]
repo-doctor mcp                     # MCP server jen pro čtení (stdio)
repo-doctor schedule install|status|remove|test
repo-doctor forges test [NÁZEV]     # otestuje připojení k hostingu, token nikdy nevypíše
repo-doctor config path|validate
repo-doctor tools [--install] [--yes]
repo-doctor update [--check]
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
- Formáty: **md** (Markdown), **json** (verzované schéma `schema_version`), **html**
  (samostatná stránka s filtry). Tajemství jsou v reportech vždy maskovaná.

**Exit kódy:** `0` = žádný nález nad prahem, `1` = nálezy nad prahem (`--fail-on`, výchozí
`high`), `2` = chyba.

## Použití v CI

GitHub Actions (stejně tak Forgejo/Gitea Actions):

```yaml
- name: repo-doctor
  run: |
    curl -fsSL https://github.com/Luquas95/repo-doctor/releases/latest/download/repo-doctor-linux-x86_64.tar.gz | tar xz
    ./repo-doctor/repo-doctor scan . --offline --fail-on high
```

## Hlídač tajemství před pushem

`repo-doctor guard` je určený pro hook `pre-push`: zkontroluje commity, které se chystáš
pushnout, a když v nich najde tajemství, push zastaví. Nejjednodušší je nechat hook přidat
léčbu nálezu `prepush-guard` (do pre-commitu nebo lokálně do `.git/hooks/pre-push`).

## SBOM

`repo-doctor sbom ~/projekty/web -o web.cdx.json` vytvoří SBOM (CycloneDX 1.5) z lockfilů
repa, bez sítě. V aplikaci totéž klávesou `b` na kartě repa.
