<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Edit_Profile",
    "title": "U\u017eivatel\u00e9: Nov\u00fd nebo Upravit",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Uživatelé: Nový nebo Upravit* se používá k vytvoření nového uživatele nebo úpravě existujícího
uživatele.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

Úprava existujícího uživatele:

- V nabídce administrace vyberte **Uživatelé → Spravovat**. Poté...
  - Vyhledejte požadovaného uživatele a vyberte odkaz s jeho jménem ve sloupci
    **Jméno**.

Vytvoření nového uživatele:

- V nabídce administrace vyberte **Uživatelé → Spravovat**. Poté...
  - Na panelu nástrojů vyberte tlačítko **Nový**.
- Nebo... V nabídce administrace vyberte **Uživatelé → Spravovat → ikona plus**.
- Nebo... V nabídce administrace vyberte **ikonu Uživatelé → Nástěnka**. Poté...
  - V panelu Uživatelé vyberte ikonu **Plus**.
- Nebo... V nabídce administrace začněte výběrem **Domovská nástěnka → Panel webu → ikona plus u Uživatelů**.

## Snímek obrazovky

![karta podrobností úprav uživatele](../../../cs/images/users/users-new-or-edit/01-account-details-tab.png)

## Pole formuláře

### Podrobnosti účtu

