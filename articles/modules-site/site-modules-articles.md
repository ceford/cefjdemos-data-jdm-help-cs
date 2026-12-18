<!--
{
    "source": "https://docs.joomla.org/Help5.x:Site_Modules:_Articles",
    "title": "Moduly: \u010cl\u00e1nky",
    "description": " ",
    "author": ""
}
-->

## Popis

Modul **Články** zobrazuje seznam článků. Je určen k nahrazení
pěti dalších modulů článků:

* [Moduly: Články – Archivované](jdocmanual?article=help/modules-site/site-modules-articles-archived).
* [Moduly: Články – Kategorie](jdocmanual?article=help/modules-site/site-modules-articles-category).
* [Moduly: Články – Nejnovější](jdocmanual?article=help/modules-site/site-modules-articles-latest).
* [Moduly: Články – Nejčtenější](jdocmanual?article=help/modules-site/site-modules-articles-most-read).
* [Moduly: Články – Aktuality](jdocmanual?article=help/modules-site/site-modules-articles-newsflash).

Možnosti modulu **Články** se konfigurují především prostřednictvím čtyř karet:

- *Karta Možnosti filtrování* slouží k určení, které články se zobrazí.
- *Karta Možnosti zobrazení* určuje, jak se články v modulu zobrazí a které podrobnosti budou zahrnuty.
- *Karta Možnosti řazení* slouží ke konfiguraci pořadí článků.
- *Karta Možnosti seskupování* slouží ke konfiguraci pořadí článků.

**Důležité:** Modul se zobrazí pouze tehdy, když existuje jeden nebo více odpovídajících článků k zobrazení. Pokud je prázdný, modul se nezobrazí.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Moduly: Moduly](jdocmanual?article=help/modules/modules-module-tab).
* [Karta Moduly: Přiřazení k nabídce](jdocmanual?article=help/modules/modules-menu-assignment-tab).
* [Karta Moduly: Rozšířené](jdocmanual?article=help/modules/modules-advanced-tab).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce administrátora vyberte **Obsah → Moduly webu** nebo **Systém → Panel správy → Moduly webu**, případně na domovském panelu vyberte **Panel webu → Moduly**.
  Poté...
  - Chcete-li vytvořit nový modul: v seznamu *Moduly* vyberte na panelu nástrojů tlačítko **Nový**.
    Poté...
     - Vyberte modul **Články**.
  - Chcete-li upravit existující modul: vyhledejte modul v seznamu nainstalovaných modulů a vyberte odkaz s názvem ve sloupci **Název**.

## Snímek obrazovky

![Formulář modulu Články – karta modulu](../../../cs/images/modules-site/site-modules-articles/01-module-tab.png)

## Pole formuláře

### Karta modulu

#### Levý panel

- **Režim**
  - *Normální režim* nakonfiguruje modul tak, aby zobrazoval statický seznam článků.
  - *Dynamický režim* nakonfiguruje modul tak, aby zjistil, zda používá zobrazení kategorie, a podle toho zobrazil seznam článků v dané kategorii. Pokud je zvolen dynamický režim, je nejlepší ponechat modul nastavený na zobrazování na všech stránkách, protože modul dynamicky rozhodne, zda má něco zobrazit.
- **Články k zobrazení** Maximální počet článků, které se mají zobrazit.
- **Typ filtrování kategorií** Určuje, jak se články filtrují na základě kategorií uvedených v poli *Kategorie*.
  - *Zahrnout* Zobrazí se pouze články ze zadaných kategorií.
  - *Vyloučit* Články ze zadaných kategorií jsou vyloučeny.
