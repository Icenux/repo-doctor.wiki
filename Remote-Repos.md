# Remote Repos

The **Remote repos** screen (key `3`) compares your hosts with your disk. It has two views:

- **on hosting without a local clone** – repos your host token sees that have no local clone; you can clone them here;
- **local without a (known) remote** – local repos with no backup on a host, or with a remote the host doesn't know.

`v` switches between the views and `ctrl+r` reloads the lists from the hosts. The screen needs a connected host (see [Folders and Hosts](Folders-and-Hosts#hosts)).

## Clone a repo from the host

![Remote repos screen listing nekdo/notes on forgejo, a private repository without a local clone](images/remote-repos.png)

1. Press `3`. The title is `remote repos · on hosting without a local clone` and the first line says `1 repository without a local clone · c clones the selected one · v switches the view`. The table has the columns **hosting**, **repository**, **visibility**, **status** and **description**; with the sample data it lists `forgejo  nekdo/notes  ○ private  Notes that exist only on the host.`
2. Select the repo and press `c`. The **Clone nekdo/notes** dialog opens:

   ![Upper part of the Clone dialog with the target watched folder ~/projekty and the folder name notes](images/clone-dialog.png)

   | Field | Meaning |
   |---|---|
   | Target watched folder | one of your [watched folders](Folders-and-Hosts#folders), here `~/projekty` |
   | Folder name | the name of the new folder, by default the repo name |

   Below the fields you see the exact command, e.g. `git clone https://git.example.ts.net/nekdo/notes.git → ~/projekty/notes` (the dialog shows the full path of your home folder instead of `~`). The protocol (SSH or HTTPS) comes from the host's **Clone protocol**.
3. Press `Tab` three times to reach **Clone** and press `Enter`. The status line shows `Cloned into ~/projekty/notes. R starts a scan.` and the list says `All repos from hostings have a local clone. ✓`
4. Press `0` and `R`. `notes` is now a normal local repo instead of `hosting only`.

Cloning never overwrites an existing folder. The clone uses your SSH key or git credential helper; the host token is never handed to git.

## Local repos without a remote

1. On the Remote repos screen press `v`. The title changes to `remote repos · local without a (known) remote`.
2. The table lists **repository**, **path**, **problem** and **git**. With the sample data: `api` and `website`, both `no remote`. Their commits exist only on this disk.

![Remote repos in the local only view listing api and website without a remote](images/remote-local.png)

## Related

- [Folders and Hosts](Folders-and-Hosts#repos-that-exist-only-on-the-host) – how repos that exist only on the host are scanned
- [Keyboard Shortcuts](Keyboard-Shortcuts#remote-repos)
