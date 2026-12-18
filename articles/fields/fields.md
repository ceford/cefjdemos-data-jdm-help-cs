<!--
{
    "source": "https://docs.joomla.org/Help4.x:Component:_Fields",
    "title": "Komponenta: Pole",
    "description": " ",
    "author": ""
}
-->

## Popis

Pole se používají k zobrazení dalších atributů článků, kontaktů nebo uživatelů.
Data se zadávají ve formuláři úprav administrátora a zobrazují se na webu.
Příklad:

Předpokládejme, že píšete články o aspektech přírody, někdy o květinách a někdy
o zvířatech. Jedním z polí, které byste mohli chtít zaznamenávat a zobrazovat u obou,
je latinský název, k čemuž je zapotřebí textové pole. Dalším může být prostředí:
les, rybník, louka a podobně, k čemuž je zapotřebí rozevírací seznam. U květin můžete chtít
zaznamenávat období kvetení pomocí 4 zaškrtávacích polí, po jednom pro každé roční období,
nebo 12 zaškrtávacích polí, po jednom pro každý měsíc.

Prázdná pole ve vstupním formuláři se ve výstupu webu nezobrazují, takže můžete
ponechat všechna pole v jednom dlouhém seznamu. Obvykle je však lepší použít pro
články kategorie, například Květiny a Zvířata. Pole lze přiřadit
více než jedné kategorii. Pole Latinský název a Prostředí by tedy byla přiřazena
oběma kategoriím, ale Období kvetení by bylo přiřazeno pouze kategorii Květiny.

Pokud pole není přiřazeno ke skupině, zobrazí se ve formuláři úprav na kartě
Pole. Pokud je pole přiřazeno ke skupině, zobrazí se na kartě s názvem
dané skupiny. Pro skupinu Květiny tedy může být vhodné vytvořit skupinu
s názvem Údaje o květinách (nebo jen Květiny, ačkoli používání stejného názvu pro různé
věci může být matoucí). Pro ostatní společná pole můžete použít skupinu
Příroda.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Řazení položek seznamu](jdocmanual?article=help/common-elements/list-ordering).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).
* [Dávkové zpracování seznamu](jdocmanual?article=help/common-elements/list-batch-process).

### Související článek

* Delší příklad použití [polí a skupin polí](jdocmanual?article=user/fields/fields-and-field-groups) najdete v samostatném článku.
* Článek v magazínu komunity obsahuje použití vlastních polí
  v kategorii k [vytvoření banneru z popisu kategorie v Joomle](https://magazine.joomla.org/all-issues/july-2024/create-a-banner-from-joomla-s-category-description).

## Jak získat přístup

* V nabídce administrátora vyberte **Obsah → Pole**.
* V rozevíracím seznamu *Článek/Kategorie* vyberte **Články**.
  * Chcete-li přidat nové pole, vyberte na *panelu nástrojů* tlačítko **Nový**.
  * Chcete-li upravit existující pole, vyberte ze seznamu jeho **Název**.

**Poznámka:** K dispozici je rozevírací seznam, který umožňuje vytvářet pole pro
kategorii a poštu v komponentě Kontakt. K přípravě vhodných přepsání šablon
je zapotřebí určitá zkušenost s programováním.

## Snímek obrazovky

![Seznam polí článků](../../../cs/images/fields/fields/01-fields-list.png)

K dispozici je 16 typů polí, přičemž každý z nich je implementován jako plugin. V budoucnu
pravděpodobně přibudou další.

*Přeložil openai.com*