<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Modules:_Wrapper",
    "title": "Moduly: Ob\u00e1lka",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ modulu *Obálka* umožňuje zobrazit externí webovou stránku
v modulu. Funkce je stejná jako u *Obálky iFrame*,
kterou můžete přidat jako položku nabídky. Pokud je stránka, na kterou je obálka
odkazována, větší než rámeček, zobrazí se svislé a vodorovné posuvníky.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Moduly: karta Moduly](jdocmanual?article=help/modules/modules-module-tab).
* [Moduly: karta Přiřazení nabídky](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Moduly: karta Pokročilé](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Panel správy → Moduly webu**. Poté...
  - Chcete-li vytvořit nový modul: na panelu nástrojů vyberte tlačítko **Nový**. Poté...
    - Vyberte požadovaný typ modulu.
  - Chcete-li upravit existující modul:
    - Vyhledejte modul v seznamu nainstalovaných modulů a vyberte
      odkaz s názvem ve sloupci **Název**.

## Snímek obrazovky

![karta modulu obálky](../../../cs/images/modules-site/site-modules-wrapper/01-module-tab.png)

## Pole formuláře

- **Název** Název modulu. Jedná se také o název zobrazený
  pro modul v závislosti na poli formuláře *Zobrazit název*

### Karta Modulu

#### Levý panel

- **URL** URL webu nebo souboru, který chcete zobrazit v rámci iframe.
- **Automaticky přidat** Ve výchozím nastavení bude přidáno http://, pokud
  v zadané URL nerozpozná http:// nebo https://. To umožňuje
  tuto funkci vypnout.
- **Posuvníky** Zobrazit nebo skrýt vodorovné a svislé posuvníky.
- **Šířka** Šířka okna iFrame. Můžete zadat absolutní
  hodnotu v pixelech nebo relativní hodnotu přidáním znaku %.
- **Výška** Výška okna iFrame.
- **Automatická výška** Výška bude automaticky nastavena podle velikosti
  externí stránky. To bude fungovat pouze u stránek ve vaší vlastní doméně.
- **Ohraničení rámu** Zobrazit ohraničení rámu kolem iframe.
- **Název cíle** Název iFrame při použití jako cíl

*Přeložil openai.com*