<!--
{
    "source": "https://docs.joomla.org/Help6.x:List_Filters",
    "title": "Filtry seznamu",
    "description": " ",
    "author": ""
}
-->

## Účel¶

Většina komponent má zobrazení seznamů, která zobrazují položky z databáze. Může
jich být stovky, možná tisíce nebo dokonce miliony. Filtry seznamu se tedy
používají k omezení zobrazeného seznamu na položky, které pravděpodobně obsahují
tu, se kterou potřebujete pracovat.

Například položky v koši se ve výchozím nastavení obvykle nezobrazují. Pokud
chcete zobrazit položky v koši, musíte nastavit filtr **- Vybrat stav -** na
hodnotu **V koši**. Následující snímek obrazovky zobrazuje filtry pro stránku
Články.

## Možnosti filtrů seznamu článků¶

![Seznam článků](../../../cs/images/common-elements/list-filters/01-articles-list-filter-options.png)

Možnosti **zobrazíte** nebo **skryjete** výběrem tlačítka **Možnosti filtrů**.
Všimněte si, že Možnosti se při návratu na libovolnou stránku, na které byla
vybrána některá Možnost, vždy zobrazí.

Počet zobrazených Možností se liší podle komponenty. Dokonce i komponenta
Obsah, která zobrazuje seznam článků, může mít další filtry. Pokud má například
komponenta Obsah povolené **Pracovní postupy**, zobrazí se filtr
**- Vybrat fázi -**.

## Vyhledávací panel

### Hledání podle textu

*Umístěte kurzor* nebo *vyberte* pole *Hledat*, abyste zobrazili *Nápovědu*
nebo slyšeli *zvukový* ekvivalent s informací o tom, ve kterých polích se bude
hledat. Výchozím chováním je hledání zadaného textu v textu názvu.

Komponenta obsahu umožňuje použití předpony pro hledání v ID, Autorovi nebo
Obsahu. Každý z těchto výrazů vyžaduje dvojtečku, ale může být v libovolné
*Velikosti písmen*, například *ID:19*, *Author:John* nebo
*content:lorem ipsum*.

Chcete-li provést hledání, zadejte část hledaného výrazu a vyberte ikonu
**Hledat** (<span class="filter-search-bar__button-icon icon-search" aria-hidden="true"></span>).

### Možnosti filtrů a vymazání

Tlačítko **Možnosti filtrů** slouží k přepínání zobrazení různých filtrů. Pokud
komponenta nemá žádné Filtry, toto tlačítko nebude k dispozici.

Tlačítko **Vymazat** slouží k vymazání všech filtrů a obnovení seznamu do jeho
nefiltrovaného stavu. Pokud komponenta nemá žádné filtry, toto tlačítko nebude
k dispozici.

### Pořadí výsledků

Pořadí, ve kterém se výsledky zobrazují, může zvolit uživatel. U článků je
výchozím pořadím *ID sestupně*, což umístí nejnovější články na začátek seznamu.
Můžete však chtít vyhledat články podle nejvyššího počtu zobrazení,
*Počet zobrazení sestupně*, nebo články, které brzy zmizí,
*Publikování dokončeno vzestupně*.

Pořadí výsledků lze změnit výběrem ikony pořadí v záhlavích sloupců seznamu.
Výchozí ikonu *ID sestupně* představuje šipka dolů
(<span class="ms-1 icon-caret-down" aria-hidden="true"></span>).
Pokud se pořadí řazení obrátí, změní se na šipku nahoru, *ID vzestupně*.

### Počet výsledků

Počet výsledků v seznamu se nastavuje na stránce Globální konfigurace, na kartě
Web, v poli Výchozí limit seznamu. Výchozí hodnota pro novou instalaci je 20.

Někdy to není vhodné. Možná budete chtít zobrazit *50* nebo *100*. Při volbě
*Vše* buďte opatrní. Načtení výsledků a vykreslení stránky může trvat dlouho.
Serveru může dojít paměť nebo čas a může dojít k závažné chybě. Prohlížeči
také může zobrazení stránky trvat dlouho.

Výchozí hodnota pro tuto sadu dokumentace byla nastavena na 5, protože to
postačuje pro názorné snímky obrazovky.

## Jak používat filtry

Účel každého filtru by měl být zřejmý z jeho popisku nefiltrovaného výběru.
Například filtr **- Vybrat stav -** u článků nabízí pět možností: *V koši*,
*Nezveřejněné*, *Zveřejněné*, *Archivované* a *Vše*. Poslední možnost je
funkčně ekvivalentní nefiltrovanému stavu (*- Vybrat stav -*).

Po změně možnosti filtru se stránka automaticky znovu načte a výsledky se
vyfiltrují podle nové možnosti filtru.

## Skrýt sloupce

Některé seznamy komponent mají mnoho sloupců a mohou být pro vaši obrazovku
příliš široké. To platí zejména pro některé překlady textu záhlaví sloupců.
Nejvíce obtěžujícím výsledkem je, že se názvy mohou zalamovat a být obtížně
čitelné.

Chcete-li získat více prostoru pro název, můžete otevřít rozevírací seznam
Sloupce a vybrat méně důležité sloupce, které chcete skrýt. Poté seznam Sloupce
znovu zavřete. Efekt je okamžitý, protože JavaScript skryje vybrané sloupce
v rozvržení. Sloupce jsou na stránce stále přítomné.

Vaše nastavení ukládá prohlížeč, takže se budou používat, dokud je znovu
nezměníte, a to i po odhlášení a opětovném přihlášení.

*Přeložil openai.com*