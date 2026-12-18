<!--
{
    "source": "https://docs.joomla.org/Help4.x:Glossary",
    "title": "Glos\u00e1\u0159: \u00davod",
    "description": " ",
    "author": ""
}
-->

Glosář Joomla! je užitečný pro vysvětlení běžných termínů používaných
v tutoriálech Joomla!, obrazovkách nápovědy a pokročilé dokumentaci.

## Seznam řízení přístupu

## Alias

## Kotva

Kotva se vytváří pomocí značky `<a>` v HTML. Kotva umožňuje
umístit záložku dovnitř HTML stránky. V Joomla! můžete kotvu umístit
dovnitř článku (například pomocí editoru TinyMCE). To vám umožní
vytvořit odkaz, který přejde přímo na dané místo v článku.

Zdrojový kód HTML pro kotvu vypadá takto:

    <a name="my_anchor" title="My Anchor"></a>

Na kotvu ze stejné stránky můžete odkazovat pomocí kódu HTML

    <a href="#my_anchor" ></a>

Kliknutím na tento odkaz přejdete přímo na místo značky kotvy.

Na kotvu na jiné stránce můžete odkazovat připojením znaku „#“ a názvu
kotvy na konec URL. V předchozím příkladu, pokud by URL
článku byla `http://www.mysite.com/my_article.html`, mohli byste
na kotvu na této stránce odkazovat přímo pomocí URL
`http://www.mysite.com/my_article.html#my_anchor`.

## Článek

## Kaskádové styly (CSS)

Kaskádový styl nebo CSS se používá k řízení vzhledu
stránky XHTML. Soubor CSS například často řídí písmo,
okraje, barvu, grafiku pozadí a další aspekty vzhledu webové stránky.
CSS umožňuje oddělit obsah stránky XHTML od jejího vzhledu. V Joomla!
jsou soubory CSS (například template.css) obvykle součástí šablony.

**Viz také:** Šablona, Přípona třídy stránky, Přípona třídy modulu

## Kategorie

Každá část webu využívajícího Joomla! nebo jakéhokoli webu typu CMS potřebuje
způsob, jak logicky zobrazovat a ukládat svůj obsah. Obvyklým způsobem
je použití kategorií a podkategorií. Joomla! umožňuje více způsobů
zobrazování a používání obsahu řízeného kategorizací. Mezi typy obsahu,
které lze kategorizovat, patří články (hlavní obsah webových stránek),
bannery a kontakty.

Kategorie s názvem *Nezařazené* je výchozí kategorií přiřazenou většině
typů obsahu. Kategorie *Nezařazené* není popisná a měla by být
používána podle potřeby pro typy obsahu, které nespadají do konkrétní
kategorie.

Při vytváření a přiřazování kategorií byste měli mít naplánovanou strukturu.
Jako příklad uvádíme jeden ze způsobů kategorizace několika článků o ptácích:

- Vytvořte dvě kategorie článků nejvyšší úrovně s názvy *Zvířata* a *Rostliny*.
- V kategorii *Zvířata* vytvořte podkategorie s názvy *Ptáci* a
  *Savci*.
- V podkategorii *Ptáci vytvořte kategorie s názvy *Jestřábi*, *Papoušci*
  a *Vrabci*. Výsledná struktura kategorií je

```
- Animals
  - Birds
    - Hawks
    - Parrots
    - Sparrows
  - Mammals
```

Nyní můžete vytvořit více článků v podkategoriích Jestřábi, Papoušci a Vrabci
s použitím různých rodových nebo obecných názvů konkrétních
druhů těchto ptáků.

## Chrome

Viditelné prvky grafického rozhraní aplikace se někdy
označují jako *chrome*.

## Komponenta

## Jádro

Slovo *jádro* v Joomla! označuje distribuované soubory, které jsou
potřebné k vytvoření a správě webu využívajícího CMS Joomla!. Jádro Joomla
obsahuje všechny nezbytné funkce pro rychlé a snadné vytvoření a správu
nového webu.

## Prefix tabulky databáze

Prefix tabulky databáze je řetězec (dlouhý několik znaků), který se přidává
před název tabulek Joomla!. Použití prefixu umožňuje provozovat více
instalací Joomla! pomocí jediné databáze.

