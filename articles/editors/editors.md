<!--
{
    "source": "https://docs.joomla.org/Help4.x:Editors",
    "title": "Editory: \u00davod",
    "description": " ",
    "author": ""
}
-->

## TinyMCE

TinyMCE je výchozí editor pro uživatele Frontendu a Backendu. Editor
uživatelům při úpravách obsahu poskytuje známé rozhraní textového
procesoru.

TinyMCE lze nakonfigurovat se 3 různými sadami tlačítek panelu nástrojů. Toto
se nastavuje v pluginu Editor - TinyMCE.

### Panely nástrojů

#### Jednoduchá předvolba

Sada panelu nástrojů 2 poskytuje jeden řádek tlačítek, jak je znázorněno
níže. Tato sada je ve výchozím nastavení přiřazena skupině uživatelů Veřejnost.

![Panel nástrojů TinyMCE, sada 2](../../../cs/images/editors/editors/01-set-2.png)

- Tlačítka umožňují formátovat text jako tučný, podtržený nebo přeškrtnutý.
- Zpět a Znovu provést.
- Nečíslovaný seznam, Číslovaný seznam.
- Vložit jako text: Při kopírování a vkládání textu z jiných zdrojů,
  například souborů PDF, textových dokumentů nebo webových stránek, vybraný text
  často obsahuje informace o formátování, které nejsou potřebné ani požadované. Použitím
  funkce „Vložit jako text“ se z textu odstraní veškeré formátování.

#### Střední předvolba

Sada panelu nástrojů 1 poskytuje dva řádky tlačítek, jak je znázorněno níže. Tato sada
je ve výchozím nastavení přiřazena skupinám uživatelů Správce a Registrovaný.

![Panel nástrojů TinyMCE, sada 1](../../../cs/images/editors/editors/02-set-1.png)

Tato možnost poskytuje všechna stejná tlačítka, která jsou popsána výše u sady panelu
nástrojů 2. Kromě toho jsou k dispozici následující možnosti.

#### Střední: Horní řádek

- Obsah CMS: Rozbalovací seznam poskytuje přístup k vytvoření odkazu na článek,
  kontakt, pole, médium, nabídku nebo modul.

Článek: Příklad ukazuje, jak snadno vytvořit odkaz na libovolný článek na
aktuálním webu.

![Modální okno výběru odkazu TinyMCE](../../../cs/images/editors/editors/03-link-button.png)

Vytvoření odkazu na požadovaný článek:

- Umístěte kurzor na místo v článku, kam chcete vložit název odkazovaného
  článku.
- Kliknutím na tlačítko Článek otevřete okno.
- Kliknutím na název vyberte v okně požadovaný článek. K nalezení požadovaného článku
  můžete použít vyhledávání a filtry.
- Na aktuální místo kurzoru se vloží odkaz s názvem článku.
- V případě potřeby můžete text odkazu upravit.

Stejným způsobem můžete odkazovat na další položky, například média, moduly a podobně.

Zalomení stránky: Toto tlačítko umožňuje vložit do článku zalomení stránky. Zalomení
stránky umožňuje navigaci mezi stránkami při zobrazení článku v rozvržení. To je
užitečné u dlouhých článků. Po stisknutí tohoto tlačítka se zobrazí okno, jak je
znázorněno níže:

![Formulář zalomení stránky TinyMCE](../../../cs/images/editors/editors/04-pagebreak-button.png)

- **Název stránky**. Zadejte název, který se má zobrazit pro novou stránku (například
  „Stránka 2“).
- **Alias obsahu**. Volitelné pole, které se zobrazí v obsahu této stránky. U článku
  s více stránkami Joomla zobrazí „obsah“ stránky, který uživateli umožňuje vybrat
  libovolnou stránku. Pokud je toto pole prázdné, použije se Název stránky. Pokud
  chcete v obsahu jiný název, zadejte jej sem.
- **Vložit zalomení stránky**. Kliknutím na toto tlačítko vložíte zalomení stránky
  s vyplněnými poli. Zalomení stránky se v článku zobrazí jako šedá přerušovaná čára.
  Upozorňujeme, že zalomení stránky nelze upravit. Pokud potřebujete změnit pole
  v zalomení stránky, klikněte v článku těsně za zalomení stránky, stiskněte klávesu
  Backspace, dokud nebude zalomení stránky odstraněno, a poté vložte nové zalomení
  stránky s požadovanými údaji.
