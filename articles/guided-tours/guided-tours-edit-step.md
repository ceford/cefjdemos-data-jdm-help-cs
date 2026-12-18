<!--
{
    "source": "https://docs.joomla.org/Help4.x:Guided_Tours:_New_or_Edit_Step",
    "title": "Prohl\u00eddky s pr\u016fvodcem: Upravit krok",
    "description": " ",
    "author": ""
}
-->

## Popis

Tato stránka slouží k přidání nového kroku nebo úpravě existujícího kroku prohlídky.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém -> Spravovat -> Prohlídky s průvodcem**.
- Výběrem očíslovaného tlačítka **Kroky** u prohlídky otevřete stránku kroků prohlídky.
- Výběrem tlačítka **Nový** na panelu nástrojů přidejte krok.
- Výběrem **Názvu** ze seznamu upravte krok.

## Snímek obrazovky

![Úprava kroku prohlídek s průvodcem](../../../cs/images/guided-tours/guided-tours-edit-step/01-edit-step-tab.png)

## Pole formuláře

- **Název** Název tohoto kroku. Obvykle se jedná o výzvu k akci, například `Zadejte název`, pokud krok vyžaduje interakci uživatele. Pokud je název klíčem jazyka, zobrazí se další pole představující překlad tohoto klíče pro lokalizaci uživatele.

### Karta Upravit krok

#### Levý panel

- **Popis** Zde zadáváte popis kroku, obvykle podrobné vysvětlení nebo nápovědu ke kroku.
  Popis kroku může být klíčem jazyka. V takovém případě se v sekundárním poli zobrazí přeložený popis tohoto klíče pro lokalizaci uživatele.

#### Pravý panel

- **Pozice** Pozice kroku vzhledem k informaci, na kterou odkazuje.
  - **Dole** Krok se zobrazí pod cílem.
  - **Uprostřed** Krok se zobrazí uprostřed obrazovky. Pokud cíl chybí, jedná se o výchozí pozici.
  - **Vlevo** Krok se zobrazí vlevo od cíle.
  - **Vpravo** Krok se zobrazí vpravo od cíle.
  - **Nahoře** Krok se zobrazí nad cílem.
- **Cíl** Prvek obrazovky, na který krok odkazuje. Používá syntaxi CSS.

  Například *.button-new* cílí na tlačítko stránky, které má třídu
  *button-new*.

  Pokud cíl není jedinečný, použije se první nalezený cíl. Při vytváření
  interaktivních kroků zajistěte, aby byl cíl přístupný pro fokusu. Můžete
  použít několik selektorů oddělených čárkami. První platný se stane cílem
  (selektor je platný, pokud: je nalezen na stránce, není zakázaný, není
  pouze pro čtení a není skrytý). Pokud byl cíl nastaven, ale není nalezen
  nebo je neplatný, prohlídka se nepřeruší, ale krok se zobrazí uprostřed
  obrazovky.
- **Typ** Typ kroku.
  - **Další** Uživatel procházející prohlídku přejde na další krok.
  - **Přesměrování** Krok přesměruje na jinou stránku.
  - **Interaktivní** Krok vyžaduje interakci uživatele, například zadání údajů.
- **URL** URL, na kterou se má přesměrovat u kroku typu *Přesměrování*.
  Například *administrator/index.php?option=com_users&view=user&layout=edit*
  přesměruje krok na obrazovku úprav uživatele.
- **Typ interakce** Typ interakce pro interaktivní krok.
  - **Odeslání formuláře** Cílem je tlačítko, které odešle formulář.
  - **Textové pole** Cílem je textové vstupní pole. Pokud je pole povinné,
    osoba procházející prohlídku nebude moci pokračovat na další krok,
    dokud nebudou zadány údaje.
  - **Tlačítko** Cílem je tlačítko na obrazovce.
  - **Jiné** Cílem je jakýkoli jiný prvek formuláře.

### Karta Možnosti

![Karta možností úpravy kroku prohlídek s průvodcem](../../../cs/images/guided-tours/guided-tours-edit-step/02-options-tab.png)

## Tipy

- Jako konvenci používejte **GUIDEDTOUR** v klíčích jazyka všude, kde
  se klíče jazyka používají (pro název a popis).

*Přeložil openai.com*