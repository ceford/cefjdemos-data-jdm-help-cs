<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Iframe_Wrapper",
    "title": "Ob\u00e1lka IFrame",
    "description": " ",
    "author": ""
}
-->

## Popis

Typ položky nabídky *Obálka IFrame* se používá k vytvoření stránky s vloženým
obsahem pomocí IFrame s možností nastavení velikosti, šířky a výšky iframe.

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

Vytvoření nové položky nabídky Obálka IFrame:

- V nabídce administrace vyberte **Nabídky → \[název nabídky\]**
  (například **Nabídky → Hlavní nabídka**). Poté...
  - Na panelu nástrojů vyberte tlačítko **Nový**. Poté...
  - Vyberte tlačítko pro výběr typu položky nabídky.
  - V modálním dialogu vyberte položku Uživatelé, aby se otevřel seznam, a poté
    vyberte položku nabídky **Obálka IFrame**.

Úprava existující položky nabídky *Obálka IFrame*:

- V seznamu *Nabídka: Položky* vyberte její název.

## Snímek obrazovky

![Karta podrobností obálky IFrame](../../../../cs/images/menu-items/wrapper/iframe-wrapper/01-details-tab.png)

## Pole formuláře

### Karta Parametry posuvníku

![Karta parametrů posuvníku obálky IFrame](../../../../cs/images/menu-items/wrapper/iframe-wrapper/02-scroll-bar-parameters-tab.png)

- **Šířka** Šířka okna IFrame. Zadejte počet pixelů nebo procento. Například
  *550* znamená 550 pixelů; *75%* znamená 75 % šířky kontejneru
  `<main>`. Absolutní počet pixelů může být větší než šířka kontejneru a způsobit
  problémy s rozvržením. Pokud si nejste jisti, zkuste 100 %.
- **Výška** Výška okna IFrame. Zadejte počet pixelů. Například *550* znamená
  550 pixelů.

### Karta Pokročilé

![Karta pokročilých nastavení obálky IFrame](../../../../cs/images/menu-items/wrapper/iframe-wrapper/03-advanced-tab.png)

- **Automatická výška** Automaticky nastaví výšku na výšku externí stránky.
  *Poznámka* – bude to fungovat pouze v případě, že je externí stránka ve
  **stejné doméně**. Například u `http://www.example.com` musí být externí html
  v kořenové struktuře souborů `example.com`. Subdomény nebudou fungovat,
  protože subdoména je považována za samostatnou doménu.
- **Automatické přidání** Automaticky přidá před webovou adresu http://. Tato
  funkce automaticky rozpozná URL, u které je již použito http:// nebo
  https://, a nepřidá je.
- **Líné načítání** ...

*Přeloženo openai.com*