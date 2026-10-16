# Instalace

repo-doctor je samostatná aplikace pro Linux (x86_64). Má v sobě všechno, co potřebuje,
takže nemusíš řešit Python ani žádné další prostředí. Stačí mít nainstalovaný **git**.

## Debian, Ubuntu, Linux Mint, Pop!_OS…

```sh
wget https://github.com/Luquas95/repo-doctor/releases/latest/download/repo-doctor_amd64.deb
sudo apt install ./repo-doctor_amd64.deb
```

## Fedora, RHEL, Rocky, Alma…

```sh
sudo dnf install https://github.com/Luquas95/repo-doctor/releases/latest/download/repo-doctor.x86_64.rpm
```

## Arch Linux

Balíček `repo-doctor-bin` z AUR, např. `yay -S repo-doctor-bin`. Bez AUR helperu stáhni
`PKGBUILD` z [posledního vydání](https://github.com/Luquas95/repo-doctor/releases/latest)
a v jeho složce spusť `makepkg -si`.

## Ostatní distribuce

```sh
wget https://github.com/Luquas95/repo-doctor/releases/latest/download/repo-doctor-linux-x86_64.tar.gz
tar xzf repo-doctor-linux-x86_64.tar.gz && ./repo-doctor/install.sh
```

Aplikace se nainstaluje do `~/.local/lib/repo-doctor` a příkaz `repo-doctor` do `~/.local/bin`,
bez roota. Pokud ho shell nenajde, přidej `~/.local/bin` do `PATH`.

## Ověření

```sh
repo-doctor --version
repo-doctor checks          # seznam všech kontrol
```

Pak pokračuj kapitolou [[První spuštění|Prvni-spusteni]].

## Volitelné nástroje

Bez nich všechno funguje, jen se příslušná funkce vypne:

| nástroj | k čemu |
|---|---|
| `gitleaks` | rychlejší a přesnější sken tajemství |
| `wl-clipboard` | kopírování cesty do schránky (Wayland) |
| `xdg-utils` | otevření repa na webu |
| `libnotify` (`notify-send`) | upozornění plánovaného skenu na ploše |
| klíčenka Secret Service (GNOME Keyring, KWallet) | bezpečné uložení tokenů hostingů |

Co chybí, ukáže `repo-doctor tools` nebo **Nastavení › Volitelné nástroje** v aplikaci.
Tlačítko **Nainstalovat chybějící** (nebo `repo-doctor tools --install`) je po potvrzení
doinstaluje:

- Systémové balíčky nainstaluje správce balíčků tvé distribuce (`apt-get`, `dnf`, `pacman`,
  `zypper`). Aplikace se na chvíli pozastaví a příkaz poběží viditelně v terminálu přes
  `sudo`, heslo zadáš jako obvykle.
- `gitleaks`, který Debian 12 ani Ubuntu 22.04 v repozitářích nemají, se stáhne
  z oficiálního vydání do `~/.local/share/repo-doctor/tools` a ověří se proti kontrolnímu
  součtu zapsanému přímo v repo-doctoru.
- Klíčenku aplikace neinstaluje, protože musí běžet v přihlášené relaci. Bez ní můžeš tokeny
  předávat přes proměnnou prostředí nebo příkaz (viz [[Složky a hostingy|Slozky-a-hostingy]]).

![Volitelné nástroje v Nastavení](images/nastroje.png)

## Aktualizace

- **.deb / .rpm:** balíček při instalaci přidá podepsaný repozitář repo-doctoru. Nové verze
  pak přijdou **s běžnou aktualizací systému** (`sudo apt update && sudo apt upgrade`,
  `sudo dnf upgrade` nebo grafické Aktualizace softwaru).
- **AUR:** s aktualizací přes AUR helper (`yay -Syu`).
- **Tarball:** `repo-doctor update` stáhne nové vydání, ověří jeho podpis a kontrolní součet
  a teprve pak starou verzi vymění. Potřebuje `gpg`.

Aplikace jednou denně zjistí, jestli vyšla nová verze, a upozorní tě. Vypneš to v konfiguraci
`[updates] check = false`, v offline režimu se nekontroluje vůbec. Ručně: `repo-doctor update --check`.

## Odinstalace

```sh
sudo apt remove repo-doctor          # Debian/Ubuntu (odebere i repozitář repo-doctoru)
sudo dnf remove repo-doctor          # Fedora
sudo pacman -R repo-doctor-bin       # Arch
rm -rf ~/.local/lib/repo-doctor ~/.local/bin/repo-doctor   # tarball
```

Před odinstalací vypni případný plánovaný sken (`repo-doctor schedule remove`). Konfigurace,
cache a historie zůstanou v `~/.config/repo-doctor`, `~/.cache/repo-doctor`
a `~/.local/share/repo-doctor`. Smaž je ručně, pokud je nechceš. Tokeny uložené v klíčence
odeber v jejím správci.
