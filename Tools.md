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
2. A dialog lists what will be installed and how. Select the confirm button with `Tab` and press `Enter`.
   - System packages are installed with your distribution's package manager (`apt-get`, `dnf`, `pacman`, `zypper`). The TUI pauses and the command runs visibly in the terminal through `sudo`, so you type your password there. repo-doctor never gets root by itself.
   - `gitleaks`, where the distribution doesn't ship it (Debian 12, Ubuntu 22.04): the official binary is downloaded to `~/.local/share/repo-doctor/tools` and checked against the SHA-256 recorded in repo-doctor.
3. The table shows the tool with `✓`.

`u` updates a downloaded binary to the version pinned in repo-doctor and `d` deletes it. System packages are updated and removed with the package manager.

When there is nothing to do, no dialog opens and the status line says why:

| Key | Situation | Message |
|---|---|---|
| `i` | the selected tool is installed | `gitleaks is already installed.` |
| `I` | all tools are installed | `All optional tools are installed.` |
| `u` | nothing downloaded is outdated | `Downloaded tools are up to date. System ones are updated by the package manager.` |
| `d` | the selected tool comes from the system | `gitleaks comes from the system – uninstall it with the package manager.` |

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
