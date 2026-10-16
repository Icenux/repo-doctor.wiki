Obrazovka oprav (`f` na přehledu nebo kartě, klávesa `3`). Ukáže všechny automaticky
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
  smažeš sám.

Některé opravy necommitují nic a mění jen lokální nastavení repa. Například `email-exposure`
nastaví v repu `user.email` na noreply adresu hostingu a `prepush-guard` může přidat lokální
hook `pre-push`. Existující cizí hook nepřepíší.

## Co lze opravit automaticky

`.gitignore` (chybějící nebo neúplný), licence, README, pre-commit, CI workflow, hlídač
tajemství před pushem, nebezpečné nastavení Dockerfile a CI (např. připnutí akcí na SHA),
vyřazení commitnutého `.env` ze sledování a nastavení noreply e-mailu. Přehled je
v kapitole [[Kontroly|Kontroly]] (sloupec „oprava“).

**Nikdy automaticky:** přepis historie (tajemství v historii, velké soubory), změny na
hostingu a mazání čehokoli. U těchto nálezů dostaneš v [[diagnóze|Karta-repa-a-diagnóza]] ruční postup.

## Vlastní šablony

Obsah generovaných souborů (`.gitignore`, `README`, pre-commit…) můžeš přizpůsobit vlastními
šablonami ve složce `templates_dir` ([[Konfigurace|Konfigurace]]). Licenci pro opravu
`license-missing` zvolíš v [[Nastavení|Nastavení-a-export]] (MIT, ISC, BSD-2-Clause, Unlicense).
