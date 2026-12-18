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

The first command makes sure `git` is installed. The second one asks GitHub for the tag of the latest release (for example `0.4.9`, tags have no `v`). `pacman -U` installs the package `repo-doctor`; `--noconfirm` answers its question `Proceed with installation? [Y/n]` for you (leave it out to answer `Y` yourself).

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
repo-doctor 0.4.9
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
- **.deb / .rpm:** the package adds a signed package repository, so new versions arrive with the regular system update.
- **Tarball:** `repo-doctor update` replaces the application with a newer release after checking its signature (it needs `gpg`).

`repo-doctor update --check` checks by hand whether a newer release exists and changes nothing. With the sample data of [Getting Started](Getting-Started) you can try two cases:

| Situation | Command | Output | Exit code |
|---|---|---|---|
| you have the newest release | `repo-doctor update --check` | `✓ You have the latest version 0.4.9.` | `0` |
| GitHub cannot be reached | `HTTPS_PROXY=http://127.0.0.1:9 repo-doctor update --check` | `GitHub Releases are not available: ConnectError` | `2` |

When a newer release exists, the same command (and, once a day, the TUI) names it and says how to update your kind of installation; this needs a newer release than the one you have, so the sample data cannot show it.

Turn the check off with `[updates] check = false` (see [Configuration](Configuration)); in offline mode no check is made.

## Uninstallation

```sh
sudo pacman -R repo-doctor          # Arch (repo-doctor-bin if you built it from the PKGBUILD)
sudo apt remove repo-doctor         # Debian/Ubuntu
sudo dnf remove repo-doctor         # Fedora
rm -rf ~/.local/lib/repo-doctor ~/.local/bin/repo-doctor   # tarball
```

Before uninstalling, turn off a scheduled scan with `repo-doctor schedule remove`. Configuration, cache and history stay in `~/.config/repo-doctor`, `~/.cache/repo-doctor` and `~/.local/share/repo-doctor` (or under `XDG_CONFIG_HOME`, `XDG_CACHE_HOME` and `XDG_DATA_HOME`). Delete them by hand if you don't want them. Remove tokens stored in the keyring in the keyring's own manager.
