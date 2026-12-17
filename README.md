# Kickoff

Otevři `index.html` dvojklikem v Chromu nebo Edge. V souboru je celá hra včetně obrázku, vlajek i písem. Běží bez internetu a bez účtu.

Vyber tempo, vytvoř hráče a nastav zaměření tréninku. Kliknutím na klub podepíšeš smlouvu a rovnou odehraješ tah. Výsledek se uloží před animací. Tu můžeš přeskočit klávesou Esc nebo tlačítkem **Přeskočit**. V nastavení můžeš animace omezit.

Občas dostaneš místo přestupů na výběr dvě možnosti s dopadem na hodnocení hráče. Výběrem jedné z nich zůstaneš ve stávajícím klubu. Přes tlačítko **Přestupy** můžeš rozhodnutí vynechat a vybrat si jiný tým.

Kliknutím na **Poslední tah** otevřeš souhrn, kliknutím na řádek v historii detail sezóny. Přehled trofejí najdeš ve vitríně na kartě hráče.

## Uložené kariéry

Postup je v datech prohlížeče pro dané umístění souboru. Hra ho nikam neodesílá. Kdo má přístup ke stejnému profilu prohlížeče na počítači, může si kariéry také otevřít.

Před přejmenováním nebo přesunutím souboru, vymazáním dat prohlížeče či změnou počítače použij **Nastavení → Stáhnout zálohu**. V novém umístění ji otevři přes **Nastavení → Načíst zálohu**. V anonymním okně může postup po zavření zmizet.

## Zdrojové soubory

Kluby mají vlastní herní znaky. Síla týmů, složení soutěží, tržní hodnoty i výsledky slouží pro simulaci.

K úpravám stačí Node.js. Příkaz `node build.cjs` sestaví z šablony, stylů, skriptů a složky `assets` nový `index.html`. Testy spustíš příkazem `node --test tests/game.test.cjs`.

Uložená kariéra obsahuje počáteční údaje a rozhodnutí. Změny pořadí klubů, generátoru nabídek či pravidel simulace proto vyžadují zachování původní verze pro starší uložené hry.
