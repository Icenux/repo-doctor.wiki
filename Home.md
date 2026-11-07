# repo-doctor – uživatelská příručka

**repo-doctor** je terminálová aplikace (TUI) pro Linux, která projde tvoje složky s git
repozitáři, najde v nich bezpečnostní a hygienické problémy a pomůže je bezpečně opravit.
Volitelně se připojí k tvým git hostingům (GitHub, Gitea, Forgejo, GitLab) a zkontroluje
i to, co je vidět jen tam: veřejná repa, selhávající CI, bezpečnostní alerty. Opravy umí
připravit v nové větvi a na požádání je i poslat, otevřít z nich PR/MR a po zelené CI mergnout.

![Přehled – triáž repozitářů](images/prehled.png)

## Co umí

| | |
|---|---|
| **Triáž** | Všechna repa na jedné obrazovce, seskupená podle nejzávažnějšího nálezu: HIGH / MED / LOW / BEZ NÁLEZŮ. U každého skóre 0–100, počty nálezů, stav gitu, hosting a „tep“ (aktivita za 30 dní). |
| **Diagnóza** | Ke každému z **59 kontrol** vysvětlení, proč vadí, a postup opravy krok za krokem. Karta repa ukazuje i jazyky, závislosti, historii a údaje z hostingu. |
| **Léčba** | Opravitelné nálezy (chybějící `.gitignore`, licence, pre-commit, zranitelné závislosti v lockfilu…) připraví jako commity v **nové větvi**. Tvoje rozdělaná práce zůstane nedotčená. |
| **Odeslání oprav** | Push opravné větve, PR/MR, sledování CI (i jako graf jobů) a merge **jen po zelené CI**. Každý krok zvlášť, s náhledem a potvrzením. |
| **Vyléčit a dotáhnout** | `P` v léčbě provede celou cestu větev → push → PR → čekání na CI → merge na pozadí. Průběh ukazují **Notifikace** na přehledu. |
| **Tajemství** | Najde API klíče, hesla a privátní klíče v souborech i v celé historii commitů. Na obrazovce je vždy ukáže jen maskovaně. |
| **Závislosti** | Zranitelné (OSV.dev), zastaralé a opuštěné závislosti, chybějící nebo nesedící lockfile, licence závislostí, SBOM. |
| **Hostingy** | Veřejná repa s citlivým obsahem, selhávající CI, alerty, neaktivní PR, repa na hostingu bez lokálního klonu. |
| **Úklid** | Uvolní místo po `node_modules`, `.venv`, `target`… ve starých projektech, vždy přes koš. |
| **Synchronizace** | Dožene repa, která jsou pozadu za remotem, ale jen bezpečným fast-forwardem. |
| **Nástroje** | Volitelné programy (`gitleaks`…) uvidíš na jedné obrazovce a po potvrzení je doinstaluješ. |
| **Automatizace** | Plánovaný sken s upozorněním na změny, reporty pro CI (Markdown, JSON, HTML), MCP server pro AI asistenty (ve výchozím stavu jen pro čtení). |

Funguje **úplně offline** a bez hostingů. Síťové kontroly jsou nadstavba, kterou jde kdykoli vypnout.
Rozhraní je česky i anglicky ([[Nastavení|Nastavení-a-export]] › Jazyk).

## Jak začít

1. [[Instalace|Instalace]]: jeden balíček pro tvoji distribuci, nic dalšího, stačí `git`.
2. [[První spuštění|První-spuštění]]: průvodce se zeptá na složky s repozitáři.
3. [[Přehled a triáž|Přehled-a-triáž]]: jak číst hlavní obrazovku.
4. [[Karta repa|Karta-repa-a-diagnóza]] → [[Léčba|Léčba]] → [[Odeslání oprav|Odeslání-oprav]]: od nálezu k mergnuté opravě.

## Obsah příručky

- **Začínáme:** [[Instalace|Instalace]] · [[První spuštění|První-spuštění]]
- **Obrazovky:**
  - [[Přehled a triáž|Přehled-a-triáž]]
  - [[Karta repa a diagnóza|Karta-repa-a-diagnóza]]
  - [[Léčba|Léčba]]
  - [[Odeslání oprav|Odeslání-oprav]]
  - [[Složky, hostingy a vzdálená repa|Složky-a-hostingy]]
  - [[Úklid a synchronizace|Úklid-a-synchronizace]]
  - [[Nastavení a export|Nastavení-a-export]]
  - [[Nástroje|Nástroje]]
- **Reference:**
  - [[Kontroly|Kontroly]]
  - [[Klávesové zkratky|Klávesové-zkratky]]
  - [[Příkazová řádka a CI|Příkazová-řádka-a-CI]]
  - [[Konfigurace|Konfigurace]]
- **Automatizace:** [[Plánovaný sken a upozornění|Plánovaný-sken-a-upozornění]] · [[MCP server|MCP-server]]
- **Ostatní:** [[Bezpečnost|Bezpečnost]] · [[Časté otázky|Časté-otázky]]

> **Bezpečnost na první místě:** skenování jen čte. repo-doctor **nepushuje bez tvého výslovného
> pokynu** (jen opravnou větev `repo-doctor/fixes-*`, nikdy force), nepřepisuje historii, nemaže
> větve ani stashe a na hostingu nic nemění, dokud sám nepožádáš o PR/MR nebo merge. Všechno, co by
> něco změnilo, nejdřív ukáže a čeká na potvrzení (výchozí volba je vždy „Zrušit“).
> Podrobnosti v kapitole [[Bezpečnost|Bezpečnost]].
