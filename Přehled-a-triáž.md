Hlavní obrazovka, otevře se po spuštění a z ostatních obrazovek se na ni vrátíš klávesou `q` nebo `Esc`. Místo obyčejného seznamu třídí repozitáře podle toho, jak
naléhavě potřebují pozornost.

![Přehled – triáž](images/prehled.png)

## Horní panel – vitální funkce

- **počet repozitářů** a počty nálezů podle závažnosti: `▲ HIGH`, `◆ MED`, `● LOW`,
- **zdraví**: průměrné skóre všech rep,
- **tep**: souhrnná aktivita všech rep (commity za den, posledních 30 dní),
- vpravo stav: online/offline, čas posledního skenu, počet připojených hostingů,
- pod tím průběh běžícího skenu, nebo kdy proběhl poslední (i plánovaný) sken.

## Triážní pásma

| pásmo | kdy |
|---|---|
| **KRITICKÉ** | skóre pod 40, nebo jakýkoli nález ▲ HIGH |
| **SLEDOVAT** | skóre pod 70 |
| **BEZ TEPU** | žádný commit 90+ dní (nastavitelné `no_pulse_days`) |
| **ZDRAVÉ** | všechno ostatní. Ve výchozím stavu je sbalené, `z` ho rozbalí |
| **NELZE ZKONTROLOVAT** | repo, které git odmítl otevřít (např. jiný vlastník složky) |

Pásmo sbalíš nebo rozbalíš klávesou `z`.

## Řádek repozitáře

- **SKÓRE 0–100** s barevným měřičem: pod 40 červená, pod 70 jantarová, jinak zelená.
  Skóre začíná na 100 a každý nález ho sníží (HIGH −25, MED −9, LOW −3). Jedna kontrola
  ale může skóre srazit jen do určité míry, takže deset drobností nepřebije jeden vážný problém.
- **▲ ◆ ●**: počty nálezů podle závažnosti (nula je potlačená).
- **GIT**: stav pracovní kopie: `~3` necommitnuté soubory, `↑2` nepushnuté commity,
  `detached`, `bez remote`, `čisté`.
- **HOSTING**: kde repo žije. `◉` (červeně) = **veřejné**, `○` = privátní.
- **TEP · 30 DNÍ**: sparkline commitů za den. Mrtvé repo má plochou čáru.

## Levý panel

- **SLOŽKY** a **HOSTINGY**: počty rep v jednotlivých sledovaných složkách a hostinzích.
- **FILTR**: aktuální filtry a seskupení.
- **OD VČEREJŠKA**: změna proti předchozímu skenu (např. `+2 HIGH`, `−5 LOW`).

Panel skryješ klávesou `b`. Na úzkém terminálu (pod 100 sloupců) se skryje sám.

## Náhled

Dole se ukazují hlavní nálezy vybraného repa, takže nemusíš otevírat jeho kartu.
`Enter` otevře [[kartu repa|Karta-repa-a-diagnóza]], `f` rovnou [[léčbu|Léčba]].

## Filtrování, řazení a seskupení

| klávesa | akce |
|---|---|
| `/` | hledat repo podle názvu |
| `p` | jen problémová repa |
| `Alt+1` / `Alt+2` / `Alt+3` | filtr ▲ HIGH / ◆ MED / ● LOW |
| `S` | řadit podle dalšího sloupce, `s` obrátí směr |
| `Alt+G` | seskupit: triáž / složka / hosting / remote (duplicitní klony vedle sebe) |

## Světlé téma

Klávesa `t` přepne mezi tmavým a světlým tématem (trvale v [[Nastavení|Nastavení-a-export]]).

![Přehled ve světlém tématu](images/prehled-svetle.png)
