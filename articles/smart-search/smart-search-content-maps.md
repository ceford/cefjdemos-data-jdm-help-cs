<!--
{
    "source": "https://docs.joomla.org/Help4.x:Smart_Search:_Content_Maps",
    "title": "Inteligentn\u00ed vyhled\u00e1v\u00e1n\u00ed: Mapy obsahu",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Inteligentní vyhledávání: Mapy obsahu* zobrazuje mapy obsahu, které se 
aktuálně nacházejí v indexu Inteligentního vyhledávání. Mapy obsahu umožňují 
křížově odkazovat váš indexovaný obsah (články atd.) na související meta
informace, jako je kategorie, ve které se nachází. Každá položka obsahu, která
je indexována Inteligentním vyhledáváním, je přidána do jedné nebo více map
obsahu, které lze použít jako filtry při vyhledávání v indexu.

Mapy obsahu jsou rozděleny na dvě části:

- Skupina map: Jedná se o nadřazené kontejnery pro určitý typ
  informací. Skupinou map může být například *Typ*, *Kategorie*,
  *Událost*, *Jazyk* nebo *Autor*.
- Mapa obsahu: Mapy obsahu jsou skutečné hodnoty meta
  informací v konkrétní skupině map. Mapami obsahu jsou
  například názvy kategorií nebo autorů.

Tyto skupiny map a mapy obsahu tvoří panel rozšířeného vyhledávání
dostupný na straně webu pro návštěvníky. Pro každou skupinu map může existovat
rozevírací seznam a mapy obsahu jsou přidány jako hodnoty do příslušného
seznamu. Pokročilejší tvůrci webů mohou přepsat výchozí
rozvržení a použít vícenásobné výběrové seznamy nebo zaškrtávací políčka.

Je důležité si uvědomit, že skupiny map a mapy obsahu z různých
typů obsahu jsou sloučeny do jednoho seznamu. Článek Joomla v
kategorii nazvané *Novinky* a zdroj novinek nebo kontakt v kategorii pojmenované
stejně jsou namapovány na stejnou mapu obsahu ve stejné skupině map. Je to
podobné označování různých typů obsahu stejným štítkem.
Důsledkem je, že návštěvník vašeho webu nemusí vědět, jak je váš
obsah klasifikován, aby mohl nastavit správné filtry a najít jej.

Obrazovka map obsahu zobrazuje všechny skupiny map v indexu Inteligentního
vyhledávání spolu s číslem udávajícím počet map obsahu
v dané skupině map a položek v rámci mapy obsahu. Kliknutím na
číslo skupiny map zobrazíte mapy obsahu v dané
skupině map spolu s počtem položek obsahu, které patří do
dané mapy obsahu. Položka obsahu může patřit k více mapám obsahu v rámci
skupiny map a také k více skupinám map.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Řazení položek seznamu](jdocmanual?article=help/common-elements/list-ordering).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

### Výukový program

* Pokud s Inteligentním vyhledáváním začínáte, měli byste si přečíst [stručného
  průvodce Inteligentním vyhledáváním](https://docs.joomla.org/Smart_Search_quickstart_guide).

## Jak získat přístup

- V nabídce administrátora vyberte **Komponenty → Inteligentní vyhledávání → Mapy obsahu**.

## Snímek obrazovky

![mapy obsahu inteligentního vyhledávání](../../../cs/images/smart-search/smart-search-content-maps/01-content-maps.png)

## Záhlaví sloupců

- **Stav** Stav položky obsahu v rámci Inteligentního vyhledávání. Změna 
  stavu ovlivní pouze to, zda je položka obsahu dostupná ve výsledcích vyhledávání, 
  a nemá vliv na samotnou položku obsahu.
- **Název** Název skupiny map nebo mapy obsahu.
- **Mapy** Počet map ve skupině map. Výběrem
  tohoto čísla zobrazíte mapy ve skupině map.
- **Publikovaný indexovaný obsah** Počet publikovaných položek obsahu
  ve skupině map. Výběrem tohoto čísla zobrazíte publikované položky obsahu
  ve skupině map.
- **Nepublikovaný indexovaný obsah** Počet nepublikovaných položek obsahu
  ve skupině map. Výběrem tohoto čísla zobrazíte nepublikované položky obsahu
  ve skupině map.

## Panel nástrojů

- **Akce** Zobrazí seznam akcí pro vybrané položky. Zaškrtnutím jednoho
  nebo více políček položek seznam aktivujete.
  - **Publikovat**. Zpřístupní vybrané skupiny map nebo mapy obsahu
    návštěvníkům vašich webových stránek.
  - **Zrušit publikování.** Znepřístupní vybrané skupiny map nebo mapy obsahu
    návštěvníkům vašich webových stránek. Nepublikovaná skupina map se
    na straně webu pro návštěvníky nezobrazí jako výběrový seznam. Nepublikovaná
    mapa obsahu se nezobrazí ve výběrovém seznamu skupiny map, ve které
    se nachází. Opětovné indexování nezmění stav publikování
    skupin map ani map obsahu.
- **Smazat** Smaže vybrané skupiny map nebo mapy obsahu. Funguje
  s jednou nebo více vybranými skupinami map nebo mapami obsahu. Smazané
  skupiny map nebo mapy obsahu můžete obnovit opětovným spuštěním indexování Inteligentního vyhledávání.
- **Statistiky** Zobrazí základní statistiky Inteligentního vyhledávání.

*Přeložil openai.com*