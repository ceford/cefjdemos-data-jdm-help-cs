<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Weblinks_Links_Edit",
    "title": "Webov\u00fd odkaz: Upravit",
    "description": " ",
    "author": ""
}
-->

## Popis

Tento formulář slouží k přidání nového webového odkazu nebo k úpravě
existujícího odkazu. Upozorňujeme, že před vytvořením prvního webového
odkazu musíte vytvořit alespoň jednu kategorii webových odkazů.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Vazby](jdocmanual?article=help/common-elements/edit-associations).

## Jak se dostat k této funkci

- V nabídce administrátora vyberte **Komponenty → Webové odkazy → Odkazy**. Poté...
- Chcete-li vytvořit nový odkaz, vyberte na panelu nástrojů tlačítko **Nový**. Nebo...
- Chcete-li upravit existující odkaz, vyberte v seznamu odkazů jeho název.

## Snímek obrazovky

![úprava webového odkazu, karta webový odkaz](../../../en/images/weblinks/weblinks-links-edit/01-edit-web-link-tab.png)

## Pole formuláře

#### Levý panel

- **URL** URL webového odkazu.
- **Popis** Popis položky. Popisy kategorií, podkategorií
  a webových odkazů se mohou zobrazovat na webových stránkách v závislosti na
  nastavení parametrů. Tyto popisy se zadávají pomocí stejného editoru,
  který se používá pro články.

### Karta Obrázky

![úprava webového odkazu, karta obrázků](../../../en/images/weblinks/weblinks-links-edit/02-images-tab.png)

- **První obrázek** Kliknutím na tlačítko Vybrat vyberte obrázek, který se má
  zobrazit u této položky na webu.
- **Obtékání obrázku** Určuje, kam umístit
  obrázek vzhledem k textu na stránce.
- **Alternativní text** Alternativní text pro návštěvníky, kteří nemají
  přístup k obrázkům. Tento text je nahrazen textem titulku, pokud je
  titulek k dispozici.
- **Titulek** Titulek obrázku.
- **Druhý obrázek** Kliknutím na tlačítko Vybrat vyberte obrázek, který se má
  zobrazit u této položky na webu.
- **Obtékání obrázku** (Použít globální nastavení/Vpravo/Vlevo/Žádné). Určuje, kam umístit
  obrázek vzhledem k textu na stránce.
- **Alternativní text** Alternativní text pro návštěvníky, kteří nemají
  přístup k obrázkům. Tento text je nahrazen textem titulku, pokud je
  titulek k dispozici.
- **Titulek** Titulek obrázku.

### Karta Publikování

![karta publikování úpravy webového odkazu](../../../en/images/weblinks/weblinks-links-edit/03-publishing-tab.png)

- **Zahájit publikování** Datum a čas zahájení publikování. Toto
  pole použijte, pokud chcete obsah zadat předem a poté jej nechat
  automaticky publikovat v budoucnu.
- **Ukončit publikování** Datum a čas ukončení publikování. Toto pole
  použijte, pokud chcete, aby byl obsah v budoucnu automaticky změněn
  na stav Nepublikováno (například když již není relevantní).
- **Datum vytvoření** Toto pole ve výchozím nastavení obsahuje aktuální
  čas, kdy byl článek vytvořen. Můžete zadat jiné datum a čas nebo
  kliknutím na ikonu kalendáře vyhledat požadované datum.
- **Vytvořil** Jméno uživatele Joomla!, který tuto položku vytvořil.
  Ve výchozím nastavení se použije aktuálně přihlášený uživatel. Pokud
  jej chcete změnit na jiného uživatele, kliknutím na tlačítko Vybrat
  uživatele vyberte jiného uživatele.
- **Alias autora** Toto volitelné pole umožňuje zadat alias tohoto
  autora pro tento článek. Díky tomu můžete pro tento článek zobrazit
  jiné jméno autora.
