<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Content_Group",
    "title": "Skupina obsahu",
    "description": " ",
    "author": ""
}
-->

## Popis skupiny

### Obsah – Potvrzení souhlasu

![Plugin potvrzení souhlasu obsahu](../../../cs/images/plugins/plugin-group-content/01-confirmconsent.png)

- **Stručné zásady ochrany osobních údajů** Stručné oznámení textu, který se zobrazí nad zaškrtávacím políčkem souhlasu se zpracováním osobních údajů.
- **Článek o ochraně osobních údajů** V případě potřeby vyberte nebo vytvořte článek o ochraně osobních údajů, na který chcete odkázat z formuláře.

Další informace najdete v části Souhlas se zpracováním osobních údajů – Konfigurace pluginu

### Obsah – Kontakt

![Plugin kontaktu obsahu](../../../cs/images/plugins/plugin-group-content/02-contact.png)

- **Přesměrování** Jméno autora můžete odkázat na:
  - Přiřazenou kontaktní stránku.
  - Webovou stránku uvedenou v profilu přiřazeného kontaktu.
  - E-mail uvedený v profilu přiřazeného kontaktu.
- **Použít odkaz také na alias jména** Odkaz na skutečná uživatelská data, i když je v nastavení článku nastaven alias autora.

### Obsah – Skrytí e-mailů

Tento plugin pomocí JavaScriptu skrývá všechny e-mailové adresy v obsahu, aby zmařil činnost spamových robotů. Pomáhá zabránit přidávání e-mailových adres obsažených v článcích do spamových e-mailových seznamů. Skrývání e-mailů můžete v článku deaktivovat vložením `{emailcloak=off}` kamkoli do textu článku. V takovém případě tento plugin nebude skrývat žádné e-mailové adresy v článku.

![Plugin skrytí e-mailů obsahu](../../../cs/images/plugins/plugin-group-content/03-emailcloak.png)

- **Režim** Způsob zobrazení e-mailových adres. Možnosti jsou *Jako odkazovatelná adresa mailto* nebo jako *Neodkazovatelný text*.

### Obsah – Pole

Tento plugin umožňuje zobrazit vlastní pole vložené pomocí pluginu *Tlačítko – Pole* nebo přímo do oblasti editoru pomocí syntaxe: `{field #}`. 

![Plugin polí obsahu](../../../cs/images/plugins/plugin-group-content/04-fields.png)

Syntaxe:

- **`{field 1}`** zobrazí pole s ID 1.
- **`{field 1,foo}`** zobrazí vybrané pole pomocí alternativního rozvržení `foo`.
- **`{fieldgroup 2}`** zobrazí všechna pole ve skupině polí s ID 2.

### Obsah – Chytré vyhledávání

Pokud tento plugin nepovolíte, změny obsahu neaktualizují index Chytrého vyhledávání.

![Plugin chytrého vyhledávání obsahu](../../../cs/images/plugins/plugin-group-content/05-finder.png)

### Obsah – Joomla

![Plugin Joomla obsahu](../../../cs/images/plugins/plugin-group-content/06-joomla.png)

- **Kontrola odstranění kategorií** Kontroluje, zda jsou kategorie před odstraněním zcela prázdné.
- **E-mail při novém článku webu** Odešle uživatelům e-mail, pokud je při odeslání nového článku prostřednictvím uživatelské části nastavení *Odeslat e-mail* nastaveno na *Ano*.

### Obsah – Načtení modulů

Tento plugin umožňuje umístit modul do článku pomocí syntaxe: `{loadposition xx}`, kde `xx` je uživatelem definovaný kód pozice. Pokud například vytvoříte modul s hodnotou pozice `myposition1`, zadáním textu `{loadposition myposition1}` do článku způsobíte zobrazení tohoto modulu na daném místě v článku.

![Plugin načtení modulů obsahu](../../../cs/images/plugins/plugin-group-content/07-loadmodule.png)

- **Styl** Styl načteného modulu.

### Obsah – Zalomit stránku

Tento plugin přidává do stránkovaného článku funkci obsahu. Provádí se to automaticky pomocí tlačítka Zalomit stránku přidaného do dolní části textového panelu v článku. Kód HTML je zde uveden jako reference dostupných možností. Zalomit stránku se v textovém okně zobrazí jako jednoduchá vodorovná čára.

![Plugin zalomení stránky obsahu](../../../cs/images/plugins/plugin-group-content/08-pagebreak.png)

- **Zobrazit název webu** Určuje, zda budou atributy názvu a nadpisu z pluginu přidány do značky názvu webu.
- **Nadpis rejstříku článku** Zobrazí nebo skryje nadpis rejstříku článku. Nadpis se zobrazí nad obsahem.
- **Vlastní nadpis rejstříku článku** Zadejte vlastní text nadpisu rejstříku článku. Pokud je pole prázdné, použije se standardní text.
- **Obsah** Určuje, zda se u vícestránkových článků skryje nebo zobrazí obsah.
- **Zobrazit vše** Určuje, zda mají uživatelé možnost zobrazit všechny stránky článku.
- **Styl prezentace** Zobrazí článek na samostatných stránkách, v kartách nebo posuvnících.

### Obsah – Navigace stránek

Tento plugin umožňuje přidat k článkům odkazy na předchozí a následující článek, například při použití rozvržení blogu nebo seznamu. Tuto funkci lze ovládat pomocí následujících parametrů Joomla!:

- **Zobrazit navigaci** na obrazovce Článek – Globální konfigurace
- **Zobrazit navigaci** v části Parametry – Komponenta obrazovky Položka nabídky – Nová/Upravit – Parametry – Komponenta pro rozvržení článků.

Upozorňujeme, že pokud je plugin Navigace stránek na této obrazovce zakázán, navigace stránek se nezobrazí a výše uvedená nastavení parametrů nebudou mít žádný účinek.

![Plugin dělení obsahu](../../../cs/images/plugins/plugin-group-content/09-pagenavigation.png)

- **Pozice** Pozice navigačního odkazu. Možnosti jsou *Nad článkem* nebo *Pod článkem*.
- **Relativně k** Určuje relativní umístění pro parametry Pozice. Text jej umístí přímo nad obsah článku nebo pod něj. Celý článek jej umístí nad celý obsah nebo pod něj, včetně názvu a odkazu Číst dále.
- **Text odkazu** Zvolte, co se má zobrazit jako text odkazu.

### Obsah – Hlasování

![Plugin hlasování obsahu](../../../cs/images/plugins/plugin-group-content/10-vote.png)

- **Pozice** Pozice hlasování.

*Přeloženo openai.com*