Obrazovka oprav (`f` na přehledu nebo v kartě repa). Ukáže všechny automaticky
opravitelné nálezy vybraného repa a přesný náhled změn.

![Léčba – výběr oprav a náhled změn](images/lecba.png)

## Jak to funguje

1. Vlevo v **PŘEDPISU** jsou opravy, které aplikace umí provést. Pod každou je stručně, co
   udělá (např. `+ .env, .venv/`, `MIT · 2026 · jméno`). `Space` opravu vybere nebo zruší
   výběr, `A` vybere vše.
2. Vpravo je **NÁHLED ZMĚN**, barevný diff souborů, které oprava vytvoří nebo upraví.
3. Dole je souhrn: kolik oprav, kolik commitů a do jaké větve.
4. `Enter` otevře **potvrzovací dialog**. Výchozí tlačítko je **Zrušit**, k použití oprav
   musíš výslovně zvolit **Aplikovat**.

![Potvrzení léčby](images/lecba-potvrzeni.png)

## Co se stane po potvrzení

- Vznikne **nová větev** `repo-doctor/fixes-<datum>` s jedním commitem na každou opravu.
- Commity se staví v dočasném indexu. **Tvoje aktuální větev, index ani pracovní soubory se
  nezmění.** Repo s necommitnutými změnami léčbu odmítne.
- **Nic se nepushne.** Větev si prohlédneš (`git log repo-doctor/fixes-…`), mergneš nebo
  smažeš sám, nebo ji pošleš dál na stránce [[Odeslání oprav|Odeslání-oprav]] (klávesa `p`
  na kartě repa).

Některé opravy necommitují nic a mění jen lokální nastavení repa. Například `email-exposure`
nastaví v repu `user.email` na noreply adresu hostingu a `prepush-guard` může přidat lokální
hook `pre-push`. Existující cizí hook nepřepíší.

## Vyléčit a dotáhnout do mergi (`P`)

Místo `Enter` můžeš v léčbě stisknout `P`. Po potvrzení (výchozí je opět **Zrušit**) se
**na pozadí aplikace** spustí celá cesta a mezitím můžeš procházet další repa:

![Potvrzení workflow Vyléčit a dotáhnout](images/lecba-dotahnout.png)

1. nová větev `repo-doctor/fixes-<datum>` s jedním commitem na každou opravu,
2. push jen této větve (nikdy force),
3. pull/merge request do výchozí větve,
4. čekání na CI (kontrola každých 15 s, nejvýš 45 minut),
5. **merge na hostingu až po ZELENÉ CI**, stejnými kontrolami jako ruční `M` na stránce Odeslání.

Hosting se ověří **dřív**, než vznikne větev, takže chybějící token nenechá po sobě zbytečnou
větev. Workflow se **zastaví** a upozorní tě, když CI selže (se jmény neprošlých kontrol), když
se do 90 sekund žádná CI nespustí (nikdy nemerguje naslepo), když PR nejde mergnout, když hosting
krok odmítne nebo když ukončíš aplikaci. Větev i PR zůstanou, kde jsou; `A` na stránce
[[Odeslání oprav|Odeslání-oprav]] naváže tam, kde workflow skončilo (hotové kroky přeskočí).

Průběh i výsledek vidíš v bloku **Notifikace** na [[přehledu|Přehled-a-triáž]]. Chyba workflow
přijde i jako upozornění na ploše (je-li zapnuté `[notify] desktop`). Na jedno repo běží vždy
jen jedno workflow a potřebuje hosting, takže v offline režimu není k dispozici.

## Co lze opravit automaticky

`.gitignore` (chybějící nebo neúplný), licence, README, pre-commit, CI workflow, hlídač
tajemství před pushem, nebezpečné nastavení Dockerfile a CI (např. připnutí akcí na SHA),
vyřazení commitnutého `.env` ze sledování, nastavení noreply e-mailu a **zranitelné závislosti**.
Přehled je v kapitole [[Kontroly|Kontroly]] (sloupec „oprava“).

**Zranitelné závislosti** (`deps-vulnerable`) repo-doctor opraví přímo v `uv.lock` a
`package-lock.json`: přepíše balíček na nejnižší opravenou verzi podle OSV. Nepotřebuješ k tomu
`uv`, `npm` ani jiný program: verzi, odkaz a kontrolní součet vezme z PyPI / npm registru a
lockfile upraví sám (výstup je shodný s tím, co by vytvořil `uv`, resp. `npm`). Oprava je
opatrná. Když by se musel znovu řešit strom závislostí (nová verze má jiné závislosti, jiný balíček
její verzi zakazuje, balíček není z veřejného registru…), nenabídne se a zůstane ruční postup
v diagnóze. Po mergi spusť testy projektu.

**Nikdy automaticky:** přepis historie (tajemství v historii, velké soubory), změny na
hostingu mimo odeslání, o které požádáš, a mazání čehokoli. U těchto nálezů dostaneš v
[[diagnóze|Karta-repa-a-diagnóza]] ruční postup.

## Vlastní šablony

Obsah generovaných souborů (`.gitignore`, `README`, pre-commit, CI…) můžeš přizpůsobit vlastními
šablonami ve složce `templates_dir` ([[Konfigurace|Konfigurace]]). Licenci pro opravu
`license-missing` zvolíš v [[Nastavení|Nastavení-a-export]] (MIT, ISC, BSD-2-Clause, Unlicense).
Šablona CI pro Python používá `pip` (ne `uv`) a akce `actions/checkout` a `actions/setup-python`
v aktuálních verzích.
