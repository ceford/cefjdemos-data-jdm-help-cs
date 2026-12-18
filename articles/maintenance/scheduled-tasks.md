<!--
{
    "source": "https://docs.joomla.org/Help5.x:Scheduled_Tasks",
    "title": "Napl\u00e1novan\u00e9 \u00falohy",
    "description": " ",
    "author": ""
}
-->

## Popis

Naplánované úlohy slouží ke spouštění rutinních úloh údržby webu jako alternativa k úlohám cron na serveru. Úlohy jsou definovány v zásuvných modulech ve skupině úloh. K dispozici je několik zásuvných modulů úloh, které lze použít jako příklady pro vytváření dalších specializovaných úloh.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak získat přístup

V nabídce administrátora:

- Vyberte **Systém → Panel správy → Naplánované úlohy**

Počáteční seznam naplánovaných úloh obsahuje tři položky.

## Snímek obrazovky

![seznam naplánovaných úloh](../../../cs/images/maintenance/scheduled-tasks/01-tasks-list.png)

## Záhlaví sloupců

Sloupce specifické pro naplánované úlohy:

- **Typ úlohy** Úlohy se vytvářejí z dostupného seznamu typů.
- **Datum posledního spuštění** Datum a čas posledního spuštění úlohy.
- **Datum příštího spuštění** Datum a čas příštího spuštění úlohy.
- **Test úlohy** Tlačítko pro ruční spuštění úlohy.
- **Priorita úlohy** Priorita může být Nízká, Normální nebo Vysoká. Úlohy s vyšší prioritou mohou potenciálně blokovat úlohy s nižší prioritou.

## Historie provádění

Výběrem tlačítka na panelu nástrojů zobrazíte seznam jednotlivých provedení úloh. 

![seznam historie provádění úloh](../../../cs/images/maintenance/scheduled-tasks/02-execution-history.png)

## Dostupné úlohy

Následující snímek obrazovky zobrazuje seznam dostupných úloh. Některé slouží k demonstraci, jiné jsou užitečné.

![Dostupné naplánované úlohy](../../../cs/images/maintenance/scheduled-tasks/03-task-types.png)

Každá úloha má vlastní parametry související s úlohou, které by měly být srozumitelné samy o sobě. Například úloha **Web offline** dává smysl pouze v případě, že je v části **Úprava úlohy → Základní pole → Pravidlo provádění** nastavena možnost **Ruční provedení**.

*Přeloženo pomocí openai.com*