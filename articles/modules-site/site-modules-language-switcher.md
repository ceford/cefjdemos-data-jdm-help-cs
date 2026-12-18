<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Modules:_Language_Switcher",
    "title": "Moduly: P\u0159ep\u00edna\u010d jazyka",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ modulu *Přepínač jazyka* umožňuje přepínat mezi
dostupnými jazyky obsahu. Výběrem jazyka přejdete na
odpovídající stránku v daném jazyce.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Moduly: Karta Moduly](jdocmanual?article=help/modules/modules-module-tab).
* [Moduly: Karta Přiřazení nabídky](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Moduly: Karta Rozšířené](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Panel správy → Moduly webu**. Poté...
  - Chcete-li vytvořit nový modul: vyberte na panelu nástrojů tlačítko **Nový**. Poté...
    - Vyberte požadovaný typ modulu.
  - Chcete-li upravit existující modul:
    - Vyhledejte modul v seznamu nainstalovaných modulů a vyberte
      odkaz s názvem ve sloupci **Název**.

## Snímek obrazovky

![karta modulu přepínače jazyka](../../../cs/images/modules-site/site-modules-language-switcher/01-module-tab.png)

## Pole formuláře

- **Název** Název modulu. V závislosti na poli formuláře *Zobrazit název* se jedná také o název zobrazený
  u modulu

### Karta Moduly

#### Levý panel

- **Text před** Text nebo HTML, který se zobrazí nad
  přepínačem jazyka.
- **Text za** Text nebo HTML, který se zobrazí pod
  přepínačem jazyka.
- **Použít rozevírací seznam** Následující tři položky se mění pro hodnoty *Ano* a *Ne*
  - **Ne**
    - **Použít obrázkové vlajky** Pokud je nastaveno na *Ano*, zobrazí se volba jazyka jako 
    obrázkové vlajky. V opačném případě se použijí nativní názvy jazyků obsahu. Pokud je nastaveno na
    *Ne*, zobrazí se další pole: **Úplné názvy jazyků**, které pro každý jazyk zobrazuje
    dvoumístný kód jazyka velkými písmeny.
    - **Aktivní jazyk** Zobrazit či nezobrazit aktivní jazyk.
    Pokud je zobrazen, bude k prvku přidána třída `lang-active`.
    - **Vodorovné zobrazení** Ve výchozím nastavení je nastaveno na *Ano*, tedy se vytvoří
    vodorovně zobrazený seznam. Pro svislý seznam nastavte *Ne*.
  - **Ano** Položka *Aktivní jazyk* je zobrazena jako vybraná.
    - **Použít vlajky pro rozevírací seznam** Pokud je nastaveno na *Ano*, vlajka jazyka se umístí
      před název jazyka v rozevíracím seznamu. 
    - **Úplné názvy jazyků** Pokud je nastaveno na *Ne*, zobrazí se pro každý jazyk
      dvoumístný kód jazyka velkými písmeny.
    - **Aktivní jazyk** V rozevíracím seznamu nemá žádný účinek.

*Přeložil openai.com*