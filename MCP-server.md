`repo-doctor mcp` spustí [MCP](https://modelcontextprotocol.io) server (přes stdio). AI
asistent, např. Claude, se pak může ptát na stav tvých repozitářů: „která repa mají
tajemství v historii?“, „co je špatně s projektem X?“. Ve výchozím stavu je server **jen pro
čtení**.

## Připojení

Klient `repo-doctor mcp` spouští sám. Hotové připojení ti zkopíruje tlačítko v **Nastavení** (`4`)
v sekci *MCP server pro AI asistenty*, nebo ručně.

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

## Nastavení: co smí asistent

Nastavuje se v aplikaci (**Nastavení › MCP server pro AI asistenty**) nebo v `[mcp]` v `config.toml`.
Změna platí od příštího spuštění serveru, takže v klientu ho restartuj.

![MCP server v Nastavení](images/nastaveni-mcp.png)

| volba | výchozí | význam |
|---|---|---|
| `network` | `false` | `true` = sken přes MCP smí i síťové kontroly (OSV, hostingy) |
| `restrict_to_roots` | `true` | nástroje vidí a skenují jen repa ve sledovaných složkách. `false` = i jiná repa podle cesty |
| `writes` | `[]` | které zápisové nástroje se zapnou (viz níže) |

## Zápisy (vypnuté ve výchozím stavu)

Každý zápis se zapíná zvlášť v `[mcp] writes`. Nástroj, jehož zápis je vypnutý, se vůbec
neregistruje, takže ho klient ani nevidí. Bez `confirm=true` vrací každý zápisový nástroj jen
**náhled** (diff nebo plán). Zápis se nikdy nedotkne repozitářů mimo sledované složky, nikdy
nepoužije force, nikdy nemerguje a nesahá na necommitnutou práci.

| `writes` | nástroj | co udělá |
|---|---|---|
| `fix_branch` | `fix_branch` | aplikuje opravy do nové větve `repo-doctor/fixes-<datum>` (jako léčba v aplikaci), nic se nepushne |
| `allowlist` | `allowlist_add` | skryje jeden nález (ne bezpečnostní) zápisem do allowlistu v `config.toml`, repo se nemění. Bezpečnostní nálezy (tajemství) jde do allowlistu přidat jen v aplikaci |
| `sync` | `sync_ff` | dožene čisté repo pozadu na to, co už je stažené (`git merge --ff-only`) |
| `publish` | `publish_fix` | pošle opravnou větev (po kontrole tajemství) a otevře PR/MR. Používá síť a token hostingu, nikdy nemerguje |

## Bezpečnost

- Server je ve výchozím stavu **jen pro čtení**: nic neopravuje, nefetchuje ani neklonuje.
- Ve výchozím stavu **nepoužívá síť** (sken je offline), viz `network`.
- Vidí jen repa ve sledovaných složkách (`restrict_to_roots`).
- Tajemství a e-maily jsou maskované stejně jako v reportech a nejde to vypnout.
