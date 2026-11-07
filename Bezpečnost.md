repo-doctor pracuje s tvými repozitáři, často i s cizími naklonovanými projekty, a hledá
v nich tajemství. Proto je navržený tak, aby nic nepokazil a nic neprozradil.

## Co repo-doctor nikdy neudělá

- **nepushuje bez tvého výslovného pokynu** (jen krok Odeslání oprav a workflow, které sám spustíš),
  nikdy nepoužije force ani neposílá tagy,
- nepřepisuje historii, nemaže větve ani stashe,
- nesahá na necommitnuté změny,
- na hostingu nezapíše nic, o co nepožádáš (sken jen čte, zápisem je jen PR/MR a merge po tvém potvrzení),
- **nemerguje na hostingu bez zelené CI**,
- **nikdy nevypíše tajemství**: v aplikaci, reportech, logech, JSON, MCP ani upozorněních je
  vidět jen maskovaná podoba (`AKIA…(20 znaků)`). Totéž platí pro tokeny hostingů a e-maily
  (`l***@example.com`).

## Co jen čte

- sken (aplikace, `repo-doctor scan`, plánovaný sken), karta repa, reporty, SBOM, `guard`,
  náhledy úklidu, synchronizace a odeslání (`--dry-run`, výchozí), MCP server (zápisy jsou
  volitelné a vypnuté, viz [[MCP server|MCP-server]]),
- `fetch` (`F`, `f`, `--fetch`) aktualizuje jen remote-tracking větve, a jen na požádání,
- kontrola nové verze se ptá jen GitHub Releases repo-doctoru a nic o tvých repech neposílá.

## Co mění, ale až po náhledu a potvrzení

U všech těchto akcí je výchozí volba v potvrzovacím dialogu **Zrušit**.

| akce | co přesně změní |
|---|---|
| [[Léčba|Léčba]] | commity v **nové větvi** `repo-doctor/fixes-<datum>`. Aktuální větev, index i pracovní soubory zůstanou beze změny |
| [[Odeslání oprav|Odeslání-oprav]] | jediné, co zapisuje na remote a hosting: push **jedné opravné větve** (bez force a tagů, po kontrole tajemství), PR/MR, merge PR **po zelené CI** (hosting dostane SHA hlavičky, takže při změně větve merge selže) a lokální fast-forward. Každý krok zvlášť, stav se těsně před zápisem ověří znovu |
| Vyléčit a dotáhnout (`P`) | totéž v jednom běhu na pozadí: větev → push → PR → čekání na CI → merge. Zastaví se při chybě CI, nespuštěné CI, konfliktu nebo odmítnutí hostingu, nikdy nemerguje naslepo |
| [[Úklid|Úklid-a-synchronizace]] | jen složky ignorované gitem a duplicitní klony bez změn, **do koše**. Trvalé smazání jen s dvojím potvrzením |
| [[Synchronizace|Úklid-a-synchronizace]] | jediná funkce, která mění pracovní soubory, a to **jen fast-forwardem** u čistých rep |
| Klonování, plánovaný sken | nová složka s klonem, uživatelský systemd timer |
| [[Nástroje|Nástroje]] | systémové balíčky přes `sudo` viditelně v terminálu, `gitleaks` s ověřeným kontrolním součtem |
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
proměnné prostředí nebo příkazu. Pro skenování stačí tokeny jen pro čtení, právo zápisu
potřebuješ jen pro PR/MR a merge, viz [[Složky a hostingy|Složky-a-hostingy]] a
[[Odeslání oprav|Odeslání-oprav]]. Samotný push jde přes tvůj SSH klíč nebo credential helper,
repo-doctor gitu žádný token nepředává.

## Co zůstává pod tvou kontrolou

- **Kontroly nic nespouští:** statická analýza čte soubory (Python se parsuje přes `ast`),
  z kontrolovaného repa se nic neimportuje ani nespouští.
- **Nic navíc k instalaci:** repo-doctor nevyžaduje ani nespouští `uv`, `npm`, `pip` a podobné
  programy, stačí `git`. Volitelné nástroje jsou vyjmenované na obrazovce [[Nástroje|Nástroje]].
- **MCP** vidí jen sledované složky a zápisy jsou ve výchozím stavu vypnuté.
