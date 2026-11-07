Na přehledu vyber repo a stiskni `Enter`. Karta ukazuje vše o jednom
repozitáři.

![Karta repa](images/karta.png)

## Hlavička

- **SKÓRE**, **TEP**, aktuální větev, remote a hosting, viditelnost (**veřejné** červeně), kdy byl
  poslední commit, necommitnuté a nepushnuté změny.
- **CI**: u připojeného hostingu stav posledního běhu, ochrana výchozí větve, počet
  bezpečnostních alertů a otevřených PR.
- **KÓD**: jazyky (podíl podle velikosti), počet souborů, velikost projektu a `.git`, licence.
- **ZÁVISLOSTI**: ekosystém, správce balíčků, počet přímých a všech závislostí.
- **HISTORIE**: první commit, počet commitů, aktivita za 30 dní a za rok, autoři, větve, poslední tag.
- **NA HOSTINGU**: popis, témata, hvězdy, forky, issues, kdy repo vzniklo a poslední push.

Všechno kromě údajů z hostingu se počítá offline. Tytéž údaje jsou i v JSON reportu
(`repos[].details`).

## Nálezy

Vlevo jsou nálezy seskupené podle kategorií: **Bezpečnost**, **Hosting**, **Údržba**,
**Stav gitu**. Symbol před názvem udává závažnost (▲ HIGH, ◆ MED, ● LOW). Značka `√`
znamená, že nález jde opravit automaticky na obrazovce [[Léčba|Léčba]].

## Diagnóza

Vpravo je detail vybraného nálezu (`j`/`k` mezi nálezy):

- **nález** a **kde**: soubor, řádek a u historie i commit a jeho datum,
- **PROČ TO VADÍ**: srozumitelné vysvětlení rizika,
- **POSTUP**: ruční oprava krok za krokem.

![Diagnóza nálezu – veřejné repo s infrastrukturou](images/diagnoza.png)

U tajemství vidíš jen **maskovanou ukázku** (`AKIA…(20 znaků)`). Odmaskovat ji nejde, soubor
otevřeš klávesou `o`. Nálezy, které nejdou bezpečně opravit automaticky (třeba přepis
historie), aplikace výslovně označí. Takové rozhodnutí je vždy na tobě.

## Akce

| klávesa | akce |
|---|---|
| `f` | [[léčba|Léčba]] opravitelných nálezů |
| `p` | [[odeslání oprav|Odeslání-oprav]]: push opravné větve, PR/MR, stav CI a merge |
| `a` | přidat nález do **allowlistu**: skryje ho (např. testovací fixtura), odebrat jde v [[Nastavení|Nastavení-a-export]] |
| `o` | otevřít soubor v editoru (`$VISUAL` / `$EDITOR` nebo nastavený editor) |
| `w` | otevřít repo na webu hostingu |
| `y` | kopírovat cestu do schránky |
| `b` | export SBOM (CycloneDX) ze lockfilů |
| `Esc` | zpět na přehled |

Podrobný popis každé kontroly najdeš v kapitole [[Kontroly|Kontroly]], v terminálu pak
`repo-doctor explain <id-kontroly>`.
