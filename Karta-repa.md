# Karta repa a diagnóza

Na přehledu vyber repo a stiskni `Enter` (nebo klávesu `2`). Karta ukazuje vše o jednom
repozitáři.

![Karta repa](images/karta.png)

## Hlavička

Skóre, tep, aktuální větev, remote a hosting, viditelnost (**veřejné** červeně), kdy byl
poslední commit, necommitnuté a nepushnuté změny. U připojeného hostingu navíc stav CI,
ochrana výchozí větve, počet bezpečnostních alertů a otevřených PR.

## Nálezy

Vlevo jsou nálezy seskupené podle kategorií: **Bezpečnost**, **Hosting**, **Údržba**,
**Stav gitu**. Symbol před názvem udává závažnost (▲ HIGH, ◆ MED, ● LOW). Značka `√`
znamená, že nález jde opravit automaticky na obrazovce [[Léčba|Lecba]].

## Diagnóza

Vpravo je detail vybraného nálezu (`j`/`k` mezi nálezy):

- **nález** a **kde**: soubor, řádek a u historie i commit a jeho datum,
- **PROČ TO VADÍ**: srozumitelné vysvětlení rizika,
- **POSTUP**: ruční oprava krok za krokem.

![Diagnóza nálezu – tajemství v historii](images/diagnoza.png)

U tajemství vidíš jen **maskovanou ukázku** (`AKIA…(20 znaků)`). Odmaskovat ji nejde, soubor
otevřeš klávesou `o`. Nálezy, které nejdou bezpečně opravit automaticky (třeba přepis
historie), aplikace výslovně označí. Takové rozhodnutí je vždy na tobě.

## Akce

| klávesa | akce |
|---|---|
| `f` | [[léčba|Lecba]] opravitelných nálezů |
| `a` | přidat nález do **allowlistu**: skryje ho (např. testovací fixtura), odebrat jde v [[Nastavení|Nastaveni]] |
| `o` | otevřít soubor v editoru (`$VISUAL` / `$EDITOR` nebo nastavený editor) |
| `w` | otevřít repo na webu hostingu |
| `y` | kopírovat cestu do schránky |
| `b` | export SBOM (CycloneDX) ze lockfilů |
| `Esc` | zpět na přehled |

Podrobný popis každé kontroly najdeš v kapitole [[Kontroly|Kontroly]], v terminálu pak
`repo-doctor explain <id-kontroly>`.
