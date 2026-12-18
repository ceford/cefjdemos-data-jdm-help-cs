<!--
{
    "source": "https://docs.joomla.org/Help4.x:Tags:_New_or_Edit",
    "title": "\u0160t\u00edtky: Nov\u00fd nebo Upravit",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Štítky: Nový nebo Upravit* slouží k přidávání nebo úpravám štítků, které lze použít k
zobrazení obsahu webu podle názvu štítku.

### Běžné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

- V nabídce administrace vyberte **Komponenty → Štítky**. Poté
  - Pro vytvoření nového štítku vyberte na panelu nástrojů tlačítko **Nový**.
  - Pro úpravu existujícího štítku vyberte jeho název ve sloupci **Název** seznamu.

## Snímek obrazovky

![karta podrobností úprav štítku](../../../cs/images/tags/tags-new-or-edit/01-details-tab.png)

## Pole formuláře

- **Název** Název této položky. Toto pole je povinné.
- **Alias** Interní název položky. Obvykle můžete toto pole ponechat prázdné a Joomla doplní výchozí hodnotu podle názvu malými písmeny a s pomlčkami místo mezer.

### Karta Podrobnosti štítku

#### Levý panel

- **Popis** Uveďte účel tohoto štítku.

#### Pravý panel

- **Nadřazená položka** Položka (kategorie, položka nabídky atd.), která je nadřazenou položkou upravované položky.
- **Stav** Stav publikování položky.
- **Přístup** Úroveň přístupu pro zobrazení této položky.
- **Jazyk** Jazyk položky.
- **Poznámka** Toto pole je obvykle určeno pro potřeby správce webu (například k dokumentaci informací o této položce) a nezobrazuje se ve frontendové části webu.
- **Poznámka k verzi** Volitelné pole pro identifikaci této verze položky
  v okně Historie verzí položky.

### Karta Možnosti

![karta možností úprav štítku](../../../cs/images/tags/tags-new-or-edit/02-options-tab.png)

#### Panel Možnosti

- **Rozvržení** Použijte rozvržení z dodaného zobrazení komponenty nebo přepsání v šablonách.
- **Třída CSS odkazu štítku** Přidejte konkrétní třídy CSS pro odkaz štítku.
  Pokud je pole prázdné, výchozí rozvržení štítku přidá *label label-info*.

#### Panely obrázků

- **Upoutávkový obrázek** Obrázek, který se zobrazí jako součást seznamu.
- **Obtékání** Atribut obtékání obrázku.
- **Alternativní text** Alternativní text obrázku.
- **Titulek** Titulek obrázku.
- **Celý obrázek** Obrázek, který se zobrazí v zobrazení samostatného štítku.

### Karta Publikování

![karta publikování úprav štítku](../../../cs/images/tags/tags-new-or-edit/03-publishing-tab.png)

#### Panel Publikování

- **Datum vytvoření** Datum vytvoření položky (článku, kategorie atd.).
- **Vytvořil** Jméno uživatele Joomly, který tuto položku vytvořil. Ve výchozím nastavení se použije aktuálně přihlášený uživatel. Pokud jej chcete změnit na jiného uživatele, kliknutím na tlačítko Vybrat uživatele vyberte jiného uživatele.
- **Alias autora** Toto volitelné pole umožňuje zadat alias autora tohoto článku. Umožňuje zobrazit pro tento článek jiné jméno autora.
- **Datum úpravy** Datum poslední úpravy.
- **Upravil** Uživatelské jméno uživatele, který provedl poslední úpravu.
- **Revize** ...
- **Zobrazení** Počet zobrazení položky.
- **ID** Jedinečné identifikační číslo této položky, které Joomla automaticky přiřadí. Používá se k interní identifikaci položky a toto číslo nelze změnit. Při vytváření nové položky se v tomto poli zobrazuje „0“, dokud nový záznam neuložíte; poté je mu přiřazeno nové ID.

#### Panel metadat

- **Meta description** Volitelný odstavec, který se použije jako popis stránky
  ve výstupu HTML. Obecně se zobrazí ve výsledcích vyhledávačů. Pokud je
  zadán, vytvoří se prvek HTML meta s atributem name `<description>` a
  atributem content rovným zadanému textu.
- **Klíčová slova** Volitelné zadání klíčových slov. Musí být zadána oddělená
  čárkami (například: kočky, psi, domácí zvířata) a lze je zadat velkými nebo
  malými písmeny. (Například: *KOČKY* bude odpovídat slovům *kočky* nebo
  *Kočky*). Klíčová slova lze použít několika způsoby:
  1.  K usnadnění klasifikace obsahu článku vyhledávači a dalšími systémy.
  2.  V kombinaci se štítky bannerů k zobrazení konkrétních bannerů na základě
      obsahu článku. Představte si například, že máte jeden banner s reklamou
      na produkty pro psy a jiný banner na produkty pro kočky. Můžete nastavit,
      aby se banner pro psy zobrazil, když uživatel prohlíží článek související
      se psy, a banner pro kočky při prohlížení článku souvisejícího s kočkami.
      Postupujte takto:
      - Přidejte klíčová slova „pes“ a „kočka“ k příslušným článkům.
      - Přidejte štítky „pes“ a „kočka“ k příslušným bannerům v části
        Bannery: Upravit.
      - Nastavte parametr modulu bannerů „Hledat podle štítků“ na „Ano“ v
        seznamu Moduly webu: Bannery.
  3.  Pouze u článků v kombinaci s modulem Články – Související k zobrazení
      článků, které sdílejí alespoň jedno společné klíčové slovo. Pokud má
      například aktuálně zobrazený článek klíčová slova „kočky, psi, opice“,
      v modulu „Články – Související“ se zobrazí všechny ostatní články, které
      obsahují alespoň jedno z těchto klíčových slov.
- **Autor** Volitelné zadání jména autora v metadatech. Pokud je zadáno, vytvoří
  se prvek HTML meta s atributem name nastaveným na hodnotu „author“ a atributem
  content obsahujícím zde zadaný text.
- **Roboti** Pokyny pro webové „roboty“, kteří procházejí tuto
  stránku.
  - *index, follow* Indexovat tuto stránku a následovat odkazy na této stránce.
  - *noindex, follow* Neindexovat tuto stránku, ale stále následovat odkazy na
    stránce. Můžete to například použít u stránky s mapou webu, kde chcete, aby
    byly odkazy indexovány, ale nechcete, aby se tato stránka zobrazovala ve
    vyhledávačích.
  - *index, nofollow* Indexovat tuto stránku, ale nenásledovat žádné odkazy na
    stránce. Můžete to například použít u kalendáře událostí, kde chcete, aby se
    stránka zobrazovala ve vyhledávačích, ale nechcete indexovat jednotlivé
    události.
  - *noindex, nofollow* Neindexovat tuto stránku ani nenásledovat žádné odkazy na
    stránce.
  - *Použít globální nastavení* Nastavuje se v Globální konfiguraci: Nastavení metadat.

*Přeložil openai.com*