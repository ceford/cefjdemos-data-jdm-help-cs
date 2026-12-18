<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Search",
    "title": "Vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ položky nabídky **Vyhledávání** se používá k vytvoření stránky pro
výsledky chytrého vyhledávání. Lze jej použít společně s modulem chytrého
vyhledávání k řízení rozvržení stránky s výsledky vyhledávání.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Podrobnosti](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Integrace](jdocmanual?article=help/menu-items-common/menu-item-integration).
* [Karta Typ odkazu](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Zobrazení stránky](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadata](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Asociace](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Přiřazení modulů](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak získat přístup

Vytvoření nové položky nabídky Vyhledávání:

- V nabídce administrátora vyberte **Nabídky → \[název nabídky\]**
  (například **Nabídky → Hlavní nabídka**). Poté...
  - Na panelu nástrojů vyberte tlačítko **Nový**. Poté...
  - Vyberte tlačítko pro výběr typu položky nabídky.
  - V modálním dialogu vyberte položku Chytré vyhledávání, aby se otevřel seznam,
    a poté vyberte položku **Vyhledávání**.

Úprava existující položky nabídky Vyhledávání:

- V seznamu Nabídky: Položky vyberte její název.

## Snímek obrazovky

![Karta podrobností položky nabídky Chytré vyhledávání](../../../../cs/images/menu-items/smart-search/search/01-details-tab.png)

## Pole formuláře

Pokud je u kterékoli možnosti vybrána položka *Použít globální nastavení*, použije
se výchozí hodnota z nastavení *Chytré vyhledávání: Možnosti*.

### Karta Možnosti

![Karta možností položky nabídky Chytré vyhledávání](../../../../en/images/menu-items/smart-search/search/02-search-options-tab.png)

- **Filtry data** Zobrazí nebo skryje filtry počátečního a koncového data v Rozšířeném vyhledávání.
- **Rozšířené vyhledávání** Zobrazí nebo skryje prvek Rozšířené vyhledávání.
- **Rozbalit rozšířené vyhledávání** Zobrazí nebo skryje Rozšířené vyhledávání v rozbaleném stavu.
- **Taxonomie výsledků** ...?
- **Popis výsledku** Zobrazí nebo skryje popis pod odkazem ve výsledcích vyhledávání.
- **Délka popisu** Počet znaků popisu, které se mají zobrazit
  ve výsledcích vyhledávání. Výchozí hodnota je 255.
- **Datum výsledku** ...?
- **URL výsledku** Zobrazí nebo skryje URL položky výsledku ve výsledcích vyhledávání. URL
  se nachází pod popisem.

### Karta Pokročilé

![Karta pokročilých možností položky nabídky Chytré vyhledávání](../../../../cs/images/menu-items/smart-search/search/03-advanced-tab.png)

- **Zobrazení výběru** Zobrazí nebo skryje ovládací prvek Zobrazení \#, který uživateli
  umožňuje vybrat počet položek zobrazených v seznamu.
- **Stránkování** Zobrazí nebo skryje podporu stránkování. Stránkování poskytuje
  odkazy na stránky v dolní části stránky, které uživateli umožňují přejít
  na další stránky. Ty jsou zapotřebí, pokud se uvedené položky nevejdou
  na jednu stránku.
    K dispozici jsou následující možnosti.
    - *Použít globální nastavení* Použije výchozí hodnotu z obrazovky možností komponenty.
    - *Automaticky* Odkazy stránkování se zobrazí v případě potřeby.
    - *Zobrazit* Odkazy stránkování se zobrazí v případě potřeby.
    - *Skrýt* Odkazy stránkování se nezobrazí. Poznámka: V takovém případě uživatelé nebudou
      moci přejít na další stránky.
- **Výsledky stránkování** Zobrazí nebo skryje číslo aktuální stránky a celkový počet
  stránek (například *Stránka 1 z 2*) v dolní části každé stránky.
- **Povolit prázdné vyhledávání** Pokud je vybrán filtr, umožní prázdnému
  vyhledávacímu řetězci zahájit vyhledávání s omezeními filtru.
- **Měli jste na mysli** Určuje, zda se mají navrhovat alternativní hledané výrazy, když
  vyhledávání nevrátí žádný výsledek.
- **Vysvětlení dotazu** Zobrazí nebo skryje podrobné vysvětlení
  požadovaného vyhledávání.
- **Zobrazit pole řazení** Zobrazí nebo skryje další pole řazení.
- **Další pole řazení**: Vyberte jedno nebo více polí, podle kterých se mají řadit
  výsledky vyhledávání:
  - *Relevance* Seřadí výsledky podle relevance
  - *Název* Seřadí výsledky podle názvu
  - *Datum* Seřadí výsledky podle data
  - *Katalogová cena* Seřadí výsledky podle katalogové ceny
  - *Prodejní cena* Seřadí výsledky podle prodejní ceny
- **Směr řazení** Směr řazení výsledků vyhledávání.

*Přeložil openai.com*