<!--
{
    "source": "https://docs.joomla.org/Help4.x:Help_screens_styleguide",
    "title": "Pr\u016fvodce stylem obrazovek n\u00e1pov\u011bdy",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
Tento průvodce stylem je určen pro instalaci Joomla MediaWiki (docs.joomla.org).
</div>

Tento dokument je stále rozpracovaný a měl by sloužit jako vodítko pro
vytváření obrazovek nápovědy pro **Joomla 3.x**. Obrazovky nápovědy,
které existují na Joomla! Docs Wiki, jsou přístupné z každé instalace
Joomla! používající výchozí systém nápovědy. Dodržováním tohoto
průvodce stylem může projekt Joomla! zajistit konzistentní vzhled
obrazovek nápovědy a usnadnit tak navigaci.

Pokud máte dotaz, napište jej na související diskusní stránku
obrazovky nápovědy kliknutím na kartu ***Diskuse*** v horní části
stránky obrazovky nápovědy.

## Rozvržení stránky obrazovky nápovědy

### Popis

Každá obrazovka nápovědy by měla obsahovat sekci „**Popis**“. Tato
sekce podrobněji popisuje, co obrazovka dělá, a používá se v tabulkách
obrazovek nápovědy v celé této wiki. <a
href="https://docs.joomla.org/Menu_Management#Menu_Management_Help_Screens"
class="mw-redirect" title="Správa nabídek">Zde je příklad použití</a>.

Pro tuto sekci neexistuje žádný konkrétní formát, protože popis by měl
přímo odpovídat účelu a funkcím obrazovky. Popis může obsahovat
podsekce, které uvádějí konkrétnější podrobnosti. Snažte se, aby byl
popis stručný a výstižný; pokud je dlouhý, zvažte jeho shrnutí pomocí
odrážek.

## Jak se dostat

Každá obrazovka nápovědy by měla obsahovat sekci **Jak se dostat**,
která uvádí kroky potřebné k přechodu na popisovanou obrazovku. To může
být nadbytečné, protože uživatel musí být na obrazovce administrace,
aby mohl obrazovku nápovědy zobrazit. Nezapomeňte, že obrazovky
nápovědy lze zobrazit několika různými způsoby. Například někdo, kdo
pomocí vyhledávače hledá, jak něco provést, může narazit na obrazovku
nápovědy na wiki, aniž by kdy použil systém nápovědy.

#### Poznámky:

- Pokud se na obrazovku přechází z jiné obrazovky, měl by být název této
  obrazovky odkazem na její obrazovku nápovědy.
- Na tlačítka včetně tlačítek panelu nástrojů „klikáte“, ale položky
  nabídky „vybíráte“. Důsledné používání této terminologie by mělo
  uživatelům pomoci.
- Pro snadné vykreslení šipky doprava ( → ) použijte **Toto
  ukazuje → na tamto**.

### Snímek obrazovky

Snímek obrazovky zobrazující celkový vzhled obrazovky.

#### Poznámky:

- Obrázky snímků obrazovky mohou mít libovolnou šířku, ale u větších
  obrázků by měl být ve zdroji přidán parametr \|800px.
- Název souboru by měl odpovídat našim
  <a href="https://docs.joomla.org/JDOC:Image_naming_convention"
  class="mw-redirect" title="Standardní konvence pojmenování obrázků">standardním konvencím pojmenování</a> pro obrazovky nápovědy.
  **Help-3x-***\<menu
  system-path-in-lowercase-separated-by-dashes\>***-screen-en.png**.
  Například snímek obrazovky Správce článků by byl
  **\[\[File:Help-3x--content-article-manager-screen-en.png\]\]**.
- Název souboru by měl vždy na konci obsahovat kód jazyka; pro angličtinu
  se přidává -en.
- Můžete použít soubory .png nebo .jpg.

## Pole formuláře (podle karty)

### Karta Podrobnosti

Tato sekce by měla být zahrnuta pouze na obrazovkách nápovědy, které
popisují obrazovky obsahující formulář. Patří sem všechny obrazovky pro
přidávání a úpravy, ale také obrazovky, jako je Globální konfigurace
webu, a modální vyskakovací okna, například <a
href="https://docs.joomla.org/Help4.x:Components_Article_Manager_Options"
title="Help4.x:Možnosti Správce článků komponenty">Help4.x:Možnosti
Správce článků komponenty</a>.

### Jiné typy karet

Pokud jsou pole seskupena do sad polí nebo karet, seskupte je pod
podnadpisy.

### Záhlaví sloupců

Tato sekce by měla být zahrnuta pouze na obrazovkách nápovědy, které
popisují obrazovky správců v administraci, tedy tam, kde se zobrazuje
seznam položek. Tato sekce by měla popisovat jednotlivé sloupce
seznamu.

### Filtry seznamu

Tato sekce by měla být zahrnuta pouze na obrazovkách nápovědy, které
popisují obrazovky správců v administraci, tedy tam, kde se zobrazuje
seznam položek. Tato sekce by měla popisovat, jak používat filtry
seznamu k filtrování obsahu obrazovky. Viz
<a href="https://docs.joomla.org/Screen.content.15#List_Filters"
title="Screen.content.15">Screen.content.15#List_Filters</a> jako příklad
z verze 1.5.

### Možnosti

Tato část by měla být zahrnuta pouze na obrazovkách nápovědy, kde je na obrazovce tlačítko panelu nástrojů Možnosti, které otevře modální podobrazovku možností. Pokud existuje mnoho možností a obrazovka nápovědy by se při jejich popisu zde stala nadměrně dlouhou, odkažte na samostatnou obrazovku nápovědy s příponou „\_Options“. Příklad naleznete v části <a
href="https://docs.joomla.org/Help4.x:Components_Article_Manager_Options"
title="Help4.x:Components Article Manager Options">Možnosti správce článků komponent</a>.

Protože je modální obrazovka Možnosti obvykle rozdělena na karty, měli byste pod touto částí přidat podčást pro každou kartu. Pokud například existuje karta označená „Rozvržení úprav“, měli byste přidat nadpis třetí úrovně s tímto názvem a v této podčásti popsat každé dostupné pole. Každou podčást byste měli začít snímkem obrazovky příslušného panelu Možnosti.

### Panel nástrojů

Tato část by samozřejmě měla být zahrnuta pouze na obrazovkách nápovědy, kde je přítomen panel nástrojů.

Popisuje dostupná tlačítka a jejich související funkce. Zde používejte **fragmenty**, protože mnoho z nich bude pro různé obrazovky stejných.
Nejlepší je přidat obrázek panelu nástrojů.

První slovo by mělo být vždy sloveso a pokud nejde o nepravidelné sloveso, mělo by také končit písmenem „s“. To znamená, že popis byste měli formulovat, jako by podmětem bylo slovo „toto“, ale podmět z věty vynechat. Vznikne tak vlastně větný fragment. Například:

- Místo „Chcete-li najít zakopané poklady, klikněte na toto tlačítko.“
  - Uveďte „Vyhledává zakopané poklady.“
- Místo „Kliknutím na toto tlačítko můžete do aktuálního dokumentu vložit obrázek Johna Stamose.“
  - Uveďte „Vkládá obrázek Johna Stamose.“
- Místo „Informujte se, že obrázek Johna Stamose je totéž co zakopaný poklad.“
  - Uveďte „Informuje vás, že obrázek Johna Stamose je totéž co zakopaný poklad.“

Protože je mnoho panelů nástrojů na různých obrazovkách stejných, konvence pojmenování souborů obrázků panelů nástrojů má usnadnit jejich opakované použití, kdykoli je to možné. Obrázky panelů nástrojů by měly dodržovat tuto konvenci pojmenování: Help\<version\>-Toolbar-\<iconslist\>.png, kde
\<iconslist\> je seznam legend panelu nástrojů oddělených znakem „-“. Každé slovo by mělo začínat velkým písmenem, mezery a znak „&“ se odstraňují. Například:
Help30-Toolbar-New-Edit-Delete-Options-Help.png

### Dávkové zpracování

Tato část by měla být zahrnuta pouze na obrazovkách nápovědy, kde je k dispozici funkce dávkového zpracování. Příklad naleznete v části
<a href="https://docs.joomla.org/Help4.x:Components_Banners_Categories"
title="Help4.x:Components Banners Categories">Kategorie bannerů komponent</a>.

### Tipy

Jak název napovídá, tato část by měla obsahovat tipy, rady a návrhy, které mohou uživateli pomoci při provádění úkolů souvisejících s danou obrazovkou.

*Přeloženo webem openai.com*