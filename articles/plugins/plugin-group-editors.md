<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Editor_Group",
    "title": "Skupina editor\u016f",
    "description": " ",
    "author": ""
}
-->

## Popis skupiny

Moduly editorů pomáhají uživatelům zadávat text se značkami nebo rozvržením pro speciální účely, například části HTML nebo kódu. Chcete-li použít editor, vývojář softwaru označí pole pro zadávání dat jako typ `Editor`. Pokud nejsou povoleny žádné moduly editorů, zobrazí se jako jednoduché textové pole. Pokud je povolen jeden nebo více modulů editorů, použije se výchozí modul webu nastavený v Globální konfiguraci, pokud není přepsán uživatelem preferovaným modulem nastaveným v uživatelském profilu. Joomla obsahuje tři níže uvedené základní moduly editorů. Mohou být k dispozici další moduly editorů třetích stran. Některé editory mají velmi rozsáhlý výběr možností.

### Editor – CodeMirror

Editor CodeMirror je editor kódu, který poskytuje editor vhodnější pro zdrojový kód. Nabízí zvýraznění syntaxe kódu pro mnoho programovacích jazyků. Dokáže zobrazit nesprávně spárované značky a také pomáhá udržovat konzistentní odsazení kódu.

![Formulář možností editoru CodeMirror](../../../cs/images/plugins/plugin-group-editors/01-codemirror.png)

- **Čísla řádků** Zobrazí v editoru čísla řádků.
- **Sbalování kódu** Umožní sbalování bloků kódu.
- **Okraje** Značka kódu a sbalování kódu.
- **Zvýraznění aktivního řádku** Zvýrazní řádek, na kterém se nachází kurzor.
- **Zvýraznění shod označení** Zvýrazní výskyty vybraného slova v celém dokumentu.
- **Shoda značek** Zvýrazní odpovídající značky.
- **Shoda závorek** Zvýrazní odpovídající závorky.
- **Doplňování značek** Automatické doplňování značek.
- **Doplňování závorek** Automatické doplňování závorek.
- **Mapování kláves** Umožní, aby CodeMirror fungoval jako jiné oblíbené editory.
- **Přepnutí na celou obrazovku** Vyberte funkční klávesu, která se použije k přepnutí režimu celé obrazovky.
- **Použít modifikátory** Vyberte libovolné modifikační klávesy, které se použijí s klávesou pro přepnutí na celou obrazovku.

### Editor – Žádný

Tento modul načte základní textový editor. Tuto možnost lze použít při vkládání kódu HTML z jiného zdroje, pokud nechcete, aby byl kód HTML upraven editorem WYSIWYG. Tento modul nemá žádné možnosti.

![Modul editoru Žádný nemá žádné možnosti](../../../cs/images/plugins/plugin-group-editors/02-none.png)

### Editor – TinyMCE

Editor TinyMCE je WYSIWYG editor a je výchozím editorem pro zadávání HTML v systému Joomla!.

![Formulář možností pluginu TinyMCE](../../../cs/images/plugins/plugin-group-editors/03-tinymce.png)

- **Karta výběru sady** Vyberte funkce *Sady 2*, *Sady 1* nebo *Sady 0*. Pokud je vybrána *Sada 2*, zobrazí se editor pro *Veřejnost*. Vybraná *Sada 1* je výchozí pro skupiny Manažeři a Registrovaní, vybraná *Sada 0* je výchozí pro Administrátory, Editory a Super uživatele.

Každá karta obsahuje dlouhý seznam možností, které zde nejsou znázorněny. Následující seznam je výběrem.

