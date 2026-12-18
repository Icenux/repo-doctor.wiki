# repo-doctor

repo-doctor is a terminal application (TUI) for auditing and maintaining your local git repositories. It walks the folders with your repositories, optionally connects to their git hosts (GitHub, Gitea, Forgejo, GitLab) and finds security and hygiene problems: secrets in history, vulnerable dependencies, a missing `.gitignore`, risky CI and more. It can then **safely** prepare fixes as commits on a new branch and, only when you ask, push the branch, open a PR/MR and merge it after green CI.

![Overview screen with five repositories sorted by score, the Running and waiting block on the left and a preview of the selected repo at the bottom](images/overview.png)

It only reads by default. Anything that changes files, repositories or a host shows a preview first and waits for your confirmation, and the default button in every confirmation is **Cancel**. It works fully offline and needs nothing but `git`.

## Pages in reading order

1. [Installation](Installation): install on Arch Linux, Debian/Ubuntu, Fedora or from a tarball, then verify, update and uninstall.
2. [Getting Started](Getting-Started): first run, the wizard and your first scan with sample data.
3. [Basic Usage](Basic-Usage): the screen layout, the overview (triage), moving around, searching and filtering.
4. [Repo Card](Repo-Card): findings of one repository, the diagnosis and confidence of every finding, hiding a finding and checking whether a leaked token still works.
5. [Treatment](Treatment): fixing findings on a new branch.
6. [Publishing Fixes](Publishing-Fixes): push, PR/MR, CI, merge and sync of the fix branch.
7. [Folders and Hosts](Folders-and-Hosts): which folders are scanned and how to connect a git host.
8. [Remote Repos](Remote-Repos): repositories that exist only on the host, and cloning them.
9. [Cleanup and Sync](Cleanup-and-Sync): freeing disk space and catching up with the remote by fast-forward.
10. [Export and Reports](Export-and-Reports): Markdown, JSON, HTML and SBOM reports.
11. [Settings](Settings): the Settings screen.
12. [Tools](Tools): optional helper programs such as `gitleaks`.
13. [Scheduled Scan and Notifications](Scheduled-Scan-and-Notifications): a regular scan in the background.
14. [MCP Server](MCP-Server): read-only access for AI assistants.
15. [Checks](Checks): every check repo-doctor runs.
16. [Configuration](Configuration): every key of `config.toml` and the environment variables.
17. [Keyboard Shortcuts](Keyboard-Shortcuts): all keys by screen.
18. [Command Line](Command-Line): every command and option, exit codes and use in CI.
19. [Security](Security): what repo-doctor never does, and how secrets and tokens are handled.
20. [FAQ](FAQ): common problems and their solutions.
