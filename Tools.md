# Tools

repo-doctor works without any other program than `git`. Optional tools add features: a faster secret scan, copying to the clipboard, opening the web, desktop notifications. The **Tools** screen (key `8`) shows their state and installs the missing ones.

![Tools screen listing gitleaks, wl-clipboard, xdg-utils and libnotify as installed from the system, and the keyring as not running](images/tools.png)

## The screen

Press `8`. The table has the columns **tool**, **purpose**, **source** and **path**:

| Tool | Purpose | Without it |
|---|---|---|
| `gitleaks` | faster and more accurate secret scan | the built-in secret rules are used |
| `wl-clipboard` | copying the path to the clipboard (Wayland) | `y` on the repo card can't copy |
| `xdg-utils` | opening the repo on the web | `w` can't open the browser |
| `libnotify` | desktop notifications of the scheduled scan | no desktop notification |

`✓` means the tool is available; the **source** is `system` (from your distribution) or, for a binary downloaded by repo-doctor, `downloaded` with its version. `✗` marks a missing tool.

The last line is the **keyring** (Secret Service, e.g. GNOME Keyring or KWallet), used to store host tokens. repo-doctor does not install it; it must run in your login session. Without it, tokens come from an environment variable, a command or a file (see [Folders and Hosts](Folders-and-Hosts#where-the-token-comes-from)).

## Install a missing tool

1. Select the tool and press `i` (**install selected**), or press `I` (**install all**).
2. The **Install tools** dialog lists what will be installed and how; **Cancel** is selected and `Esc` (or **Cancel**) installs nothing. You can open it and cancel it with the sample data, see [See the install dialog when everything is installed](#see-the-install-dialog-when-everything-is-installed).

**Install** (select it with `Tab`, then `Enter`) runs your package manager through `sudo` in the terminal, or downloads `gitleaks` and keeps it only if its SHA-256 matches the one pinned in repo-doctor; for a downloaded tool `u` updates it and `d` deletes it. This changes your system, so the sample data stops at the dialog.

When there is nothing to do, no dialog opens and the status line says why:

| Key | Situation | Message |
|---|---|---|
| `i` | the selected tool is installed | `gitleaks is already installed.` |
| `I` | all tools are installed | `All optional tools are installed.` |
| `u` | nothing downloaded is outdated | `Downloaded tools are up to date. System ones are updated by the package manager.` |
| `d` | the selected tool comes from the system | `gitleaks comes from the system – uninstall it with the package manager.` |

### See the install dialog when everything is installed

The dialog opens only for a missing tool. To see it without uninstalling anything, start repo-doctor with a `PATH` in which `gitleaks` is missing:

```sh
mkdir ~/nogl && for b in /usr/bin/*; do [ "${b##*/}" = gitleaks ] || ln -s "$b" ~/nogl/; done
PATH="$HOME/nogl:$HOME/.local/bin" repo-doctor
```

On the Tools screen (`8`) `gitleaks` is now `✗` with source `missing`. Select it and press `i`: the **Install tools** dialog says what would happen, for example `Downloads gitleaks 8.30.1 from GitHub to ~/.local/share/repo-doctor/tools (verifies the SHA-256 pinned in repo-doctor)` (with the full path of your home folder) or, on a distribution that ships it, the package manager command. Press `Esc` (or **Cancel**): nothing is installed. Quit with `Ctrl+Q` and remove the folder with `rm -rf ~/nogl`. `PATH="$HOME/nogl:$HOME/.local/bin" repo-doctor tools` prints `✗ gitleaks      faster and more accurate secret scan` and `Install the missing tools with: repo-doctor tools --install`.

## From the command line

```sh
repo-doctor tools
```

prints the same state, for example:

```
✓ gitleaks      faster and more accurate secret scan  [system] /usr/bin/gitleaks
✓ wl-clipboard  copying the path to the clipboard (Wayland)  [system] /usr/bin/wl-copy
✓ xdg-utils     opening the repo on the web  [system] /usr/bin/xdg-open
✓ libnotify     desktop notifications of the scheduled scan  [system] /usr/bin/notify-send
✗ keyring       no keyring (Secret Service) is running – tokens go through env or cmd
```

`repo-doctor tools --install` installs the missing tools after confirmation (`-y` / `--yes` skips it), `--update` updates downloaded ones and `--remove gitleaks` deletes a downloaded one. See [Command Line](Command-Line#tools).

## Related

- [Installation](Installation#optional-tools)
- [Keyboard Shortcuts](Keyboard-Shortcuts#tools)