- Konfigurace se nastavuje v pluginu Obsah - Zalomení stránky.

Číst dále: Toto tlačítko vloží do článku zalomení Číst dále. V článku se zobrazí
jako červená tečkovaná čára.

- Pokud článek obsahuje zalomení Číst dále, zobrazí se zpočátku pouze text před
  zalomením, nazývaný Úvodní text, spolu s odkazem Číst dále. Pokud uživatel na tento
  odkaz klikne, zobrazí se buď celý článek, nebo pouze část za odkazem Číst dále.
  Záleží na nastavení parametrů
  Úvodního
  textu
  článku.
- Zalomení Číst dále umožňuje ušetřit místo na stránkách tím, že se zobrazí pouze
  Úvodní text.
- Pokud chcete vložit zalomení do článku zobrazeného v rozvržení článku, použijte
  tlačítko Zalomení stránky.

Tlačítka v rozbalovacím seznamu obsahu CMS lze zakázat v části
Pluginy - editory-xtd.

- Tlačítka vlevo nahoře umožňují nastavit text jako kurzívu. Vedle nich
  jsou tlačítka pro zarovnání doleva, doprava, na střed a do bloku.
- Formáty: Vyberte předdefinované formáty pro Nadpisy, Řádkové prvky, Bloky a
  podobně.
- Zmenšit odsazení (posunout doleva) a Zvětšit odsazení (odsadit doprava).
- 3 tečky: Zobrazit druhý řádek panelu nástrojů.

#### Střední: druhý řádek

- Vložit/upravit odkaz: Chcete-li vložit nebo upravit odkaz, vyberte
  propojený text a stiskněte toto tlačítko. Zobrazí se dialogové okno,
  ve kterém můžete zadat podrobnosti o odkazu.
- Odebrat odkaz: Chcete-li odebrat odkaz, označte propojený text a stiskněte
  toto tlačítko.
- Kotva: Kotva je záložka uvnitř článku, která umožňuje vytvořit odkaz
  přímo na dané místo v článku.
- Zdrojový kód: Zobrazí se okno se zdrojovým kódem HTML, který můžete
  upravit.
- Vložit vodorovnou čáru: Chcete-li vložit vodorovnou čáru, umístěte kurzor
  na požadované místo v článku a klikněte na toto tlačítko.
- Tabulka: Vložit novou tabulku, vlastnosti řádku tabulky, vlastnosti buňky
  tabulky, vložit řádek před, vložit řádek za, odstranit řádek, vložit sloupec
  před, vložit sloupec za, odstranit sloupec, rozdělit sloučené buňky tabulky,
  sloučit buňky tabulky.
- Dolní index, horní index, speciální znak.
- Náhled textu ve vyskakovacím okně.

#### Pokročilá předvolba

Sada panelu nástrojů 0 poskytuje nejrozsáhlejší možnosti úprav, jak je
uvedeno níže. Sada je ve výchozím nastavení přiřazena uživatelským skupinám
Administrator, Editor a Super Users.

![TinyMCE data set 0](../../../cs/images/editors/editors/05-set-0.png)

Tato možnost poskytuje všechna stejná tlačítka jako výše popsaný panel
nástrojů sady 1. Kromě toho jsou k dispozici následující možnosti.

#### Pokročilé: horní řádek

- Bloky: odstavec, nadpisy, předformátovaný text.
- Písma: Vyberte požadované písmo.
- Velikost písma: Vyberte požadovanou velikost písma.
- Najít a nahradit.
- Vložit/upravit obrázek: Chcete-li vložit obrázek, umístěte kurzor na
  požadované místo a stiskněte toto tlačítko. Zobrazí se dialogové okno,
  ve kterém můžete zadat zdroj, šířku nebo výšku a další informace
  o obrázku.

#### Pokročilé: druhý řádek

- Vyberte barvu textu nebo barvu pozadí.
- Celá obrazovka.
- Emotikony.
- Vložit médium: Chcete-li vložit médium, umístěte kurzor na požadované
  místo a stiskněte toto tlačítko. Zobrazí se dialogové okno, ve kterém
  můžete zadat typ, soubor nebo URL a další informace o médiu.
