<!--
{
    "source": "https://docs.joomla.org/Help6.x:Modules_Advanced_Tab",
    "title": "Moduly: karta Roz\u0161\u00ed\u0159en\u00e9",
    "description": " ",
    "author": ""
}
-->

## Popis

Karta Moduly: Rozšířené se používá s drobnými odchylkami ve všech formulářích pro úpravu modulů.

## Snímek obrazovky

![Karta Rozšířené u modulů](../../../en/images/modules/modules-advanced-tab/01-advanced-tab.png)

## Pole formuláře

### Karta Rozšířené

- **Rozvržení** Pokud jste definovali jedno nebo více alternativních rozvržení
  pro modul buď v šabloně, nebo v jádru Joomla!, můžete vybrat
  rozvržení, které se má pro tento modul použít.
- **Třída modulu** Přípona použitá pro třídu CSS modulu.
  Umožňuje vytvořit vlastní styly CSS, které se použijí
  pouze pro tento modul. Poté upravte soubor `user.css` své
  šablony, aby se styl použil na tuto novou třídu. Zadejte tento parametr
  s počáteční mezerou, abyste vytvořili novou třídu CSS pro tento modul.
  Zadáním parametru bez počáteční mezery změníte název třídy CSS
  pro tento modul.
- **Automatický titulek** Je přítomen v některých modulech pro ...
- **Ukládání do mezipaměti** Použít globální nastavení / Neukládat do mezipaměti. Určuje, zda
  se má obsah tohoto modulu ukládat do mezipaměti. Nastavení *Použít globální nastavení*
  použije nastavení mezipaměti ze stránky Globální konfigurace.
- **Doba mezipaměti** Počet sekund, po které se má položka ukládat
  lokálně do mezipaměti. Lze bezpečně ponechat výchozí hodnotu.
- **Styl modulu** Tuto možnost můžete použít k potlačení stylu šablony
  pro její pozici.
- **Značka modulu** Značka HTML, do které se modul umístí. Ve výchozím
  nastavení jde o značku `div`, ale lze použít i další prvky HTML5.
- **Velikost Bootstrapu** (Hodnoty 0 až 12) Umožňuje zvolit
  šířku modulu pomocí prvku span zabudovaného do Bootstrapu.
- **Značka záhlaví** Značka HTML, která se použije pro záhlaví nebo titulek modulu.
  Může jít o značku `h1`, `h2`, `h3`, `h4`, `h5`, `h6` nebo `p`. Upozorňujeme, že
  musíte použít styl modulu (chrome) HTML5 nebo přidat vlastní styly modulů
  do `<mytemplate>/html/modules.php`.
- **Třída záhlaví** Zde můžete přidat volitelné třídy CSS k prvku záhlaví
  nebo titulku modulu.

*Přeložil openai.com*