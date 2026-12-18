<!--
{
    "source": "https://docs.joomla.org/Help4.x:Guided_Tours:_New_or_Edit_Tour",
    "title": "Prohl\u00eddky s pr\u016fvodcem: Upravit prohl\u00eddku",
    "description": " ",
    "author": ""
}
-->

## Popis

Tato stránka slouží k přidání nové prohlídky nebo úpravě existující prohlídky. Prohlídka musí
obsahovat alespoň jeden krok. Po vytvoření nové prohlídky přejděte do seznamu Prohlídky
a ve sloupci Kroky vyberte tlačítko s označením *0*. První krok prohlídky se automaticky
vytvoří z názvu a popisu prohlídky.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém -> Spravovat -> Prohlídky s průvodcem**.
- Chcete-li přidat prohlídku, vyberte tlačítko **Nová** na panelu nástrojů.
- Chcete-li upravit prohlídku, vyberte **Název** ze seznamu.

## Snímek obrazovky

![Úprava prohlídky s průvodcem](../../../cs/images/guided-tours/guided-tours-edit-tour/01-edit-tour-tab.png)

## Pole formuláře

- **Název** Název této prohlídky. Pokud je název klíčem jazyka, zobrazí se
další pole představující překlad tohoto klíče pro lokalizaci uživatele.
- **Identifikátor prohlídky** Jedinečný identifikátor prohlídky. Při *Uložení* nebo
*Uložení jako kopie* se ve výchozím nastavení zadá hodnota. Doporučený formát je
*authorname-tourname*, *companyname-tourname* nebo *domain-tourname*.
Tento identifikátor má několik účelů: spustit prohlídku odkudkoli
(nejen z modulu Prohlídky s průvodcem), rozlišit prohlídky pocházející
z různých zdrojů a na vícejazyčných webech určuje strukturu názvů jazykových souborů.

### Karta Upravit prohlídku

#### Levý panel

- **Relativní URL** Povinná relativní cesta, ze které se prohlídka spouští.
   Chcete-li například spustit prohlídku ze stránky prohlídek, zadejte
   `administrator/index.php?option=com_guidedtours&view=tours`.
- **Popis** Zde zadáváte popis prohlídky.
   Popis prohlídky může být klíčem jazyka. V takovém případě sekundární pole
   zobrazí přeložený popis tohoto klíče pro lokalizaci uživatele.

#### Pravý panel

- **Výběr komponenty** Prohlídka bude přednostně viditelná na stránkách
   vybraných rozšíření. Pomocí možnosti *Vše* zobrazíte prohlídku na všech stránkách.
   Pokud je nastavena možnost *Vše*, prohlídka se v rozevíracím seznamu modulu
   umístí na poslední místo v seznamu kontextových prohlídek. Toto pole je povinné.
- **Automatické spuštění** Umožňuje automatické spuštění prohlídky, když uživatel
   dosáhne kontextu, ve kterém se má prohlídka zobrazit.

## Tipy

- Existují 2 způsoby, jak pomocí editoru TinyMCE vložit obrázek do popisu prohlídky.
  1. Rozevírací seznam **Obsah CMS** poskytuje přístup k obrazovce **Média**,
     která umožňuje procházet obrazové soubory a nahrávat obrázky.
  2. Rozevírací seznam *Vložit* je jednoduchý formulář, u kterého potřebujete znát
     URL obrázku. Používá se pro externí obrázky.
- Prohlídky lze ve vícejazyčném prostředí vytvořit 2 způsoby:
  1. Vytvořte jednu prohlídku pro každý podporovaný jazyk.
  2. Vytvořte pouze jednu prohlídku pro všechny jazyky a pro název
     a popis použijte jazykové klíče.
- V jazykových klíčích používejte jako konvenci **GUIDEDTOUR** všude, kde se
  jazykové klíče používají (pro název a popis).

*Přeložil openai.com*