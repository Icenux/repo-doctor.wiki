[[Léčba|Léčba]] vytvoří opravnou větev `repo-doctor/fixes-<datum>`. Na stránce **Odeslání oprav**
(`p` na kartě repa) ji dostaneš ven: push, pull/merge request, sledování CI a merge. Každý krok
je samostatný, s náhledem a potvrzením (výchozí volba je **Zrušit**). Všechno jde i z příkazové
řádky: `repo-doctor publish push|pr|merge|merge-local`.

![Odeslání oprav – zelená CI, merge je možný](images/odeslani.png)

## Co stránka ukazuje

Celou cestu větve: **push → PR/MR → CI → merge** (a lokální merge), u každého kroku stav a další
klávesu. U pull requestu vypíše **jednotlivé kontroly CI** (název, výsledek, odkaz) a u merge
důvod, proč zatím nejde. `Enter` na řádku kontroly otevře její detail.

![Odeslání oprav – CI selhala, merge zatím nejde](images/odeslani-ci-selhala.png)

Dokud CI běží, stránka se každých 20 sekund sama obnovuje, `ctrl+r` stav načte hned. V offline
režimu se PR ani CI nenačítají.

## Kroky

| krok | klávesa | co se stane |
|---|---|---|
| Push | `P` | pošle jen tuto větev na remote, nikdy force ani tagy. Nové commity projdou kontrolou tajemství (jako `repo-doctor guard`), hooky se nespouštějí |
| PR/MR | `C` | vytvoří pull/merge request na hostingu, popis se sestaví z commitů. Větev už musí být na remote |
| Merge | `M` | mergne PR na hostingu, **jen když je CI zelená (nebo žádná není)** a hosting hlásí, že jde mergnout. Hosting dostane SHA hlavičky, takže merge selže, pokud se větev mezitím změnila |
| Lokální merge | `L` | posune výchozí větev na opravnou, **jen fast-forward** (žádný merge commit). Funguje i bez remote. Pracovní strom se změní jen tehdy, když je výchozí větev checkoutnutá a repo je čisté |
| Push výchozí větve | `U` | po lokálním merge pošle výchozí větev (bez force) |
| Dokončit automaticky | `A` | na pozadí dotáhne, co chybí: push, PR, čekání na CI a po zelené CI merge. Hotové kroky přeskočí |
| Web | `w` | otevře PR/MR (v grafu průběhu job) na webu |

![Potvrzení merge](images/odeslani-merge.png)

Bez dokončené zelené CI merge nabídnutý není. Posílat jde jen opravná větev `repo-doctor/fixes-*`
a po lokálním merge výchozí větev, nic jiného. Samotný push jde přes tvůj SSH klíč nebo credential
helper (repo-doctor žádný token gitu nepředává), PR a merge používají token hostingu z konfigurace,
který potřebuje [právo zápisu](#oprávnění-tokenu). Metodu merge (merge commit, squash, rebase)
určuje `[publish] merge_method` (`auto` = první povolená v repu). Po mergi na hostingu změny
stáhneš v [[Synchronizaci|Úklid-a-synchronizace]] (`7`).

## Průběh CI jako graf

Klávesa `v` přepne tabulku kontrol na **graf jobů** po vzoru GitHub Actions: joby jako boxy ve
sloupcích podle závislostí, spojnice mezi nimi a u každého stav (`✓` prošel, `✗` selhal, točící
se kolečko běží, `○` čeká, `⊘` přeskočen) a doba trvání. Šipkami nebo `j`/`k` vybereš job, `Enter`
rozbalí jeho kroky, `w` ho otevře na webu.

![Průběh CI jako graf jobů](images/odeslani-graf.png)

![Rozbalené kroky jobu](images/odeslani-kroky.png)

Co graf ukazuje, závisí na hostingu:

| hosting | graf |
|---|---|
| GitHub | joby všech běhů workflow na commitu včetně kroků, závislosti (`needs`) se čtou z workflow na commitu PR |
| GitLab | joby pipeline, sloupce jsou stages |
| Gitea / Forgejo | jen plochý seznam stavů commitu seskupený podle workflow (víc API nedává) |

## Oprávnění tokenu

Skenování stačí token jen pro čtení. Pro PR/MR a merge potřebuje token navíc zápis:

| hosting | navíc pro PR/MR a merge |
|---|---|
| GitHub | *Contents* a *Pull requests*: read & write (klasický token: `repo`; `repo-doctor forges test` varuje před zbytečně širokým oprávněním) |
| Gitea / Forgejo | `write:repository` a `write:issue` |
| GitLab | `api` |

Nepoužíváš-li odesílání, nech token jen pro čtení.

## Z příkazové řádky

```sh
repo-doctor publish push [REPO] [--branch B] [--apply]         # push opravné větve (--default: výchozí větve)
repo-doctor publish pr [REPO] [--branch B] [--apply]           # PR/MR z opravné větve
repo-doctor publish merge [REPO] [--branch B] [--apply]        # merge PR na hostingu po zelené CI
repo-doctor publish merge-local [REPO] [--branch B] [--apply]  # lokální fast-forward
```

Bez `--apply` je to jen náhled, zapisuje se až s `--apply`. Výchozí větev je nejnovější
`repo-doctor/fixes-*`. Exit kód: `0` hotovo, `1` nejde provést, `2` chyba zadání.
