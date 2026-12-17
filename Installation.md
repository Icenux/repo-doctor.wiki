# Installation

repo-doctor is a standalone application for Linux (x86_64). It bundles everything it needs, so you don't install Python or any other runtime. The only requirement is **git**. Fixes need nothing else either: repo-doctor rewrites `uv.lock` and `package-lock.json` itself, without `uv` or `npm`.

## Requirements

- Linux x86_64
- `git`
- a terminal at least 80 columns wide (the layout is designed for about 150 columns, see [Basic Usage](Basic-Usage#narrow-terminals))

## Arch Linux

There is no AUR package. Every release carries a ready-made pacman package. These commands download the package of the latest release and install it:

```sh
sudo pacman -S --needed git
ver=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/Icenux/repo-doctor/releases/latest | sed 's#.*/##')
curl -fLO "https://github.com/Icenux/repo-doctor/releases/download/$ver/repo-doctor-$ver-1-x86_64.pkg.tar.zst"
sudo pacman -U --noconfirm "./repo-doctor-$ver-1-x86_64.pkg.tar.zst"
```

The first command makes sure `git` is installed. The second one asks GitHub for the tag of the latest release (for example `0.4.11`, tags have no `v`). `pacman -U` installs the package `repo-doctor`; `--noconfirm` answers its question `Proceed with installation? [Y/n]` for you (leave it out to answer `Y` yourself).

To build the package yourself instead, every release also carries a `PKGBUILD`:

```sh
sudo pacman -S --needed git base-devel
mkdir -p ~/repo-doctor-pkg && cd ~/repo-doctor-pkg
curl -fLO https://github.com/Icenux/repo-doctor/releases/latest/download/PKGBUILD
makepkg -si --noconfirm
```

`makepkg` downloads the release tarball, checks its SHA-256 and installs the package `repo-doctor-bin`.

## Debian, Ubuntu, Linux Mint, Pop!_OS

```sh
wget https://github.com/Icenux/repo-doctor/releases/latest/download/repo-doctor_amd64.deb
sudo apt install ./repo-doctor_amd64.deb
```

## Fedora, RHEL, Rocky, Alma

```sh
sudo dnf install https://github.com/Icenux/repo-doctor/releases/latest/download/repo-doctor.x86_64.rpm
```

## Other distributions (tarball)

```sh
wget https://github.com/Icenux/repo-doctor/releases/latest/download/repo-doctor-linux-x86_64.tar.gz
tar xzf repo-doctor-linux-x86_64.tar.gz && ./repo-doctor/install.sh
```

The application goes to `~/.local/lib/repo-doctor` and the `repo-doctor` command to `~/.local/bin` (no root needed). If your shell can't find the command, add `~/.local/bin` to `PATH`.

## Verify the installation

```sh
repo-doctor --version
```

prints the version, for example:

```
repo-doctor 0.4.11
```

`repo-doctor checks` lists all available checks (see [Checks](Checks)). Then continue with [Getting Started](Getting-Started).

## Optional tools

Everything works without them; the related feature is simply turned off. See [Tools](Tools) for how to install them from repo-doctor.

| Tool | Purpose |
|---|---|
| `gitleaks` | faster and more accurate secret scan |
| `wl-clipboard` | copying a path to the clipboard (Wayland) |
| `xdg-utils` | opening the repo or PR on the web |
| `libnotify` (`notify-send`) | desktop notification from the [scheduled scan](Scheduled-Scan-and-Notifications) |
| Secret Service keyring (GNOME Keyring, KWallet) | storing host tokens; it must be running in your login session |

## Updates

- **Arch Linux:** download and install the package of the new release the same way (`sudo pacman -U`). With the `PKGBUILD`, download the new `PKGBUILD` and run `makepkg -si --noconfirm` again.
- **.deb / .rpm:** on installation the package adds a signed package repository, so new versions arrive with the regular system update (`sudo apt update && sudo apt upgrade`, `sudo dnf upgrade`).
- **Tarball:** `repo-doctor update` downloads the new release, verifies its signature and checksum with a key built into the application and only then replaces the old version. It needs `gpg`.

Once a day the TUI checks whether a new version exists and tells you. `repo-doctor update --check` checks by hand. Without access to GitHub it prints `GitHub Releases are not available: …` and exits with code `2`; nothing changes. Turn the check off with `[updates] check = false` (see [Configuration](Configuration)); in offline mode no check is made.

## Uninstallation

```sh
sudo pacman -R repo-doctor          # Arch (repo-doctor-bin if you built it from the PKGBUILD)
sudo apt remove repo-doctor         # Debian/Ubuntu
sudo dnf remove repo-doctor         # Fedora
rm -rf ~/.local/lib/repo-doctor ~/.local/bin/repo-doctor   # tarball
```

Before uninstalling, turn off a scheduled scan with `repo-doctor schedule remove`. Configuration, cache and history stay in `~/.config/repo-doctor`, `~/.cache/repo-doctor` and `~/.local/share/repo-doctor` (or under `XDG_CONFIG_HOME`, `XDG_CACHE_HOME` and `XDG_DATA_HOME`). Delete them by hand if you don't want them. Remove tokens stored in the keyring in the keyring's own manager.
