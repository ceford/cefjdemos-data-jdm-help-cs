<!--
{
    "source": "https://docs.joomla.org/Help4.x:Permissions_for_User",
    "title": "Opr\u00e1vn\u011bn\u00ed u\u017eivatele",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Oprávnění uživatele* zobrazuje přehled oprávnění s přesnými 
oprávněními daného uživatele napříč všemi prostředky webu. Je užitečná při 
ladění problémů s přístupem uživatelů.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak získat přístup

- V nabídce administrátora vyberte **Uživatelé → Spravovat**. Poté...
  - U konkrétního uživatele vyberte tlačítko **Oprávnění**.

## Snímek obrazovky

![oprávnění uživatele]( [[PROTECTED../../../en/images/users/permissions-for-user/01-permissions-list.png]] )

Nad tabulkou oprávnění jsou vybrané položky zobrazující přístupová oprávnění
pomocí ikon pro *Povoleno*, *Nepovoleno* a *Zakázáno*. Vysvětlivky ikon jsou
pod tabulkou. 

- **Přihlášení na web** Může se uživatel přihlásit do frontendu webu.
- **Přihlášení do administrace** Může se uživatel přihlásit do backendu webu.
- **Přihlášení webových služeb** Může uživatel přistupovat k rozhraní Joomla Web Services
  API prostřednictvím tokenu API superuživatele.
- **Přístup v režimu offline** Může uživatel přistupovat do frontendu webu, když je
  web v režimu offline.

### Záhlaví sloupců

Tabulka obsahující prostředky webu zobrazuje oprávnění pro vybraného uživatele.

- **Název prostředku** Název prostředku v běžném jazyce.
- **Název prostředku** Interní název prostředku.
- **Super uživatel** Může uživatel provádět akce superuživatele pro daný prostředek 
  bez ohledu na ostatní nastavení oprávnění.
- **Nastavení konfigurace** Může uživatel upravovat nastavení prostředku (kromě oprávnění).
- **Přístup do administrace** Může uživatel přistupovat do administrace daného prostředku.
- **Vytvořit** Může uživatel vytvářet obsah v daném prostředku.
- **Smazat** Může uživatel mazat obsah v daném prostředku.
- **Upravit** Může uživatel upravovat obsah v daném prostředku.
- **Upravit stav** Může uživatel upravovat stav prostředku.
- **Upravit vlastní** Může uživatel upravovat jakýkoli obsah v daném prostředku, jehož je uživatel vlastníkem.
- **Upravit hodnotu vlastního pole** Může uživatel upravovat jakoukoli
  hodnotu vlastního pole v daném prostředku.
- **LFT** Levá a pravá hodnota v hierarchii vnoření. Používá se
  pro vnořování a řazení prostředků.
- **ID** Jedná se o jedinečné identifikační číslo této položky, které automaticky
  přiřazuje Joomla. Používá se k interní identifikaci položky
  a nelze je změnit. 

*Přeložil openai.com*