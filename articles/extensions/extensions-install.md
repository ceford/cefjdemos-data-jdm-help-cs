<!--
{
    "source": "https://docs.joomla.org/Help4.x:Extensions:_Install",
    "title": "Roz\u0161\u00ed\u0159en\u00ed: Instalace",
    "description": " ",
    "author": ""
}
-->

## Popis

Rozšíření slouží k přidání funkcí do Joomly!, které nejsou součástí
standardní instalace. Pro Joomlu! jsou k dispozici stovky rozšíření a
další jsou neustále vyvíjena.

Rozšíření se dělí do pěti typů:

- *Komponenta* je miniaplikace, která vykresluje hlavní část stránky.
  Příkladem komponent jsou Kontakty, Úvodní stránka a Zpravodajské
  kanály.
- *Modul* je menší rozšíření, které se obvykle používá k vykreslení
  malého prvku zobrazovaného na více stránkách. Příkladem modulů jsou
  Nabídky a Související položky.
- *Plugin* je část kódu, která se spustí, když v Joomle! nastane předem
  definovaná událost. Například editory jsou pluginy, které se spouštějí
  při otevření relace úprav.
- Rozšíření *Jazyk* umožňuje, aby byla Joomla! v uživatelské i
  administrátorské části zobrazena v libovolném jazyce, pro který existuje
  jazykové rozšíření. Joomla! tak může být vydána v novém jazyce bez
  změn v hlavním programu.
- *Šablona* určuje způsob zobrazení obsahu webu včetně umístění a
  rozvržení prvků, barev, písem atd. Šablony umožňují oddělit vzhled webu
  od jeho obsahu.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Instalační panel → Rozšíření**.

K dispozici jsou čtyři způsoby instalace. Pokud byla možnost **Instalovat
z webu** umístěna na začátek seznamu nebo pokud byla naposledy vybrána,
dojde ke krátké prodlevě, během níž Joomla stáhne počáteční výběr dat o
rozšířeních z adresáře rozšíření Joomla.

Běžné pořadí karet pro způsoby instalace je následující:

* Nahrát soubor balíčku
* Instalovat z adresáře
* Instalovat z URL
* Instalovat z webu

K instalaci daného rozšíření je potřeba pouze jeden způsob. Běžný postup
instalace rozšíření Joomly! je následující:

1.  Stáhněte jeden nebo více archivních souborů (obvykle ve formátu
    „.zip“ nebo „tar.gz“) z webu poskytovatele rozšíření do místního
    adresáře ve svém počítači. Upozorňujeme, že některá rozšíření se
    instalují jako jeden soubor (například jedna komponenta nebo modul),
    zatímco jiná rozšíření mohou mít dva nebo více souborů (například
    komponentu a modul). Pokud má rozšíření dvě nebo více částí, každá z
    nich může mít vlastní archivní soubor. Části mohou být také spojeny do
    souboru balíčku.
2.  Zvolte jeden z popsaných způsobů instalace rozšíření.
3.  Po dokončení se na obrazovce zobrazí zpráva **Úspěch** nebo
    **Neúspěch**.
4.  V závislosti na rozšíření může být nutné rozšíření povolit (například
    v seznamech modulů nebo pluginů).

## Karta Nahrát soubor balíčku

![Karta instalace rozšíření pro nahrání souboru balíčku](../../../cs/images/extensions/extensions-install/01-upload-package-file.png)

- Přetáhněte soubor nebo přejděte do umístění, kam jste stáhli archivní
  soubor rozšíření.

Nahrávání začne automaticky. Všimněte si **Maximální velikosti nahrávání:
32.00MB**, která je definována pro vaši instalaci. Pokud tuto hodnotu
nemůžete zvýšit, můžete použít možnost *Instalovat z adresáře*.

## Karta Instalovat z adresáře

![Karta instalace rozšíření z adresáře](../../../cs/images/extensions/extensions-install/02-install-from-folder.png)

1.  Vytvořte dočasný adresář na místním pevném disku a rozbalte archivní
    soubor rozšíření do tohoto dočasného adresáře.
2.  Pomocí FTP nahrajte obsah tohoto adresáře (včetně souborů a
    podadresářů) do adresáře na serveru.
3.  Do pole *Instalační adresář* zadejte adresář na serveru, do kterého
    jste nahráli soubory a podadresáře balíčku.
4.  Klikněte na tlačítko *Zkontrolovat a instalovat* a Joomla! nainstaluje
    obsah zadaného adresáře.

Upozorňujeme, že běžnou praxí je umístit složku obsahující rozbalené
rozšíření do složky tmp vašeho webu Joomla.

## Karta Instalovat z URL

![Karta instalace rozšíření z URL](../../../cs/images/extensions/extensions-install/03-install-from-url.png)

Místo stažení archivního souboru do místního počítače jednoduše zadejte
URL cílového archivního souboru. Poté klikněte na tlačítko „Zkontrolovat a
instalovat“ a Joomla! jej automaticky nainstaluje přímo z této URL.
*Upozorňujeme, že při použití této metody nebudete mít kopii archivního
souboru ve svém místním počítači.*

## Karta Instalovat z webu

Slouží k přímé instalaci rozšíření z adresáře rozšíření Joomla (JED).
Rozšíření můžete vybírat podle kategorie nebo vyhledávat podle části názvu.

![Karta instalace rozšíření z webu](../../../cs/images/extensions/extensions-install/04-install-from-web.png)

## Tipy

- Jak je uvedeno výše, jsou k dispozici čtyři alternativní metody instalace.
  Nejběžnější je metoda „Nahrát soubor balíčku“.
- Pokud chcete nainstalovat modul nebo plugin třetí strany, který patří ke
  komponentě, budete obvykle muset nainstalovat také komponentu,
  abyste mohli modul nebo plugin používat. To je obvykle popsáno v pokynech
  k instalaci rozšíření na webových stránkách autora.
- Podobně platí, že pokud odinstalujete komponentu třetí strany, která má také
  vlastní moduly nebo pluginy, tyto moduly a pluginy již nebude možné
  používat. Proto se obvykle doporučuje odinstalovat také tyto závislé
  moduly a pluginy.
- Některé komponenty vyvinuté vývojáři třetích stran mohou mít ve
  svém instalačním programu zahrnuty vlastní moduly nebo pluginy. V takovém
  případě se ujistěte, že jsou tyto adresáře modulů nebo pluginů zapisovatelné.
  Jinak nebude rozšíření fungovat správně.
- **BEZPEČNOSTNÍ VAROVÁNÍ:** Doporučujeme, abyste na svém webu používali pouze
  rozšíření třetích stran, která skutečně potřebujete. Nepoužívejte
  svůj produkční web k testování, protože tím můžete ohrozit svůj web
  i server. Nová rozšíření před nasazením na produkční web otestujte
  na místním testovacím webu.
- Neinstalujte rozšíření Joomla! stažená ze stránek
  [Warez](https://en.wikipedia.org/wiki/Warez), protože
  mohou být napadena virem nebo malwarem, který může způsobit škody
  na serveru a infikovat počítače vašich návštěvníků!
- Instalace ze vzdálené adresy URL může být nebezpečná. Z tohoto důvodu se
  při instalaci nových rozšíření obecně doporučuje používat možnosti
  „Instalovat z webu“, „Nahrát soubor balíčku“ nebo „Instalovat ze složky“.

*Přeloženo webem openai.com*