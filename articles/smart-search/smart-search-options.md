<!--
{
    "source": "https://docs.joomla.org/Help4.x:Smart_Search:_Options",
    "title": "Inteligentn\u00ed vyhled\u00e1v\u00e1n\u00ed: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka * Inteligentní vyhledávání: Možnosti* umožňuje nastavit parametry
používané globálně pro inteligentní vyhledávání.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce administrátora vyberte **Komponenty → Inteligentní vyhledávání → Index**. Poté...
  - Na panelu nástrojů vyberte tlačítko Možnosti.

## Snímek obrazovky

![Karta inteligentního vyhledávání s možnostmi inteligentního vyhledávání](../../../cs/images/smart-search/smart-search-options/01-smart-search-tab.png)

## Pole formuláře

### Karta Inteligentní vyhledávání

- **Metoda shody slov** Metoda pro porovnávání slov.
- **Taxonomie výsledků** Zobrazit nebo skrýt ...
- **Popis výsledku** Zobrazit nebo skrýt popis spolu s výsledky vyhledávání.
- **Délka popisu** Počet znaků popisu ve výsledcích vyhledávání. Výchozí hodnota je 255.
- **Datum výsledku** Zobrazit nebo skrýt filtry počátečního a koncového data v rozšířeném vyhledávání.
- **URL výsledku** Zobrazit nebo skrýt URL položky výsledku ve výsledcích vyhledávání. URL se nachází pod popisem.
- **Shromažďovat statistiky vyhledávání** Zaznamenávat vyhledávací fráze odeslané návštěvníky.
- **Povolit prázdné vyhledávání** Pokud je vybrán filtr, umožní prázdnému vyhledávacímu řetězci zahájit vyhledávání s omezeními filtru.
- **Návrhy vyhledávání** Zobrazit nebo skrýt automatické návrhy vyhledávání.
- **Měli jste na mysli** Zobrazit nebo skrýt návrhy alternativních vyhledávacích výrazů, pokud vyhledávání nevrátí žádný výsledek.
- **Vysvětlení dotazu** Zobrazit nebo skrýt podrobné vysvětlení požadovaného vyhledávání.
- **Rozšířené vyhledávání** Zobrazit nebo skrýt, zda by uživatelé měli mít možnost zobrazit možnosti rozšířeného vyhledávání.
- **Rozšířené tipy** Zobrazit nebo skrýt, zda by uživatelé měli mít možnost zobrazit tipy pro rozšířené vyhledávání.
- **Rozbalit rozšířené vyhledávání** Zobrazit nebo skrýt, zda mají být možnosti rozšířeného vyhledávání ve výchozím nastavení rozbalené.
- **Pole řazení** Pole, podle kterého se mají výsledky vyhledávání řadit.
- **Směr řazení** Směr řazení výsledků vyhledávání.
- **Zvýraznit vyhledávací výrazy** Přepíná, zda mají být vyhledávací výrazy ve výsledcích vyhledávání zvýrazněny.
- **Povolit OpenSearch** (Ano/Ne)
- **Název OpenSearch** Název, pod kterým je tento web zobrazen jako poskytovatel vyhledávání.
- **Popis OpenSearch** Popis, pod kterým je tento web zobrazen jako poskytovatel vyhledávání.

### Karta Index

![Karta indexu možností inteligentního vyhledávání](../../../cs/images/smart-search/smart-search-options/02-index-tab.png)

- **Vyhledávat fráze** Zakázáním zlepšíte výkon, povolením zlepšíte kvalitu výsledků.
- **Velikost dávky indexeru** Velikost dávky určuje, kolik položek se zpracuje v jedné dávce. Velké velikosti dávek vyžadují velké množství paměti, zatímco malé velikosti dávek vyžadují méně paměti, ale provádějí více požadavků, což obvykle trvá déle.
- **Násobitel váhy textu názvu** Násobitel slouží k určení, jak velký vliv má shodný text na celkové skóre relevance výsledku vyhledávání. Násobitel se posuzuje ve vztahu k ostatním násobitelům. Text názvu pochází z názvu obsahu.
- **Násobitel váhy textu těla** Násobitel slouží k určení, jak velký vliv má shodný text na celkové skóre relevance výsledku vyhledávání. Násobitel se posuzuje ve vztahu k ostatním násobitelům. Text těla pochází ze souhrnu a/nebo těla obsahu.
- **Násobitel váhy metadat** Násobitel slouží k určení, jak velký vliv má shodný text na celkové skóre relevance výsledku vyhledávání. Násobitel se posuzuje ve vztahu k ostatním násobitelům. Metadata pocházejí z řady zdrojů včetně meta klíčových slov a meta popisu, jmen autorů atd.
- **Násobitel váhy textu cesty** Násobitel slouží k určení, jak velký vliv má shodný text na celkové skóre relevance výsledku vyhledávání. Násobitel se posuzuje ve vztahu k ostatním násobitelům. Text cesty pochází z SEF URL obsahu.
- **Násobitel váhy ostatního textu** Násobitel slouží k určení, jak velký vliv má shodný text na celkové skóre relevance výsledku vyhledávání. Násobitel se posuzuje ve vztahu k ostatním násobitelům. Ostatní text pochází z řady zdrojů včetně komentářů a dalších souvisejících údajů.
- **Povolit protokolování** Povolením této možnosti vytvoříte během procesu indexování soubor protokolu ve složce protokolů webu. Tento soubor je užitečný při řešení problémů s procesem indexování. Pokud není protokolování nezbytné, doporučuje se ho zakázat.
- **Výchozí jazyk** (Výchozí jazyk webu/Žádný/Angličtina (Spojené království))
- **Filtrovat běžná slova** (Ano/Ne)
- **Filtrovat číselné výrazy** (Ano/Ne)

*Přeložil openai.com*