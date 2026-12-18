<!--
{
    "source": "https://docs.joomla.org/Help5.x:Field_Groups:_Edit",
    "title": "Komponenta: Upravit skupinu pol\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Skupiny polí slouží ke shromáždění souvisejících polí pod pojmenovanou kartou ve
formuláři pro zadávání dat. Komponenta: Upravit skupinu polí je podobná pro všechny komponenty,
které implementují pole, ale název stránky se mění podle kontextu:
Články: Upravit skupinu polí, Kontakty: Upravit skupinu polí nebo Uživatelé: Upravit skupinu
polí.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

* V nabídce administrátora vyberte **Obsah → Skupiny polí**. Nebo...
* V nabídce administrátora vyberte **Kontakty → Skupiny polí**. Nebo...
* V nabídce administrátora vyberte **Uživatelé → Skupiny polí**. Poté...
  * kliknutím na tlačítko **Nový** na panelu nástrojů vytvořte nové pole. Nebo...
  * Vyberte ze seznamu **Název**, chcete-li upravit existující pole.

**Poznámka:** K dispozici je rozevírací seznam, který umožňuje vytvořit pole pro
kategorii a poštu v komponentě Kontakt. K přípravě vhodných přepsání šablon je
zapotřebí určitá zkušenost s programováním.

## Snímek obrazovky

Tento příklad představuje stránku *Články: Upravit skupinu polí*. Stránky *Kontakty: Upravit skupinu polí*
a *Uživatelé: Upravit skupinu polí* jsou podobné.

![upravit skupinu polí článků](../../../cs/images/fields/field-groups-edit/01-edit-field-group.png)

## Pole formuláře

- **Název** Název této skupiny polí.

### Obecné

#### Levý panel

- **Popis** Text, který se zobrazí jako nápověda při najetí myší
  na textové pole při vytváření článku, kontaktu nebo v
  komponentě třetí strany, která podporuje vlastní pole. Tento text není
  přeložitelný. Tento popis se ve frontendu nezobrazuje.

#### Pravý panel

- **Stav** Stav publikování této skupiny polí.
  - *Publikováno* Skupina polí je viditelná při úpravě článku nebo
    kontaktu. Je také viditelná ve frontendu.
  - *Nepublikováno* Skupina polí nebude uživatelům viditelná při
    úpravě článku nebo kontaktu.
  - *Archivováno* Skupina polí se již nebude zobrazovat při úpravě článku
    nebo kontaktu. Můžete ji otevřít ve Skupinách polí, když nastavíte filtr
    na archivované.
  - *V koši* Skupina polí je odstraněna, ale stále se nachází v databázi. Lze ji
    trvale odstranit z databáze ve Skupinách polí pomocí funkce
    Vyprázdnit koš.
- **Přístup** Vyberte úroveň přístupu pro zobrazení této skupiny polí. Úrovně
  přístupu závisí na nastavení v části Uživatelé: Úrovně přístupu.
- **Jazyk** Vyberte jazyk této skupiny polí. Pokud nepoužíváte vícejazyčnou
  funkci Joomly, ponechte výchozí hodnotu *Vše*.
- **Poznámka** Volitelné pole pro vaše osobní poznámky ke skupině polí.

### Možnosti

- **Zobrazit při režimu pouze pro čtení** Pokud je skupina polí pouze pro čtení (možná
  uživatel nemá požadovanou úroveň přístupu), má se skupina polí
  zobrazit, nebo skrýt.

*Přeložil openai.com*