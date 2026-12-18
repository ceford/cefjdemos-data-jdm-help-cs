<!--
{
    "source": "https://docs.joomla.org/Help4.x:Edit_Permissions",
    "title": "\u00daprava opr\u00e1vn\u011bn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Účel

Mnoho rozšíření má obrazovky úprav s kartou Oprávnění, která se používá ke změně
oprávnění přidělených uživatelským skupinám. Počet uživatelských skupin se může
lišit, protože lze přidávat vlastní uživatelské skupiny pro zvláštní účely. Počet
akcí, které lze upravovat, se také liší podle rozšíření. Tento článek je stručným
popisem obrazovek oprávnění pro takové zvláštní účely.

Představte si uživatele, který se stará o média (obrázky a soubory), ale
nemá povoleny žádné jiné úkoly. Byla vytvořena skupina s názvem Oddjob a
přiřazena k úrovni přístupu Special. Byl také vytvořen uživatel s názvem Oddjob
a přiřazen ke skupině Oddjob.

Podrobnější informace o uživatelských skupinách, úrovních přístupu a oprávněních
naleznete v samostatném návodu [Řízení přístupu](jdocmanual?article=user/users/access-control).

## Oprávnění globální konfigurace

V tomto příkladu bylo uživatelům ve skupině Oddjob přiděleno globální
oprávnění přihlásit se do administrátorského rozhraní, ale nic dalšího.

![Snímek obrazovky oprávnění](../../../cs/images/common-elements/edit-permissions/01-global-configuration-permissions-tab.png)

## Oprávnění konfigurace komponenty

Pro přístup ke konkrétní komponentě musí být oprávnění nastavena v možnostech komponenty.
V tomto příkladu jde o možnosti komponenty Média.

![Snímek obrazovky médií](../../../cs/images/common-elements/edit-permissions/02-media-options-permissions-tab.png)

Všimněte si, že tato komponenta má k dispozici méně akcí a skupině Oddjob
jsou povolena pouze oprávnění potřebná k provedení dané práce.

Postup změny oprávnění pro tuto komponentu:

* Vyberte skupinu kliknutím na její název umístěný vlevo.<br>
    Najděte požadovanou akci.
    * Odstranit. Uživatelé mohou tento článek odstranit.
    * Upravit. Uživatelé mohou tento článek upravovat.
    * Upravit stav. Uživatel může změnit stav publikování a související informace tohoto článku.
* Vyberte požadované oprávnění pro akci, kterou chcete změnit.
    * Zděděno. Zděděno pro uživatele v této skupině z Globální konfigurace, Možností článků nebo Kategorie článků.
    * Povoleno. Povoleno pro uživatele v této skupině.Poznámka: Pokud je tato akce na některé z vyšších úrovní zakázána, oprávnění Povoleno zde nebude účinné. Nastavení Zakázáno nelze přepsat.
    * Zakázáno. Zakázáno pro uživatele v této skupině.
* Klikněte na Uložit na panelu nástrojů nahoře. Po obnovení obrazovky se ve sloupci Vypočítané nastavení zobrazí účinné oprávnění pro tuto skupinu a akci.

## Uživatelská zkušenost

Po přihlášení uživatel ve skupině Oddjob uvidí všechny moduly domovského panelu,
u kterých je nastaven přístup **Special**, a také odkaz položky nabídky na komponentu Média.

![Domovský panel pro Oddjob](../../../cs/images/common-elements/edit-permissions/03-home-dashboard-for-oddjob.png)

Obrazovka Média pro uživatele Oddjob je podle očekávání:

![Obrazovka Média pro Oddjob](../../../cs/images/common-elements/edit-permissions/04-media-screen-for-oddjob.png)

*Přeloženo webem openai.com*