- Směr zleva doprava nebo směr zprava doleva: Tato tlačítka umožňují zadat
  nebo změnit směr textu, například u jazyků, které se čtou zprava doleva.
- Vyjmout, kopírovat, vložit.
- Zobrazit neviditelné znaky (například konce odstavců).
- Zobrazit bloky.
- Nezlomitelná mezera.
- Citace bloku.
- Vložit šablonu.

#### Pokročilé: třetí řádek

- Vytisknout text článku.
- Vložit/upravit ukázku kódu.
- Vložit datum/čas.
- Vymazat formátování.

### Přístupnost

TinyMCE je kompatibilní s odečítači obrazovky, jako jsou
<a href="https://www.freedomscientific.com/products/software/jaws/"
rel="nofollow noreferrer noopener">JAWS</a> a
<a href="https://www.nvaccess.org/"
rel="nofollow noreferrer noopener">NVDA</a>. Můžete jej
efektivně používat, i když nepoužíváte myš.

#### Klávesové zkratky

| Úloha                                    | PC                     | macOS                  |
|------------------------------------------|------------------------|------------------------|
| Přepnout fokus na/přejít na panel nabídek | Alt+F9                 | ⌥+F9                 |
| Přepnout fokus na/přejít na panel nástrojů | Alt+F10                | ⌥+F10                |
| Přepnout fokus na/přejít na cestu prvku  | Alt+F11                | ⌥+F11                |
| Zavřít nabídku/podnabídku/dialog        | Esc                    | esc                    |
| Vrátit se do oblasti obsahu editoru      | Esc                    | esc                    |
| Procházet nabídku/panel nástrojů doleva/doprava | Tab a šipky          | Tab a šipky          |

Další informace naleznete zde:

- <a href="https://www.tiny.cloud/docs/advanced/accessibility/"
  rel="nofollow noreferrer noopener">TinyMCE – Přístupnost</a>
- Seznam dostupných
  <a href="https://www.tiny.cloud/docs/advanced/keyboard-shortcuts/"
  rel="nofollow noreferrer noopener">klávesových zkratek</a> (PC, Mac)
  v těle editoru.

## CodeMirror

Editor „CodeMirror“ je navržen tak, aby usnadnil zadávání kódu HTML
do článku nebo popisu. CodeMirror podporuje zvýrazňování syntaxe
a automatické dokončování, jak je znázorněno na tomto snímku obrazovky.

![codemirror edit form](../../../cs/images/editors/editors/06-codemirror.png)

- Tlačítka zobrazená pod editačním oknem poskytují přístup k odkazu na
  libovolnou položku webu.
- CodeMirror nabízí některé stejné výhody jako použití editoru „Editor -
  None“, ale poněkud usnadňuje práci s nezpracovaným kódem HTML.
- Konfigurace se nastavuje v zásuvném modulu Editor -
  CodeMirror
  plugin.

## Žádný

Pokud je pro uživatele vybrána možnost „Editor – Žádný“, zobrazí se jednoduchý textový editor.
Ten umožňuje zadávat nezpracovaný, neformátovaný HTML kód. Pomocí tlačítka „Náhled“ na panelu nástrojů
si můžete zobrazit náhled toho, jak se HTML zobrazí.

Upozorňujeme, že možnost „Žádný“ může být užitečná při zadávání
„standardního textu“ nebo vlastního HTML kódu, například pro vytvoření odkazu PayPal.
TinyMCE při uložení souboru automaticky přeformátuje a odstraní některé části HTML.
To může způsobit, že složitý HTML kód nebude fungovat správně.

Pokud k tomu dojde, můžete dočasně změnit editor na možnost „Žádný“
a vytvořit požadovaný obsah. Upozorňujeme, že pokud budete chtít tento obsah
v budoucnu upravit, měli byste editor znovu nastavit na možnost „Žádný“.
Jinak můžete při otevření a uložení obsahu pomocí TinyMCE přijít
o vlastní HTML kód.

Plugin „Editor – Žádný“ nemá žádnou konfiguraci.

*Přeložil openai.com*