- **Jméno** Zadejte jméno uživatele.
- **Přihlašovací jméno** Zadejte přihlašovací jméno (uživatelské jméno) uživatele.
- **Heslo** Vyplňte (nové) heslo. Ačkoli toto pole není povinné, uživatel se nebude moci přihlásit, pokud není nastaveno žádné heslo.
- **Potvrdit heslo** Znovu vyplňte heslo z výše uvedeného pole, abyste ho ověřili. Toto pole je povinné, pokud jste vyplnili pole Nové heslo.
- **E-mail** Zadejte e-mailovou adresu uživatele.
- **Datum registrace** Datum registrace uživatele.
- **Datum poslední návštěvy** Datum poslední návštěvy uživatele na webu.
- **Datum posledního resetování** Datum a čas posledního resetování hesla.
- **Počet resetování hesla** Počet resetování hesla od začátku posledního období resetování.
- **Přijímat systémové e-maily** (*Ano*/*Ne*) Pokud je nastaveno Ano, uživatel bude přijímat systémové e-maily.
- **Stav uživatele** (*Blokován*/*Povolen*) Povolte nebo zablokujte tohoto uživatele.
- **Vyžadovat resetování hesla** (*Ano*/*Ne*) Pokud je nastaveno Ano, uživatel bude muset při příštím přihlášení k webu resetovat své heslo.
- **ID** Číslo záznamu v databázi.

### Karta Přiřazené skupiny uživatelů

![karta přiřazených skupin uživatelů při úpravě uživatele](../../../cs/images/users/users-new-or-edit/02-assigned-user-groups-tab.png)

Výchozí hodnota je *Registrovaní*, ale lze ji změnit na stránce *Uživatel: Možnosti*.

### Základní nastavení

![karta základního nastavení při úpravě uživatele](../../../cs/images/users/users-new-or-edit/03-basic-settings-tab.png)

- **Styl šablony backendu** Vyberte styl šablony pro rozhraní administrace backendu. Toto nastavení ovlivní pouze tohoto uživatele.
- **Jazyk backendu** Vyberte jazyk rozhraní administrace backendu. Toto nastavení ovlivní pouze tohoto uživatele.
- **Jazyk frontendu** Vyberte jazyk rozhraní frontendu. Toto nastavení ovlivní pouze tohoto uživatele.
- **Editor** Vyberte editor pro tohoto uživatele. Výchozí je TinyMCE, pokud nebyl změněn v globální konfiguraci.
- **Časové pásmo** K dispozici je dlouhý seznam časových pásem uspořádaných podle kontinentů, přičemž Evropa je téměř na konci. Výchozí časové pásmo webu se nastavuje v globální konfiguraci.

### Nastavení přístupnosti

![karta nastavení přístupnosti při úpravě uživatele](../../../cs/images/users/users-new-or-edit/04-accessibility-settings-tab.png)

- **Monochromatické zobrazení** Ano/Ne
- **Vysoký kontrast** Ano/Ne
- **Zvýrazňovat odkazy** Ano/Ne
- **Zvětšit velikost písma** Ano/Ne

### Možnosti protokolu akcí uživatele

Tato karta je dostupná pouze superuživatelům!

- **Odesílat oznámení o protokolu akcí uživatele** Pokud je nastaveno Ano,
  uživatel bude dostávat oznámení protokolu akcí uživatele e-mailem
- **Vyberte události, o kterých chcete být informováni** Vyberte oznámení protokolu akcí uživatele, která mají být odesílána e-mailem.

### Webové ověřování W3C (WebAuthn) – přihlášení

Tato karta je přítomna pouze v případě, že je web navštíven prostřednictvím protokolu https. K nastavení přihlášení bez hesla potřebujete hardwarové zařízení dostupné na Amazonu a podobných místech přibližně za 15 £, případně zařízení s rozpoznáváním otisku prstu či obličeje nebo podobným biometrickým softwarem. Můžete přidat více než jeden autentizátor. Po nastavení se můžete přihlásit kliknutím na tlačítko Webové ověřování v přihlašovacím formuláři a následným stisknutím tlačítka na zařízení po vyzvání.

Tato karta je ve formuláři pro úpravu uživatele přítomna, ale nelze ji použít, protože přihlášení bez hesla může nastavit pouze daný uživatel prostřednictvím formuláře Upravit profil.

### Token API Joomla

Tato karta slouží ke správě bezpečnostních tokenů používaných k ověřování v aplikaci Joomla API (vzdálený přístup k vašemu webu). Pokud si nejste jisti, k čemu tato funkce slouží, pravděpodobně ji nepotřebujete a můžete tato nastavení bezpečně ignorovat.

Token je viditelný pouze pro váš vlastní účet.

### Vícefaktorové ověřování

![karta vícefaktorového ověřování při úpravě uživatele](../../../cs/images/users/users-new-or-edit/05-multi-factor-authentication-tab.png)

Tato karta umožňuje nastavit jednu nebo více metod, které umožní přístup k vašemu
účtu po přihlášení pomocí uživatelského jména a hesla. Je k dispozici pouze při
úpravě vlastního profilu. K dispozici je několik metod. Pokud z jakéhokoli důvodu
ztratíte přístup k jedné metodě, můžete na obrazovce ověření po přihlášení zvolit
jinou metodu. Alternativní metody musí být nastaveny předem!

#### Záložní kódy

Tato metoda vygeneruje sadu čísel, která si můžete uložit nebo vytisknout. Každé
číslo lze použít pouze jednou, proto po použití nezapomeňte svůj seznam aktualizovat.

#### Ověřovací kód

Další formulář k vyplnění s alternativními způsoby nastavení kódu. Prohlédněte si jej
a pokud se rozhodnete nepokračovat, klikněte na tlačítko Zrušit.

#### Yubi Key

Toto je určeno pro jiný typ hardwarového klíče, který zobrazuje kód na obrazovce.
Prohlédněte si jej a pokud se rozhodnete nepokračovat, zvolte možnost Zrušit.

#### Webové ověřování

Pro hardwarové zařízení s tlačítkem, které je třeba stisknout. Prohlédněte si jej a
pokud se rozhodnete nepokračovat, zvolte možnost Zrušit. Upozorňujeme, že tato
metoda bude obejita, pokud použijete samostatnou metodu přihlášení WebAuthn.

#### Kód e-mailem

Při použití této metody je na vaši e-mailovou adresu odeslán kód. Pro získání
přístupu k webu budete vyzváni k zadání tohoto kódu. Jedná se o jednorázový kód.
Při každém přihlášení je odeslán nový kód. Prohlédněte si jej a pokud se rozhodnete
nepokračovat, zvolte možnost Zrušit.

## Tipy

- Jméno, přihlašovací jméno a e-mail jsou povinné.
- Pokud jste nevyplnili konkrétní jazyk, editor, web nápovědy a/nebo časové pásmo,
  použijí se výchozí nastavení z Globální konfigurace, Správce jazyků a/nebo
  Správce šablon.

*Přeložil openai.com*