Ovládání je inspirované nástroji lazygit a k9s: všechno jde z klávesnice, myš je volitelná. Spodní lišta na každé obrazovce ukazuje nejdůležitější klávesy aktuální obrazovky.

- `?` zobrazí nápovědu **k aktuální obrazovce** (k čemu slouží, jak se s ní pracuje a její zkratky),
- `H` zobrazí **úplnou nápovědu**: typický postup, přehled obrazovek, pojmy, bezpečnostní zásady a všechny zkratky. Mezi oběma záložkami přepíná `Tab`,
- `Ctrl+P` otevře **příkazovou paletu**: všechny akce a přechod na libovolné repo podle názvu.

Tabulky níže vznikají ze stejných definic jako nápověda v aplikaci.

![Nápověda k aktuální obrazovce](images/napoveda.png)

![Úplná nápověda](images/napoveda-vse.png)

![Příkazová paleta](images/paleta.png)

## Vlastní mapování

Zkratky jdou přemapovat v `config.toml`:

```toml
[keys]
scan_all = "F5"
open_fix = "ctrl+f"
```

Neplatné nebo kolidující mapování se při startu nahlásí srozumitelnou chybou (`repo-doctor config validate` ho ověří předem). Identifikátory akcí najdeš v nápovědě a v [README](https://github.com/Icenux/repo-doctor#keyboard-shortcuts). Jedna funkce má jednu klávesu: léčbu otevírá jen `f` (na přehledu i na kartě repa), kartu repa `Enter`, zpět vede `q` nebo `Esc`. Starší názvy akcí (`screen_fix`, `screen_detail`) dál fungují.

## Přehled kláves

**Globální**

| Klávesa | Akce |
|---|---|
| `?` | nápověda |
| `H` | úplná nápověda (vše) |
| `ctrl+p` | příkazová paleta |
| `1` | složky s repy |
| `2` | hostingy (GitHub, Forgejo…) |
| `3` | vzdálená repa |
| `4` | nastavení |
| `5` | export |
| `6` | úklid místa |
| `7` | synchronizace |
| `8` | nástroje |
| `/` | hledat repo |
| `R` | skenovat všechna repa |
| `r` | skenovat vybrané repo |
| `F` | skenovat vše + git fetch (novinky z remote) |
| `x` | zrušit běžící sken |
| `O` | offline režim (bez síťových kontrol) |
| `q` | zpět |
| `ctrl+q` | konec (zastaví i běžící sken) |

**Pohyb**

| Klávesa | Akce |
|---|---|
| `j` | dolů |
| `k` | nahoru |
| `g` | začátek seznamu |
| `G` | konec seznamu |
| `ctrl+d` | půl stránky dolů |
| `ctrl+u` | půl stránky nahoru |
| `tab` | další panel |
| `shift+tab` | předchozí panel |

**Přehled (triáž)**

| Klávesa | Akce |
|---|---|
| `⏎` | karta repa |
| `f` | léčba (opravy) |
| `z` | sbalit / rozbalit skupinu |
| `S` | řadit podle sloupce |
| `s` | obrátit řazení |
| `alt+1` | filtr ▲ HIGH |
| `alt+2` | filtr ◆ MED |
| `alt+3` | filtr ● LOW |
| `p` | jen problémová repa |
| `alt+g` | seskupit: triáž / složka / hosting / remote |
| `N` | notifikace: označit vše jako přečtené |

**Karta repa**

| Klávesa | Akce |
|---|---|
| `f` | léčba (opravy) |
| `a` | skrýt nález (allowlist) |
| `o` | otevřít v editoru |
| `w` | otevřít na webu |
| `y` | kopírovat cestu |
| `b` | export SBOM (CycloneDX) |
| `p` | odeslání oprav: push, PR, merge a stav CI |

**Odeslání oprav**

| Klávesa | Akce |
|---|---|
| `P` | poslat opravnou větev (push) |
| `C` | vytvořit PR/MR z opravné větve |
| `M` | mergnout PR na hostingu (po zelené CI) |
| `L` | lokální merge opravy (fast-forward) |
| `U` | poslat výchozí větev (po lokálním merge) |
| `ctrl+r` | načíst stav znovu (PR, CI) |
| `w` | otevřít PR/MR (v průběhu job) na webu |
| `A` | dokončit automaticky: push, PR, po zelené CI merge (na pozadí) |
| `v` | přepnout: tabulka kontrol ↔ průběh CI (graf jobů) |
| `⏎` | v průběhu: rozbalit kroky jobu |

**Léčba**

| Klávesa | Akce |
|---|---|
| `space` | vybrat opravu |
| `A` | vybrat vše |
| `⏎` | provést vybrané |
| `P` | vyléčit a dotáhnout: push, PR, po zelené CI merge |

**Složky**

| Klávesa | Akce |
|---|---|
| `n` | přidat složku |
| `e` | upravit složku |
| `d` | odebrat složku |
| `space` | zapnout / vypnout |

**Hostingy**

| Klávesa | Akce |
|---|---|
| `n` | přidat hosting |
| `e` | upravit hosting |
| `d` | odebrat hosting |
| `T` | otestovat připojení |

**Vzdálená repa**

| Klávesa | Akce |
|---|---|
| `c` | naklonovat repo |
| `v` | přepnout: chybí lokálně ↔ jen lokálně |
| `ctrl+r` | načíst znovu |

**Nastavení**

| Klávesa | Akce |
|---|---|
| `d` | odebrat z allowlistu |

**Nástroje**

| Klávesa | Akce |
|---|---|
| `i` | nainstalovat vybraný |
| `I` | nainstalovat vše |
| `u` | aktualizovat stažené |
| `d` | odebrat stažený |

**Export**

| Klávesa | Akce |
|---|---|
| `e` | exportovat report |

**Úklid**

| Klávesa | Akce |
|---|---|
| `space` | vybrat repo |
| `A` | vybrat vše / nic |
| `⏎` | přesunout do koše |
| `D` | trvale smazat |

**Synchronizace**

| Klávesa | Akce |
|---|---|
| `f` | stáhnout novinky (fetch) |
| `space` | vybrat repo |
| `⏎` | dohnat vybrané (fast-forward) |

**Průvodce prvním spuštěním**

| Klávesa | Akce |
|---|---|
| `ctrl+s` | uložit a skenovat |
| `ctrl+n` | přidat hosting |

**Formulářové dialogy**

| Klávesa | Akce |
|---|---|
| `ctrl+s` | uložit / potvrdit formulář |
