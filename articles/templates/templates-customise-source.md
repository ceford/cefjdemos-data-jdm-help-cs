<!--
{
    "source": "https://docs.joomla.org/Help4.x:Templates:_Customise_Source",
    "title": "\u0160ablony: P\u0159izp\u016fsoben\u00ed zdroje",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
Tato stránka se zobrazuje v rejstříku stránek nápovědy, ale nepoužívá se prostřednictvím tlačítka Nápověda.
Jedná se o chybu, která bude pravděpodobně opravena.
</div>

## Popis

Na stránce *Šablony: Přizpůsobení zdroje* se upravuje zdrojový kód souborů
šablony. Poskytuje rozhraní s prostým textem pro úpravu souborů šablony.
Syntaxe programovacích jazyků HTML a PHP je zvýrazněna, aby byly zdrojové
soubory lépe čitelné. V záhlaví se jako název šablony zobrazuje slovo
*Zdroj*, například *(Cassiopeia)*.

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Panel šablon → Šablony webu**. Nebo...
- V nabídce administrátora vyberte **Systém → Panel šablon → Šablony administrace**.
  Poté...
  - Ve sloupci **Šablony** vyberte název šablony. Poté...
    - Na kartě Editor vyberte soubor, který chcete upravit.

## Snímek obrazovky

![Editor na kartě přizpůsobení šablony Cassiopeia](../../../cs/images/templates/templates-customise-source/01-editor-tab.png)

## Pole formuláře

### Karta Editor

- Vyberte soubor, který chcete upravit. Oblast úprav zobrazuje text se
  zvýrazněnou syntaxí pro většinu typů souborů.

### Karta Vytvořit přepsání

- Vyberte položku, kterou chcete přepsat. Pokud vyberete složku, rozbalí se a zobrazí
  seznam souborů. Pokud vyberete soubor, okamžitě se zkopíruje do složky html
  bez výzvy k potvrzení. Přepsání se umístí na příslušné místo. Zobrazí se
  potvrzovací zpráva, například:
  *Přepsání vytvořeno v /templates/cassiopeia/html/mod_whosonline*.

### Karta Aktualizované soubory

Pokud od vytvoření přepsání nedošlo k žádným aktualizacím šablony, bude tato karta
obsahovat jednoduchou zprávu:

- **Upozornění** Přepsané soubory jsou aktuální. Při poslední aktualizaci
  rozšíření nebo systému Joomla nebylo nic změněno.

Pokud došlo k aktualizacím, tabulka zobrazí seznam přepsání,
která je třeba zkontrolovat.

### Karta Popis šablony

- **Miniatura a popis** Informace o této šabloně.

## Panel nástrojů

Ikony panelu nástrojů se mění podle prováděné akce. Můžete vidět:

- **Uložit** Uloží položku a zůstane na aktuální obrazovce.
- **Uložit a zavřít** Uloží položku a zavře aktuální obrazovku.
- **Kopírovat šablonu** Zkopíruje aktuální šablonu. Dialogové okno vás vyzve
  k zadání nového názvu.
- **Náhled šablony** Výběrem otevřete web v nové kartě prohlížeče.
- **Spravovat složky** Umožňuje vytváření a mazání složek šablony
  pomocí dialogového okna.
- **Nový soubor** Umožňuje nahrát soubor z počítače do hierarchie souborů
  šablony pomocí dialogového okna.
- **Přejmenovat soubor** Vyberte soubor, který chcete upravit. Výběrem tlačítka Přejmenovat
  zobrazíte výzvu k zadání nového názvu.
- **Smazat soubor** Budete vyzváni k potvrzení nebo zrušení.
- **Zavřít soubor** Zavře otevřený soubor a vrátí se na kartu Editor.
- **Nápověda** Otevře tuto obrazovku nápovědy.

## Tipy

- Důležité: Výchozí soubory šablony nemažte pomocí FTP, protože to
  způsobí chybu ve frontendu i backendu.
- Před úpravou souboru HTML a CSS šablony je vhodné vytvořit
  zálohu upravovaného souboru. Tyto soubory můžete také upravovat
  mimo Joomla! pomocí editoru HTML nebo CSS podle vlastního výběru.

*Přeložil openai.com*