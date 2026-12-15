## Složky (`1`)

Seznam sledovaných složek s repozitáři, uložený v `~/.config/repo-doctor/config.toml`.

![Složky](images/slozky.png)

| klávesa | akce |
|---|---|
| `n` | přidat složku (s našeptáváním a kontrolou, že cesta existuje) |
| `e` | upravit hloubku prohledávání a vylučující vzory (např. `**/archiv/**`) |
| `Space` | dočasně vypnout / zapnout |
| `d` | odebrat |
| `R` | sken |

Jak se repa hledají:

- složka se prochází do nastavené hloubky a přeskakují se `node_modules`, `.venv`, `target`,
  `dist` a podobné,
- do vnořených repozitářů se nevstupuje (submoduly patří k rodiči),
- symlinky se nenásledují, pokud to u složky nepovolíš (`follow_symlinks = true`),
- stejné repo dostupné dvěma cestami se započítá jednou.

## Hostingy (`2`)

Připojení ke GitHubu, Gitea, Forgejo nebo GitLabu je volitelné. Sken, karta repa a reporty z hostingu
jen **čtou**, takže stačí token jen pro čtení. Díky němu repo-doctor zjistí, jestli je repo
veřejné, jestli selhává CI, otevřené bezpečnostní alerty, neaktivní PR a další
([[kontroly typu Hosting|Kontroly]]). Jediné, co na hostingu něco zapíše (PR/MR a merge), je
[[Odeslání oprav|Odeslání-oprav]] po tvém potvrzení.

![Hostingy](images/hostingy.png)

| klávesa | akce |
|---|---|
| `n` | přidat hosting |
| `e` | upravit |
| `T` | otestovat připojení (ověří token a ukáže, kolik repozitářů účet vidí) |
| `d` | odebrat |

![Přidání hostingu](images/hosting-formular.png)

### Tokeny

Token se v aplikaci nikdy nezobrazí a **nikdy se neukládá do `config.toml`**. Zdroj tokenu je
jeden z těchto:

| zdroj | konfigurace |
|---|---|
| systémová klíčenka (Secret Service), doporučeno | `token_source = "keyring"` |
| proměnná prostředí | `token_env = "FORGEJO_TOKEN"` |
| příkaz (výstup se nikam neloguje) | `token_cmd = "pass show git/forgejo"` |

Pro skenování stačí tokeny **jen pro čtení**:

| hosting | minimální token (čtení) |
|---|---|
| GitHub | fine-grained token, read-only: *Metadata*, *Contents*, *Actions*, *Commit statuses*, *Dependabot alerts*, *Secret scanning alerts*, *Code scanning alerts* |
| Gitea / Forgejo | scopes `read:repository`, `read:user`, `read:issue` |
| GitLab | `read_api` (+ `read_repository` pro HTTPS klon) |

**Stav CI na GitHubu:** fine-grained token rozhraní check-runs nepřečte nikdy (GitHub ho dovolí jen GitHub Apps). repo-doctor proto stav CI u PR čte z běhů Actions (oprávnění *Actions*) a z commit statusů jiných CI služeb (*Commit statuses*). Bez práva *Actions* zůstane stav CI neznámý a [[Odeslání oprav|Odeslání-oprav]] merge nenabídne – `repo-doctor forges test` na to upozorní.

Chceš-li přes [[Odeslání oprav|Odeslání-oprav]] otevírat PR/MR a mergovat, token potřebuje navíc
právo zápisu (GitHub *Contents* + *Pull requests* read & write, Gitea/Forgejo `write:repository`
a `write:issue`, GitLab `api`). Samotný push jde přes tvůj SSH klíč nebo credential helper, ne
přes tyto tokeny. `repo-doctor forges test` varuje před zbytečně širokým oprávněním.

### Self-hosted Forgejo / Gitea (např. za Tailscale)

```toml
[[forges]]
name = "domaci-forgejo"
type = "forgejo"
url = "https://git.tailnet-name.ts.net:3000"
user = "ja"
token_cmd = "pass show git/forgejo"
ca_bundle = "~/.local/share/certs/homelab-ca.pem"   # pro self-signed certifikát
clone_protocol = "ssh"
```

- **Self-signed certifikát:** použij `ca_bundle`. Vypnutí ověřování (`verify_tls = false`)
  jde nastavit, ale aplikace před ním varuje.
- **Server jen na `http://`** (šifrování zajišťuje VPN): repo-doctor `http` ve výchozím stavu
  odmítne. Host musíš povolit výslovně v `allow_http_hosts` (hostname, `*.domena`, IP nebo
  síť CIDR, bez portu), viz [[Konfigurace|Konfigurace]]. Hosting s takovým hostem je na
  obrazovce Hostingy označený „nešifrované spojení, povoleno v allow_http_hosts“. Povolení
  nabídne průvodce prvním spuštěním i dialogy *Přidat hosting* a *Upravit hosting* přímo na místě
  (s vysvětlením rizika), nebo ho zapíšeš v **Nastavení** (`4`) do pole *Hosty s povoleným
  nešifrovaným http*. Repo si `http` samo povolit nemůže (`.repo-doctor.toml` tuto volbu nezná).
- SSH remoty (`ssh://git@host:2222/…`) se k hostingu přiřadí podle hostname (SSH port se
  může lišit od webového). Fungují i aliasy z `~/.ssh/config`. SSH příkaz se bere z
  `GIT_SSH_COMMAND`, jinak z globálního `core.sshCommand`.
- Když je hosting nedostupný (třeba vypnutý Tailscale), nic se nezablokuje. Kontroly
  hostingu se jen označí jako nedostupné.

## Vzdálená repa (`3`)

Repozitáře na připojených hostinzích, které **nemáš naklonované** lokálně. `v` přepne na
opačný pohled: lokální repa bez remote nebo s remotem, který hosting nezná.

![Vzdálená repa](images/vzdalena-repa.png)

`c` vybrané repo **naklonuje** po potvrzení do zvolené složky. Existující složku nikdy
nepřepíše. `Ctrl+R` načte seznam znovu.
