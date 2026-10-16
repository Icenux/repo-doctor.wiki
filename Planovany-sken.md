# Plánovaný sken a upozornění

repo-doctor může repozitáře kontrolovat sám na pozadí a upozornit tě, když se objeví
něco nového.

## Zapnutí

V aplikaci: **Nastavení** (`7`) › **Plánovaný sken**, zvol týdně nebo denně a čas
a stiskni **Zapnout**. Z příkazové řádky:

```sh
repo-doctor schedule install --interval weekly --time 08:00
repo-doctor schedule status
repo-doctor schedule test       # pošle zkušební upozornění
repo-doctor schedule remove
```

Vznikne **uživatelský** systemd timer (`~/.config/systemd/user/repo-doctor.timer`), nic se
neinstaluje jako root. Zmeškaný běh (např. při uspaném notebooku) se dožene po probuzení.
Bez systemd příkaz vypíše řádek, který si vložíš do `crontab -e`.

## Na co upozorní

**Jen na změny** proti minulému skenu, aby upozornění neotravovala:

- nové nálezy ▲ HIGH,
- repo, které je nově veřejné a obsahuje citlivý obsah,
- nové zranitelné závislosti.

Upozornění obsahuje jen názvy rep a počty, nikdy tajemství ani cesty k souborům. Výsledek
posledního plánovaného běhu je vidět i v horním panelu aplikace.

## Kanály

```toml
[notify]
desktop = true                          # upozornění na ploše (notify-send)
ntfy_url = "https://ntfy.sh/moje-tema"  # push na mobil přes ntfy
email = "ja@example.com"                # e-mail přes lokální sendmail

[schedule]
fetch = false                           # true = nejdřív stáhnout novinky z remotů
```

Pro ntfy s přístupovým tokenem nastav `token_source` (`env`, `cmd` nebo `keyring`), stejně
jako u hostingů.
