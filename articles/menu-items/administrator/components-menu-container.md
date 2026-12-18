<!--
{
    "source": "https://docs.joomla.org/Help4.x:Menu_Item:_Components_Menu_Container",
    "title": "Polo\u017eka nab\u00eddky: Kontejner nab\u00eddky komponent",
    "description": " ",
    "author": ""
}
-->

## Popis

Kontejner nabídky komponent se používá k zobrazení kontejneru komponent
v rozhraní Administrace. Případ použití může vypadat následovně:

Předpokládejme, že chcete určitým uživatelům zobrazit pouze odkazy na podmnožinu
komponent na vašem webu. Super uživatelé samozřejmě uvidí odkazy na vše.
Můžete to provést následujícím způsobem:

- Vytvořte novou uživatelskou skupinu s názvem například Branch, s nadřazenou skupinou Public.
- Nastavte globální oprávnění této skupiny na Povolit přihlášení do administrace.
- Vytvořte novou nabídku s názvem například Branch Menu bez importovaných předvoleb.
- Vytvořte propojený modul s názvem například Branch Menu s nabídkou k zobrazení Branch Menu. Nastavte Kontrolovat nabídku na Ne a Přístup na Public.
- Vytvořte položku nabídky Kontejner nabídky komponent pro Branch Menu s názvem například Branch Components.
  - Skryjte všechny komponenty, které nechcete uživatelům Branch zobrazit.
  - Zobrazte ty, ke kterým by měli mít přístup.
- Nastavte oprávnění komponent pro skupinu Branch na povoleno pro vše kromě Konfigurovat ACL a Konfigurovat možnosti.

Pro superuživatele bude nabídka Administrace obsahovat zjevné duplicitní odkazy. Uživatel Branch však uvidí pouze nabídku Branch Components a řídicí panel Domů. Budete také muset upravit oprávnění Přístup u modulů Rychlé ikony! A skutečně potřebujete vytvořit modul řídicího panelu pro všechny komponenty, ke kterým mají uživatelé Branch přístup.

Uživatelům, kteří potřebují přístup k článkům, můžete do Branch Menu přidat další položky nabídky. Tímto způsobem můžete pro uživatele Branch vytvořit kompletní vlastní nabídku.

### Běžné prvky

Některé části této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Typ odkazu](jdocmanual?article=help/menu-items-common/menu-item-link-type).

## Jak získat přístup

Vytvoření nové položky nabídky Kontejner komponent:

- Vytvořte novou nabídku z nabídky Administrace **Nabídky → Správa**.
  - V rozbalovacím seznamu *Web/Administrace* vyberte **Administrace**.
  - Na panelu nástrojů vyberte tlačítko **Nový**. Vyplňte formulář:
    - **Název** Branch Menu
    - **Jedinečný název** branch_menu
    - **Popis** Vlastní nabídka pro Branch.
    - **Import předvolby** Žádná
    - **Uložit**
    - **Oprávnění** Vyberte skupinu *Branch* a u všech nastavte *Povolit*.
    - **Uložit a zavřít**
    - Vyberte tlačítko **Vytvořit modul** a vyplňte dialogové okno:
    - **Název** Branch Components
    - **Kontrolovat nabídku** Ne (jinak se zobrazí zpráva s výzvou k 
      *zapnutí režimu obnovení nabídky*.)
    - **Přístup** Speciální
    - **Pozice** Nabídka
- V nabídce Administrace vyberte **Nabídky → \[název nabídky\]**.
- Výběrem tlačítka **Nový** na panelu nástrojů vytvořte novou položku nabídky.
- Vyberte tlačítko **Vybrat** u položky Typ položky nabídky.
- V modálním dialogu Typ položky nabídky vyberte odkaz **Seznam kontejneru komponent** v části
  **Systémové odkazy**.

Chcete-li upravit existující položku nabídky Kontejner komponent, vyberte její název
v seznamu položek nabídky.

## Snímek obrazovky

![Položka nabídky Kontejner nabídky komponent](../../../../en/images/menu-items/administrator/components-menu-container/01-details-tab.png)

## Pole formuláře

- **Název** Název položky nabídky, například *Branch Menu*. Zobrazí se
  v dolní části nabídky Administrace.
- **Alias** Interní název položky. Obvykle jej můžete ponechat
  prázdný a Joomla doplní výchozí hodnotu z názvu malými písmeny a
  s pomlčkami místo mezer.

### Karta Podrobnosti

#### Levý panel

- **Typ položky nabídky** V tomto případě *Kontejner nabídky komponent*.
- **Zobrazit nebo skrýt položky nabídky** Seznam položek nabídky s tlačítky pro nastavení
  stavu viditelnosti. Pokud je nadřazená položka nastavena na *Skrýt*, jsou skryty také všechny podřízené
  položky, i když jsou nastaveny na *Zobrazit*.

#### Pravý panel

- **Nabídka** Zobrazuje, ve které nabídce se odkaz zobrazí.
- **Nadřazená položka** Položka (kategorie, položka nabídky atd.), která je
  nadřazenou položkou upravované položky.
- **Řazení** Určuje pořadí této položky nabídky v nabídce. Výchozí pořadí je přidat
  položku nabídky na konec nabídky. Tato položka nabídky bude přesunuta na pozici pořadí
  hned za položku nabídky vybranou z rozbalovacího seznamu. Upozorňujeme, že pořadí položek nabídky
  lze změnit také ve Správci položek nabídky.
- **Stav** Stav publikování položky.
- **Poznámka** Toto pole je obvykle určeno pro potřeby správce webu (například
  k zaznamenání informací o této položce) a nezobrazuje se ve frontendu webu.

## Tipy

- Položka **Branch Components** se zobrazí v dolní části nabídky Administrace.
  Přístup k hlavní nabídce Administrace a k této části lze
  přizpůsobit pro skupinu Branch.

*Přeložil openai.com*