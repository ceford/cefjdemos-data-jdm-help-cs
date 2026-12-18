<!--
{
    "source": "https://docs.joomla.org/Help4.x:Smart_Search:_Indexed_Content",
    "title": "Chytr\u00e9 vyhled\u00e1v\u00e1n\u00ed: Indexovan\u00fd obsah",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Chytré vyhledávání: Indexovaný obsah* zobrazuje seznam všech položek obsahu,
které byly indexovány v Chytrém vyhledávání.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Řazení položek seznamu](jdocmanual?article=help/common-elements/list-ordering).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

### Tutoriál

* Pokud s Chytrým vyhledáváním začínáte, měli byste si přečíst
  [stručného průvodce Chytrým vyhledáváním](https://docs.joomla.org/Smart_Search_quickstart_guide).

## Jak se dostat na stránku

- V nabídce administrátora vyberte **Komponenty → Chytré vyhledávání → Index**.

## Snímek obrazovky

![indexovaný obsah Chytrého vyhledávání](../../../cs/images/smart-search/smart-search-indexed-content/01-indexed-content.png)

## Vytvoření indexu

Na panelu nástrojů vyberte tlačítko **Index**. Otevře se okno se zobrazením
průběhu indexování. Operace indexování může v závislosti na počtu položek obsahu
webu a počtu hledaných slov a frází obsažených v jednotlivých položkách obsahu
trvat určitou dobu. Ukazatel průběhu zobrazí, jaká část procesu indexování již
byla dokončena. Toto okno nezavírejte, dokud nebude indexování dokončeno. Na webech
s velkým množstvím obsahu může operace trvat dlouho (desítky minut).

Indexer byste měli spustit po přidání nového obsahu na web, o kterém funkce
Chytrého vyhledávání není automaticky informována. Například při dávkovém importu
nového obsahu, kdy import neaktivuje automatické indexování každé nové položky
obsahu pomocí Chytrého vyhledávání. POZNÁMKA: Indexer Chytrého vyhledávání lze
v případě potřeby spustit také z rozhraní příkazového řádku (CLI). Viz Nastavení
automatického indexování Chytrého vyhledávání.

## Panel nástrojů

- **Index** Spustí indexer Chytrého vyhledávání. Zobrazí se malé vyskakovací okno
  s ukazatelem průběhu, který se posouvá podle toho, jak indexování prochází obsah webu.
- **Akce** Zaškrtnutím políčka aktivujete rozevírací seznam.
  - **Publikovat** Zpřístupní vybrané položky návštěvníkům webu.
  - **Odpublikovat** Znepřístupní vybrané položky návštěvníkům
    webu.
- **Smazat** Smaže vybrané položky obsahu. Funguje s jednou nebo
  více vybranými položkami obsahu. Smazáním položky obsahu z Chytrého vyhledávání
  dojde pouze k jejímu odstranění z indexu a samotná položka obsahu nebude ovlivněna.
- **Údržba**
  - **Optimalizovat**
  - **Vymazat index** Vyprázdněním všech tabulek indexu vymaže index Chytrého
    vyhledávání. Chcete-li Chytré vyhledávání nadále používat, vyberte po vymazání
    na panelu nástrojů tlačítko Index. VAROVÁNÍ: Vymazáním indexu se vyprázdní také
    filtry obsahu. Po cyklu Vymazat index–Index je nutné je znovu ručně zadat.
- **Statistiky** Zobrazí základní statistiky Chytrého vyhledávání.

## Tipy

- Pokud spustíte indexer a zobrazí se chyba *undefined null*, zkontrolujte
  oprávnění k adresáři Joomla `/logs`. Webový server musí mít k tomuto adresáři
  oprávnění k zápisu, aby indexer fungoval.
- Pokud je seznam prázdný, ujistěte se, že byl povolen zásuvný modul Chytré vyhledávání.

*Přeložil openai.com*