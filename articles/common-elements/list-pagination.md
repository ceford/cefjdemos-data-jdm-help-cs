<!--
{
    "source": "https://docs.joomla.org/Help6.x:List_Pagination",
    "title": "Str\u00e1nkov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Účel¶

Většina komponent má zobrazení seznamu, která zobrazují položky z databáze. Může
jich být stovky, možná tisíce nebo dokonce miliony. Výchozí *Limit seznamu*,
tedy počet položek zobrazených na stránce výsledků, je obvykle 20.
Pod každou stránkou výsledků, pokud je výsledků více než aktuální limit,
najdete panel *Stránkování*:

![Panel stránkování seznamu článků](../../../cs/images/common-elements/list-pagination/01-articles-list-pagination-bar.png)

Když je v panelu stránkování vybráno první číslo, zobrazí se v seznamu prvních
20 výsledků nebo libovolný počet výsledků, na který byl nastaven Limit seznamu.
Výběrem dalšího čísla nebo ikony Další
(<span class="icon-angle-right"></span>) přejdete na další stránku položek.

Maximální počet stránek zobrazených v jednom panelu stránkování je 10.
Čísla stránek pod aktuální stránkou a nad ní se však zobrazují, aby bylo
snadné přejít o stránku vpřed nebo se o stránku vrátit.

Zde je snímek obrazovky seznamu zásuvných modulů po přechodu na stránku 10,
kde je Limit seznamu nastaven na 5:

![Panel stránkování seznamu zásuvných modulů](../../../cs/images/common-elements/list-pagination/02-plugins-list-pagination-bar.png)

### Ikony

* <span class="icon-angle-double-left"></span> Přejít na *první* stránku.
* <span class="icon-angle-left"></span> Přejít na *předchozí* stránku.
* <span class="icon-angle-right"></span> Přejít na *další* stránku.
* <span class="icon-angle-double-right"></span> Přejít na *poslední* stránku

Na první stránce jsou ikony *První* stránka a *Předchozí* stránka deaktivované. Na
poslední stránce jsou ikony *Další* stránka a *Poslední* stránka deaktivované.

*Přeložil openai.com*