# MCP server pro AI asistenty

`repo-doctor mcp` spustí [MCP](https://modelcontextprotocol.io) server (přes stdio). AI
asistent, např. Claude, se pak může ptát na stav tvých repozitářů: „která repa mají
tajemství v historii?“, „co je špatně s projektem X?“.

## Připojení

Claude Code:

```sh
claude mcp add repo-doctor -- repo-doctor mcp
```

Claude Desktop (`claude_desktop_config.json`):

```json
{ "mcpServers": { "repo-doctor": { "command": "repo-doctor", "args": ["mcp"] } } }
```

## Co server umí

| nástroj | k čemu |
|---|---|
| `list_repos` | seznam rep, filtr podle složky, stavu a skóre |
| `repo_status` | stav jednoho repa |
| `repo_findings` | nálezy repa |
| `search_findings` | hledání v nálezech napříč repy |
| `last_scan_summary` | souhrn posledního skenu |
| `scan` | offline sken všech rep nebo jednoho (s časovým limitem) |
| `explain_check` | popis kontroly |

Výstupy jsou strukturované a stránkované (`offset`, `limit` ≤ 100).

## Bezpečnost

- Server je **jen pro čtení**: nic neopravuje, nefetchuje ani neklonuje.
- Ve výchozím stavu **nepoužívá síť** (sken je offline). Síťové kontroly povolíš v konfiguraci
  `[mcp] network = true`.
- Tajemství a e-maily jsou maskované stejně jako v reportech.
