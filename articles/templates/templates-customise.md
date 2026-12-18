<!--
{
    "source": "https://docs.joomla.org/Help4.x:Templates:_Customise",
    "title": "\u0160ablony: P\u0159izp\u016fsoben\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Šablony: Přizpůsobení* slouží k úpravě zdrojového kódu šablony. Můžete 
vytvářet přepisy souborů php a soubory user.css a user.js, které se přidají
k verzím systému. Můžete vytvářet podřízené šablony, které umožní úpravu
hlavních souborů šablony s přepisy.

## Jak získat přístup

- V nabídce administrace vyberte **Systém → Panel šablon → Šablony webu**. Nebo...
- V nabídce administrace vyberte **Systém → Panel šablon → Šablony administrace**.
  Poté...
  - Vyberte název šablony ve sloupci **Šablona**.

## Snímek obrazovky

Obrazovky šablon administrace a webu používají stejné rozložení.
Zde je znázorněna obrazovka šablony webu.

![karta editoru přizpůsobení šablony cassiopeia](../../../cs/images/templates/templates-customise/01-editor-tab.png)

## Pole formuláře

### Karta Editor

- Vyberte soubor, který chcete upravit. Oblast pro úpravy zobrazuje text
  se zvýrazněnou syntaxí pro většinu typů souborů.

### Karta Vytvořit přepisy

![karta vytvoření přepisů šablony cassiopeia](../../../cs/images/templates/templates-customise/02-create-overrides-tab.png)

- Vyberte položku, kterou chcete přepsat. Položky označené plnou ikonou souboru
  se otevřou a zobrazí seznam položek. Položky označené překrývajícími se otevřenými
  a vyplněnými ikonami stránek vytvoří přepis okamžitě bez výzvy k potvrzení.
  Přepis se umístí na příslušné místo. Zobrazí se potvrzovací zpráva, například:
  *Přepis vytvořen v /templates/cassiopeia/html/mod_whosonline*.

### Karta Aktualizované soubory

![karta aktualizovaných souborů šablony cassiopeia](../../../cs/images/templates/templates-customise/03-updated-files-tab.png)

Pokud od vytvoření přepisů neproběhly žádné aktualizace šablony, bude tato karta
obsahovat jednoduchou zprávu:

<div class="alert alert-success">
Přepsané soubory jsou aktuální. Při poslední aktualizaci rozšíření ani Joomla
nebylo nic změněno.
</div>

Pokud aktualizace proběhly, tabulka zobrazí seznam přepisů, které
je třeba zkontrolovat.

### Karta Popis šablony

![karta popisu šablony cassiopeia](../../../cs/images/templates/templates-customise/04-template-description-tab.png)

- **Náhled a popis** Informace o této šabloně.

## Panel nástrojů

Upozorňujeme, že tlačítka panelu nástrojů se při výběru souboru k úpravě mění.

### Není vybrán žádný soubor

V horní části stránky uvidíte panel nástrojů zobrazený na výše uvedeném
snímku obrazovky. K dispozici jsou tyto funkce:

- **Vytvořit podřízenou šablonu** Vyberte tuto možnost pro vytvoření nové kompletní
  podřízené šablony. Budete vyzváni k zadání názvu nové podřízené šablony. K dispozici
  je také možnost Zavřít bez vytvoření nové podřízené šablony. Chcete-li novou
  podřízenou šablonu odstranit, vyberte tlačítko **Zavřít**, v panelu nástrojů
  seznamu šablon vyberte tlačítko Styly, zaškrtněte políčko šablony nové podřízené
  šablony a v panelu nástrojů vyberte možnost Odstranit.
- **Náhled šablony** Vyberte tuto možnost pro otevření výchozího zobrazení webu
  pomocí této šablony.
- **Spravovat složky** Vyberte tuto možnost pro vytvoření nové složky v hierarchii
  šablony. Zobrazí se vyskakovací okno. **Důležité:** Před vytvořením nové složky
  vyberte složku, ve které se má nová složka zobrazit.
- **Nový soubor** Vyberte tuto možnost pro vytvoření nového souboru nebo nahrání
  souboru z počítače do hierarchie šablony Joomla!. Zobrazí se vyskakovací okno.
  **Důležité:** Před vytvořením nového souboru vyberte složku, ve které se má
  nový soubor zobrazit.
- **Kontrola přepisů** Aktivuje se, když je na kartě *Přepisy* vybrán přepis.
  K dispozici jsou tyto možnosti:
  - Označit jako zkontrolované
  - Označit jako nezkontrolované
  - Odstranit záznam
- **Zavřít** Zavře aktuální obrazovku a vrátí se na předchozí obrazovku bez uložení
  případných provedených změn. Tato ikona panelu nástrojů se nezobrazuje,
  pokud vytváříte novou položku.
- **Nápověda** Otevře tuto obrazovku nápovědy.

### Je vybrán soubor

- **Uložit** Uloží položku a zůstane na aktuální obrazovce.
- **Uložit a zavřít** Uloží položku a zavře aktuální obrazovku.
- **Přejmenovat soubor** Vyberte soubor, který chcete upravit. Po výběru tlačítka
  Přejmenovat budete vyzváni k zadání nového názvu.
- **Odstranit soubor** Budete vyzváni k potvrzení nebo zrušení.
- **Kontrola přepisů** Aktivuje se, když je na kartě *Přepisy* vybrán přepis.
- **Zavřít soubor** Zavře otevřený soubor a vrátí se na kartu Editor.
- **Nápověda** Otevře tuto obrazovku nápovědy.

## Tipy

- Před úpravou souboru HTML a CSS šablony je dobré vytvořit zálohu upravovaného
  souboru. Tyto soubory můžete také upravovat mimo Joomla! pomocí editoru HTML
  nebo CSS dle vlastního výběru.

*Přeložil openai.com*