- **Datum úpravy** (Pouze informativní) Datum poslední úpravy.
- **Upravil** (Pouze informativní) Uživatelské jméno uživatele, který
  provedl poslední úpravu.
- **Revize** (Pouze informativní) Počet revizí této položky.
- **Návštěvy** Počet zobrazení položky.
- **ID** Jedná se o jedinečné identifikační číslo této položky, které
  automaticky přiřazuje Joomla!. Používá se k interní identifikaci
  položky a toto číslo nelze změnit. Při vytváření nové položky se v
  tomto poli zobrazuje hodnota 0, dokud nový záznam neuložíte. Poté je
  položce přiřazeno nové ID.
- **Popis metadat** Volitelný odstavec, který se použije jako popis
  stránky ve výstupu HTML. Obecně se zobrazí ve výsledcích vyhledávačů.
  Pokud jej zadáte, vytvoří se prvek HTML meta s atributem name
  nastaveným na hodnotu "description" a atributem content rovnajícím se
  zadanému textu.
- **Klíčová slova metadat** Volitelné zadání klíčových slov. Musí být
  zadána oddělená čárkami (například "kočky, psi, domácí zvířata") a lze
  je zadat velkými nebo malými písmeny. (Například "KOČKY" bude odpovídat
  slovům "kočky" nebo "Kočky").
- **Externí odkaz** Volitelný odkaz používaný k propojení s externími
  zdroji dat. Pokud jej zadáte, vytvoří se prvek HTML meta s atributem
  name nastaveným na hodnotu "xreference" a atributem content rovnajícím
  se zadanému textu.
- **Roboti** Pokyny pro webové „roboty“, kteří procházejí tuto stránku.
  - Použít globální nastavení: Použije hodnotu nastavenou v části Komponentaâ†’Možnosti pro tuto komponentu.
  - Indexovat, sledovat: Indexovat tuto stránku a sledovat odkazy na této stránce.
  - Neindexovat, sledovat: Tuto stránku neindexovat, ale odkazy na stránce
    přesto sledovat. Můžete to například použít u stránky s mapou webu,
    kde chcete, aby byly odkazy indexovány, ale nechcete, aby se tato
    stránka zobrazovala ve vyhledávačích.
  - Indexovat, nesledovat: Indexovat tuto stránku, ale nesledovat žádné
    odkazy na stránce. Můžete to například použít u kalendáře událostí,
    kde chcete, aby se stránka zobrazovala ve vyhledávačích, ale nechcete
    indexovat jednotlivé události.
  - Neindexovat, nesledovat: Tuto stránku neindexovat ani nesledovat
    žádné odkazy na stránce.
- **Práva k obsahu** Popište, jaká práva mají ostatní k použití tohoto
  obsahu.

### Karta Možnosti

![karta možností úpravy webového odkazu](../../../en/images/weblinks/weblinks-links-edit/04-options-tab.png)

- **Cíl** Jak otevřít odkaz. Možnosti jsou:
  - Otevřít v nadřazeném okně. Otevře odkaz v aktuálním okně prohlížeče
    a umožní navigaci vpřed a zpět.
  - Otevřít v novém okně. Otevře odkaz v novém okně prohlížeče
    a umožní navigaci vpřed a zpět.
  - Otevřít ve vyskakovacím okně. Otevře odkaz ve vyskakovacím okně.
  - Modální okno. Otevře odkaz v modálním okně.
- **Šířka** Šířka okna IFrame. Zadejte počet pixelů nebo procentuální
  hodnotu (%). Například "550" znamená 550 pixelů. "75%" znamená 75 %
  šířky stránky.
- **Výška** Výška okna IFrame. Zadejte počet pixelů nebo procentuální
  hodnotu (%). Například "550" znamená 550 pixelů. "75%" znamená 75 %
  výšky stránky.
- **Počítat kliknutí** Zda sledovat, kolikrát byl tento webový odkaz
  otevřen.

*Přeložil openai.com*