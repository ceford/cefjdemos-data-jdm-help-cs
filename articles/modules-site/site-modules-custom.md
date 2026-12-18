<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Modules:_Custom",
    "title": "Moduly: Vlastn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ modulu *Vlastní* umožňuje vytvořit samostatnou jednotku HTML,
kterou lze umístit na libovolné platné místo na stránce.

Existuje mnoho případů, kdy můžete chtít umístit volný kód HTML na
webovou stránku. Například můžete chtít vytvořit obrazovou mapu HTML nebo
zkopírovat kód HTML ze služby PayPal, Amazon nebo jiného webu.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panel nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Moduly: karta Moduly](jdocmanual?article=help/modules/modules-module-tab).
* [Moduly: karta Přiřazení nabídky](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Moduly: karta Pokročilé](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce správce vyberte **Systém → Panel pro správu → Moduly webu**. Poté...
  - Chcete-li vytvořit nový modul: vyberte na panelu nástrojů tlačítko **Nový**. Poté...
    - Vyberte požadovaný typ modulu.
  - Chcete-li upravit existující modul:
    - Vyhledejte modul v seznamu nainstalovaných modulů a vyberte
      odkaz s názvem ve sloupci **Název**.

## Snímek obrazovky

![karta vlastního modulu](../../../cs/images/modules-site/site-modules-custom/01-module-tab.png)

## Pole formuláře

- **Název** Název modulu. Toto je také název zobrazený
  pro modul v závislosti na poli formuláře *Zobrazit název*

### Karta Modul

#### Levý panel

- **Editor** Textové filtry Joomla a editor TinyMCE neumožňují zadávat
  určité značky HTML. 
  - Textové filtry lze nastavit na kartě *Textové filtry*
    v Globálním nastavení. Ve výchozím nastavení například skupiny uživatelů Host,
    Veřejnost a Registrovaní uživatelé nemohou zadávat žádný kód HTML do žádných polí formuláře.
  - Filtry TinyMCE lze nastavit v jeho zásuvném modulu. Ve výchozím nastavení není povoleno
    zadávání značek script, applet a iframe.

### Karta Možnosti

- **Připravit obsah** Volitelně připraví obsah pomocí zásuvných modulů obsahu Joomla.
- **Vybrat obrázek na pozadí** Pokud zde vyberete obrázek, bude
  automaticky vložen jako vložený styl pro obalující prvek div.

*Přeložil openai.com*