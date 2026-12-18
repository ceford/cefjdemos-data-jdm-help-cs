<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menus",
    "title": "Nab\u00eddky: \u00davod",
    "description": " ",
    "author": ""
}
-->

## Popis

Nabídky umožňují uživateli procházet web. Nabídka je objekt,
který obsahuje jednu nebo více položek nabídky. Každá položka nabídky odkazuje na
logickou stránku webu. K umístění nabídky na stránku je vyžadován modul nabídky.
Jedna nabídka může mít více než jeden modul. Jeden modul může například
zobrazovat pouze položky nabídky první úrovně a druhý modul může
zobrazovat položky nabídky druhé úrovně.

Stránka *Nabídky* poskytuje přehled nabídek dostupných na webu Joomla.
Obsahuje podrobnosti o počtu publikovaných, nepublikovaných a odstraněných
položek jednotlivých nabídek a názvy propojených modulů.

Postup přidání nabídky na web je obvykle následující:

1.  Vytvořte novou nabídku (pomocí této stránky).
2.  Vytvořte jednu nebo více nových položek nabídky. Každá položka nabídky bude
    mít konkrétní typ položky nabídky.
3.  Vytvořte jeden nebo více modulů nabídky, které nabídku zobrazí na webu.
    - Vyberte položky nabídky (stránky), na kterých se modul zobrazí.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Řazení položek seznamu](jdocmanual?article=help/common-elements/list-ordering).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak se dostat na stránku

- V nabídce administrace vyberte **Nabídky → Spravovat**.

## Snímek obrazovky

![seznam nabídek](../../../cs/images/menus/menus/01-menus-list.png)

## Záhlaví sloupců

- **Název** Název nabídky.
- **Položky nabídky** Odkaz na položky dané nabídky.
- **\# Publikováno** Počet publikovaných položek v této nabídce.
- **\# Nepublikováno** Počet nepublikovaných položek v této nabídce.
- **\# Odstraněno** Počet odstraněných položek v této nabídce.
- **Propojené moduly** Rozbalovací seznam zobrazuje název, úroveň přístupu a pozici v šabloně
  všech modulů nabídky přidružených k nabídce.

## Tipy

- Číslovaná tlačítka vedou na filtrovaný seznam položek dané nabídky.
- Nabídka by měla mít krátký popisný název vhodný pro použití v seznamech a
  rozbalovacích seznamech.
- *Popis* je užitečnou připomínkou účelu, pro který byla nabídka
  vytvořena.
- Pokud nabídka nemá žádné přidružené moduly, tlačítko ve sloupci *Propojené moduly*
  odkazuje na modální dialog *Přidat modul pro tuto nabídku*.
- Pokud odstraníte existující nabídku, nezapomeňte, že budou odstraněny také všechny položky nabídky
  příslušné nabídky. Zobrazí se varovná zpráva:

  **Opravdu chcete tyto nabídky odstranit? Potvrzením odstraníte
  vybrané typy nabídek, všechny jejich položky nabídky a přidružené moduly nabídky.**
- Hlavní nabídka obsahuje výchozí položku nabídky webu. **Neměla by být
  odstraněna**! Výchozí položka nabídky určuje stránku, která se zobrazí při
  návštěvě URL domény webu, například `www.example.com`. Pokud ji odstraníte, web nebude fungovat. Obvykle jde o položku nabídky *Domů*, ale lze nastavit libovolnou položku nabídky, včetně položky nabídky ve skryté nabídce. Pokud se výchozí položka nabídky změní, ujistěte se, že ani tato položka nabídky nebude odstraněna!

*Přeložil openai.com*