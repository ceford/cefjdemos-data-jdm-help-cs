<!--
{
    "source": "https://docs.joomla.org/Help4.x:Redirects:_Links",
    "title": "P\u0159esm\u011brov\u00e1n\u00ed: Odkazy",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Přesměrování: Odkazy* zobrazuje seznam aktuálních přesměrování webu.

Komponenta přesměrování slouží k přesměrování URL webových stránek, které již
na vašem webu neexistují, na webové stránky, které fungují. URL, ze které chcete
přesměrovávat, nesmí fungovat ani skutečně načítat webovou stránku. Může jít
o URL webové stránky, kterou jste deaktivovali.

*URL s prošlou platností*, kterou zadáte při vytvoření přesměrování,
by měla být úplná URL, jakou byste zadali do webového prohlížeče. Komponenta
v seznamu přesměrování zobrazí pouze poslední část zdrojové URL.

*Nová URL*, kterou zadáte při vytvoření přesměrování,
musí být také úplná URL. Aby vytvořená přesměrování fungovala, musíte mít
v možnostech *Globální konfigurace* instalace Joomla! povolenou volbu
*Použít přepisování URL*.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak se dostat na stránku

- V nabídce administrátora vyberte **Systém → Panel Správa → Přesměrování**.

## Snímek obrazovky

![Odkazy přesměrování](../../../cs/images/redirects/redirects-links/01-links-list.png)

## Záhlaví sloupců

- **URL s prošlou platností** URL, která je na vašem webu přesměrovávána.
  V tomto seznamu je zobrazena pouze část URL označující webovou stránku.
- **Nová URL** Cílová URL přesměrování.
- **Odkazující stránka** Webová stránka, ze které přesměrování odkazuje.
- **Datum vytvoření** Datum vytvoření položky (článek, kategorie atd.).
- **Zásahy 404** Počet zásahů 404, ke kterým u této URL došlo.
- **Stavový kód** Stavový kód stránky.

## Tipy

- Aby přesměrování fungovala, musíte v možnostech **Globální konfigurace**
  instalace Joomla! povolit volbu **Použít přepisování URL**. Upozorňujeme také,
  že pouhé povolení volby *Použít přepisování URL* nestačí. Musíte provést
  ještě další krok a přejmenovat soubor `htaccess.txt` v adresáři webu, kam jste
  Joomla! nainstalovali, na `.htaccess` nebo na jakýkoli název souboru,
  který váš webový server Apache vyžaduje pro další konfigurační direktivy.
  V konfiguračním souboru Apache se toto nastavení nazývá `AccessFileName`
  a ve výchozím nastavení je nastaveno na `.htaccess`.

*Přeložil openai.com*