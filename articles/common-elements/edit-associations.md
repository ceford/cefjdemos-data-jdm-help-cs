<!--
{
    "source": "https://docs.joomla.org/Help4.x:Edit_Associations",
    "title": "Upravit asociace",
    "description": " ",
    "author": ""
}
-->

## Účel

Na vícejazyčných webech je možné vytvořit položku v jednom jazyce a
propojit ji s ekvivalentní položkou v jednom nebo více dalších jazycích. Toto propojení
se nazývá **asociace**. Musí být vytvořeno ručně.

Karta Asociace to umožňuje ve formuláři úprav různých komponent: článku,
kategorie, kontaktu, položky nabídky a kanálu novinek.

## Příklad: Články: Karta Upravit asociace

![Karta úprav asociací článku](../../../cs/images/common-elements/edit-associations/01-articles-edit-association-tab.png)

Na této ilustraci byl článek vytvořen v němčině. Právě tento článek je
upravován. Seznam asociací zobrazuje dostupné jazyky kromě němčiny.
Byla vytvořena asociace se stejným článkem v angličtině. Lze ji upravit
nebo vymazat. Asociace se stejným článkem v dalších jazycích lze vytvořit
výběrem článku z již dostupných článků nebo vytvořením nového článku.

Tlačítko **Vybrat** otevře modální dialog obsahující seznam článků ve
vybraném jazyce, ze kterého lze vybírat.

Tlačítko **Vytvořit** otevře modální dialog obsahující formulář **Nový článek**,
ve kterém je jazyk již nastaven.

Tlačítko **Upravit** otevře modální dialog obsahující formulář **Upravit článek**.

Tlačítko **Propagovat** je trochu obtížné pochopit. Předpokládejme, že máte
dva články s názvy *Lorem Ipsum (fr-FR)* a *Lorem Ipsum (en-GB)*, které jsou
již asociovány. Rozhodnete se přidat třetí článek a asociovat jej s těmito
dvěma již asociovanými články.

* V panelu nástrojů seznamu článků vyberte tlačítko **Nový**.
* Zadejte název a vyberte **Jazyk**. Výchozí možnost *Vše* nefunguje pro
    vícejazyčné asociace.
* Vyberte kartu **Asociace**.
* U **jazyka**, o kterém víte, že má existující asociaci, kterou chcete
    asociovat s novým článkem:
    * Pomocí tlačítka **Vybrat** ji vyhledejte a vyberte. Například
    *Lorem Ipsum (fr-FR)*. Nově vybraná asociace bude mít tlačítko
    *Propagovat*.
* Vyberte tlačítko **Propagovat**.
* Všechny další položky asociované s *Lorem Ipsum (fr-FR)* budou asociovány
    s vaší novou položkou; v tomto příkladu bude také vybrán *Lorem Ipsum (de-DE)*
    a bude mít tlačítko *Propagovat*.
* Vyberte tlačítko **Uložit a zavřít**.

*Přeložil openai.com*