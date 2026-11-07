## Úklid místa (`6`)

Staré projekty často obsahují desítky GB složek, které jde kdykoli znovu vytvořit:
`node_modules`, `.venv`, `target`, `dist`, `build`… Obrazovka Úklid je najde a uvolní místo.

![Úklid místa](images/uklid.png)

- Nabízí **jen složky ignorované gitem**. Nic sledovaného ani necommitnutého se nesmaže.
- **Předvybraná** jsou jen repa neaktivní 60+ dní (`[cleanup] inactive_days`). Aktivní
  projekty si můžeš vybrat ručně.
- `Space` vybere, `A` vybere vše nebo nic. Dole vidíš, kolik místa se uvolní.
- `Enter` přesune vybrané složky **do koše** (freedesktop Trash), takže je jde obnovit.
- `D` je trvale smaže, ale jen po **dvojím potvrzení**.
- Nabízí i celé **duplicitní klony** stejného repa, pokud nemají žádné změny.

Z příkazové řádky:

```sh
repo-doctor clean ~/projekty            # jen náhled (--dry-run je výchozí)
repo-doctor clean ~/projekty --apply    # přesun do koše
repo-doctor clean --all --duplicates    # i aktivní repa a duplicitní klony bez změn
```

Další volby: `--include-dirty` (i repa s necommitnutými změnami), `--depth N` (hloubka hledání
v zadaných složkách). Nikdy se nemaže nic sledovaného gitem ani repo cizího vlastníka.

## Synchronizace (`7`)

Přehled, která repa jsou **pozadu**, **napřed** nebo **rozdělená** vůči remotu, a možnost
je bezpečně dohnat.

![Synchronizace](images/synchronizace.png)

- `f` nejdřív stáhne novinky ze všech remotů (`git fetch`, mění jen remote-tracking větve).
- `Space` vybere repo, `Enter` **rychle dožene** vybraná repa.
- Dohnání je **jen fast-forward** (`git merge --ff-only`). Nikdy nevznikne merge commit,
  rebase ani reset.
- Repo se dožene, jen když je čisté (bez necommitnutých změn) a na sledované větvi.
  Rozdělenou historii musíš vyřešit ručně. Těsně před provedením se stav ověří znovu.
- Hodí se i po mergi opravy na hostingu ([[Odeslání oprav|Odeslání-oprav]]): změny z hostingu
  stáhneš sem.

Z příkazové řádky:

```sh
repo-doctor sync ~/projekty --fetch     # náhled po stažení novinek (bez --apply se nic nemění)
repo-doctor sync ~/projekty --apply     # dohnat fast-forwardem
```
