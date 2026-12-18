<!--
{
    "source": "https://docs.joomla.org/Help4.x:Banners:_Edit",
    "title": "Bannery: \u00dapravy",
    "description": " ",
    "author": ""
}
-->

## Popis

Slouží k přidání nebo úpravě bannerů, které lze zobrazit na vašem webu
Joomla! Před vytvořením bannerů nezapomeňte vytvořit alespoň jednoho klienta
bannerů a jednu kategorii bannerů.

### Běžné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).
* [Vyskakovací okno historie verzí](jdocmanual?article=help/common-elements/edit-version-history).

## Jak se dostat na tuto stránku

V nabídce administrace:
- Vyberte **Komponenty → Bannery**, čímž přejdete na stránku se seznamem bannerů.
- Chcete-li vytvořit nový banner, vyberte na panelu nástrojů tlačítko **Nový**.
- Chcete-li upravit existující banner, vyberte jeho **název** ve sloupci *Název*.

## Snímek obrazovky

Banner může být obrázek, na který lze kliknout, nebo vlastní kód. Typ obrázku
je zobrazen na níže uvedeném snímku obrazovky. U vlastního typu je pole pro výběr
obrázku nahrazeno textovou oblastí pro kód.

![Karta podrobností úprav banneru](../../../cs/images/banners/banners-edit/01-details-tab.png)

## Pole formuláře

- **Název** Název banneru. Tento název se zobrazí
  ve sloupci *Název* seznamu bannerů.
- **Alias** Interní název položky. Obvykle můžete toto pole ponechat
  prázdné a Joomla doplní výchozí hodnotu odvozenou od názvu, ale
  převede ji na malá písmena a místo mezer použije pomlčky.

## Karta Podrobnosti

### Levý panel

- **Typ** Typ banneru, který se má zobrazit. Možnosti jsou soubor obrázku nebo
  vlastní kód HTML.
  - **Obrázek** Soubor obrázku, který se zobrazí jako banner. Kliknutím na tlačítko
    *Vybrat* můžete procházet soubory a vybrat soubor obrázku, který chcete použít.
    K nahrání souborů obrázků bannerů na web použijte stránku Média. Obrázky bannerů
    musí být v adresáři /images/banners/.
    - **Šířka** Pevná šířka, na kterou se má obrázek banneru změnit. Ponechte
      toto pole prázdné, pokud chcete použít skutečnou šířku souboru obrázku banneru.
    - **Výška** Pevná výška, na kterou se má obrázek banneru změnit. Ponechte
      toto pole prázdné, pokud chcete použít skutečnou výšku souboru
      obrázku banneru.
    - **Alternativní text** Text, který se zobrazí místo obrázku banneru
      v případě, že obrázek nelze zobrazit.
    - **Alternativní text** Alternativní text obrázku banneru.
  - **Vlastní** Vyberte možnost Vlastní, pokud chcete zadat vlastní kód
    pro banner.
    - **Vlastní kód** Pomocí {CLICKURL} a {NAME} vložíte do vlastního kódu
      hodnoty „URL po kliknutí“ a „Název“. Například:<br>
      `<a href=`&#34;`{CLICKURL}"><img src=`&#34;`enter url to image" alt="{NAME}" title="{NAME}"></a>`.
      Další možností je zadat vlastní kód HTML. Například:<br>
      `<div class="yourclass"><a href=`&#34;`https://yourdomain.com"><img src=`&#34;`pathofyourimage"></a></div>`
- **URL po kliknutí** URL, na kterou se uživatel přesměruje po kliknutí na
  banner.
- **Popis** Zadejte popis banneru.

### Pravý panel

- **Stav** Stav publikování položky.
- **Připnuto** Určuje, zda je banner *připnutý*. Pokud je v kategorii
  označen jako *připnutý* jeden nebo více bannerů, budou mít přednost před
  bannery, které připnuté nejsou.
    - Pokud jsou například v kategorii připnuté dva bannery a třetí banner
      připnutý není, třetí banner se nezobrazí, pokud je nastavení modulu
      zobrazení bannerů *Připnuté, náhodně* nebo *Připnuté, podle pořadí*. Zobrazí se
      pouze dva připnuté bannery. Pokud mají připnuté bannery pevně stanovený
      počet zobrazení, po vyčerpání těchto zobrazení se připnuté bannery
      přestanou zobrazovat a nepřipnuté bannery se začnou zobrazovat automaticky.
- **Jazyk** Jazyk položky.
- **Poznámka k verzi** Volitelné pole pro identifikaci této verze položky
  v okně Historie verzí položky.

### Záložka Podrobnosti banneru

![Záložka úprav podrobností banneru](../../../cs/images/banners/banners-edit/02-banner-details-tab.png)

- **Max. počet zobrazení** Počet zobrazení zakoupených pro tento
  banner. Zobrazení označuje počet případů, kdy se banner zobrazí
  na stránce. Pokud je povolen neomezený počet zobrazení, zaškrtněte
  políčko „Neomezeně“.
- **Celkový počet zobrazení** Počet případů, kdy byl tento banner
  zobrazen uživateli na webové stránce. Údaj nelze upravovat. Tuto
  hodnotu můžete vynulovat stisknutím tlačítka „Resetovat zobrazení“.
- **Celkový počet kliknutí** Počet případů, kdy bylo na tento banner
  kliknuto. Údaj nelze upravovat. Tuto hodnotu můžete vynulovat stisknutím
  tlačítka *Resetovat kliknutí*.
- **Klient** Klient tohoto banneru. Vyberte jej z rozevíracího seznamu
  existujících klientů.
- **Typ nákupu:** Typ nákupu banneru. Slouží k určení, jak klient banneru
  zakoupil dobu zobrazování banneru.
- **Sledovat zobrazení** Určuje, zda se má sledovat počet případů, kdy se
  banner zobrazí návštěvníkům webu.
- **Sledovat kliknutí** Určuje, zda se má sledovat počet případů, kdy
  návštěvníci webu na banner kliknou.

## Tipy

- Bannery se umisťují na konkrétní stránky přidáním modulů typu *Bannery*
  pomocí seznamu modulů.
- Pokud máte řadu bannerů, které chcete zobrazovat na jedné nebo více
  stránkách v náhodném pořadí:
  1.  Vytvořte bannery, které chcete zahrnout, a ujistěte se, že mají
      stejného klienta a kategorii.
  2.  Vytvořte modul bannerů pro tohoto klienta a kategorii a v části
      Přiřazení menu vyberte položky nabídky, na kterých se má modul
      zobrazovat.
  3.  V modulu bannerů nastavte hodnotu *Náhodné pořadí* na *Přichycené,
      náhodné pořadí*.

  S tímto nastavením se různé bannery daného klienta a kategorie budou
  zobrazovat na vybraných stránkách v náhodném pořadí.

*Přeloženo webem openai.com*