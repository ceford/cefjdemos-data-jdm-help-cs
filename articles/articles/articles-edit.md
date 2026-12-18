<!--
{
    "source": "https://docs.joomla.org/Help4.x:Articles:_Edit",
    "title": "\u010cl\u00e1nky: Upravit",
    "description": " ",
    "author": ""
}
-->

## Popis

Tato stránka slouží k přidání nového článku nebo úpravě existujícího článku, obvykle
pomocí editoru Wysiwyg. Výchozím editorem je TinyMCE, ale pokud jsou nainstalovány
jiné editory, lze výchozí editor nastavit jinak pro celý web nebo pro jednotlivé uživatele.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Schéma](jdocmanual?article=help/common-elements/edit-schema).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta Asociace](jdocmanual?article=help/common-elements/edit-associations).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).
* [Vyskakovací okno Historie verzí](jdocmanual?article=help/common-elements/edit-version-history).

Nebo v článcích pro uživatele:

* [Přidání obrázku do článku](jdocmanual?article=user/articles/adding-an-image-to-an-article)

## Jak získat přístup

* V nabídce administrace vyberte **Obsah → Články**. Nebo...
* Na hlavním panelu vyberte **Články**. Poté...
    * V seznamu vyberte **Název** existujícího článku a upravte jej. Nebo...
    * Chcete-li vytvořit nový článek, vyberte na panelu nástrojů tlačítko **Nový**.
Nový článek můžete také vytvořit výběrem ikony **+** v nabídce nebo
na hlavním panelu.

## Snímek obrazovky

![Snímek obrazovky úprav článku](../../../cs/images/articles/articles-edit/01-content-tab.png)

## Pole formuláře

- **Název** Název tohoto článku.
- **Alias** Interní název tohoto článku. Obvykle můžete toto pole ponechat
  prázdné a Joomla doplní výchozí hodnotu podle názvu, ale malými písmeny
  a s pomlčkami místo mezer.

### Karta Obsah

#### Levý panel

- **Text článku** Zde zadáváte obsah článku.
    Joomla obsahuje 3 editory, výše je zobrazen výchozí Editor -
    TinyMCE.

    Rozbalovací seznam Obsah CMS umožňuje přístup k odkazům na článek,
    kontakt, pole, obrázek médií, nabídku, modul, zalomení stránky nebo
    zalomení Číst více.

    Symbol tří teček (<span class="icon-ellipsis-h"></span>) přepíná viditelnost
    dalších nástrojů.
- **Přepnout editor** Tlačítko pod editačním oknem umožňuje přepínat
    mezi editorem TinyMCE a režimem bez editoru. Díky tomu můžete zobrazit
    a někdy také opravit kód HTML.

#### Pravý panel

- **Stav** Stav publikování tohoto článku.
  - *Publikováno* Článek je viditelný ve frontendové části webu.
  - *Nepublikováno* Článek nebude ve frontendové části webu viditelný návštěvníkům.
    Může být viditelný přihlášeným uživatelům, kteří mají oprávnění
    upravovat stav článku.
  - *Archivováno* Článek se již nebude zobrazovat v položkách nabídky ani v seznamu kategorií.
  - *V koši* Článek je odstraněn z webu, ale stále se nachází v databázi.
- **Kategorie** Vyberte kategorii pro tento článek.
- **Doporučené** Vyberte Ano, pokud se má článek zobrazovat v doporučené položce nabídky.
- **Přístup** Vyberte úroveň přístupu pro zobrazení tohoto článku. Úrovně
  přístupu závisí na nastavení v části Uživatelé: Úrovně přístupu.
- **Jazyk** Vyberte jazyk tohoto článku. Pokud nepoužíváte vícejazyčnou
  funkci, ponechte výchozí hodnotu „Vše“.
- **Štítky** Přiřaďte tomuto článku štítky. Štítek můžete vybrat z
  předdefinovaného seznamu nebo
  zadat nový štítek napsáním jeho názvu do pole a stisknutím klávesy Enter.
- **Poznámka** Toto pole je obvykle určeno pro potřeby administrátora (například
  k zaznamenání informací o tomto článku) a nezobrazuje se ve frontendové
  části webu.
- **Poznámka k verzi** Volitelné pole k identifikaci verze tohoto
  článku v Historii verzí článku.

### Karta Obrázky a odkazy

**Poznámka:** Tuto kartu může uživatel s oprávněními administrátora skrýt v části
*Článek: Možnosti*. Umožňuje zobrazovat obrázky a odkazy v článcích pomocí
standardizovaných rozvržení.

![Karta Obrázky a odkazy při úpravě článku](../../../cs/images/articles/articles-edit/02-images-and-links-tab.png)

#### Úvodní obrázek

