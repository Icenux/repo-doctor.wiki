# Složky, hostingy a vzdálená repa

## Složky (`4`)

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

## Hostingy (`5`)

Připojení ke GitHubu, Gitea, Forgejo nebo GitLabu je volitelné a **jen pro čtení**:
repo-doctor na hostingu nic nemění. Díky němu ale zjistí, jestli je repo veřejné, jestli
selhává CI, otevřené bezpečnostní alerty, neaktivní PR a další ([[kontroly typu Hosting|Kontroly]]).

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

Stačí tokeny **jen pro čtení**:

| hosting | minimální token |
|---|---|
| GitHub | fine-grained token, read-only: *Metadata*, *Contents*, *Actions*, *Dependabot alerts*, *Secret scanning alerts* |
| Gitea / Forgejo | scopes `read:repository`, `read:user`, `read:issue` |
| GitLab | `read_api` (+ `read_repository` pro HTTPS klon) |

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
  síť CIDR, bez portu), viz [[Konfigurace|Konfigurace]].
- SSH remoty (`ssh://git@host:2222/…`) se k hostingu přiřadí podle hostname. Fungují
  i aliasy z `~/.ssh/config`.
- Když je hosting nedostupný (třeba vypnutý Tailscale), nic se nezablokuje. Kontroly
  hostingu se jen označí jako nedostupné.

## Vzdálená repa (`6`)

Repozitáře na připojených hostinzích, které **nemáš naklonované** lokálně. `v` přepne na
opačný pohled: lokální repa bez remote nebo s remotem, který hosting nezná.

![Vzdálená repa](images/vzdalena-repa.png)

`c` vybrané repo **naklonuje** po potvrzení do zvolené složky. Existující složku nikdy
nepřepíše. `Ctrl+R` načte seznam znovu.
