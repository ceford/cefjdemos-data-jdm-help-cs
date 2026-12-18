<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Create_Article",
    "title": "Vytvo\u0159it \u010dl\u00e1nek",
    "description": " ",
    "author": ""
}
-->

## Popis

Položka nabídky *Vytvořit článek* umožňuje uživatelům odeslat článek prostřednictvím
rozhraní webu. Obvykle je tato možnost dostupná pouze uživatelům, kteří se
přihlásili do frontendu webu. Uživatelé musí mít oprávnění k vytváření článků.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Podrobnosti](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Typ odkazu](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Zobrazení stránky](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadata](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Asociace](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Přiřazení modulů](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak získat přístup

V nabídce administrace vyberte **Nabídky → \[název nabídky\]**.

Přidání položky nabídky:

1.  Na panelu nástrojů vyberte tlačítko **Nový**.
2.  Vyberte tlačítko *Vybrat* u položky **Typ položky nabídky**.
3.  Ve vyskakovacím dialogu vyberte položku **Články**.
4.  Vyberte položku **Vytvořit článek**.

Úprava položky nabídky:

- Ze seznamu vyberte **Název**

## Snímek obrazovky

![Karta podrobností položky nabídky Články – Vytvořit článek](../../../../cs/images/menu-items/articles/create-article/01-details-tab.png)

## Pole formuláře

- **Název** Název, který se zobrazí u této položky nabídky.
- **Alias** Interní název položky nabídky. Obvykle jej můžete ponechat
  prázdný a Joomla automaticky vyplní výchozí hodnotu Název malými písmeny
  a s pomlčkami místo mezer.

### Podrobnosti

#### Levý panel

- **Typ položky nabídky** Typ položky nabídky vybraný při vytvoření této položky
  nabídky. Může jít o jeden z typů položek nabídky jádra nebo o typ položky
  nabídky poskytovaný nainstalovaným rozšířením.
- **Odkaz** Odkaz pro tuto položku nabídky vygenerovaný systémem. Toto pole
  nelze změnit a slouží pouze pro informaci.
- **Cílové okno** Vyberte z rozevíracího seznamu.
- **Styl šablony** Vyberte z rozevíracího seznamu.

#### Pravý panel

- **Nabídka** Zobrazuje, ve které nabídce se odkaz zobrazí.

### Možnosti

![Karta podrobností položky nabídky Články – Vytvořit článek](../../../../cs/images/menu-items/articles/create-article/02-options-tab.png)

- **Konkrétní kategorie**
  - *Ano* Články budou přiřazeny k určené kategorii. Uživatel
    nebude moci vybrat kategorii.
  - *Ne* Uživatel může vybrat kategorii ze seznamu. Zobrazí se pouze
    kategorie, pro které má uživatel oprávnění *Vytvořit*.
- **Přesměrování po odeslání/zrušení** Vyberte stránku, na kterou bude uživatel
  po úspěšném odeslání článku přesměrován.
- **Vlastní přesměrování při zrušení**
  - *Ano* Nastaví stránku, na kterou bude uživatel přesměrován při zrušení
    odesílání článku.
  - *Ne* Po zrušení odesílání článku bude uživatel přesměrován na stránku
    *Přesměrování po odeslání/zrušení*.

## Příklad snímku obrazovky frontendu

Tento snímek obrazovky zobrazuje frontendovou šablonu jádra Joomla **Cassiopeia**
se všemi možnostmi rozvržení úprav nastavenými na „Skrýt“.

![articles-create-article-frontend.png](../../../../cs/images/menu-items/articles/create-article/03-frontend.png)

## Tipy

Neoprávněnému uživateli se při výběru položky nabídky
*Vytvořit článek* obvykle zobrazí chyba. Z tohoto důvodu je běžnou praxí nastavit
u položky nabídky úroveň přístupu k zobrazení tak, aby ji mohli zobrazit pouze
uživatelé oprávnění k přidávání článků.

*Přeložil openai.com*