- **Úvodní obrázek** Kliknutím na tlačítko Vybrat vyberte obrázek, který se má
  zobrazit na pevném místě v úvodním textu tohoto článku. Otevře se okno,
  které umožňuje vybrat obrázek ze složky s obrázky.
- **Popis obrázku (alternativní text)** Nastavte atribut alt pro tento
  obrázek. Několik popisných slov pro čtečky obrazovky.
- **Bez popisu** Zaškrtněte v ojedinělém případě čistě dekorativního
  obrázku. Upozorňujeme, že pokud je popis obrázku prázdný a políčko Bez
  popisu není zaškrtnuto, obrázek nebude splňovat kritéria přístupnosti. Pokud
  je popis obrázku vyplněn, nemá toto políčko žádný účinek.
- **Třída obrázku** Přidejte libovolnou třídu CSS pro vlastní stylování.
  Například pro umístění obrázku použijte float-start nebo float-end.
- **Titulek** Vytvořte titulek pro tento obrázek.

#### Obrázek celého článku

- **Obrázek celého článku** Kliknutím na tlačítko Vybrat vyberte obrázek,
  který se zobrazí na pevném místě v úplném textu tohoto článku.
  Otevře se okno, které umožňuje vybrat obrázek ze složky s obrázky.
- **Popis obrázku (alternativní text)** Nastavte atribut alt pro tento
  obrázek. Několik popisných slov pro čtečky obrazovky.
- **Bez popisu** Zaškrtněte ve vzácném případě čistě dekorativního
  obrázku. Upozorňujeme, že pokud je popis obrázku prázdný a políčko Bez
  popisu není zaškrtnuto, obrázek nebude splňovat kritéria přístupnosti.
  Pokud je popis obrázku vyplněn, nemá toto políčko žádný účinek.
- **Třída obrázku** Přidejte libovolnou třídu CSS pro vlastní stylování.
  Pro umístění obrázku použijte například float-start nebo float-end.
- **Titulek** Zadejte volitelný titulek tohoto obrázku.

#### Odkaz A

- **Odkaz A** URL prvního odkazu, který se zobrazí na pevném místě v textu
  článku. Může jít o úplnou URL externího webu nebo odkaz na stránku na
  stejném webu.
- **Text odkazu A** Text použitý pro odkaz A. Pokud je prázdný, zobrazí se
  URL.
- **Cílové okno URL** Nastaví výchozí hodnotu cíle pro první odkaz v tomto
  článku. Možnosti jsou:
  - *Otevřít v nadřazeném okně* Otevře odkaz v hlavním okně prohlížeče
    a nahradí aktuální článek Joomla.
  - *Otevřít v novém okně* Otevře odkaz v novém okně prohlížeče.
  - *Otevřít ve vyskakovacím okně* Otevře odkaz ve vyskakovacím okně
    prohlížeče (bez úplných navigačních ovládacích prvků).
  - *Modální okno* Otevře odkaz v modálním vyskakovacím okně. Od Joomly 6
    může odkaz vést na externí zdroj nebo na skrytý text v aktuálním
    článku. V níže uvedeném příkladu by místní cíl odkazu byl
    *#my-popup-target* a text odkazu libovolný vhodný:
    ```html
    <div class="hidden">
        <div id="my-popup-target">
            <p class="p-3">Lorem ipsum dolor sit amet, cu vis velit signiferumque, eos no possim mollis facilisi.</p>
        </div>
    </div>
    ```

#### Odkaz B, Odkaz C

- Stejné možnosti jako u odkazu A.

### Karta Možnosti

**Poznámka**: Tuto kartu může uživatel s oprávněními správce skrýt v
části Článek: Možnosti. Jedná se o soubor možností sloužících k řízení
toho, jak se tento článek zobrazí ve frontendu.

![Karta Možnosti](../../../cs/images/articles/articles-edit/03-options-tab.png)

#### Rozvržení

- **Rozvržení** Použijte rozvržení z dodaného zobrazení článku nebo
  přepsání v šablonách.
- **Název** Zobrazí název článku.
- **Propojené názvy** Zobrazí název jako odkaz na článek.
- **Štítky** Zadejte štítky pro tento článek. Existující štítky vyberete
  zadáním prvních několika písmen nebo zde zadáním vytvoříte nové štítky.
- **Úvodní text**
  - *Zobrazit* Úvodní text článku se zobrazí na stránce s úplným článkem.
  - *Skrýt* Na stránce s úplným článkem se zobrazí pouze část článku za
    oddělením Číst dále.
- **Pozice informací o článku**
  - *Nad* Umístí blok s informacemi o článku nad text.
  - *Pod* Umístí blok s informacemi o článku pod text.
  - *Rozdělit* Rozdělí blok s informacemi o článku na 2 samostatné bloky.
    Jeden blok je nad textem a druhý pod ním.
