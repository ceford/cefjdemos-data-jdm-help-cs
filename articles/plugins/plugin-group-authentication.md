<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_Authentication_Group",
    "title": "Skupina ov\u011b\u0159ov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis skupiny

Zásuvné moduly v této skupině se používají ke standardnímu přihlašování uživatelů do rozhraní webu nebo administrace. Výchozí metodou je ověřování Joomla. Metoda *Cookie* se používá společně s funkcí *Zapamatovat si mě* pouze pro přihlašování do webu. Cookie se nastaví po prvním přihlášení pomocí jedné z ostatních metod.

## Ověřování – Cookie

![zásuvný modul ověřování pomocí cookie](../../../en/images/plugins/plugin-group-authentication/01-authentication-cookie-plugin-tab.png)

- **Životnost cookie** Počet dní do vypršení platnosti ověřovací cookie. Jiné faktory mohou způsobit její vypršení dříve. Delší doba je méně bezpečná.
- **Délka klíče** Délka klíče použitého k šifrování cookie. Delší klíče jsou bezpečnější, ale zpomalují výkon.

## Ověřování – Joomla

Tento zásuvný modul zpracovává výchozí metodu ověřování uživatelů v Joomla. Nemá žádné možnosti.

## Ověřování – LDAP

Tento zásuvný modul zpracovává ověřování uživatelů vůči serveru LDAP.

![zásuvný modul ověřování LDAP](../../../en/images/plugins/plugin-group-authentication/02-authentication-ldap-plugin-tab.png)

- **Hostitel** URL hostitele. Například `openldap.mycompany.org`.
- **Port** Číslo portu. Výchozí hodnota je 389.
- **LDAP V3** Určuje, zda tento hostitel používá LDAP verze 3. Výchozí verze je LDAP v2.
- **Vyjednat TLS** Určuje, zda se má s tímto hostitelem používat šifrování TLS. Pokud je nastaveno na *Ano*, veškerý provoz na tento server a z něj musí být šifrován.
- **Metoda autorizace** *Připojit se přímo jako uživatel* nebo *Připojit se a vyhledat*.
- **Základní DN** Základní DN vašeho serveru LDAP.
- **Vyhledávací řetězec** Řetězec dotazu používaný k vyhledání daného uživatele. Klíčové slovo `[search]` je nahrazeno přihlašovacími údaji zadanými uživatelem. Například: `uid=[search]`. Lze zadat více vyhledávacích řetězců. Jednotlivé řetězce oddělte středníkem `;`. Tato možnost se používá pouze při vyhledávání.
- **DN uživatele** Klíčové slovo [username] je dynamicky nahrazeno uživatelským jménem zadaným uživatelem. Příklad řetězce: `uid=[username], dc=[my-domain], dc=[com]`. Lze zadat více řetězců. Jednotlivé řetězce oddělte středníkem `;`. Tato možnost se používá pouze v případě, že je výše uvedená metoda autorizace nastavena na *Připojit se přímo jako uživatel*.
- **Uživatelské jméno a heslo pro připojení** Definují parametry připojení pro fázi vyhledávání DN. Pro anonymní vyhledávání ponechte obě tato pole prázdná. Pro připojení správce je *Uživatelské jméno pro připojení* uživatelské jméno účtu správce (například *Administrator*). V takovém případě je *Heslo pro připojení* skutečné heslo tohoto účtu správce.
- **Mapování: celé jméno** Atribut LDAP, který obsahuje celé jméno uživatele.
- **Mapování: e-mail** Atribut LDAP, který obsahuje e-mailovou adresu uživatele.
- **Mapování: ID uživatele** Atribut LDAP, který obsahuje přihlašovací ID uživatele. Pro Active Directory je to `sAMAccountName`.
- **Ladění** Povolí ladění pevně nastavené na úroveň 7.

*Přeložil openai.com*