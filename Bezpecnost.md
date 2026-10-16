# Bezpečnost

repo-doctor pracuje s tvými repozitáři, často i s cizími naklonovanými projekty, a hledá
v nich tajemství. Proto je navržený tak, aby nic nepokazil a nic neprozradil.

## Co repo-doctor nikdy neudělá

- **nepushuje**, nepřepisuje historii, nemaže větve ani stashe,
- nesahá na necommitnuté změny,
- na hostingu nic nemění (API se jen čte),
- **nikdy nevypíše tajemství**: v aplikaci, reportech, logech, JSON, MCP ani upozorněních je
  vidět jen maskovaná podoba (`AKIA…(20 znaků)`). Totéž platí pro tokeny hostingů a e-maily
  (`l***@example.com`).

## Co jen čte

- sken (aplikace, `repo-doctor scan`, plánovaný sken), karta repa, reporty, SBOM, `guard`,
  náhledy úklidu a synchronizace, MCP server,
- `fetch` (`F`, `f`, `--fetch`) aktualizuje jen remote-tracking větve, a jen na požádání,
- kontrola nové verze se ptá jen GitHub Releases repo-doctoru a nic o tvých repech neposílá.

## Co mění, ale až po náhledu a potvrzení

U všech těchto akcí je výchozí volba v potvrzovacím dialogu **Zrušit**.

| akce | co přesně změní |
|---|---|
| [[Léčba|Lecba]] | commity v **nové větvi** `repo-doctor/fixes-<datum>`. Aktuální větev, index i pracovní soubory zůstanou beze změny |
| [[Úklid|Uklid-a-synchronizace]] | jen složky ignorované gitem a duplicitní klony bez změn, **do koše**. Trvalé smazání jen s dvojím potvrzením |
| [[Synchronizace|Uklid-a-synchronizace]] | jediná funkce, která mění pracovní soubory, a to **jen fast-forwardem** u čistých rep |
| Klonování, plánovaný sken | nová složka s klonem, uživatelský systemd timer |
| Doinstalace nástrojů | systémové balíčky přes `sudo` viditelně v terminálu, `gitleaks` s ověřeným kontrolním součtem |
| `repo-doctor update` | jen vlastní instalace z tarballu, a to až po ověření podpisu |

## Cizí repo nic nespustí

Repozitář může přes svou konfiguraci (`.git/config`) nebo hooky spustit libovolný program,
třeba při `git fetch`. repo-doctor to pro každé volání gitu neutralizuje:

- **hooky** se nespouští (ani tvoje globální, záměrně),
- filtry, `textconv`, externí diff a merge drivery, `fsmonitor`, `sshCommand`, editor,
  pager, `askPass` a další spustitelné volby z konfigurace repa se vypnou,
- pomocníci pro přihlašování (`credential.helper`) se berou jen z tvé globální konfigurace,
- lokální vypnutí ověřování TLS a proxy z konfigurace repa neplatí,
- síť jen přes `https` a `ssh`. `git://`, `http://`, `file://` a `ext::` remoty repo-doctor
  nefetchuje ani neklonuje (výjimkou je `http` na hosty, které výslovně povolíš
  v `allow_http_hosts`).

## Tokeny

Tokeny hostingů se nikdy neukládají do `config.toml` ani nezobrazují. Bere se z klíčenky,
proměnné prostředí nebo příkazu. Stačí tokeny jen pro čtení, viz
[[Složky a hostingy|Slozky-a-hostingy]].
