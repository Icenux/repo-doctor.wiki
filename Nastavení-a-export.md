## Nastavení (`4`)

Všechno, co tu změníš, se hned uloží do `~/.config/repo-doctor/config.toml`. Ruční úpravy
souboru (včetně komentářů) zůstávají zachované.

![Nastavení](images/nastaveni.png)

| sekce | co nastavuje |
|---|---|
| **Plánovaný sken** | pravidelný sken na pozadí (týdně/denně v zadaný čas), tlačítka Zapnout, Vypnout a Test upozornění. Viz [[Plánovaný sken|Plánovaný-sken-a-upozornění]] |
| **Sken po spuštění aplikace** | vypnutý = aplikace ukáže výsledky posledního skenu, zapnutý = po spuštění rovnou skenuje |
| **Jazyk / Language** | automaticky podle systému, čeština, angličtina. Změna platí po restartu |
| **Editor** | čím otevírat soubory (`o` na kartě repa): editory nainstalované v systému, „automaticky (`$VISUAL` / `$EDITOR`)“ nebo vlastní příkaz. Aplikace ukáže, který se opravdu spustí, a upozorní, když není nainstalovaný |
| **Práh pro exit kód CLI** | od jaké závažnosti končí `repo-doctor scan` kódem 1 (pro CI) |
| **Licence** | jakou licenci přidá oprava `license-missing` (MIT, ISC, BSD-2-Clause, Unlicense) |
| **Vlastní šablony oprav** | složka s vlastními šablonami souborů |
| **Aktivní kontroly** | zapnutí a vypnutí jednotlivých kontrol (`Space`) |
| **Limity** | velký soubor, binárka mimo LFS, stará větev, zapomenutý stash, bez tepu, neaktivní PR, časové limity skenu historie a příkazu git, počet skenů v historii, velikosti cache, max. soubor pro sken tajemství |
| **Ignorované cesty a repozitáře** | glob vzory, které se nekontrolují |
| **Hosty s povoleným http** | výjimky pro nešifrované spojení (jen důvěryhodná síť, např. Tailscale/VPN). Hostname, `*.domena`, IP nebo síť CIDR, bez portu a bez `http://` |
| **MCP server pro AI asistenty** | co smí asistent: síť, rozsah a jednotlivé zápisy, viz níže |
| **Volitelné nástroje** | odkaz na obrazovku [[Nástroje|Nástroje]] (`8`) |
| **Allowlist nálezů** | skryté nálezy, `d` odebere vybraný |

Světlé téma ani přepínač vzhledu už neexistují, aplikace má jediné téma (černé pozadí, zelené
obrysy a texty). Staré klíče `ui.theme` a `ui.show_sidebar` v konfiguraci se ignorují.

### MCP server pro AI asistenty

Asistent (Claude Code, Claude Desktop…) si `repo-doctor mcp` spouští sám. Tady jen nastavíš, co
smí. Změna platí od příštího spuštění serveru (v klientu ho restartuj).

![MCP server v Nastavení](images/nastaveni-mcp.png)

- **Síť:** jen offline (výchozí), nebo i síťové kontroly (OSV, hostingy), `[mcp] network`.
- **Rozsah:** jen repa ve sledovaných složkách (výchozí), nebo i jiná podle cesty, `[mcp] restrict_to_roots`.
- **Zápisy** (všechny vypnuté): opravná větev (`fix_branch`), výjimka do allowlistu
  (`allowlist_add`), dohnání repa fast-forwardem (`sync_ff`) a push opravné větve s PR/MR
  (`publish_fix`, používá síť). Každý se zapíná zvlášť.
- Tlačítka **Kopírovat příkaz pro Claude Code** a **Kopírovat JSON pro Claude Desktop** zkopírují
  hotové připojení.

Podrobnosti v kapitole [[MCP server|MCP-server]].

## Export reportu (`5`)

Uloží výsledky posledního skenu do souboru:

- **Markdown (.md)**: do issue nebo poznámek,
- **JSON (.json)**: stabilní verzované schéma pro skripty (`schema_version`, aktuálně 2),
- **HTML (.html)**: samostatná stránka s filtry.

Tajemství jsou v reportu vždy maskovaná.

![Export reportu](images/export.png)

Totéž z příkazové řádky: `repo-doctor scan --report md|json|html -o soubor`
(viz [[Příkazová řádka|Příkazová-řádka-a-CI]]).
