# repo-doctor – uživatelská příručka

**repo-doctor** je terminálová aplikace (TUI) pro Linux, která projde tvoje složky s git
repozitáři, najde v nich bezpečnostní a hygienické problémy a pomůže je bezpečně opravit.
Volitelně se připojí k tvým git hostingům (GitHub, Gitea, Forgejo, GitLab) a zkontroluje
i to, co je vidět jen tam: veřejná repa, selhávající CI, bezpečnostní alerty.

![Přehled – triáž repozitářů](images/prehled.png)

## Co umí

| | |
|---|---|
| **Triáž** | Všechna repa na jedné obrazovce, roztříděná podle zdraví do pásem KRITICKÉ / SLEDOVAT / BEZ TEPU / ZDRAVÉ. U každého skóre 0–100, počty nálezů, stav gitu a „tep“ (aktivita za 30 dní). |
| **Diagnóza** | Ke každému nálezu vysvětlení, proč vadí, a postup opravy krok za krokem. |
| **Léčba** | Opravitelné nálezy (chybějící `.gitignore`, licence, pre-commit…) připraví jako commity v **nové větvi**. Nic nepushne a tvoje rozdělaná práce zůstane nedotčená. |
| **Tajemství** | Najde API klíče, hesla a privátní klíče v souborech i v celé historii commitů. Na obrazovce je vždy ukáže jen maskovaně. |
| **Závislosti** | Zranitelné (OSV.dev) a zastaralé závislosti, chybějící lockfile, licence závislostí, SBOM. |
| **Hostingy** | Veřejná repa s citlivým obsahem, selhávající CI, alerty, neaktivní PR, repa na hostingu bez lokálního klonu. |
| **Úklid** | Uvolní místo po `node_modules`, `.venv`, `target`… ve starých projektech, vždy přes koš. |
| **Synchronizace** | Dožene repa, která jsou pozadu za remotem, ale jen bezpečným fast-forwardem. |
| **Automatizace** | Plánovaný sken s upozorněním na změny, reporty pro CI (Markdown, JSON, HTML), MCP server pro AI asistenty. |

Funguje **úplně offline** a bez hostingů. Síťové kontroly jsou nadstavba, kterou jde kdykoli vypnout.

## Jak začít

1. [[Instalace|Instalace]]: jeden balíček pro tvoji distribuci, nic dalšího.
2. [[První spuštění|Prvni-spusteni]]: průvodce se zeptá na složky s repozitáři.
3. [[Přehled a triáž|Prehled-a-triaz]]: jak číst hlavní obrazovku.

## Obsah příručky

- **Začínáme:** [[Instalace|Instalace]] · [[První spuštění|Prvni-spusteni]]
- **Obrazovky:**
  - [[Přehled a triáž|Prehled-a-triaz]]
  - [[Karta repa a diagnóza|Karta-repa]]
  - [[Léčba|Lecba]]
  - [[Složky, hostingy a vzdálená repa|Slozky-a-hostingy]]
  - [[Úklid a synchronizace|Uklid-a-synchronizace]]
  - [[Nastavení a export|Nastaveni]]
- **Reference:**
  - [[Kontroly|Kontroly]]
  - [[Klávesové zkratky|Klavesove-zkratky]]
  - [[Příkazová řádka a CI|Prikazova-radka]]
  - [[Konfigurace|Konfigurace]]
- **Automatizace:** [[Plánovaný sken a upozornění|Planovany-sken]] · [[MCP server|MCP-server]]
- **Ostatní:** [[Bezpečnost|Bezpecnost]] · [[Časté otázky|Caste-otazky]]

> **Bezpečnost na první místě:** repo-doctor ve výchozím stavu jen čte. Nikdy nepushuje,
> nepřepisuje historii, nemaže větve ani stashe a na hostingu nic nemění. Všechno, co by
> něco změnilo, nejdřív ukáže a čeká na potvrzení (výchozí volba je vždy „Zrušit“).
> Podrobnosti v kapitole [[Bezpečnost|Bezpecnost]].
