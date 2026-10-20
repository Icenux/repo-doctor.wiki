## Nastavení (`7`)

Všechno, co tu změníš, se hned uloží do `~/.config/repo-doctor/config.toml`. Ruční úpravy
souboru (včetně komentářů) zůstávají zachované.

![Nastavení](images/nastaveni.png)

| sekce | co nastavuje |
|---|---|
| **Plánovaný sken** | pravidelný sken na pozadí (týdně/denně v zadaný čas), tlačítka Zapnout, Vypnout a Test upozornění. Viz [[Plánovaný sken|Plánovaný-sken-a-upozornění]] |
| **Sken po spuštění aplikace** | vypnutý = aplikace ukáže výsledky posledního skenu, zapnutý = po spuštění rovnou skenuje |
| **Vzhled** | tmavé / světlé téma |
| **Editor** | čím otevírat soubory (`o`), prázdné = `$VISUAL` / `$EDITOR` |
| **Práh pro exit kód CLI** | od jaké závažnosti končí `repo-doctor scan` kódem 1 (pro CI) |
| **Licence** | jakou licenci přidá oprava `license-missing` |
| **Vlastní šablony oprav** | složka s vlastními šablonami souborů |
| **Aktivní kontroly** | zapnutí a vypnutí jednotlivých kontrol (`Space`) |
| **Limity** | velký soubor, stará větev, zapomenutý stash, bez tepu, časové limity, velikost cache… |
| **Ignorované cesty a repozitáře** | glob vzory, které se nekontrolují |
| **Hosty s povoleným http** | výjimky pro nešifrované spojení (jen důvěryhodná síť) |
| **Volitelné nástroje** | stav nástrojů a jejich doinstalace |
| **Allowlist nálezů** | skryté nálezy, `d` odebere vybraný |

### Volitelné nástroje

Ukáže, které pomocné programy jsou nainstalované, a tlačítkem **Nainstalovat chybějící** je
doplní. Podrobnosti v kapitole [[Instalace|Instalace]].

![Volitelné nástroje](images/nastroje.png)

## Export reportu (`8`)

Uloží výsledky posledního skenu do souboru:

- **Markdown (.md)**: do issue nebo poznámek,
- **JSON (.json)**: stabilní verzované schéma pro skripty,
- **HTML (.html)**: samostatná stránka s filtry.

Tajemství jsou v reportu vždy maskovaná.

![Export reportu](images/export.png)

Totéž z příkazové řádky: `repo-doctor scan --report md|json|html -o soubor`
(viz [[Příkazová řádka|Příkazová-řádka-a-CI]]).
