<!--
{
    "source": "https://docs.joomla.org/Help4.x:Articles:_Options",
    "title": "\u010cl\u00e1nky: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Články: Možnosti* slouží k nastavení globálních výchozích hodnot pro články.
Použijí se, když je u některé možnosti v položce nabídky Články vybrána volba
*Použít globální*. Chcete-li například zobrazit *Datum vytvoření* článku
v položkách nabídky Články, nastavte tuto možnost zde na *Zobrazit* a tato
hodnota se stane výchozí.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

Vyberte tlačítko **Možnosti** na panelu nástrojů libovolné stránky se seznamem *Články*.

## Snímek obrazovky

![Snímek obrazovky možností článků](../../../cs/images/articles/articles-options/01-articles-tab.png)

## Pole formuláře

### Karta Články

Tato nastavení se vztahují na rozvržení článků, pokud nejsou změněna pro konkrétní
položku nabídky nebo článek.

- **Zvolit rozvržení** Vybere výchozí hodnotu pro položky nabídky Jednotlivý článek.
- **Název** Zobrazí název článku.
- **Propojené názvy** Zobrazí název jako odkaz na článek.
- **Úvodní text**
  - **Zobrazit** Úvodní text článku se zobrazí v celém článku.
  - **Skrýt** V celém článku se zobrazí pouze část článku za oddělením Číst více.
- **Umístění informací o článku**
  - **Nad** Umístí blok s informacemi o článku nad text.
  - *Pod* Umístí blok s informacemi o článku pod text.
  - *Rozdělit* Rozdělí blok s informacemi o článku na 2 samostatné bloky.
    Jeden blok bude nad textem a druhý pod ním.
- **Název informací o článku** Zobrazí nad blokem s informacemi o článku slovo *Podrobnosti*.
- **Kategorie** Zobrazí název kategorie článku.
  - **Propojit kategorii** Zobrazí název jako odkaz na danou kategorii. Poznámka:
    Pomocí možnosti *Zvolit rozvržení* na kartě Kategorie lze nastavit buď rozvržení blogu, nebo seznamu.
- **Nadřazená kategorie** Zobrazí název nadřazené kategorie článku.
  - **Propojit nadřazenou kategorii** Zobrazí název jako odkaz na danou
    kategorii. Poznámka: Pomocí možnosti *Zvolit rozvržení* na kartě Kategorie
    lze nastavit buď rozvržení blogu, nebo seznamu.
- **Asociace** Zobrazí příslušné vlajky nebo kód jazyka.
  Pouze pro vícejazyčné weby.
  - **Použít obrázkové vlajky** Zobrazí volbu jazyka jako obrázkové vlajky, pokud je možnost Asociace
    nastavena na *Zobrazit*.
- **Autor** Zobrazí autora článku.
  - **Odkaz na kontaktní stránku autora** Zobrazí jej jako odkaz na rozvržení Kontakt
    pro daného autora. Poznámka: Autor musí být nastaven jako kontakt.
    Odkaz se také nezobrazí, pokud je pro kontakt zadána hodnota aliasu autora.
- **Datum vytvoření** Zobrazí datum vytvoření článku.
- **Datum úpravy** Zobrazí datum úpravy článku.
- **Datum zveřejnění** Zobrazí datum zahájení zveřejňování článku.
- **Navigace** Zobrazí navigační odkaz *Předchozí* nebo *Další*.
- **Odkaz „Číst více“** Zobrazí odkaz Číst více, který propojí část článku před
  oddělením Číst více se zbytkem článku.
- **Číst více s názvem**
  - *Zobrazit* Název článku je součástí odkazu Číst více. Odkaz bude
    ve formátu „Číst více: \[název článku\]“.
  - *Skrýt* Odkaz bude znít „Číst více“.
- **Omezení Číst více (znaky)** Maximální počet znaků z názvu, které se mají zahrnout. Poznámka:
  Tím lze zabránit tomu, aby se text Číst více stal příliš dlouhým, pokud má článek velmi dlouhý název.
- **Štítky** Zobrazí štítky každého článku.
- **Zaznamenávat zobrazení** Zaznamená počet zobrazení článku.
- **Zobrazení** Zobrazí počet zobrazení článku uživatelem.
- **Neautorizované odkazy**
  - *Ano* Úvodní text omezených článků se zobrazí. Kliknutí na odkaz Číst více
    vyžaduje, aby se uživatelé přihlásili a mohli zobrazit celý obsah článku.
  - *Ne* Články, k jejichž zobrazení není uživatel oprávněn (na základě
    úrovně přístupu k článku), se nezobrazí.
- **Umístění odkazů**
  - *Nad* Odkazy se zobrazí nad obsahem.
  - *Pod* Odkazy se zobrazí pod obsahem.

### Karta Úprava rozvržení

Tyto možnosti řídí rozvržení stránky pro úpravu článku.

![Karta úpravy rozvržení možností článků](../../../cs/images/articles/articles-options/02-editing-layout-tab.png)

- **Povolit CAPTCHA při odeslání** Vyberte zásuvný modul CAPTCHA,
  který bude použit ve formuláři pro odeslání článku. Pokud je vybrána
  možnost *Použít globální nastavení*, ujistěte se, že je v globální
  konfiguraci vybrán zásuvný modul CAPTCHA.
- **Možnosti publikování** Skrýt kartu Možnosti publikování
  v backendu při úpravě článků. To znamená, že uživatelé backendu
  nebudou moci upravovat pole na této kartě. Tato pole budou vždy
  nastavena na výchozí hodnoty.
- **Možnosti článku** Skrýt kartu Možnosti článku
  v backendu při úpravě článků. To znamená, že uživatelé backendu
  nebudou moci upravovat pole na této kartě. Tato pole budou vždy
  nastavena na výchozí hodnoty.
- **Možnosti obrazovky úprav** Skrýt kartu Konfigurace obrazovky úprav
  při úpravě článků.
- **Oprávnění článku** Skrýt kartu Oprávnění
  při úpravě článků.
- **Vícejazyčná propojení** Skrýt kartu Propojení
  při úpravě článků.
- **Povolit verze** Ukládat historii verzí článků a kategorií.
- **Maximální počet verzí** Maximální počet verzí, které se mají uchovávat
  pro článek nebo kategorii. Pokud je článek nebo kategorie uložen a
  bylo dosaženo maximálního počtu verzí, nejstarší verze bude
  automaticky odstraněna. Pokud je nastaveno „0“, verze nebudou nikdy
  automaticky odstraňovány.
- **Obrázky a odkazy ve frontendu** Skrýt kartu Obrázky a odkazy na obrazovce
  editoru článku ve frontendu.
- **Obrázky a odkazy správce** Skrýt kartu Obrázky a odkazy
  v backendu při úpravě článků.
- **Cílové okno adresy URL A** Nastavuje výchozí hodnotu cíle pro
  první odkaz v článku. Možnosti jsou:
  - *Otevřít v nadřazeném okně* Otevře odkaz v hlavním okně prohlížeče
    a nahradí aktuální článek Joomla.
  - *Otevřít v novém okně* Otevře odkaz v novém okně prohlížeče.
  - *Otevřít ve vyskakovacím okně* Otevře odkaz ve vyskakovacím okně prohlížeče (bez
    úplných navigačních ovládacích prvků).
  - *Modální okno* Otevře odkaz v modálním vyskakovacím okně.
- **Třída úvodního obrázku** Nastavuje atribut třídy pro úvodní obrázek
  vybraný v poli Úvodní obrázek.
- **Třída obrázku celého textu** Nastavuje atribut třídy pro obrázek
  celého článku vybraný v poli Obrázek celého článku.

### Karta Kategorie

Tato nastavení se použijí pro možnosti kategorií článků, pokud nejsou změněna
nastavením konkrétní kategorie nebo nabídky.

![Karta kategorie možností článků](../../../cs/images/articles/articles-options/03-category-tab.png)

- **Zvolit rozvržení** Vyberte výchozí rozvržení, které se zobrazí při
  výběru odkazu na kategorii.
- **Název kategorie** Zobrazit název kategorie.
- **Popis kategorie** Zobrazit popis kategorie.
- **Obrázek kategorie** Zobrazit obrázek kategorie.
- **Úrovně podkategorií** Určuje, kolik úrovní podkategorií se má
  zobrazit.
- **Prázdné kategorie** Zobrazit kategorie, které neobsahují žádné články
  ani podkategorie.
- **Zpráva při absenci článků** Zobrazit zprávu „V této kategorii nejsou žádné články“.
- **Nadpis podkategorií** Zobrazit podkategorie na stránce jako podnadpis.
- **Popisy podkategorií** Zobrazit popisy
  podkategorií.
- **\# článků v kategorii** Zobrazit počet celkového počtu
  článků v každé kategorii.
- **Štítky** Zobrazit štítky kategorie.

### Karta Kategorie

Tato nastavení se použijí pro možnosti kategorií článků, pokud nejsou změněna
nastavením konkrétní kategorie nebo nabídky.

![Karta kategorií možností článků](../../../cs/images/articles/articles-options/04-categories-tab.png)

- **Popis kategorie nejvyšší úrovně** Zobrazit popis kategorie
  nejvyšší úrovně.
- **Úrovně podkategorií** Určuje, kolik úrovní podkategorií se má
  zobrazit.
- **Prázdné kategorie** Zobrazit kategorie, které neobsahují žádné články
  ani podkategorie.
- **Popisy podkategorií** Zobrazit popis
  podkategorií.
- **\# článků v kategorii** Zobrazit počet celkového počtu
  článků v každé kategorii.

### Karta rozvržení blogu/hlavních článků

Tato nastavení se použijí pro rozvržení blogu nebo hlavních článků, pokud nejsou
 změněna pro konkrétní položku nabídky.

![Karta možností článků pro rozvržení blogu a hlavních článků](../../../cs/images/articles/articles-options/05-blog-layouts-tab.png)

- **# Úvodní články** Počet článků, které se zobrazí na celou
  šířku hlavní zobrazovací oblasti. „0“ znamená, že při použití celé šířky
  se nezobrazí žádné články. Pokud článek obsahuje oddělení „Číst dál...“,
  zobrazí se pouze část textu před oddělením (úvodní text).
- **Třída úvodního článku** Přidejte libovolnou třídu CSS pro přizpůsobení
  rozvržení. Okraj nahoře přidáte třídou boxed. Pro umístění obrázku
  použijte například image-left nebo image-right. Pro střídavé pořadí
  úvodních obrázků přidejte image-alternate.
- **# Úvodní články** Určuje počet článků, které se zobrazí
  po úvodním článku. Tyto články se zobrazí v počtu sloupců nastaveném
  níže v parametru Sloupce. Pokud článek obsahuje oddělení „Číst dál...“,
  zobrazí se pouze text před oddělením (úvodní text), po kterém následuje
  odkaz „Číst dál...“. Pořadí, ve kterém se články zobrazí, je určeno
  níže uvedenými parametry Pořadí kategorií a Pořadí článků.
- **Třída článku** Přidejte libovolnou třídu CSS pro vlastní stylování. Okraj
  nahoře přidáte třídou boxed. Pro umístění obrázku použijte
  například image-left nebo image-right. Pro střídavé pořadí úvodních obrázků
  přidejte image-alternate.
- **# Sloupce** Počet sloupců, které se použijí v oblasti úvodních článků.
  Obvykle se jedná o 1 až 3 sloupce (v závislosti na použité šabloně).
  Pokud je použit 1 sloupec, úvodní články se zobrazí na celou šířku
  zobrazovací oblasti stejně jako úvodní články.
- **Směr více sloupců** V rozvrženích blogu s více sloupci určuje,
  zda se mají články řadit dolů po sloupcích, nebo napříč sloupci.
  - *Dolů* Řadí články směrem dolů v prvním sloupci a poté pokračuje
    do dalšího sloupce.
  - *Napříč* Řadí články napříč sloupci a poté se vrací do prvního sloupce.
- **# Odkazy** Počet odkazů, které se zobrazí v oblasti odkazů
  na stránce. Tyto odkazy umožňují uživateli přejít na další články,
  pokud je článků více, než se jich vejde na první stránku rozvržení blogu.
- **Zahrnout podkategorie**
  - *Žádné* Zobrazí se pouze články z aktuální kategorie.
  - *Všechny* Zobrazí se všechny články z aktuální kategorie a všech podkategorií.
  - *1–5* Zobrazí se všechny články z aktuální kategorie a podkategorií
    až do uvedené úrovně včetně.
- **Proklikávací úvodní obrázek** Pokud je nastaveno Ano, kliknutí na úvodní
  obrázek zobrazí článek.

### Karta seznamových rozvržení

Tato nastavení se použijí pro možnosti seznamových rozvržení, pokud nejsou změněna
 pro konkrétní položku nabídky nebo kategorii.

![Karta možností článků pro seznamová rozvržení](../../../cs/images/articles/articles-options/06-list-layouts-tab.png)

- **Zobrazení výběru** Zobrazí ovládací prvek Zobrazit \#, který uživateli
  umožňuje vybrat počet zobrazených článků.
- **Pole filtru** Zobrazí v uživatelské části textové pole, pomocí kterého může
  uživatel filtrovat články. Možnosti při úpravě položky nabídky v administraci.
  - *Skrýt* Pole filtru se nezobrazí.
  - *Název* Filtrování podle názvu článku.
  - *Autor* Filtrování podle jména autora.
  - *Přístupy* Filtrování podle počtu přístupů k článku.
  - *Štítky* Filtrování podle štítků článku.
  - *Měsíc (publikování)* Filtrování podle měsíce publikovaných článků.
- **Záhlaví tabulky** Zobrazí v uživatelské části záhlaví v seznamu článků.
- **Datum** Zobrazí v seznamu datum.
  - *Skrýt* Nezobrazí se žádné datum.
  - *Vytvoření* Zobrazí datum vytvoření.
  - *Změny* Zobrazí datum poslední změny.
  - *Publikování* Zobrazí počáteční datum publikování.
- **Přístupy** Zobrazí počet přístupů k článkům.
- **Autor** Zobrazí jméno autora.
- **\# článků v seznamu** Počet článků zobrazených v seznamu.

### Sdílená karta

Tato nastavení se vztahují na sdílené možnosti v rozvrženích Seznam, Blog a Doporučené,
pokud nejsou změněna nastavením nabídky.

![Sdílené možnosti článků – karta](../../../cs/images/articles/articles-options/07-shared-tab.png)

- **Řazení kategorií**
  - *Bez řazení* Články jsou řazeny pouze podle řazení článků bez ohledu
    na kategorii.
  - *Název abecedně* Kategorie jsou zobrazeny v abecedním pořadí
    (A až Z).
  - *Název obráceně abecedně* Kategorie jsou zobrazeny v obráceném
    abecedním pořadí (Z až A).
  - *Řazení kategorií* Kategorie jsou řazeny podle hodnoty ve sloupci Řazení
    zadané v části Články: Kategorie.
- **Řazení článků**
  - *Nejnovější nejdříve* Články jsou zobrazeny od nejnovějších po nejstarší.
  - *Nejstarší nejdříve* Články jsou zobrazeny od nejstarších po nejnovější.
  - *Název abecedně* Články jsou zobrazeny podle názvu v abecedním
    pořadí (A až Z).
  - *Název obráceně abecedně* Články jsou zobrazeny podle názvu v
    obráceném abecedním pořadí (Z až A).
  - *Autor abecedně* Články jsou zobrazeny podle autora v
    abecedním pořadí (A až Z).
  - *Autor obráceně abecedně* Články jsou zobrazeny podle autora v
    obráceném abecedním pořadí (Z až A).
  - *Nejvíce zobrazení* Články jsou zobrazeny podle počtu zobrazení, od
    článku s největším počtem zobrazení po článek s nejmenším počtem zobrazení.
  - *Nejméně zobrazení* Články jsou zobrazeny podle počtu zobrazení, od
    článku s nejmenším počtem zobrazení po článek s největším počtem zobrazení.
  - *Řazení* Články jsou řazeny podle hodnoty ve sloupci Řazení zadané
    v části Články.
  - *Řazení obráceně* Články jsou řazeny opačně podle hodnoty ve sloupci
    Řazení zadané v části Články.
- **Datum pro řazení** Datum použité při řazení článků podle data.
  - *Vytvoření* Použije se datum vytvoření článku.
  - *Úpravy* Použije se datum úpravy článku.
  - *Publikování* Použije se datum zahájení publikování článku.
- **Stránkování** Stránkování poskytuje odkazy na stránky v dolní části
  stránky, které uživateli umožňují přejít na další stránky. Tyto odkazy jsou
  potřeba, pokud se články nevejdou na jednu stránku.
  - *Skrýt* Odkazy stránkování se nezobrazí. Poznámka: Uživatelé nebudou moci
    přejít na další stránky.
  - *Zobrazit* Odkazy stránkování se zobrazí, pokud jsou potřeba.
  - *Automaticky* Odkazy stránkování se zobrazí, pokud jsou potřeba.
- **Souhrn stránkování** Zobrazí číslo aktuální stránky a celkový počet stránek
  (např. „Stránka 1 ze 2“) v dolní části každé stránky.
- **Doporučené články**
  - *Zobrazit* Zobrazí doporučené i nedoporučené články.
  - *Skrýt* Zobrazí pouze nedoporučené články.
  - *Pouze* Zobrazí pouze doporučené články.

### Karta integrace

Tato nastavení určují, jak bude komponenta článků integrována s jinými
rozšířeními.

![Možnosti článků – karta integrace](../../../cs/images/articles/articles-options/08-integration-tab.png)

#### Panel informačních kanálů

- **Odkaz kanálu RSS** Pokud je nastaven na Zobrazit, zobrazí se v adresním
  řádku většiny prohlížečů odkaz na kanál v podobě ikony kanálu.
- **Zahrnout do kanálu**
  - *Úvodní text* V kanálu se zobrazí pouze úvodní text článku.
  - *Celý text* V kanálu se zobrazí celý text článku.
- **Odkaz „Číst dále“** Zobrazí v kanálu odkaz „Číst dále“.

#### Panel směrování

- **Odstranit ID z URL** Odstraní z odkazu databázové ID článků.

#### Panel vlastních polí

- **Upravit vlastní pole** Povolí vytváření vlastních polí.

#### Panel pracovního postupu

- **Povolit pracovní postup** Použije vlastní pracovní postupy ke správě článků.

## Tipy

- Začátečníci mohou ponechat výchozí hodnoty.
- Zkušení uživatelé mohou ušetřit čas vytvořením vhodných výchozích hodnot.
  Nové položky nabídky a články pak budou moci používat výchozí hodnoty pro
  většinu možností.
- Všechny zde nastavené hodnoty lze přepsat na úrovni položky nabídky, kategorie
  nebo článku.

*Přeloženo openai.com*