<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_List_All_News_Feed_Categories",
    "title": "V\u00fdpis v\u0161ech kategori\u00ed zdroj\u016f zpr\u00e1v",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ položky nabídky **Výpis všech kategorií ve stromu kategorií zdrojů zpráv** se používá
k zobrazení seznamu všech kategorií RSS zdrojů zpráv. Kategorie se zobrazují v
hierarchickém seznamu. V závislosti na vybraných možnostech tohoto rozvržení lze
vybrat název kategorie a zobrazit tak zdroje zpráv v dané kategorii.

### Společné prvky

Některé části této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Podrobnosti](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Kategorie](jdocmanual?article=help/menu-items-common/menu-item-category).
* [Karta Rozvržení seznamu](jdocmanual?article=help/menu-items-common/menu-item-list-layouts).
* [Karta Typ odkazu](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Zobrazení stránky](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadata](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Asociace](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Přiřazení modulů](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak získat přístup

Chcete-li vytvořit novou položku nabídky Výpis všech kategorií ve stromu kategorií zdrojů zpráv:

- V nabídce administrace vyberte **Nabídky → \[název nabídky\]**
  (například **Nabídky → Hlavní nabídka**). Poté...
  - Na panelu nástrojů vyberte tlačítko Nový. Poté...
  - Vyberte tlačítko Výběr typu položky nabídky.
  - V modálním dialogu vyberte položku Zdroje zpráv, čímž otevřete seznam,
    a poté vyberte položku **Výpis všech kategorií zdrojů zpráv**.

Chcete-li upravit existující položku nabídky Výpis všech kategorií zdrojů zpráv:

- V seznamu Nabídky: Položky vyberte její název.

## Snímek obrazovky

![Položka nabídky Výpis všech kategorií zdrojů zpráv, karta Podrobnosti](../../../../cs/images/menu-items/news-feeds/list-all-news-feed-categories/01-details-tab.png)

## Pole formuláře

### Karta Kategorie

![Položka nabídky Výpis všech kategorií zdrojů zpráv, karta Kategorie](../../../../cs/images/menu-items/news-feeds/list-all-news-feed-categories/02-categories-tab.png)

- **Popis kořenové kategorie** Zobrazí nebo skryje popis
  kořenové kategorie. Upozorňujeme, že tento popis lze pro toto rozvržení
  přepsat zadáním *Alternativního popisu*.
- **Alternativní popis** Pokud do tohoto pole zadáte text,
  nahradí popis kořenové kategorie, pokud nějaký existuje. Pokud je možnost
  Popis kořenové kategorie nastavena na *Zobrazit*, zobrazí se tento popis
  místo běžného popisu kategorie.
- **Úrovně podkategorií** Počet úrovní podkategorií, které se mají v rozvržení
  zobrazit. Výběrem možnosti *Všechny* zobrazíte všechny úrovně v hierarchii
  podkategorií.
- **Prázdné kategorie** Zobrazí nebo skryje kategorie, které neobsahují žádné
  položky obsahu ani podkategorie.
- **Popisy podkategorií** Zobrazí nebo skryje popis kategorie
  podkategorií.
- **Počet zdrojů v kategorii** Zobrazí nebo skryje počet zdrojů zpráv v kategorii.

### Karta Možnosti zobrazení zdroje

![Položka nabídky Výpis všech kategorií zdrojů zpráv, karta Kategorie](../../../../cs/images/menu-items/news-feeds/list-all-news-feed-categories/03-feed-display-options-tab.png)

- **Obrázek zdroje** Zobrazí nebo skryje obrázek zdrojů zpráv.
- **Popis zdroje** Zobrazí nebo skryje popisy zdrojů zpráv.
- **Obsah zdroje** Zobrazí nebo skryje obsah zdrojů zpráv.
- **Počet znaků** Počet znaků, které se mají zobrazit, pokud je nastaveno
  zobrazení obsahu zdroje zpráv.

## Tipy

- Kategorie lze *vnořovat* do úrovní, podobně jako složky na disku.
  Teoreticky neexistuje absolutní omezení počtu úrovní,
  které můžete mít. Z praktického hlediska se však doporučuje udržovat
  počet úrovní na minimu. Rozvržení Zobrazit všechny kategorie nemusí fungovat
  správně, pokud je počet zobrazených úrovní větší než pět.
- Pokud nastavíte názvy kategorií jako odkazy, může uživatel přejít
  do kategorie. Pokud pro tuto kategorii již existuje položka nabídky
  (například položka nabídky Seznam kategorií), budou zobrazení této stránky
  řídit možnosti této položky nabídky. Jinak budou zobrazení stránky řídit
  možnosti nastavené pro aktuální položku nabídky Zobrazit všechny kategorie.
- Možnost odkazu na seznam lze nastavit na dvou místech.
  - V části *Zdroje zpráv: Možnosti* můžete nastavit výchozí hodnotu pro všechny kategorie.
  - V části *Kategorie: Upravit* můžete pro kategorii zdrojů zpráv nastavit hodnotu
    pro konkrétní kategorii. Pokud je tato hodnota nastavena, přepíše výchozí hodnotu.

*Přeložil openai.com*