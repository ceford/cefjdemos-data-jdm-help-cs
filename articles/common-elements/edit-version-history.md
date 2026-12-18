<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Version_History",
    "title": "Upravit historii verz\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Vyskakovací okno Historie verzí zobrazuje předchozí verze upravované položky. Je
k dispozici pro články, bannery a klienty, kontakty, kanály novinek,
uživatelské poznámky a všechny kategorie.

Při každém uložení položky se automaticky vytvoří nová verze. Počet verzí,
které se mají pro každou položku uchovávat, se nastavuje v možnostech
komponenty. Jednu nebo více verzí lze označit k trvalému uchování. Takové
verze nebudou automaticky odstraněny, ani když dojde k překročení maximálního
počtu verzí zadaného v možnostech.

**Poznámka:** Pokud se používá verzování, vlastní pole se neukládají v různých verzích.

## Jak získat přístup

Na stránce úprav položky vyberte v nástrojové liště tlačítko **Verze**.

## Snímek obrazovky

![Vyskakovací okno historie verzí](../../../cs/images/common-elements/edit-version-history/01-versions-dialog.png)

## Záhlaví sloupců

- **Zaškrtávací políčko** Zaškrtnutím tohoto políčka vyberete jednu nebo více položek. Chcete-li vybrat všechny položky, zaškrtněte políčko v záhlaví sloupce. Po zaškrtnutí políček vyberte tlačítko na nástrojové liště a proveďte akci s vybranými položkami.
- **Datum** Čas a datum uložení verze. Výběrem tohoto odkazu otevřete náhled dané verze ve vyskakovacím okně. Upozorňujeme, že za jedním z dat bude následovat symbol hvězdičky. To označuje verzi, která je aktuálně uložena a upravována.
- **Poznámka k verzi** Poznámku k verzi lze použít k usnadnění identifikace povahy změn mezi jednotlivými verzemi. Poznámka k verzi zadaná před uložením položky se zobrazí v tomto sloupci.
- **Uchovat navždy** Tento sloupec zobrazuje, zda byla verze označena k trvalému uchování. Za normálních okolností bude každá verze uchována podle nastavení na stránce možností komponenty. Výchozím nastavením je uchovávat maximálně 10 předchozích verzí položky. Pokud je uložena položka, která již má 10 uložených verzí, nejstarší verze se odstraní. Pokud je verze označena jako Uchovat navždy, nebude započítána mezi uložené verze a nebude odstraněna po dosažení maximálního počtu.
  - Chcete-li stav Uchovat navždy zapnout nebo vypnout, vyberte tlačítko *Ne* nebo *Ano*, případně zaškrtněte políčko verze a poté vyberte tlačítko Zapnout/vypnout uchování na nástrojové liště.
- **Autor** Uživatel, který tuto verzi uložil.
- **Počet znaků** Celkový počet znaků uložených v této verzi. Upozorňujeme, že tento počet zahrnuje názvy sloupců databáze i skutečně zadané znaky.

## Nástrojová lišta

- **Obnovit** Aktuální verze položky je označena hvězdičkou napravo od data. Chcete-li obnovit některou z ostatních uložených verzí, zaškrtněte políčko požadované verze a vyberte tlačítko Obnovit. Aktuální verze položky bude nahrazena vybranou verzí a obrazovka úprav se znovu načte s obnovenou verzí v editoru.
- **Náhled** Chcete-li zobrazit náhled verze, vyberte buď sloupec Datum u požadované verze, nebo zaškrtněte políčko a poté tlačítko Náhled. V samostatném vyskakovacím okně se načte vybraná verze položky.
- **Porovnat** Chcete-li porovnat dvě verze a zjistit, co se změnilo, zaškrtněte políčka u obou verzí a poté vyberte tlačítko Porovnat. Otevře se nové okno prohlížeče se seznamem změněných polí a změn provedených v těchto polích.
  - První sloupec obsahuje název pole, druhý starší verzi, třetí novější verzi a poslední sloupec zvýrazňuje rozdíly mezi oběma verzemi.
- **Zapnout/vypnout uchování** Toto tlačítko zapíná nebo vypíná funkci Uchovat navždy pro danou verzi. Za normálních okolností bude nejstarší verze položky automaticky odstraněna, pokud dojde k překročení maximálního počtu verzí (nastaveného v možnostech komponenty). Pokud u verze nastavíte vlastnost Uchovat navždy, nikdy nebude automaticky odstraněna.
- **Odstranit** Toto tlačítko umožňuje ručně odstranit jednu nebo více verzí. Zaškrtněte políčko u verzí, které chcete odstranit, a poté vyberte tlačítko Odstranit. Upozorňujeme, že tím nedojde k odstranění upravované položky. Odstraní se pouze historie verzí této položky.

*Přeložil openai.com*