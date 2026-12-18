<!--
{
    "source": "https://docs.joomla.org/Help4.x:Templates:_Edit_Style",
    "title": "\u0160ablony: \u00daprava stylu",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Šablony: Úprava stylu* slouží k úpravě stylů šablon. Při první
instalaci šablony se pro ni vytvoří výchozí styl. Výchozí styl šablony
bude mít stejný název jako šablona s příponou *- Výchozí*. Chcete-li
vytvořit jinou variantu výchozího stylu šablony, zaškrtněte políčko
výchozího stylu a na panelu nástrojů stiskněte ikonu *Duplikovat*. Poté
duplikát upravte.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

- V nabídce administrace vyberte **Systém → Panel šablon → Styly šablon
  webu**. Nebo...
- V nabídce administrace vyberte **Systém → Panel šablon → Styly šablon
  administrace**. Poté...
  - Ve sloupci Styl vyberte název stylu šablony, který chcete upravit.

## Snímek obrazovky

![editor karty úprav stylu šablony cassiopeia](../../../cs/images/templates/templates-edit-style/01-details-tab.png)

## Pole formuláře

- **Název stylu** Název stylu. Tento název se zobrazí ve sloupci Styl
  na obrazovce *Šablona: Styly*.

### Karta Podrobnosti

- **Informace** Název šablony, indikátor Web nebo Administrace a stručný
  popis.

### Karta Rozšířené

![editor karty úprav stylu šablony cassiopeia](../../../cs/images/templates/templates-edit-style/02-advanced-tab.png)

Tato část nemusí být k dispozici u všech stylů. Pokud šablona, ze které
je styl odvozen, obsahuje konfigurovatelné možnosti, zobrazí se zde.
Právě tyto další konfigurovatelné možnosti umožňují mít více různých
stylů šablon s různými variantami těchto možností. Dostupné možnosti se
budou lišit podle toho, které možnosti zpřístupnil vývojář šablony.

### Nastavení barev Atum

Výchozí šablona administrace umožňuje experimentovat s barevnými
variantami. Uložte změny a prohlédněte si výsledek!

### Nastavení obrázků Atum

Můžete vybrat obrázek, který nahradí **Logo přihlášení** ve formuláři
přihlášení do administrace a **Logo značky** v titulním pruhu administrace
v rozšířeném i kompaktním režimu. Výchozími hodnotami jsou loga značky
Joomla. V titulním pruhu je slovo Joomla! přítomno ve verzi
**Velká značka** a vynecháno ve verzi **Malá značka**. Zvolte
**Přepnout nabídku** a změnu si prohlédněte.

Pokud zadáte vlastní malou značku, musíte také zadat přepsání stylu šířky.
Vytvořte za tímto účelem v kořenovém adresáři šablony soubor user.css
a vložte do něj následující kód, přičemž hodnotu 3rem nahraďte vhodnou
šířkou svého obrázku:

       .header .logo.small {
           width: 3rem;
       }

### Karta Přiřazení nabídky

![editor karty úprav stylu šablony cassiopeia](../../../cs/images/templates/templates-edit-style/03-menu-assignment-tab.png)

Tato část obsahuje všechny položky nabídek nakonfigurované na vašem webu
Joomla! Chcete-li použít aktuální styl na odpovídající webovou stránku
položky nabídky, zaškrtněte políčko vedle položky nabídky. Stisknutím
tlačítka *Přepnout výběr* můžete výběr položek nabídky invertovat.

**Poznámka** Pokud je políčko zašedlé a nelze jej zaškrtnout, může to být
proto, že položku nabídky používá jiný uživatel. Zda je tomu tak, můžete
ověřit na obrazovce správce nabídek příslušné nabídky. Pokud je vedle
položky nabídky symbol zámku, právě ji používá jiný uživatel.

*Přeloženo službou openai.com*