- **Kategorie** Zobrazí nebo vyloučí články s vybranými kategoriemi. Toto nastavení funguje spolu s dalšími parametry filtrování.
- **Články z podkategorií** Zobrazuje se pouze tehdy, když je parametr *Vyloučit nebo zahrnout články* nastaven na *Zahrnout*. Zahrne nebo vyloučí články z kategorií, které jsou podkategoriemi kategorií uvedených v poli *Kategorie*.
- **Hloubka kategorie** Zobrazuje se pouze tehdy, když je parametr *Články z podkategorií* nastaven na *Zahrnout*. Určuje, kolik úrovní podkategorií se použije.
- **Vyloučit nebo zahrnout články** Zahrne nebo vyloučí konkrétní články.
- **Články k zahrnutí** Zobrazuje se pouze tehdy, když je parametr *Vyloučit nebo zahrnout články* nastaven na *Zahrnout*. Pokud je prázdné, zahrnou se všechny články — jinak se zahrnou pouze vybrané články.
- **Vyloučit aktuální článek** Zobrazuje se pouze tehdy, když je parametr *Vyloučit nebo zahrnout články* nastaven na *Vyloučit*. Vyloučí nebo zahrne aktuální článek.
- **Články k vyloučení** Zobrazuje se pouze tehdy, když je parametr *Vyloučit nebo zahrnout články* nastaven na *Vyloučit*. Určuje články, které mají být ze seznamu vyloučeny.

### Karta Možnosti zobrazení

![Karta formuláře modulu Články](../../../cs/images/modules-site/site-modules-articles/02-display-options-tab.png)

- **Pouze titulek (seznamy)** (*Ano/Ne*). Pokud je nastaveno na *Ano*, seznam článků obsahuje pouze titulky článků s odkazy na články. Všechny ostatní možnosti jsou skryté.
- **Rozvržení**
  - *Svislé* Články se zobrazují v jediném svislém sloupci.
  - *Vodorovné* Články se zobrazují v maximálně 1–4 svislých sloupcích v závislosti na šířce modulu; šířka modulu je určena pozicí modulu, rozvržením stránky, šablonou, šířkou obrazovky, šířkou zobrazení v prohlížeči a dalšími faktory. 
- **Max. počet sloupců** Tato možnost se zobrazí pouze při nastavení rozvržení na Vodorovné. Určuje maximální počet sloupců ve vodorovném rozvržení (*2–4*).
- **Titulek článku** Zobrazí nebo skryje titulek článku.
- **Úroveň nadpisu** Tato možnost se zobrazí pouze při nastavení položky *Titulek článku* na *Zobrazit*. Určuje úroveň HTML nadpisu titulku článku (*h1–h5, žádná*). 
- **Odkaz titulku** Tato možnost se zobrazí pouze při nastavení položky *Titulek článku* na *Zobrazit*. 
  - *Ano* Titulek je hypertextový odkaz na článek.
  - *Ne* Titulek není hypertextovým odkazem na článek.
- **Autor** Zobrazí nebo skryje autora článku.
- **Kategorie** Zobrazí nebo skryje kategorii článku.
- **Odkaz kategorie** Zobrazí se pouze v případě, že je *Kategorie* zobrazena.
  - *Zobrazit* Propojí titulek kategorie s její stránkou.
  - *Skrýt* Zobrazí titulek kategorie, ale nevytvoří na něj odkaz.