- **Vzhled webu** Vyberte vzhled, který bude použit pro editor TinyMCE při jeho zobrazení na vašem webu.
- **Vzhled administrace** Vyberte vzhled, který bude použit pro editor TinyMCE při jeho zobrazení v administraci.
- **Režim panelu nástrojů** Určuje, jak se mají zobrazovat tlačítka panelu nástrojů, která nejsou v prvním řádku.
- **Přetahování obrázků** Povolí nahrávání obrázků přetažením.
- **Adresář obrázků** Adresář se soubory obrázků, které mají být uvedeny relativně k výchozímu adresáři obrázků (nastavenému v Media > Možnosti).
- **Kódování entit** Určuje, jak se kódují entity HTML. Doporučené nastavení je `raw`. `named` = používá pojmenované kódování entit (například `<`). `numeric` = používá číselné kódování HTML (například `%03c`). raw = Entity HTML se nekódují. Upozorňujeme, že vyhledávání v obsahu nemusí fungovat správně, pokud nastavení není `raw`.
- **Automatický výběr jazyka** Pokud je nastaveno Ano, jazyk editoru se automaticky shoduje s vybraným jazykem uživatelského rozhraní. Pokud jazyk TinyMCE neexistuje, bude jako jazyk editoru použit angličtina.
- **Směr textu** Určuje, zda se jazyk čte *zleva doprava* nebo *zprava doleva* (například jako arabština). Výchozí je *zleva doprava*.
- **Třídy CSS šablony** Určuje, zda se načte soubor *editor.css*. Pokud takový soubor není ve výchozí šabloně nalezen, použije se soubor *editor.css* ze systémové šablony. Výchozí hodnota je *Ano*.
- **Vlastní třídy CSS** Volitelná úplná URL cesta k vlastnímu souboru CSS. Pokud je zadána, potlačí nastavení Třídy CSS šablony.
- **URL** Určuje, zda se pro odkazy použijí relativní, nebo absolutní URL. Výchozí je *Relativní*.
- **Nové řádky** Určuje, zda se nové řádky interpretují jako *prvky P*, nebo *prvky BR*. Výchozí jsou *prvky P*.
- **Použít textový filtr Joomla** Pokud je zapnuto, použije se textový filtr z globální konfigurace Joomla pro každou skupinu uživatelů. Pokud je vypnuto, použijí se pro všechny skupiny uživatelů filtry definované zde.
- **Zakázané prvky** Prvky, které budou z textu odstraněny. Výchozí je *applet*, který z textu odstraní prvky applet.
- **Platné prvky** Určuje, které prvky zůstanou v upravovaném textu při uložení editorem (výchozí sada pravidel této možnosti je kombinací úplné specifikace HTML5 a HTML4).
- **Rozšířené platné prvky** Volitelný seznam platných prvků HTML, které se přidají k existující sadě pravidel.
- **Změna velikosti** Povolí nebo zakáže změnu velikosti oblasti editoru (svisle a také vodorovně, pokud je povolena *Vodorovná změna velikosti*).
- **Vodorovná změna velikosti** Povolí nebo zakáže vodorovnou změnu velikosti.
- **Cesta prvku** Pokud je nastaveno na ZAPNUTO, zobrazí nastavené třídy označeného textu.
- **Počet slov** Zapne nebo vypne počítání slov.
- **Markdown** Umožňuje používat syntaxi ve stylu Markdown k vytváření odkazů, seznamů a dalších stylů. Tato speciální syntaxe se převede a uloží jako běžné HTML. Uživatel může například zadat # text a vytvořit tak nadpis nebo **text** pro tučné písmo.
- **Pokročilý obrázek** Zapne nebo vypne pokročilejší dialogové okno obrázku.
- **Pokročilý seznam** Zapne nebo vypne možnost nastavit formáty číslování a typy odrážek v číslovaných a nečíslovaných seznamech.
- **Kontextová nabídka** Zapne nebo vypne kontextovou nabídku.
- **Vlastní plugin** Přidejte do editoru vlastní pluginy TinyMCE jejich zadáním zde.
- **Vlastní tlačítko** Přidejte do editoru vlastní tlačítka TinyMCE jejich zadáním zde.

*Přeložil openai.com*