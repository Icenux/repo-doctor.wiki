## Nástroje (`8`)

repo-doctor funguje **bez jakýchkoli dalších programů, stačí `git`**. Tato obrazovka spravuje
volitelné pomocné programy, které některé funkce zrychlí nebo zpříjemní. Co chybí, jen
vypne příslušnou funkci.

![Obrazovka Nástroje](images/nastroje.png)

U každého nástroje vidíš, k čemu slouží, **odkud je** (systém, nebo stažený repo-doctorem
i s verzí) a kde leží. Dole je stav klíčenky (Secret Service), do které se ukládají tokeny hostingů.

| nástroj | k čemu |
|---|---|
| `gitleaks` | rychlejší a přesnější sken tajemství (repo-doctor má vestavěný skener i bez něj) |
| `wl-clipboard` | kopírování cesty do schránky (Wayland) |
| `xdg-utils` | otevření repa na webu |
| `libnotify` (`notify-send`) | upozornění plánovaného skenu na ploše |
| klíčenka Secret Service (GNOME Keyring, KWallet) | bezpečné uložení tokenů hostingů |

## Klávesy

| klávesa | akce |
|---|---|
| `i` | nainstalovat nástroj pod kurzorem |
| `I` | nainstalovat všechny chybějící |
| `u` | aktualizovat stažené nástroje na verzi připnutou v repo-doctoru |
| `d` | odebrat stažený nástroj |

Instalaci vždy potvrzuješ. Systémové balíčky nainstaluje správce balíčků distribuce
(`apt-get`, `dnf`, `pacman`, `zypper`): aplikace se na chvíli pozastaví a příkaz poběží viditelně
v terminálu přes `sudo`, root si repo-doctor sám neopatří. `gitleaks` tam, kde ho distribuce
nemá (Debian 12, Ubuntu 22.04), se stáhne do `~/.local/share/repo-doctor/tools` a ověří proti
kontrolnímu součtu SHA-256 zapsanému přímo v repo-doctoru. Systémové balíčky aktualizuje a
odinstalovává správce balíčků. Klíčenku aplikace neinstaluje, musí běžet v přihlášené relaci.

Totéž z příkazové řádky:

```sh
repo-doctor tools                    # stav
repo-doctor tools --install [--yes]  # doinstalovat chybějící
repo-doctor tools --update           # aktualizovat stažené
repo-doctor tools --remove gitleaks  # odebrat stažený
```

Aplikace jednou upozorní, že sken tajemství by byl s `gitleaks` přesnější. Opravy
(například přepis zranitelných závislostí v lockfilech) repo-doctor píše sám, takže `uv`, `npm`
a podobné programy nepotřebuje a nikdy je nespouští.
