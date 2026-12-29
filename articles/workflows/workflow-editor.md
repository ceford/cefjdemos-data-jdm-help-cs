<!--
{
    "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
    "title": "Editor pracovn\u00edho postupu",
    "description": "",
    "author": ""
}
-->

## Popis

Editor pracovního postupu zobrazuje pracovní postup jako diagram. Fáze jsou rámečky a přechody jsou čáry mezi nimi. Fáze a přechody můžete přidávat, upravovat, přesouvat a odstraňovat přímo v diagramu místo v samostatných seznamech.

### Výukové lekce

* [Publikační pracovní postup](jdocmanual?article=user/workflows/workflow).
* [Scénáře pracovních postupů](jdocmanual?article=user/workflows/workflow-scenarios).

### Související stránky nápovědy

* [Pracovní postupy](jdocmanual?article=help/workflows/workflows).
* [Fáze](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Přechody](jdocmanual?article=help/workflows/transitions-basic-workflow).

## Jak získat přístup

- Povolte pracovní postupy v nabídce administrátora **Obsah → Články → Možnosti → karta Integrace**. Poté...
- V nabídce administrátora vyberte **Obsah → Pracovní postupy**.
- Vyberte tlačítko ve sloupci **Graf** u pracovního postupu.

## Snímek obrazovky

![editor pracovního postupu se třemi fázemi a třemi přechody](../../../cs/images/workflows/workflow-editor/01-workflow-editor.png)

## Diagram

Nad diagramem vidíte název pracovního postupu, zda je povolen, a počet fází a přechodů.

- **Fáze** Rámeček s názvem fáze a jejím stavem: Povoleno nebo Zakázáno. Fáze pro nové položky je označena jako Výchozí.
- **Přechod** Čára se šipkou z aktuální fáze do cílové fáze. Název přechodu je uveden na čáře. Zakázaný přechod má přerušovanou čáru.
- **Od každého** Tento fialový rámeček není fáze. Čáry z tohoto rámečku jsou přechody, které lze použít v každé fázi.

## Přidání fáze

1. Vyberte **Přidat fázi**.
2. Vyplňte formulář a vyberte **Uložit & Zavřít**.
3. Přetáhněte novou fázi na správné místo.

## Přidání přechodu

Můžete to udělat dvěma způsoby:

- Najeďte na povolenou fázi. Na jejím okraji se objeví zelené body. Táhněte z bodu do jiné povolené fáze. Otevře se formulář, ve kterém jsou obě fáze již vyplněny.
- Vyberte **Přidat přechod** a ve formuláři zvolte pole **Aktuální fáze** a **Cílová fáze**. Pro přechod z libovolné fáze zvolte jako aktuální fázi **Vše**.

Vyplňte zbytek formuláře a vyberte **Uložit & Zavřít**. Ve formuláři také nastavíte, co přechod dělá a kdo ho může použít.

## Úprava nebo odstranění fáze či přechodu

Najeďte na fázi nebo na název přechodu a vyberte tlačítko se třemi tečkami. Poté zvolte úpravu nebo odstranění.

![nabídka fáze s možnostmi Upravit fázi a Odstranit fázi](../../../cs/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- Výchozí fázi nelze odstranit. Nejprve nastavte jako výchozí jinou fázi.
- Fázi s přechody nelze odstranit. Nejprve odstraňte její přechody.
- Odstraněné fáze a přechody se přesunou do koše a v diagramu se již nezobrazují. Chcete-li je obnovit nebo trvale smazat, otevřete seznam fází nebo přechodů, vyberte **Nástroje vyhledávání** a zvolte stav **V koši**.

## Uspořádání diagramu

- **Přesunutí fáze** Přetáhněte fázi. Nová poloha se po několika sekundách automaticky uloží. Než editor zavřete, počkejte na zprávu **Všechny změny byly uloženy.** vpravo nahoře.
- **Posunutí zobrazení** Táhněte pozadí nebo táhněte v malém přehledu vlevo dole.
- **Přiblížení** Použijte tlačítka plus a minus vpravo dole. Tlačítko pod nimi, **Přizpůsobit zobrazení**, zobrazí celý diagram.
- **Přehled** Tlačítkem u přehledu jej skryjete nebo zobrazíte.

Umístění mění pouze vzhled diagramu, nikoli fungování pracovního postupu.

## Zobrazení diagramu v článku

Diagram mohou vidět také autoři a editoři, aniž by mohli pracovní postup měnit. Otevřete článek v administraci nebo na webu a vyberte **Grafické zobrazení** vedle pole **Tabulka fází pracovního postupu**. Diagram ukazuje, kam může článek dále pokračovat.

## Panel nástrojů

- **Zavřít** Vrátí se na seznam pracovních postupů.
- **Nápověda** Otevře tuto stránku nápovědy.
- **Zkratky** Zobrazí klávesové zkratky.

## Klávesové zkratky

| Klávesa | Akce |
| --- | --- |
| Alt + N | Přidat fázi |
| Alt + M | Přidat přechod |
| Tab | Přejít na další skupinu: tlačítka, fáze, přechody |
| Šipky | Přejít na další nebo předchozí položku ve skupině |
| Enter nebo mezerník | Vybrat fázi nebo přechod a otevřít nabídku |
| E | Upravit vybranou fázi nebo vybraný přechod |
| Delete nebo Backspace | Odstranit vybranou fázi nebo vybraný přechod |
| Shift + šipky | Přesunout vybranou fázi. Pokud není nic vybráno: posunout zobrazení |
| Escape | Zrušit výběr |
| `+` nebo `=` | Přiblížit |
| `-` nebo `_` | Oddálit |
| F | Přizpůsobit zobrazení celému diagramu |

## Tipy

- Co můžete dělat, závisí na vašich oprávněních. Pokud v pracovním postupu nemůžete vytvářet položky, tlačítka **Přidat fázi** a **Přidat přechod** se nezobrazí.
- Editor je k dispozici od verze Joomla 6.1.
