<!--
{
    "source": "https://docs.joomla.org/Help4.x:Languages:_Edit_Override",
    "title": "Jazyky: \u00daprava p\u0159eps\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

V kódu systému Joomla jsou textové řetězce, které se mají zobrazit v
uživatelském rozhraní, ať už v rozhraní webu nebo v rozhraní administrátora,
vyjádřeny jako řetězcové konstanty. Například řetězec *Vaše relace vypršela.
Přihlaste se znovu.* je vyjádřen jako `JLIB_ENVIRONMENT_SESSION_EXPIRED`.
Textový řetězec lze přeložit do libovolného jazyka. Výchozím jazykem je
britská angličtina. V instalaci systému Joomla jsou tisíce takových řetězců.

Pokud řetězec nevyhovuje vašemu webu, můžete použít funkci Přepsání jazyka a
nahradit původní řetězec. Stránka *Jazyky: Přepsání* zobrazuje seznam
existujících přepsání, takže je zpočátku prázdná.

### Společné prvky

Některé části této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak se dostat na tuto stránku

- Vyberte **Systém → Panel pro správu → Přepsání jazyka**. Potom...
  - Z rozevíracího seznamu vyberte **Jazyk a klienta**. Potom...
    - Chcete-li vytvořit nové přepsání, vyberte na panelu nástrojů tlačítko
      **Nový**. Nebo...
    - Chcete-li upravit existující přepsání, vyberte odkaz konstanty ve sloupci
      **Konstanta**.

## Snímek obrazovky

![Jazyky: Úprava přepsání](../../../cs/images/languages/languages-edit-override/01-override-form.png)

## Pole formuláře

### Pravý panel: Vyhledávání textu, který chcete změnit

- **Hledat** Začněte zde! Pravděpodobněji znáte hodnotu
  (expired) než konstantu (`_EXPIRED`). V obou případech se vyhledává
  část řetězce bez ohledu na velikost písmen.
- **Hledaný text** Zadejte text, který chcete vyhledat, a vyberte tlačítko
  *Hledat*.
- **Výsledky vyhledávání** V samostatném panelu Výsledky pod pravým panelem
  se zobrazí seznam řetězců obsahujících hledaný výraz. Vyberte ten,
  který hledáte. Konstanta a text se zkopírují do *levého panelu*, kde je
  můžete aktualizovat a uložit.

### Levý panel: Vytvoření nového přepsání nebo úprava tohoto přepsání

- **Jazyk** a **Umístění** Tyto hodnoty byly vybrány před otevřením tohoto
  editačního formuláře a nelze je změnit.
- **Jazyková konstanta** Jedná se o řetězec používaný vývojářem v kódu.
  Pokud hodnota v kódu neexistuje, řetězec se nikdy nepoužije.
- **Text** Zde nahradíte výchozí výraz vlastní verzí.
- **Pro obě umístění** Vyberte, chcete-li přepsání použít pro veřejnou část
  i administraci.
- **Soubor** Zobrazuje umístění souboru s přepsáním v systému souborů.
  Tyto informace můžete potřebovat při řešení problémů.

*Přeložil openai.com*