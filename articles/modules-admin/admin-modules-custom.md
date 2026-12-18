<!--
{
    "source": "https://docs.joomla.org/Help4.x:Admin_Modules:_Custom",
    "title": "Moduly: Vlastn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ modulu *Vlastní* umožňuje vytvořit samostatnou jednotku HTML
a následně ji umístit na libovolné platné místo na stránce.

Existuje mnoho případů, kdy se v rozhraní správce zobrazí HTML ve volném formátu.
Například dočasná systémová zpráva může být zobrazena 
nahoře na všech stránkách správce (pozice th customtop). Další stylování 
může být vyžadováno na kartě Rozšířené.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Moduly: Modul](jdocmanual?article=help/modules/modules-module-tab).
* [Karta Moduly: Rozšířené](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce správce vyberte **Systém → Správa panelu → Moduly správce**.
  Poté...
  - Chcete-li vytvořit nový modul: na panelu nástrojů vyberte tlačítko **Nový**.
    Poté...
    - Vyberte požadovaný typ modulu.
  - Chcete-li upravit existující modul:
    - Najděte modul v seznamu nainstalovaných modulů a vyberte
      odkaz s názvem ve sloupci **Název**.

## Snímek obrazovky

![karta nejnovějších článků modulů](../../../cs/images/modules-admin/admin-modules-custom/01-module-tab.png)

## Pole formuláře

- **Název** Název modulu. Toto je také název zobrazený
  pro modul v závislosti na poli formuláře *Zobrazit název*

### Karta Modul

#### Levý panel

- **Editor** Textové filtry Joomla a editor TinyMCE nepovolují zadávání
  určitých značek HTML. 
  - Textové filtry lze konfigurovat na kartě *Textové filtry* v Globální konfiguraci.
    Ve výchozím nastavení například skupiny uživatelů Host, Veřejnost a Registrovaní
    nemají povoleno zadávat žádný kód HTML do žádných polí formuláře.
  - Filtry TinyMCE lze konfigurovat v jeho zásuvném modulu. Ve výchozím nastavení nepovoluje
    zadávání značek script, applet a iframe.

*Přeložil openai.com*