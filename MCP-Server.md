# MCP Server

`repo-doctor mcp` starts an [MCP](https://modelcontextprotocol.io) server over stdio, so that an AI assistant such as Claude Code or Claude Desktop can ask about the state of your repositories.

By default the server is **read-only**: it fixes, fetches and clones nothing and doesn't use the network (its scan is offline). It only sees repositories under your [watched folders](Folders-and-Hosts#folders). Secrets and e-mail addresses are masked the same way as in reports, and this can't be turned off.

## Connect an assistant

The client starts `repo-doctor mcp` by itself; you only register it.

Claude Code:

```sh
claude mcp add repo-doctor -- repo-doctor mcp
```

Claude Desktop (`claude_desktop_config.json`):

```json
{ "mcpServers": { "repo-doctor": { "command": "repo-doctor", "args": ["mcp"] } } }
```

In the TUI, **Settings** (key `4`) → **MCP server for AI assistants** has the buttons **Copy command for Claude Code** and **Copy JSON for Claude Desktop**, which copy exactly these texts to the clipboard (needs `wl-clipboard`, see [Tools](Tools)).

## What it may do

Set in **Settings → MCP server for AI assistants** or in `[mcp]` (see [Configuration](Configuration)). A change applies the next time the client starts the server.

| Setting | Values | Config key |
|---|---|---|
| network | `offline only (default)`, `network checks too (OSV, hosts)` | `[mcp] network = false` |
| scope | `only repos in watched folders (default)`, `other repos by path too` | `[mcp] restrict_to_roots = true` |
| writes | none by default | `[mcp] writes = []` |

## Tools

| Tool | What it returns |
|---|---|
| `last_scan_summary` | a summary of the last scan (start here) |
| `list_repos` | repositories, filtered by folder, state and score |
| `repo_status` | the state of one repo |
| `repo_findings` | findings of one repo |
| `search_findings` | findings across all repos (by check, severity…) |
| `scan` | an offline scan of all repos or one, with a time limit |
| `explain_check` | the explanation and manual steps of a check |

Outputs are structured and paginated (`offset`, `limit` up to 100). Every finding has its `severity` and its `confidence` (`certain`, `likely` or `guess`, see [Repo Card](Repo-Card#confidence)); snippets are always masked. The MCP server never checks whether a token still works; that is only possible in the app (`t` on the repo card) or with `repo-doctor verify-token`.

## Writes (off by default)

Each write is enabled separately in `[mcp] writes`. A tool whose write is disabled isn't registered at all, so the client doesn't even see it. Without `confirm=true` every write tool only returns a preview (diff or plan). Writes never touch repositories outside the watched folders, never force-push, never merge and never touch uncommitted work.

| `writes` value | Tool | What it does |
|---|---|---|
| `fix_branch` | `fix_branch` | applies fixes on a new `repo-doctor/fixes-<date>` branch, like the [Treatment](Treatment); nothing is pushed |
| `allowlist` | `allowlist_add` | hides one finding that is not in the Security category in the allowlist of `config.toml` (with a reason, without a `kind`); security findings, secrets included, can be hidden only in the app, so that an agent cannot silence the pre-push check and then publish |
| `sync` | `sync_ff` | fast-forwards a clean repo that is behind to what is already fetched (`git merge --ff-only`) |
| `publish` | `publish_fix` | pushes the fix branch (after the secret check) and opens a PR/MR; uses the network and the host token; never merges |

## Related

- [Security](Security)
- [Command Line](Command-Line#mcp)
