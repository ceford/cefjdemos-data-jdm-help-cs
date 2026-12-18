<!--
{
    "source": "https://docs.joomla.org/Help6.x:Modules",
    "title": "Moduly: \u00davod",
    "description": " ",
    "author": ""
}
-->

## Popis

Moduly jsou lehká a flexibilní rozšíření používaná k zobrazení úryvků informací v rámečcích rozmístěných kolem komponenty na stránce. Známým příkladem je modul *Přihlášení*. Moduly se přiřazují jednotlivým položkám nabídky, takže můžete rozhodnout, zda se modul zobrazí nebo skryje podle toho, kterou stránku uživatel právě prohlíží.

Některé moduly jsou propojeny s komponentami. Například modul *Nejnovější zprávy* je propojen s komponentou obsahu a zobrazuje odkazy na nejnovější články. Moduly nemusí být propojeny s komponentami. Nemusí být propojeny dokonce vůbec s ničím a mohou obsahovat pouze statické HTML nebo text.

Může existovat více instancí stejného modulu. Můžete například použít jednu instanci modulu *Náhodný obrázek* pro některé stránky a jinou instanci pro jiné stránky, přičemž každá používá k výběru obrázků jinou složku.

Seznamy *Moduly (web)* a *Moduly (administrace)* zobrazují aktuálně nainstalované moduly v jednotlivých rozhraních a poskytují přístup k přidávání nových modulů nebo úpravě stávajících modulů. 

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Řazení položek seznamu](jdocmanual?article=help/common-elements/list-ordering).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).
* [Dávkové zpracování seznamu](jdocmanual?article=help/common-elements/list-batch-process).

Chcete-li zobrazit seznamy nainstalovaných a dostupných modulů, vyberte jednu z
následujících možností:

* [Moduly webu](jdocmanual?article=help/modules-site/site-modules-site)
* [Moduly administrace](jdocmanual?article=help/modules-admin/admin-modules-administrator)

## Jak získat přístup

- V nabídce administrace vyberte **Obsah → Moduly webu**. Nebo...
- V nabídce administrace vyberte **Obsah → Moduly administrace**.

## Filtry seznamu

* **Web nebo administrace** Vybere moduly webu nebo administrace.

## Záhlaví sloupců

Toto je stručný seznam záhlaví jedinečných pro seznamy modulů.

- **Pozice** Pozice na stránce, na které se tento modul zobrazuje.
- **Typ** Systémový název modulu.
- **Stránky** Položky nabídky, na kterých se tento modul zobrazí. Tato položka
  není přítomna v seznamech modulů administrace.
  - *Všechny* Zobrazen na všech stránkách
  - *Žádné* Nezobrazen na žádných stránkách
  - *Vybrané* Zobrazen pouze na vybraných stránkách
  - *Všechny kromě vybraných* Zobrazen na všech stránkách kromě vybraných
- **Přístup** Úroveň přístupu pro zobrazení tohoto modulu.
- **Jazyk** Jazyk modulu, výchozí hodnota je *Všechny*. Tato položka není přítomna
  v seznamech modulů administrace.

### Pozice modulů

Chcete-li zobrazit pozice modulů na živém webu, přejděte do **Systém  → Šablony** a na panelu nástrojů vyberte tlačítko **Možnosti**. Nastavte možnost *Náhled pozic modulů* na povoleno a klikněte na *Uložit*. Toto nastavení platí pro šablony webu i administrace. Poté přidejte `?tp=1` na konec adresy URL, která již neobsahuje řetězec dotazu, nebo `&tp=1` na konec adresy URL, která již řetězec dotazu obsahuje. Stránka zobrazí všechny dostupné pozice modulů, včetně těch, kterým nebyly přiřazeny žádné moduly. Pozice se zobrazují také ve formuláři pro úpravu modulu.

## Tipy

- Weby Joomla vyžadují alespoň jeden modul nabídky.
- Ostatní typy modulů (například bannery) jsou volitelné.
- Některé moduly jsou propojeny s komponentami. Každý modul nabídky
  je například propojen s jednou nabídkou.
- Jiné moduly (například drobečková navigace) nejsou závislé na žádném jiném obsahu.
- Vícenásobný výskyt modulu je povolený a běžný.

*Přeložil openai.com*