- **Název informací o článku** Zobrazí nad blokem s informacemi o článku
  text „Podrobnosti“.

#### Kategorie

- **Kategorie** Zobrazí název kategorie článku.
- **Propojit kategorii** Zobrazí název jako odkaz na danou kategorii.
- **Nadřazená kategorie** Zobrazí název nadřazené kategorie článku.
- **Propojit nadřazenou kategorii** Zobrazí název jako odkaz na danou
  kategorii.

#### Asociace

- **Asociace** Zobrazí příslušné vlajky nebo kód jazyka.
  Pouze pro vícejazyčné weby.

#### Autor

- **Autor** Zobrazí autora článku.
- **Odkaz na kontaktní stránku autora** Zobrazí jej jako odkaz na rozvržení
  Kontakt pro daného autora. Poznámka: Autor musí být nastaven jako
  kontakt.

#### Datum

- **Datum vytvoření** Zobrazí datum vytvoření článku.
- **Datum úpravy** Zobrazí datum úpravy článku.
- **Datum zveřejnění** Zobrazí datum zahájení zveřejňování článku.

#### Možnosti

- **Navigace** Při zobrazení stránky obsahující celý článek zobrazí
  navigační odkazy *Předchozí* a/nebo *Další*.
- **Návštěvy** Zobrazí počet zobrazení článku uživatelem.
- **Neautorizované odkazy** Pokud je nastaveno Ano, zobrazí se úvodní text
  omezených článků. Kliknutí na odkaz Číst dále vyžaduje, aby se uživatelé
  přihlásili a zobrazili úplný obsah článku.
- **Umístění odkazů**
  - *Nad* Odkazy se zobrazí nad obsahem.
  - *Pod* Odkazy se zobrazí pod obsahem.
- **Text Číst dále** Přizpůsobte text, který se zobrazuje pro výchozí
  znění „Číst dále“.
- **Název stránky prohlížeče** Text názvu stránky prohlížeče, který se
  použije při zobrazení článku pomocí položky nabídky, která není typu
  článek. Pokud je prázdný, použije se místo něj název článku.

### Karta polí

Tato část zobrazuje vlastní pole definovaná pro tento článek. Jedná se o pole,
která nejsou přiřazena ke skupině polí. Každá skupina polí, pokud je definována,
se zobrazí jako samostatná karta.

![Karta polí](../../../cs/images/articles/articles-edit/04-fields-tab.png)

### Karta Konfigurovat obrazovku úprav

**Poznámka:** Uživatel s oprávněními správce může tuto kartu skrýt v části
Možnosti článku.

![Karta Konfigurovat obrazovku úprav](../../../cs/images/articles/articles-edit/05-configure-edit-screen-tab.png)

- **Možnosti publikování** Pokud je nastaveno Skrýt, karta Možnosti publikování
  se v administraci nezobrazí. Uživatelé administrace tak nebudou moci upravovat
  pole na této kartě. Tato pole budou vždy nastavena na své výchozí hodnoty.
- **Možnosti článku** Pokud je nastaveno Skrýt, karta Možnosti článku
  se v administraci nezobrazí. Uživatelé administrace tak nebudou moci upravovat
  pole na této kartě. Tato pole budou vždy nastavena na své výchozí hodnoty.
- **Obrázky a odkazy administrátora** Pokud je nastaveno Ano, zobrazí se karta
  Obrázky a odkazy.
- **Obrázky a odkazy ve frontendu** Pokud je nastaveno Ano, zobrazí se karta
  Obrázky a odkazy na obrazovce editoru článku ve frontendu.

## Tipy

- Existují 2 způsoby, jak vložit obrázek do článku pomocí editoru TinyMCE.
  1. Rozbalovací seznam *Obsah CMS* poskytuje přístup k obrazovce Médií.
  2. Rozbalovací seznam *Vložit* obsahuje jednoduchý formulář, který vyžaduje
    URL obrázku. Používá se pro externí obrázky.
- Vložení *Číst dále* šetří místo na stránce s rozvržením Doporučené nebo Blog
  tím, že zobrazí pouze první část článku. Vložení *Konce stránky* poskytuje
  vícestránkovou navigaci pro dlouhé články. V případě potřeby lze oba prvky
  použít v jednom článku. Například oddělovač *Číst dále* lze umístit za první
  odstavec a oddělovače *Konec stránky* za další skupiny odstavců, čímž vznikne
  vícestránkový článek. Na stránce Doporučené nebo Blog se až do výběru odkazu
  Číst dále uživateli nezobrazí žádná navigace mezi stránkami. Poté se zobrazí
  obsah článku s odkazy na každou stránku.

*Přeložil openai.com*