Hlavní obrazovka, otevře se po spuštění a z ostatních obrazovek se na ni vrátíš klávesou `q` nebo `Esc`.
Místo obyčejného seznamu třídí repozitáře podle toho, jak naléhavě potřebují pozornost.

![Přehled – triáž](images/prehled.png)

## Horní panel – vitální funkce

- **počet repozitářů** a počty nálezů podle závažnosti: `▲ HIGH`, `◆ MED`, `● LOW`,
- **zdraví**: průměrné skóre všech rep,
- **tep**: souhrnná aktivita všech rep (commity za den, posledních 30 dní),
- vpravo stav: online/offline, čas posledního skenu, počet připojených hostingů,
- pod tím průběh běžícího skenu (animace běží jen v dosud nevyplněné části pruhu), nebo kdy
  proběhl poslední sken, kolik trval, `⚠ N upozornění` (např. nedostupný hosting) a výsledek
  posledního plánovaného skenu.

## Triážní skupiny

Repa jsou seskupená podle **nejzávažnějšího nálezu**. Uvnitř skupiny jdou podle skóre od nejhoršího.

| skupina | kdy |
|---|---|
| **HIGH** | repo má alespoň jeden nález ▲ HIGH |
| **MED** | nejzávažnější nález je ◆ MED |
| **LOW** | nejzávažnější nález je ● LOW |
| **BEZ NÁLEZŮ** | žádný nález |
| **NELZE ZKONTROLOVAT** | repo, které git odmítl otevřít (např. jiný vlastník složky) |

Skupinu sbalíš nebo rozbalíš klávesou `z`. „Tep“ (aktivita) už není samostatná skupina, je to jen
sloupec vpravo a údaj v hlavičce. Barva skóre odpovídá skupině (HIGH červená, MED jantarová,
LOW modrá, bez nálezů zelená).

## Řádek repozitáře

- **SKÓRE 0–100** s barevným měřičem. Skóre začíná na 100 a každý nález ho sníží (HIGH −25,
  MED −9, LOW −3). Jedna kontrola ale může skóre srazit jen do určité míry (HIGH 50, MED 18,
  LOW 6 bodů), takže deset drobností nepřebije jeden vážný problém. Pod 30 bodů se skóre jen
  blíží nule a nikdy nespadne na 0, aby se i nejhorší repa dál lišila. Při shodě skóre
  rozhoduje počet HIGH, MED a LOW nálezů.
- **▲ ◆ ●**: počty nálezů podle závažnosti (nula je potlačená).
- **GIT**: stav pracovní kopie: `~3` necommitnuté soubory, `↑2` nepushnuté commity,
  `detached`, `bez remote`, `čisté`.
- **HOSTING**: kde repo žije. `◉` (červeně) = **veřejné**, `○` = privátní. Známé služby se
  ukazují jménem (GitHub, GitLab, Codeberg). U vlastního Forgejo/Gitea, který nemáš v
  [[Hostinzích|Složky-a-hostingy]], se ukáže adresa serveru; přidáním hostingu se pojmenuje.
- **TEP · 30 DNÍ**: sparkline commitů za den. Mrtvé repo má plochou čáru.

## Levý panel

- **SLOŽKY** a **HOSTINGY**: počty rep v jednotlivých sledovaných složkách a hostinzích.
- **NOTIFIKACE**: běžící workflow [[Vyléčit a dotáhnout|Léčba]] (`⟳`) a posledních pět událostí
  (`●` nepřečtené, `✓` v pořádku, `!` varování, `✗` chyba). `Enter` nebo klik otevře stránku
  [[Odeslání oprav|Odeslání-oprav]] daného repa, `N` označí vše jako přečtené. Blok se objeví,
  jakmile je co ukázat. Notifikace přežijí restart aplikace.
- **FILTR**: aktuální filtry a seskupení. Položky jdou přepínat i kliknutím.
- **OD VČEREJŠKA**: změna proti předchozímu skenu (např. `+2 HIGH`, `−5 LOW`).

Na úzkém terminálu (pod 100 sloupců) se levý panel skryje sám, stejně jako sloupce TEP a HOSTING,
pokud by se jinak nevešly názvy repozitářů.

## Náhled

Dole se ukazují hlavní nálezy vybraného repa, takže nemusíš otevírat jeho kartu.
`Enter` otevře [[kartu repa|Karta-repa-a-diagnóza]], `f` rovnou [[léčbu|Léčba]].

## Filtrování, řazení a seskupení

| klávesa | akce |
|---|---|
| `/` | hledat repo podle názvu (i v nálezech) |
| `p` | jen problémová repa |
| `Alt+1` / `Alt+2` / `Alt+3` | filtr ▲ HIGH / ◆ MED / ● LOW |
| `S` | řadit podle dalšího sloupce, `s` obrátí směr |
| `Alt+G` | seskupit: triáž / složka / hosting / remote (duplicitní klony vedle sebe) |
| `z` | sbalit / rozbalit skupinu |
| `N` | označit všechny notifikace jako přečtené |

Spodní lišta ukazuje nejdůležitější klávesy, včetně `4` pro Nastavení. `?` otevře nápovědu
k přehledu, `H` úplnou nápovědu.
