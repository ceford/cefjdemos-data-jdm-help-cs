<!--
{
    "source": "https://docs.joomla.org/Help4.x:Banners:_New_or_Edit_Client",
    "title": "Bannery: \u00daprava klienta",
    "description": " ",
    "author": ""
}
-->

## Popis

Formulář Bannery: Úprava klienta slouží k zadání nebo změně údajů klienta banneru.
Před vytvořením banneru je vyžadován alespoň jeden klient banneru.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích
nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Vyskakovací okno historie verzí](jdocmanual?article=help/common-elements/edit-version-history).

## Jak získat přístup

- V nabídce administrátora vyberte **Komponenty → Bannery → Klienti**.
  - Chcete-li vytvořit nového klienta, vyberte na panelu nástrojů tlačítko **Nový**.
  - Chcete-li upravit existujícího klienta, vyberte jeho **název** ve sloupci Klient.

## Snímek obrazovky

![Úprava klienta banneru](../../../cs/images/banners/banners-edit-client/01-details-tab.png)

## Pole formuláře

- **Název** Název tohoto klienta.

### Karta Podrobnosti

- **Jméno kontaktu** Jméno kontaktní osoby tohoto klienta.
- **E-mail kontaktu** E-mailová adresa klienta banneru.
- **Typ nákupu** Typ nákupu banneru. Používá se k určení, jak klient banneru zakoupil dobu zobrazení banneru – měsíčně, ročně atd.
- **Sledovat zobrazení** Určuje, zda se má sledovat počet zobrazení banneru návštěvníkům webu.
- **Sledovat kliknutí** Určuje, zda se má sledovat počet kliknutí návštěvníků webu na banner.
- **Další informace** Zadejte další informace, které chcete pro tohoto klienta uložit.
- **Stav** Stav publikace položky. Možné hodnoty jsou:
  - *Publikováno*: Položka je publikována. Toto je jediný stav, který běžným uživatelům webu umožní tuto položku zobrazit.
  - *Nepublikováno*: Položka není publikována.
  - *Archivováno*: Položka byla archivována.
  - *V koši*: Položka byla přesunuta do koše.
- **Poznámka k verzi** Volitelné pole k identifikaci této verze položky
  v okně Historie verzí položky.

### Karta Metadata

![Karta metadat při úpravě klienta banneru](../../../cs/images/banners/banners-edit-client/02-metadata-tab.png)

- **Klíčová slova** Volitelné zadání klíčových slov. Musí být zadána a oddělena
  čárkami (například „kočky, psi, domácí zvířata“) a lze je zadat
  velkými nebo malými písmeny. (Například „KOČKY“ bude odpovídat slovům
  „kočky“ nebo „Kočky“.) Klíčová slova lze použít několika způsoby:
  1.  K usnadnění klasifikace obsahu článku vyhledávači a dalšími systémy.
  2.  V kombinaci se značkami bannerů k zobrazování konkrétních bannerů na základě obsahu článku. Předpokládejme například, že máte jeden banner s reklamou na produkty pro psy a další banner na produkty pro kočky. Můžete nastavit zobrazování banneru pro psy, když uživatel prohlíží článek související se psy, a banneru pro kočky při prohlížení článku souvisejícího s kočkami. Postupujte takto:
      - Přidejte klíčová slova „pes“ a „kočka“ do příslušných článků.
      - Přidejte značky „pes“ a „kočka“ k příslušným bannerům v části
        Bannery: Úprava.
      - Nastavte parametr modulu banneru „Vyhledávat podle značek“ na hodnotu „Ano“ v seznamu
        Moduly webu: Bannery.
  3.  Pouze u článků v kombinaci s modulem Články – Související k zobrazování článků, které sdílejí alespoň jedno společné klíčové slovo. Pokud má například aktuálně zobrazený článek klíčová slova „kočky, psi, opice“, zobrazí se v modulu „Články – Související“ všechny ostatní články s alespoň jedním z těchto klíčových slov.
- **Použít vlastní předponu** Určuje, zda se má použít předpona banneru, nebo předpona klienta. Pokud chcete použít předponu klienta banneru, vyberte *Ne*.
- **Předpona metadatového klíčového slova** Při porovnávání metadatových klíčových slov vyhledávat pouze metadatová klíčová slova s těmito volitelnými předponami. Zlepšuje výkon.

*Přeloženo službou openai.com*