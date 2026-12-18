<!--
{
    "source": "https://docs.joomla.org/Help4.x:Permissions_for_Group",
    "title": "Opr\u00e1vn\u011bn\u00ed pro skupinu",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Oprávnění pro skupinu* zobrazuje přehled oprávnění s přesnými 
oprávněními pro libovolnou uživatelskou skupinu napříč všemi prostředky webu. Je užitečná
pro ladění problémů s přístupem uživatelů.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak získat přístup

- V nabídce administrátora vyberte **Uživatelé → Skupiny**. Poté...
  - V seznamu uživatelských skupin vyberte ikonu **Oprávnění** u konkrétní skupiny.

## Snímek obrazovky

![oprávnění uživatelů pro skupinu](../../../cs/images/users/permissions-for-group/01-permissions-list.png)

Nad tabulkou oprávnění jsou zobrazeny vybrané položky s přístupovými oprávněními
pomocí ikon pro *Povoleno*, *Nepovoleno* a *Zakázáno*. Vysvětlivky ikon jsou pod
tabulkou. 

- **Přihlášení na web** Mohou se uživatelé ve skupině přihlásit k uživatelské části webu?
- **Přihlášení do administrace** Mohou se uživatelé ve skupině přihlásit do administrace webu?
- **Přihlášení webových služeb** Mohou uživatelé ve skupině přistupovat k rozhraní API webových služeb Joomla prostřednictvím tokenu API superuživatele?
- **Přístup v režimu offline** Mohou uživatelé ve skupině přistupovat k uživatelské části webu, když je web v režimu offline?
- **Superuživatel** Mohou uživatelé ve skupině provádět jakoukoli akci v celém webu bez ohledu na ostatní nastavení oprávnění?

### Záhlaví sloupců

Tabulka obsahující prostředky webu zobrazuje oprávnění pro vybranou skupinu.

- **Název prostředku** Název prostředku v běžném jazyce.
- **Název prostředku** Interní název prostředku.
- **Nastavit možnosti** Mohou uživatelé ve skupině upravovat
  možnosti (kromě oprávnění) tohoto prostředku?
- **Přístup k administračnímu rozhraní** Mohou uživatelé ve skupině přistupovat k 
  administračnímu rozhraní prostředku?
- **Vytvořit** Mohou uživatelé ve skupině vytvářet obsah v prostředku?
- **Odstranit** Mohou uživatelé ve skupině odstraňovat obsah v prostředku?
- **Upravit** Mohou uživatelé ve skupině upravovat obsah v prostředku?
- **Upravit stav** Mohou uživatelé ve skupině upravovat stav prostředku?
- **Upravit vlastní** Mohou uživatelé ve skupině upravovat jakýkoli obsah, který v prostředku vlastní?
- **Upravit hodnotu vlastního pole** Mohou uživatelé ve skupině upravovat jakoukoli
  hodnotu vlastního pole v prostředku?
- **LFT** Levá a pravá hodnota v hierarchii vnoření. Používá se
  pro vnořování prostředků a jejich řazení.
- **ID** Jedná se o jedinečné identifikační číslo této položky, které automaticky
  přiřazuje Joomla. Používá se k interní identifikaci položky
  a nelze jej změnit. 

*Přeloženo serverem openai.com*