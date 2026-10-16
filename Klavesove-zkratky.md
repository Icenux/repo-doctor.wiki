# Klávesové zkratky

Ovládání je inspirované nástroji lazygit a k9s: všechno jde z klávesnice, myš je volitelná. Spodní lišta na každé obrazovce ukazuje nejdůležitější klávesy aktuální obrazovky.

- `?` zobrazí nápovědu se všemi klávesami (generovanou ze stejných definic jako tato tabulka),
- `Ctrl+P` otevře **příkazovou paletu**: všechny akce a přechod na libovolné repo podle názvu.

![Nápověda](images/napoveda.png)

![Příkazová paleta](images/paleta.png)

## Vlastní mapování

Zkratky jdou přemapovat v `config.toml`:

```toml
[keys]
scan_all = "F5"
detail_fix = "ctrl+f"
```

Neplatné nebo kolidující mapování se při startu nahlásí srozumitelnou chybou (`repo-doctor config validate` ho ověří předem). Identifikátory akcí najdeš v nápovědě a v [README](https://github.com/Luquas95/repo-doctor#klávesové-zkratky).

## Přehled kláves

**Globální**

| Klávesa | Akce |
|---|---|
| `?` | nápověda |
| `ctrl+p` | příkazová paleta |
| `1` | přehled |
| `2` | karta repa |
| `3` | léčba |
| `4` | složky |
| `5` | hostingy |
| `6` | vzdálená repa |
| `7` | nastavení |
| `8` | export |
| `9` | úklid místa |
| `0` | synchronizace |
| `/` | hledat |
| `R` | sken |
| `r` | sken repa |
| `F` | sken s git fetch |
| `x` | zrušit sken |
| `O` | offline režim |
| `t` | světlé / tmavé téma |
| `q` | zpět / konec |
| `ctrl+c` | okamžitý konec |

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
| `⏎` | karta |
| `f` | léčba |
| `z` | sbalit |
| `S` | řadit podle sloupce |
| `s` | obrátit řazení |
| `alt+1` | filtr ▲ HIGH |
| `alt+2` | filtr ◆ MED |
| `alt+3` | filtr ● LOW |
| `p` | jen problémová repa |
| `alt+g` | seskupit: triáž / složka / hosting / remote |
| `b` | levý panel |

**Karta repa**

| Klávesa | Akce |
|---|---|
| `f` | léčba |
| `a` | allowlist |
| `o` | editor |
| `w` | web |
| `y` | kopírovat cestu |
| `b` | export SBOM (CycloneDX) |

**Léčba**

| Klávesa | Akce |
|---|---|
| `space` | vybrat |
| `A` | vše |
| `⏎` | potvrdit |

**Složky**

| Klávesa | Akce |
|---|---|
| `n` | přidat |
| `e` | upravit |
| `d` | odebrat |
| `space` | zapnout / vypnout |

**Hostingy**

| Klávesa | Akce |
|---|---|
| `n` | přidat |
| `e` | upravit |
| `d` | odebrat |
| `T` | otestovat připojení |

**Vzdálená repa**

| Klávesa | Akce |
|---|---|
| `c` | naklonovat |
| `v` | přepnout pohled |
| `ctrl+r` | načíst znovu |

**Nastavení**

| Klávesa | Akce |
|---|---|
| `d` | odebrat z allowlistu |

**Export**

| Klávesa | Akce |
|---|---|
| `e` | exportovat |

**Úklid**

| Klávesa | Akce |
|---|---|
| `space` | vybrat |
| `A` | vše / nic |
| `⏎` | do koše |
| `D` | trvale smazat |

**Synchronizace**

| Klávesa | Akce |
|---|---|
| `f` | fetch všech |
| `space` | vybrat |
| `⏎` | rychle dohnat |

**Průvodce prvním spuštěním**

| Klávesa | Akce |
|---|---|
| `ctrl+s` | uložit a skenovat |
| `ctrl+n` | přidat hosting |

**Formulářové dialogy**

| Klávesa | Akce |
|---|---|
| `ctrl+s` | uložit / potvrdit formulář |