Prefix tabulky databáze lze nastavit během instalace. Jeho pozdější změna
je možná, ale vyžaduje přístup k databázi prostřednictvím
prostředku mimo Joomla! nebo rozšíření Joomla!, jako je Akeeba Admin Tools,
a způsobí určitou dobu nedostupnosti.

Vývojáři rozšíření musí k označení prefixu používat řetězec `#__`.
Ten bude za běhu nahrazen skutečným prefixem.

## Rozšíření

## LDAP

## Jazyk

Jazyky jsou možná nejzákladnějším a nejdůležitějším typem rozšíření. Jazyky
jsou distribuovány buď jako základní jazykový balíček, nebo jako jazykový balíček
rozšíření. Tyto balíčky se skládají ze souborů INI obsahujících dvojice
klíč/hodnota, které poskytují překlad statických textových řetězců ve zdrojovém
kódu Joomla!. To umožňuje internacionalizaci jádra Joomla! i komponent
a modulů třetích stran. Základní jazykové balíčky obsahují také metadatový
soubor XML popisující jazyk a poskytující informace o písmech používaných
pro generování obsahu PDF.

## Nabídka

V Joomla! je **nabídka** modul obsahující sadu **položek nabídky**, které slouží
k navigaci. Každá položka nabídky definuje URL stránky na webu. Obsahuje
nastavení, která řídí zobrazení obsahu stránky a její styl.

## Model-View-Controller

Joomla ve velké míře využívá návrhový
<a href="http://en.wikipedia.org/wiki/Model-view-controller"
class="external text" target="_blank"
rel="nofollow noreferrer noopener">Model-View-Controller</a>
pattern.

Když Joomla začne zpracovávat požadavek uživatele, například požadavek GET
na konkrétní stránku nebo požadavek POST obsahující data formuláře, jednou
z prvních věcí, které Joomla provede, je analýza URL s cílem určit,
která komponenta bude zodpovědná za zpracování požadavku, a předání
řízení této komponentě.

Pokud byla komponenta navržena podle vzoru MVC, předá řízení kontroleru.
Kontroler zodpovídá za analýzu požadavku a určení, které modely budou
potřeba k vyřízení požadavku a které zobrazení má být použito k odeslání
výsledků zpět uživateli.

Model zapouzdřuje data používaná komponentou. Ve většině případů budou
tato data pocházet z databáze, ať už z databáze Joomla, nebo z nějaké
externí databáze, ale model může získávat data také z jiných zdrojů,
například prostřednictvím API webových služeb běžícího na jiném
serveru. Model rovněž odpovídá za aktualizaci databáze, pokud je to
vhodné. Účelem modelu je oddělit kontroler a zobrazení od podrobností
způsobu získávání nebo úprav dat.

Zobrazení odpovídá za generování výstupu, který komponenta odešle do
prohlížeče. Pro všechny potřebné informace využívá model a vhodně je
formátuje. Například seznam datových položek načtených z modelu může
zobrazení obalit do tabulky HTML.

Protože je Joomla navržena jako vysoce modulární, výstup komponenty je
obvykle pouze částí celé webové stránky, kterou uživatel nakonec uvidí.
Jakmile zobrazení vygeneruje výstup, komponenta předá řízení zpět
frameworku Joomla, který následně načte a spustí šablonu. Šablona
zkombinuje výstup komponenty a všech modulů aktivních na aktuální stránce,
aby jej bylo možné doručit do prohlížeče jako jednu stránku.

Aby webovým designérům, kteří se mohou zabývat pouze vytvářením nových
návrhů, nikoli úpravou základního kódu, poskytla větší možnosti a
flexibilitu, rozděluje Joomla tradiční zobrazení na samostatné zobrazení
a rozvržení. Zobrazení načítá data z modelu stejně jako v tradičním
vzoru MVC, ale poté tato data pouze zpřístupní rozvržení, které odpovídá
za formátování dat pro prezentaci uživateli. Výhodou tohoto rozdělení je,
že systém šablon Joomla poskytuje jednoduchý mechanismus pro přepsání
rozvržení v šabloně. Tato přepsání rozvržení (často nazývaná „přepsání
šablony“, protože jsou součástí šablony, ačkoli ve skutečnosti dochází
k přepsání rozvržení) jsou součástí šablony a poskytují jejímu návrháři
úplnou kontrolu nad veškerým výstupem jádra Joomla a všech
nainstalovaných rozšíření třetích stran, která dodržují návrhový vzor MVC.

