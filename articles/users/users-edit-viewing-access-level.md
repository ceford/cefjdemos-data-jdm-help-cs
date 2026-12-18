<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Edit_Viewing_Access_Level",
    "title": "U\u017eivatel\u00e9: Upravit \u00farove\u0148 p\u0159\u00edstupu pro zobrazen\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Úrovně přístupu určují, kteří uživatelé mohou na webu zobrazit která
aktiva.
Aktiva zahrnují položky nabídek, moduly, kategorie a položky komponent
(články, kontakty a podobně). Každému aktivu na webu je přiřazena jedna
úroveň přístupu. Uživatelské skupiny jsou také přiřazeny ke každé úrovni
přístupu.

Pokud je uživatel členem skupiny, která má následně oprávnění pro určitou
úroveň přístupu, může tento uživatel zobrazit všechna aktiva přiřazená k
této úrovni přístupu. Je důležité si uvědomit, že uživatelské skupiny lze
uspořádat do hierarchie nadřazených a podřízených skupin. V takovém
případě má podřízená skupina přístup ke všem úrovním přístupu, ke kterým
má přístup nadřazená skupina. Podřízené skupině tedy nemusíte přiřazovat
přístup k úrovním, ke kterým již má přístup její nadřazená skupina.

### Společné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

- V nabídce administrátora vyberte **Uživatelé → Úrovně přístupu**.
  Poté...
  - Výběrem odkazu ve sloupci **Název úrovně** upravíte existující
    úroveň. Nebo...
  - Výběrem tlačítka Nový vytvoříte novou úroveň přístupu.

## Snímek obrazovky

![uživatelé zobrazující úrovně přístupu](../../../cs/images/users/users-edit-viewing-access-level/01-details-tab.png)

### Karta Podrobnosti úrovně

- **Název úrovně** Zadejte název této úrovně přístupu.
- **Uživatelské skupiny s přístupem pro zobrazení** Zaškrtněte všechny
  skupiny, které mají mít tuto úroveň přístupu.

### Karta Uživatelské skupiny s přístupem pro zobrazení

![uživatelé zobrazující úrovně přístupu](../../../en/images/users/users-edit-viewing-access-level/02-ugwva-tab.png)

Zaškrtnutím políčka přidáte uživatelskou skupinu k úrovni prohlížení. V
uvedeném příkladu jsou všechny skupiny podřízené skupině Veřejné, takže
není nutné zaškrtávat žádnou z podřízených skupin. Dědí oprávnění pro
přístup skupiny Veřejné. Tato funkce by měla být používána pouze pro
vlastní skupiny!

## Tipy

- Pokud přidáte novou skupinu, může být nutné upravit všechny úrovně
  přístupu, ke kterým má mít tato skupina přístup.

*Přeložil openai.com*