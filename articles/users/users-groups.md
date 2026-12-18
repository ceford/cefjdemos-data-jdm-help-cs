<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Groups",
    "title": "U\u017eivatel\u00e9: Skupiny",
    "description": " ",
    "author": ""
}
-->

## Popis

Skupiny uživatelů určují, jaké akce může uživatel na webu provádět. Mezi akce
patří například zobrazení článku, vytvoření článku, změna možností komponenty
nebo přihlášení. Správce webu přiřazuje oprávnění pro různé akce jednotlivým
skupinám. Oprávnění pro akce lze přiřadit na různých místech v hierarchii
komponent, například v globální konfiguraci, v možnostech komponenty nebo
v možnostech modulu. Pokud skupina uživatelů nemá oprávnění k určité akci,
uživatel v této skupině danou akci nemůže provést.

Řízení přístupu k zobrazení je implementováno pomocí **Úrovní přístupu**,
kterým je přiřazena jedna nebo více skupin uživatelů. Aktivům, jako jsou články,
položky nabídky nebo moduly, je přiřazena úroveň přístupu. Uživatel, který je
členem skupiny přiřazené ke konkrétní úrovni přístupu, může zobrazit libovolné
aktivum přiřazené k této úrovni přístupu.

Skupiny uživatelů lze uspořádat do hierarchie, ve které všechny podřízené
skupiny dědí oprávnění k akcím a úrovně přístupu nadřazené skupiny. Při
rozumném použití může tato funkce ušetřit mnoho času, protože není nutné
duplikovat nastavení systému zabezpečení webu.

Stránka *Uživatelé: Skupiny* zobrazuje aktuální skupiny uživatelů v hierarchii.
Lze ji použít k vytváření nových skupin uživatelů a odstraňování skupin, které
již nejsou potřebné. Neodstraňujte žádné výchozí skupiny uživatelů!

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak získat přístup

- V nabídce administrace vyberte **Uživatelé → Skupiny**.

## Snímek obrazovky

![users groups](../../../cs/images/users/users-groups/01-groups-list.png)

## Tipy

- Výběrem názvu skupiny upravíte její vlastnosti.
- Výběrem ikony Oprávnění zobrazíte oprávnění skupiny k přístupu ke každému
  aktivu. Tato možnost se často používá k ladění problémů s přístupovými
  oprávněními.
- Výběrem počtu povolených uživatelů zobrazíte seznam povolených uživatelů
  v dané skupině.
- Výběrem počtu zablokovaných uživatelů zobrazíte seznam zablokovaných
  uživatelů v dané skupině.

*Přeloženo openai.com*