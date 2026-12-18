<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_List_All_Categories",
    "title": "Vypsat v\u0161echny kategorie",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ položky nabídky *Vypsat všechny kategorie ve stromu kategorií článků* se používá k zobrazení kategorií v hierarchickém seznamu. V závislosti na vybraných možnostech tohoto rozvržení můžete kliknutím na název kategorie zobrazit články v dané kategorii.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Podrobnosti](jdocmanual?article=help/menu-items-common/menu-item-details).
* [Karta Kategorie](jdocmanual?article=help/menu-items-common/menu-item-category).
* [Karta Rozvržení blogu](jdocmanual?article=help/menu-items-common/menu-item-blog-layout).
* [Karta Rozvržení seznamu](jdocmanual?article=help/menu-items-common/menu-item-list-layouts).
* [Karta Možnosti](jdocmanual?article=help/menu-items-common/menu-item-article-options).
* [Karta Integrace](jdocmanual?article=help/menu-items-common/menu-item-integration).
* [Karta Typ odkazu](jdocmanual?article=help/menu-items-common/menu-item-link-type).
* [Karta Zobrazení stránky](jdocmanual?article=help/menu-items-common/menu-item-page-display).
* [Karta Metadata](jdocmanual?article=help/menu-items-common/menu-item-metadata).
* [Karta Asociace](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Přiřazení modulů](jdocmanual?article=help/menu-items-common/menu-item-module-assignment).

## Jak získat přístup

V nabídce administrace vyberte **Nabídky → \[název nabídky\]**.

Přidání položky nabídky:

1.  Na panelu nástrojů vyberte tlačítko **Nový**.
2.  Vyberte tlačítko **Vybrat** u položky **Typ položky nabídky**.
3.  Vyberte položku **Články**.
4.  Vyberte položku **Vypsat všechny kategorie ve stromu kategorií článků**.

Úprava položky nabídky:

- vyberte ze seznamu **Název**

## Snímek obrazovky

![Položka nabídky Články Vypsat všechny kategorie, karta podrobností](../../../../cs/images/menu-items/articles/list-all-categories/01-details-tab.png)

## Pole formuláře

- **Název** Název, který se zobrazí pro tuto položku nabídky.
- **Alias** Interní název položky nabídky. Obvykle můžete toto pole ponechat prázdné a Joomla automaticky vyplní výchozí hodnotu podle názvu, malými písmeny a s pomlčkami místo mezer.

### Karta Podrobnosti

#### Levý panel

- **Typ položky nabídky** Typ položky nabídky vybraný při vytvoření této položky nabídky. Může jít o jeden z typů položek nabídky jádra nebo o typ položky nabídky poskytovaný nainstalovaným rozšířením.
- **Vybrat kategorii nejvyšší úrovně**
  - *Kořen* Zahrne všechny kategorie článků.
  - Jinak vyberte požadovanou kategorii nejvyšší úrovně. Všechny podkategorie vybrané kategorie se zobrazí v položce nabídky.
- **Odkaz** Systémem vygenerovaný odkaz pro tuto položku nabídky. Toto pole nelze změnit a slouží pouze pro informaci.
- **Cílové okno** Vyberte z rozevíracího seznamu.
- **Styl šablony** Vyberte z rozevíracího seznamu.

#### Pravý panel

- **Nabídka** Zobrazuje, ve které nabídce se odkaz zobrazí.

### Karta Kategorie

![Položka nabídky Články Vypsat všechny kategorie, karta kategorií](../../../../cs/images/menu-items/articles/list-all-categories/02-categories-tab.png)

- **Popis kategorie nejvyšší úrovně** Zobrazí popis kategorie nejvyšší úrovně.
- **Alternativní popis** Zadejte popis, který nahradí popis kategorie pro tuto položku nabídky.
- **Úrovně podkategorií** Určuje, kolik úrovní podkategorií se má zobrazit.
- **Prázdné kategorie** Zobrazí kategorie, které neobsahují žádné články ani podkategorie.
- **Popisy podkategorií** Zobrazí popis podkategorií.
- **Počet článků v kategorii** Zobrazí celkový počet článků v každé kategorii.

### Karta Rozvržení blogu

Možnosti rozvržení blogu určují vzhled podrobného zobrazení kategorie, pokud výsledkem je rozvržení blogu.

Formulář rozvržení blogu má jiné uspořádání než formulář popsaný výše ve Společných prvcích, ale pole jsou podobná.

### Karta Sdílené

Sdílené možnosti se použijí pro sdílené možnosti v seznamech, blogu a doporučených článcích, pokud nejsou změněny nastavením nabídky.

![Položka nabídky Články Vypsat všechny kategorie, karta kategorií](../../../../cs/images/menu-items/articles/list-all-categories/03-shared-tab.png)

- **Stránkování** Stránkování poskytuje odkazy na stránky v dolní části stránky, které uživateli umožňují přejít na další stránky. Jsou zapotřebí, pokud se články nevejdou na jednu stránku.
  - *Skrýt* Odkazy stránkování se nezobrazí. *Poznámka* Uživatelé nebudou moci přejít na další stránky.
  - *Zobrazit* Odkazy stránkování se zobrazí podle potřeby.
  - *Automaticky* Odkazy stránkování se zobrazí podle potřeby.
- **Souhrn stránkování** Zobrazí číslo aktuální stránky a celkový počet stránek (například *Stránka 1 ze 2*) v dolní části každé stránky.

## Tipy

- Kategorie lze *vnořovat* do úrovní, podobně jako složky na diskové
  jednotce. Teoreticky neexistuje žádné absolutní omezení počtu úrovní,
  které můžete mít. Z praktického hlediska se však doporučuje omezit
  počet úrovní na minimum. Rozvržení Zobrazit všechny kategorie nemusí
  fungovat správně, pokud je zobrazeno více než 5 úrovní.
- Pokud nastavíte názvy kategorií jako odkazy, uživatel může procházet
  kategorii do nižších úrovní. V takovém případě se mu obvykle zobrazí
  buď nabídka Seznam kategorií, nebo Blog kategorie, podle toho, která
  možnost je vybrána. Pokud pro tuto kategorii již existuje položka nabídky
  (například položka nabídky Blog kategorie), zobrazí se tato položka při
  procházení do nižších úrovní a nastavení této položky nabídky budou řídit
  zobrazení stránky. V opačném případě budou zobrazení stránky řídit
  nastavení aktuální položky nabídky Zobrazit všechny kategorie.
- Možnost procházení do seznamu nebo blogu můžete nastavit na 2 místech.
  - V části *Články: Možnosti* můžete nastavit výchozí hodnotu pro všechny kategorie.
  - V části *Kategorie: Upravit* můžete nastavit hodnotu pro konkrétní kategorii. Pokud je tato hodnota
    nastavena, přepíše výchozí hodnotu.
- Chcete-li přizpůsobit *Formát data*, můžete použít `D M Y` pro den, měsíc a rok nebo `d-m-y`
  pro krátkou verzi, například 17-08-05. Pokud pole ponecháte prázdné, použije se překlad klíče DATE_FORMAT_LC1
  z vašeho jazykového souboru.

*Přeložil openai.com*