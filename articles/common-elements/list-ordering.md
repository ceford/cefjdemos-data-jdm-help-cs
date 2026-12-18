<!--
{
    "source": "https://docs.joomla.org/Help6.x:List_Ordering",
    "title": "\u0158azen\u00ed seznamu",
    "description": " ",
    "author": ""
}
-->

## Kdy na pořadí záleží

Pořadí položek v seznamu začne být důležité při zobrazení na frontendu
webu. Představte si například, že máte několik doporučených článků, které
prezentujete v rozvržení Doporučený článek. Formulář pro zadávání dat nabídky
pro toto rozvržení nabízí několik alternativ *Pořadí článků*, z nichž jedna je
**Pořadí doporučených článků**. Výchozím pořadím je pořadí, ve kterém byly
články přidány. Co ale dělat, když chcete, aby byl jeden konkrétní článek
v seznamu první? Pokud máte výbor s články o každém členovi, můžete chtít,
aby předseda byl v rozvržení úvodní stránky na prvním místě.

Stejný princip platí pro rozvržení Blog kategorie. Můžete mít několik výborů,
z nichž každý je v jiné kategorii. V takovém případě filtrujete seznam článků
podle kategorie a článek o předsedovi umístíte v seznamu na první místo.

## Sloupec pořadí

V zobrazení seznamu komponent je sloupec Pořadí obvykle druhý zleva
(v jazycích psaných zleva doprava), hned vedle sloupce Zaškrtávací políčko.
Pokud seznam není seřazen podle sloupce pořadí, bude prázdný. V takovém případě
musíte vybrat ikonu sloupce pořadí, dvojitou šipku
(<span class="ms-1 icon-sort"></span>). Při každém
výběru ikony se pořadí přepne ze vzestupného na sestupné. K přetažení
položky směrem nahoru k začátku seznamu potřebujete vzestupné pořadí
(<span class="ms-1 icon-caret-up"></span>). To je uvedeno v poli
řazení ve vyhledávacím panelu.

## Přetažení

Když je sloupec pořadí nastaven k použití, každá položka bude obsahovat ikonu
svislé elipsy (<span class="icon-ellipsis-v"></span>). Tuto ikonu lze
přetáhnout nahoru nebo dolů a změnit tak pořadí seznamu. Nové pořadí seznamu
se nastaví v databázi pomocí volání JavaScriptu. Stránka se znovu nenačte.

Je to trochu ošidné! Musíte si to procvičit. A právě v těchto případech
možná budete chtít nastavit limit seznamu na *Vše*.

*Přeložil openai.com*