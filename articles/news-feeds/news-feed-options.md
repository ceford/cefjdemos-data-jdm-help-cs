<!--
{
    "source": "https://docs.joomla.org/Help4.x:News_Feed:_Options",
    "title": "Novinky: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Konfigurační stránka *Novinky: Možnosti* umožňuje nastavit parametry
používané globálně pro všechny kanály novinek.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce administrátora vyberte **Komponenty → Kanály novinek → Kanály**. Nebo...
- V nabídce administrátora vyberte **Komponenty → Kanály novinek → Kategorie**. Poté...
  - Na panelu nástrojů vyberte tlačítko *Možnosti*.

## Snímek obrazovky

![Možnosti kanálů novinek – karta kanálu novinek](../../../cs/images/news-feeds/news-feed-options/01-news-feed-tab.png)

## Pole formuláře

### Karta Kanál novinek

Tato nastavení se použijí pro všechny kanály novinek, pokud nejsou změněna
pro konkrétní položku nabídky nebo kanál novinek

- **Zvolit rozvržení** Vyberte rozvržení, které se má použít pro články.
- **Povolit verze** Určuje, zda se má pro tuto komponentu ukládat historie verzí. Pokud je nastaveno na *Ne*, historie verzí se nebude ukládat pro položky komponenty ani pro kategorie této komponenty.
- **Maximální počet verzí** Maximální počet verzí, které se mají uložit pro položku. Pokud je položka uložena a bylo dosaženo maximálního počtu verzí, nejstarší verze bude automaticky odstraněna. Pokud je nastaveno na 0, verze se nikdy nebudou automaticky odstraňovat. Některé verze mohou být také označeny jako *Ponechat navždy* a nebudou automaticky odstraněny. Upozorňujeme, že verze lze odstranit ručně pomocí tlačítka Odstranit na obrazovce Historie verzí.
- **Obrázek kanálu** Zobrazit nebo skrýt obrázek kanálu.
- **Popis kanálu** Zobrazit nebo skrýt popis kanálu.
- **Obsah kanálu** Zobrazit nebo skrýt obsah kanálu.
- **Počet znaků** Maximální počet znaků, který se má zobrazit pro každý kanál. Jedná se o způsob omezení velikosti kanálu.
- **Pořadí zobrazení kanálů** Pořadí, v jakém se mají kanály zobrazit.
- **Obtékání prvního obrázku** Určuje, kde se má obrázek na stránce zobrazit.
- **Obtékání druhého obrázku** Určuje, kde se má obrázek na stránce zobrazit.
- **Zobrazit štítky** Zobrazit nebo skrýt štítky kanálu.

### Karta Kategorie

![Možnosti kanálů novinek – karta kategorie](../../../cs/images/news-feeds/news-feed-options/02-category-tab.png)

- **Zvolit rozvržení** Vyberte Blog, Seznam nebo uživatelsky definované rozvržení, které se má ve výchozím nastavení zobrazit po výběru odkazu na kategorii. 
- **Název kategorie** Zobrazit nebo skrýt název kategorie.
- **Popis kategorie** Zobrazit nebo skrýt popis kategorie.
- **Obrázek kategorie** Zobrazit nebo skrýt obrázek kategorie.
- **Úrovně podkategorií** Kategorie v Joomla lze vytvářet v hierarchii. Tato volba určuje, kolik úrovní podkategorií se má zobrazit při zobrazení kategorie: *Žádné*, *Všechny* nebo číslo od 1 do 5. 
- **Prázdné kategorie** Zobrazit nebo skrýt kategorie, které neobsahují žádné položky ani podkategorie.
- **Popisy podkategorií** Zobrazit nebo skrýt popisy zobrazených podkategorií.
- **Počet kanálů v kategorii** Zobrazit nebo skrýt počet kanálů novinek v kategorii.
- **Zobrazit štítky** Zobrazit nebo skrýt štítky jedné kategorie.

### Karta Kategorie

![Možnosti kanálů novinek – karta kategorií](../../../cs/images/news-feeds/news-feed-options/03-categories-tab.png)

- **Popis kategorie nejvyšší úrovně** Zobrazit nebo skrýt popis kategorie nejvyšší úrovně.
- **Úrovně podkategorií** Kolik úrovní hierarchie zobrazit.
- **Prázdné kategorie** Zobrazit nebo skrýt kategorie, které neobsahují žádné položky ani podkategorie.
- **Popisy podkategorií** Zobrazit nebo skrýt popis každé podkategorie.
- **Počet kanálů v kategorii** Zobrazit nebo skrýt počet kanálů novinek v kategorii.

### Karta Rozvržení seznamu

![Možnosti kanálů novinek – karta rozvržení seznamu](../../../cs/images/news-feeds/news-feed-options/04-list-layouts-tab.png)

- **Pole filtru** Pole filtru vytvoří textové pole, do kterého může uživatel zadat hodnotu použitou k filtrování článků zobrazených v seznamu.
    - *Skrýt* Nezobrazovat pole filtru.
    - *Název* Filtrovat podle názvu článku.
    - *Autor* Filtrovat podle jména autora.
    - *Počet zobrazení* Filtrovat podle počtu zobrazení článku.
- **Výběr zobrazení** Zobrazit nebo skrýt ovládací prvek Zobrazit \#, který uživateli umožňuje vybrat počet položek zobrazených v seznamu.
- **Záhlaví tabulky** Zobrazit nebo skrýt záhlaví nad seznamem článků.
- **\# článků** Zobrazit nebo skrýt počet článků v každém kanálu.
- **Odkazy kanálu** Zobrazit nebo skrýt URL odkazů kanálu.
- **Stránkování** Skrýt nebo zobrazit podporu stránkování. Stránkování poskytuje odkazy na stránky v dolní části stránky, které uživateli umožňují přejít na další stránky.
- **Výsledky stránkování** Zobrazit nebo skrýt číslo aktuální stránky a celkový počet stránek (například *Stránka 1 ze 2*) v dolní části každé stránky. Volba Globální použije výchozí hodnotu z možností komponenty.

### Karta Integrace

![Možnosti kanálů novinek – karta integrace](../../../cs/images/news-feeds/news-feed-options/05-integration-tab.png)

- **Odstranit ID z URL** Určuje, zda se má v odkazu zobrazovat ID kanálu novinek z databáze.

## Tipy

- Pokud jste začínající uživatel, můžete zde ponechat výchozí hodnoty,
  dokud se nedozvíte více o používání globálních možností.
- Pokud jste pokročilý uživatel, můžete ušetřit čas vytvořením vhodných
  výchozích hodnot zde. Při nastavování položek nabídky a vytváření položek
  nabídky kanálů zpráv budete moci přijmout výchozí hodnoty pro většinu
  možností.
- Všechny hodnoty nastavené zde lze přepsat na úrovni položky nabídky,
  kategorie nebo kanálu zpráv.

*Přeložil openai.com*