- **Datum** Zobrazí nebo skryje datum článku.
- **Pole data** Tato možnost se zobrazí pouze při nastavení položky *Datum* na *Zobrazit*. Určuje, které datum článku se zobrazí: *Datum vytvoření/Datum úpravy/Datum zahájení publikování*.
- **Formát data** Tato možnost se zobrazí pouze při nastavení položky *Datum* na *Zobrazit*. Určuje formát data, například Y-m-d H-i-s. Informace o formátování naleznete v [příručce PHP](https://www.php.net/manual/en/datetime.format.php).
- **Zobrazení** Zobrazí nebo skryje počet zobrazení článku.
- **Rozvržení informací o článku** Zobrazí se pouze v případě, že je zobrazena některá z výše uvedených metadatových položek (*Autor, Kategorie, Datum nebo Zobrazení*). Určuje, jak se zobrazují metadata článku:
  - *Více řádků* Každý parametr se zobrazí na vlastním řádku.
  - *Jeden řádek* Parametry se zobrazí vedle sebe na jednom řádku, který se může v závislosti na jejich velikosti a šířce modulu zalamovat.
- **Štítky** Zobrazí nebo skryje štítky článku.
- **Spouštět události zásuvných modulů** Nastavením na *Ano* se spustí další události zásuvných modulů pro zobrazení dalšího obsahu, například vlastních polí nebo informací o hlasování.
- **Úvodní text** Zobrazí nebo skryje úvodní text článku. Množství zobrazeného textu je řízeno parametrem *Limit úvodního textu (znaky)*.
- **Limit úvodního textu (znaky)** Tato možnost se zobrazí pouze při nastavení položky *Úvodní text* na *Zobrazit*. Určuje počet zobrazených úvodních znaků. Pokud je nastaven na 0, zobrazí se text celého článku. 
- **Zobrazit obrázky článku** Tato možnost se zobrazí pouze při nastavení položky *Úvodní text* na *Zobrazit* a nastavení položky *Limit úvodního textu (znaky)* na nulu (čímž se zobrazí celý text článku). Pokud je nastaveno na *Zobrazit*, obrázky článku se zobrazí společně s textem.
- **Zobrazit úvodní/celý obrázek** Zobrazí úvodní obrázek článku, celý obrázek článku nebo žádný obrázek nad titulkem a podrobnostmi článku.
- **Odkaz „Číst dále“** Zobrazí nebo skryje odkaz „Číst dále“ pod podrobnostmi článku.
- **„Číst dále“ s titulkem** Tato možnost se zobrazí pouze při nastavení možnosti *Číst dále* na *Zobrazit*. Přidá titulek k odkazu *Číst dále*.
- **Limit „Číst dále“ (znaky)** Tato možnost se zobrazí pouze při nastavení možnosti *„Číst dále“ s titulkem* na *Zobrazit*. Určuje maximální počet znaků titulku, které se zobrazí v odkazu *Číst dále*.

### Karta Možnosti filtrování

![Karta formuláře modulu článků](../../../cs/images/modules-site/site-modules-articles/03-filtering-options-tab.png)

- **Vybrané články**
  - *Zobrazit* Umožní zobrazení vybraných článků v seznamu.
  - *Skrýt* Vyloučí vybrané články ze seznamu.
  - *Pouze* Zobrazí v seznamu pouze vybrané články.
- **Archivované články** Určuje, jak se archivované články zobrazí v seznamu.
  - *Žádné* Vyloučí archivované články ze seznamu.
  - *Pouze* Zobrazí v seznamu pouze archivované články.
- **Štítky** Pokud jsou zadány, omezí seznam pouze na články, které obsahují alespoň jeden ze zadaných štítků.
- **Typ filtrování podle autora** Filtruje seznam podle autora.
  - *Včetně* Omezí seznam pouze na články od zadaných autorů.
  - *Mimo* Vyloučí články od zadaného autora.
  - *Pouze od aktuálního uživatele* Zobrazí pouze články, jejichž autorem je aktuální uživatel.
- **Autoři** Seznam autorů, které zahrnout nebo vyloučit.
- **Typ filtrování podle aliasu autora** Filtruje seznam podle aliasu autora.
  - *Včetně* Omezí seznam pouze na články od zadaných aliasů autorů.
  - *Mimo* Vyloučí články od zadaných aliasů autorů.
- **Aliasy autorů** Seznam aliasů autorů, které zahrnout nebo vyloučit.
- **Filtrování podle data** Určuje, jak se články filtrují podle data.
  - *Vypnuto* Filtrování podle data není aktivní.
  - *Rozsah dat* Omezí seznam na články s daty spadajícími do zadaného rozsahu dat.
  - *Relativní datum* Omezí seznam na články spadající do zadaného počtu dnů od aktuálního data.
- **Pole rozsahu dat** Tato možnost se zobrazí pouze tehdy, když je *Filtrování podle data* nastaveno na *Rozsah dat* nebo *Relativní datum*. Určuje, které datum článku se použije při filtrování podle data (*Datum vytvoření/Datum úpravy/Datum zahájení publikování*).
- **Počáteční datum rozsahu** Tato možnost se zobrazí pouze tehdy, když je *Filtrování podle data* nastaveno na *Rozsah dat*. Určuje počáteční datum a čas filtru rozsahu dat.
- **Do data** Tato možnost se zobrazí pouze tehdy, když je *Filtrování podle data* nastaveno na *Rozsah dat*. Určuje koncové datum a čas filtru rozsahu dat.
- **Relativní datum** Tato možnost se zobrazí pouze tehdy, když je *Filtrování podle data* nastaveno na *Relativní datum*. Určuje počet dnů vzhledem k aktuálnímu datu, které se mají zahrnout do seznamu článků.

### Karta Možnosti řazení

![Karta formuláře modulu článků](../../../cs/images/modules-site/site-modules-articles/04-ordering-options-tab.png)

- **Pole článku, podle kterého řadit**
  - *Pořadí článků* Pořadí, ve kterém jsou články ručně uspořádány na obrazovce administrace *Obsah > Články*.
  - *Pořadí vybraných článků* Pořadí, ve kterém jsou vybrané články uspořádány na obrazovce administrace *Obsah > Vybrané články*.
  - *Počet zobrazení* Řazení podle počtu zobrazení stránek (zobrazení).
  - *Název* Řazení podle názvu článku.
  - *ID* Řazení podle číselného identifikátoru článku.
  - *Alias* Navigační alias článku.
  - *Datum vytvoření/Datum úpravy/Datum zahájení publikování/Datum ukončení publikování* Řazení podle data článku.
  - *Náhodné* Náhodné pořadí při každém přístupu na stránku nebo jejím obnovení. *Směr řazení* se ignoruje.

### Karta Možnosti seskupování

![Karta formuláře modulu článků](../../../cs/images/modules-site/site-modules-articles/05-grouping-options-tab.png)

*Pole seskupování podle data* a *Formát zobrazení měsíce a roku* jsou viditelná pouze tehdy, když je vybráno seskupování související s datem.

- **Seskupování článků**
  - *Žádné* Bez seskupování.
  - *Rok* Zobrazí rok jako nadpisy.
  - *Měsíc a rok* Zobrazí měsíc a rok jako nadpisy.
  - *Autor* Zobrazí *Alias autora* nebo *Autora* jako nadpisy.
  - *Kategorie* Kategorie se zobrazí jako nadpisy.
  - *Štítky* Štítky se zobrazí jako nadpisy. Články s více štítky se zobrazí pod více nadpisy.
- **Pole seskupování podle data** Zobrazí se pouze při výběru možností *Rok* nebo *Měsíc a rok*. Datum článku, podle kterého se má seskupovat (*Datum vytvoření/Datum úpravy/Datum zahájení publikování*).
- **Formát zobrazení měsíce a roku** Zobrazí se pouze při výběru možností *Rok* nebo *Měsíc a rok*. Určuje, jak se má zobrazit nadpis měsíce a roku. Informace o formátování naleznete v [příručce PHP](https://www.php.net/manual/en/datetime.format.php).
- **Směr seskupování** Určuje, jak se mají řadit nadpisy skupin (*Vzestupně/Sestupně*).

## Snímek obrazovky front endu

*Obrázky příkladů webu front endu byly pořízeny s šablonou Cassiopeia.*

Modul článků v pravém postranním panelu zobrazující pouze názvy.

![Snímek obrazovky webu s modulem zobrazujícím pouze názvy článků](../../../en/images/modules-site/site-modules-articles/06-site-titles.png)

Modul článků v pravém postranním panelu zobrazující název, autora a datum.

![Snímek obrazovky webu s modulem zobrazujícím názvy, autory a data článků](../../../en/images/modules-site/site-modules-articles/07-title-author-date.png)

Modul článků v hlavní horní oblasti zobrazující úvodní text a obrázek a tlačítko *Číst dál*.

![Snímek obrazovky webu s modulem v horní oblasti a tlačítkem Číst dál](../../../en/images/modules-site/site-modules-articles/08-top-text-image-readmore.png)

Modul článků v hlavní horní oblasti nakonfigurovaný pro vodorovné rozvržení s úvodním textem a obrázkem a tlačítkem *Číst dál*.

![Snímek obrazovky webu s modulem zobrazujícím úvodní text článku, obrázek a tlačítko Číst dál](../../../en/images/modules-site/site-modules-articles/09-text-image-readmore.png)

## Příklady konfigurace

Modul článků zobrazuje seznam článků v různých formátech a rozvrženích. Byl navržen s cílem vytvořit jediný vysoce konfigurovatelný modul schopný nahradit omezenou funkcionalitu pěti samostatných modulů článků. Tato část nabízí jednoduché příklady konfigurace modulu pro každou z těchto rolí.

## Články – Archivované

Modul *Články – Archivované* zobrazuje seznam nadpisů měsíců/roků pro měsíce obsahující archivované články. Nadpis je odkazem na zobrazení archivovaných článků, kde jsou zobrazeny jednotlivé články. Modul *Články* lze nakonfigurovat tak, aby dosáhl podobného výsledku.

**Nastavení konfigurace**

| Karta              | Parametr          | Nastavení |
|-------------------|--------------------|---------|
| Možnosti zobrazení   | Pouze název (seznamy) | Ano     |
| Možnosti filtrování | Archivované články  | Pouze    |
| Možnosti seskupování  | Seskupování článků   | Měsíc a rok |
| Možnosti seskupování  | Formát zobrazení měsíce a roku | F, Y |

![Porovnání archivovaných článků při použití jednotlivých metod](../../../en/images/modules-site/site-modules-articles/10-config-archived.png)

<big>*Poznámky*</big>

Modul *Články – Archivované* zobrazuje jediný odkaz na stránku archivovaných článků, která zobrazuje seznam archivovaných článků a umožňuje upravit datum archivu. Modul *Články* zobrazuje seznam článků přímo – seskupení podle měsíce a roku je volitelné. Seznam lze přesně filtrovat pomocí mnoha různých dostupných ovládacích prvků a k dispozici je široká škála možností zobrazení dalších podrobností článků. 

## Články – Kategorie

Modul *Články – Kategorie* zobrazuje seznam odkazů na články v určené kategorii.

**Nastavení konfigurace**

| Karta             | Parametr          | Nastavení |
|-----------------|--------------------|----|
| Modul          | Kategorie           | [určete požadovanou kategorii a podkategorie]|
| Možnosti zobrazení | Pouze název (seznamy) | Ano |

![Porovnání článků podle kategorií při použití jednotlivých metod](../../../en/images/modules-site/site-modules-articles/11-config-category.png)

## Články – Nejnovější

Modul *Články – Nejnovější* zobrazuje seznam odkazů na nejnovější články.

**Nastavení konfigurace**

| Karta              | Parametr          | Nastavení |
|------------------|--------------------|----|
| Možnosti zobrazení  | Pouze název (seznamy) | Ano |
| Možnosti řazení | Pole článku, podle kterého řadit | Datum zahájení publikování |
| Možnosti řazení | Směr řazení | Sestupně |

![Porovnání nejnovějších článků při použití jednotlivých metod](../../../en/images/modules-site/site-modules-articles/12-config-latest.png)

<big>*Poznámky*</big>

Modul *Články* nenabízí řazení *Naposledy upraveno*, které se nachází v modulu *Články – Nejnovější*, ale obsahuje řadu možností řazení, které v modulu *Články – Nejnovější* nejsou k dispozici. 

## Články – Nejčtenější

Modul *Články – Nejčtenější* zobrazuje seznam odkazů na články s nejvyšším počtem zobrazení.

**Nastavení konfigurace**

| Karta              | Parametr          | Nastavení |
|------------------|--------------------|----|
| Možnosti zobrazení  | Pouze název (seznamy) | Ano |
| Možnosti řazení | Pole článku, podle kterého řadit | Zobrazení |
| Možnosti řazení | Směr řazení | Sestupně |

![Porovnání nejčtenějších článků při použití jednotlivých metod](../../../en/images/modules-site/site-modules-articles/13-config-most-read.png)

## Články – Newsflash

Modul *Články – Newsflash* zobrazuje text jednoho nebo více článků. Ve výchozím nastavení se zobrazuje pouze text článku; modul však lze nakonfigurovat tak, aby zobrazoval nadpis, obrázky, odkazy „Číst dále“ a další prvky. Zde je nakonfigurován tak, aby zobrazoval nadpis a text více článků. V tomto příkladu je modul *Články* nakonfigurován tak, aby napodoboval toto základní chování.

**Nastavení konfigurace**

| Karta             | Parametr          | Nastavení |
|------------------|--------------------|----|
| Možnosti řazení | Pole článku, podle kterého řadit | Datum zahájení publikování |
| Možnosti řazení | Směr řazení | Sestupně |
| Možnosti zobrazení  | Pouze nadpis (seznamy) | Ne |
| Možnosti zobrazení  | Odkaz nadpisu         | Ne |
| Možnosti zobrazení  | Úvodní text          | Zobrazit |
| Možnosti zobrazení  | Limit úvodního textu (znaky) | 0 (pro neomezený text) |

![Porovnání newsflash článků při použití jednotlivých metod](../../../en/images/modules-site/site-modules-articles/14-config-news-flash.png)

*Přeložil openai.com*