## Modul

## Přípona třídy modulu

Přípona třídy modulu je parametr používaný v modulech k přidání nové třídy CSS
modulu. Používá se společně se styly definovanými v souboru user.css
ke změně standardního vzhledu modulu.

Název nové třídy lze použít k přidání libovolného požadovaného stylu modulu,
aniž by bylo nutné znovu vytvářet veškerý existující kód CSS. Upozorňujeme,
že pokud vytvoříte nový název třídy, měl by být jedinečný a neměl by kolidovat
s žádnými existujícími názvy tříd.

## Pozice modulu

## Vzhled modulu

## PHP

PHP je skriptovací jazyk určený k vytváření dynamických webových
stránek. PHP se široce používá při vývoji webů a lze jej vkládat do
HTML. Obvykle běží na webovém serveru, kde jako vstup přijímá kód PHP a
jako výstup vytváří webové stránky. Joomla! je napsána především
v jazyce PHP.

## Přípona třídy stránky

Přípona třídy stránky je parametr používaný v položkách nabídky obsahu k přidání nové třídy CSS
do rozvržení stránky. Používá se společně se styly definovanými v souboru
user.css ke změně standardního vzhledu modulu.

Název nové třídy lze použít k přidání libovolného požadovaného stylu stránky, aniž
by bylo nutné znovu vytvářet veškerý existující kód CSS. Upozorňujeme, že pokud vytvoříte
nový název třídy, měl by být jedinečný a neměl by kolidovat s žádnými
existujícími názvy tříd.

## Oprava

## Zásuvný modul

## URL vhodné pro vyhledávače

URL vhodné pro vyhledávače je termín běžně zkracovaný jako SEF URL
nebo zkráceně SEF. Běžné URL v Joomla! vypadají například takto:

    http://www.yoursite.org/index.php?option=com_content&view=section&id=3&Itemid=41

Volitelně můžete nastavit, aby URL vypadala jako statické stránky HTML,
například takto:

    http://www.yoursite.org/faq.html

Pro generování SEF URL jsou k dispozici vestavěné možnosti. Ty se aktivují v
*Nastavení SEO* (optimalizace pro vyhledávače) na kartě Web stránky
Globální konfigurace. Existují také rozšíření třetích stran, která vytvářejí
SEF URL pro Joomla!.

## Rozdělené nabídky

Rozdělená nabídka znamená, že různé úrovně jedné nabídky jsou zobrazeny na
dvou nebo více místech jedné webové stránky.

Běžným požadavkem je například zobrazení nabídky položek nejvyšší úrovně
v horní části stránky. Po kliknutí na jednu z položek je uživatel
přesměrován na stránku, kde sekundární nabídka, například na levé straně
stránky, zobrazuje položky druhé úrovně v rámci vybrané položky nejvyšší
úrovně.

Nabídky se na stránce zobrazují na různých místech, ale souvisejí spolu,
protože jedna zobrazuje pouze položky nejvyšší úrovně, zatímco druhá
zobrazuje položky druhé úrovně. Tento princip lze rozšířit také o nabídky
pro položky třetí úrovně a další.

V Joomla lze tuto funkci implementovat pomocí jediné víceúrovňové nabídky
a následným vytvořením více modulů nabídky, z nichž každý odkazuje na jinou
úroveň.

## Šablona

Šablona je typ rozšíření Joomla!, který řídí vzhled stránky. 
- Šablona webu řídí veřejný vzhled obsahu webu. 
- Šablona administrace řídí vzhled webu pro administrativní úkoly, jako je 
  správa uživatelů, nabídek, článků, kategorií, modulů, komponent, pluginů 
  a šablon.

## Styl šablony

## Aktualizační balíček

Aktualizační balíček v Joomla! je balíček souborů obsahující soubory,
které se změnily mezi jednotlivými verzemi Joomla!. Po rozbalení tohoto
archivu nahradí starou verzi upravených souborů jejich novou verzí. Pokud
se například mezi verzemi 5.1 a 5.2 změnilo padesát souborů, aktualizační
balíček by obsahoval těchto padesát souborů a pokyny k provedení aktualizace.
Někdy zahrnuje také aktualizace databáze a odstranění souborů, které se již
nepoužívají.

*Přeloženo společností openai.com*