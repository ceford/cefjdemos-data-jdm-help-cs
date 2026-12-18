<!--
{
    "source": "https://docs.joomla.org/Help4.x:Tags:_Options",
    "title": "\u0160t\u00edtky: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Štítky: Možnosti* slouží k nastavení globálních výchozích hodnot pro položky nabídky, které zobrazují štítky. Tyto výchozí hodnoty se použijí, když je u možnosti v položce nabídky Štítky vybrána hodnota *Použít globální*. Chcete-li například zobrazit *Název štítku* u *Seznamu označených položek* v položkách nabídky *Štítky*, nastavte tuto možnost zde na *Zobrazit* a bude použita jako výchozí hodnota. Nemusíte nastavovat žádnou z těchto možností. Váš web Joomla bude fungovat s výchozím nastavením.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak se dostat na tuto stránku

- V nabídce administrátora vyberte **Komponenty → Štítky**. Poté...
  - Na panelu nástrojů vyberte tlačítko **Možnosti**.

## Snímek obrazovky

![karta označených položek možností štítků](../../../cs/images/tags/tags-options/01-tagged-items-tab.png)

## Pole formuláře

### Karta Označené položky

- **Výchozí rozvržení označených položek** Vyberte výchozí rozvržení označených položek. Toto rozvržení se použije, když uživatel vybere štítek, pro který není definována položka nabídky.
- **Povolit verze** Určuje, zda se má pro tuto komponentu ukládat historie verzí. 
- **Maximální počet verzí** Maximální počet verzí, které se mají ukládat pro položku. Pokud je položka uložena a bylo dosaženo maximálního počtu verzí, nejstarší verze bude automaticky odstraněna. Pokud je nastavena hodnota 0, verze nebudou nikdy automaticky odstraněny. Konkrétní verze lze také označit jako *Ponechat navždy* a nebudou automaticky odstraněny. Upozorňujeme, že verze lze odstranit ručně pomocí tlačítka Odstranit na obrazovce Historie verzí.
- **Zobrazit název štítku** U rozvržení s jedním štítkem zobrazí název štítku.
- **Obrázek štítku** U rozvržení s jedním štítkem zobrazí obrázek štítku.
- **Popis štítku** Zobrazí nebo skryje popis štítku (používá se pouze při výběru jediného štítku).
- **Obrázek** Zobrazí obrázek štítku (celý obrázek).
- **Pořadí** Pořadí, ve kterém budou položky zobrazeny.
- **Směr** Řazení. Sestupně znamená od nejvyššího po nejnižší. Vzestupně znamená od nejnižšího po nejvyšší.
- **Záhlaví tabulky** Zobrazí nebo skryje záhlaví v rozvrženích seznamu.
- **Zobrazit datum** Určuje, zda se má v seznamu článků zobrazit sloupec s datem. Výběrem možnosti Skrýt datum skryjete, nebo vyberte datum, které chcete zobrazit.
- **Obrázky položek** Zobrazí první obrázek každé položky v seznamu.
- **Popis položky** Určuje, zda se má popis každé položky v seznamu zobrazit nebo skrýt. Délku lze omezit pomocí možnosti Maximální počet znaků.
- **Maximální počet znaků** Maximální počet znaků, které se mají zobrazit z popisu každého štítku.

### Karta Výběr položek

![karta označených položek možností štítků](../../../cs/images/tags/tags-options/02-item-selection-tab.png)

- **Minimální délka vyhledávání** Toto nastavení určuje minimální počet znaků pro vyhledávání a přidávání štítků pomocí režimu Ajax v poli štítků.
- **Typ shody** Hodnota Vše vrátí položky, které mají všechny štítky. Hodnota Libovolné vrátí položky, které mají alespoň jeden ze štítků.
- **Podřízené štítky** Zahrne nebo vyloučí podřízené štítky ze seznamu výsledků pro štítek.
- **Maximální počet položek** Maximální počet vrácených výsledků.
- **Filtr jazyka** Volitelně filtruje seznam štítků podle jazyka.

### Karta Zobrazit všechny štítky

![karta zobrazit všechny štítky možností štítků](../../../cs/images/tags/tags-options/03-list-all-tags-tab.png)

- **Výchozí rozvržení Zobrazit všechny štítky** Vyberte výchozí rozvržení pro seznam všech štítků.
- **Pořadí** Pořadí, ve kterém budou položky zobrazeny.
- **Směr** Řazení. Sestupně znamená od nejvyššího po nejnižší. Vzestupně znamená od nejnižšího po nejvyšší.
- **Obrázky položek** Zobrazí první obrázek každé položky v seznamu.
- **Popis štítku** Zobrazí nebo skryje popis každého uvedeného štítku.
- **Maximální počet znaků** Maximální počet znaků, které se mají zobrazit z popisu každého štítku.
- **Návštěvy** Zobrazí počet návštěv.

### Karta Sdílené rozvržení

![karta sdíleného rozvržení možností štítků](../../../cs/images/tags/tags-options/04-shared-layout-tab.png)

- **Pole filtru** Určuje, zda se má pro seznam zobrazit pole filtru. Výběrem možnosti Skrýt skryjete pole filtru.
- **Výběr zobrazení** Určuje, zda se má zobrazit nebo skrýt rozevírací seznam Výběr zobrazení.
- **Stránkování** Zobrazí nebo skryje podporu stránkování. Stránkování poskytuje odkazy na stránky v dolní části stránky, které uživateli umožňují přejít na další stránky. Jsou zapotřebí, pokud se informace nevejdou na stránku.
- **Výsledky stránkování** Zobrazí nebo skryje informace o výsledcích stránkování, například *Stránka 1 ze 4*.

### Karta Zadávání údajů

![karta zadávání údajů možností štítků](../../../cs/images/tags/tags-options/05-data-entry-tab.png)

- **Režim zadávání štítků** Režim Ajax vyhledává štítky během psaní a umožňuje jejich vytváření za běhu. Vnořené štítky zobrazí vnořený pohled se všemi dostupnými štítky.

### Karta Integrace

![možnosti značek karta označených položek](../../../cs/images/tags/tags-options/06-integration-tab.png)

- **Zobrazit odkaz na kanál** Zobrazí nebo skryje odkaz na kanál RSS. (Odkaz na kanál
  se ve většině moderních prohlížečů zobrazí jako ikona kanálu v adresním řádku).

## Tipy

- Pokud jste začínající uživatel, ponechte zde výchozí hodnoty,
  dokud se nedozvíte více o používání globálních možností.
- Pokud jste pokročilý uživatel, ušetřete čas vytvořením vhodných
  výchozích hodnot zde. Když nastavujete položky nabídky a vytváříte značky,
  budete moci u většiny možností přijmout výchozí hodnoty.

*Přeložil openai.com*