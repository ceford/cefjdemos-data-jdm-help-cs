<!--
{
    "source": "https://docs.joomla.org/Help4.x:Maintenance:_Clear_Cache",
    "title": "\u00dadr\u017eba: Vymazat mezipam\u011b\u0165",
    "description": " ",
    "author": ""
}
-->

## Popis

Soubory mezipaměti jsou dočasné soubory, které se vytvářejí za účelem zlepšení výkonu webu,
pokud je tato funkce povolena v nastavení globální konfigurace webu. Soubory mezipaměti mohou
zastarát a způsobovat problémy s vykreslováním, které lze opravit odstraněním *všech* souborů
mezipaměti. Po odstranění může být web až do opětovného vytvoření souborů mezipaměti při používání
poněkud pomalejší.

### Běžné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Panel údržby → Vymazat mezipaměť**.

## Snímek obrazovky

![Údržba – Vymazat mezipaměť](../../../cs/images/maintenance/maintenance-clear-cache/01-cache-list.png)

## Záhlaví sloupců

- **Skupina mezipaměti** Typ položky uložené v mezipaměti v tomto souboru. Toto je
  také název podadresáře, ve kterém je tento typ souboru mezipaměti
  uložen. Soubory mezipaměti jsou uloženy v adresáři
  `\<path-to-Joomla!\>/cache/\<Cache Group Name\>`.
- **Počet souborů** Počet souborů, které se aktuálně nacházejí v této skupině mezipaměti.
- **Velikost** Celková velikost souborů mezipaměti v této skupině.

## Tipy

- Obvykle chcete odstranit všechny soubory mezipaměti. Provedete to kliknutím na
  zaškrtávací políčko v záhlaví sloupce, čímž vyberete všechny soubory, a poté kliknutím na
  ikonu Odstranit na panelu nástrojů.

*Přeložil openai.com*