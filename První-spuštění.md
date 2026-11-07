```sh
repo-doctor                 # aplikace nad složkami z konfigurace
repo-doctor ~/projekty      # jednorázově jiné složky (nic se neukládá)
```

Aplikace běží jen v interaktivním terminálu. Jazyk rozhraní se volí podle systému
(`cs_*` = česky, jinak anglicky), jednorázově ho přepne `--lang cs|en`
(nebo `REPO_DOCTOR_LANG`), trvale volba **Jazyk** v [[Nastavení|Nastavení-a-export]].

## Průvodce

Když ještě nemáš konfiguraci, otevře se **průvodce prvním spuštěním**:

![Průvodce prvním spuštěním](images/pruvodce.png)

1. **Složky s repozitáři:** napiš cestu ke složce, kde máš repozitáře (`Tab` doplní cestu)
   a přidej ji klávesou `Enter`. Takto přidáš libovolný počet složek. U každé uvidíš, kolik
   repozitářů v ní průvodce našel.
2. **Hloubka prohledávání:** průvodce navrhne, jak hluboko pod složkou repa hledat, podle
   toho, kde je opravdu našel. Návrh můžeš upravit.
3. **Git hosting (volitelné):** `Ctrl+N` přidá připojení ke GitHubu, Gitea, Forgejo nebo
   GitLabu. Pro skenování stačí token **jen pro čtení**, viz [[Složky a hostingy|Složky-a-hostingy]].
   Tento krok můžeš klidně přeskočit a hosting přidat později. Pokud je tvůj Forgejo jen na
   `http://` (např. za Tailscale), průvodce nabídne povolení nešifrovaného spojení pro tento host
   a vysvětlí riziko.

`Ctrl+S` konfiguraci uloží (do `~/.config/repo-doctor/config.toml`) a spustí první sken.
`Esc` průvodce přeskočí.

## Co se děje při skenu

- repo-doctor najde všechny git repozitáře ve sledovaných složkách a na každém spustí
  [[kontroly|Kontroly]]. Repa se kontrolují paralelně, tabulka se plní průběžně.
- Průběh vidíš v horním panelu (`sken ████░░ 31/38 › scraper · secrets-history`).
  Sken zrušíš klávesou `x`.
- Výsledek se uloží. Při dalším spuštění se aplikace **otevře okamžitě s výsledky posledního
  skenu**. Nový sken spustíš klávesou `R`. Pokud chceš, aby se skenovalo pokaždé po spuštění,
  zapni v [[Nastavení|Nastavení-a-export]] volbu **Sken po spuštění aplikace**.
- `Ctrl+Q` aplikaci ukončí. Běžící sken se přitom zastaví a všechny podprocesy `git` a `gitleaks`
  se ukončí, nic dál neběží na pozadí. (`q` aplikaci nezavírá, jen vrací o obrazovku zpět.)

## Další užitečné kroky

- `R` spustí nový sken všech repozitářů, `r` jen vybraného.
- `F` spustí sken s `git fetch`, aby repo-doctor věděl, co je nového na remotech (jinak se
  remoty nestahují).
- `O` přepne **offline režim**: síťové kontroly (OSV.dev, registry balíčků, API hostingů) se
  přeskočí.
- `?` zobrazí nápovědu k aktuální obrazovce, `H` úplnou nápovědu (postup práce, pojmy,
  bezpečnostní zásady a všechny zkratky). `Ctrl+P` otevře příkazovou paletu.
- Aplikace má jedno vzhledové téma (černé pozadí, zelené obrysy a texty); přepínač světlého
  a tmavého tématu už neexistuje.

Pokračuj kapitolou [[Přehled a triáž|Přehled-a-triáž]].
