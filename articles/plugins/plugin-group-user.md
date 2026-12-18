<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_User_Group",
    "title": "U\u017eivatelsk\u00e1 skupina",
    "description": " ",
    "author": ""
}
-->

## Popis skupiny

### Uživatel – Tvůrce kontaktu

![Formulář pro vytvoření kontaktu uživatelem](../../../en/images/plugins/plugin-group-user/01-contact-creator.png)

- **Automatická webová stránka** Formátovaný řetězec pro automatické vytvoření webové stránky kontaktu. [name] je nahrazeno jménem, [username] uživatelským jménem, [userid] ID uživatele a [email] e-mailem.
- **Kategorie** Kategorie, do které se mají kontakty ve výchozím nastavení zařadit.
- **Automaticky publikovat kontakt** Volitelně nastaví automaticky vytvořený kontakt jako publikovaný a viditelný pro návštěvníky webu.

### Uživatel – Token API Joomla

Umožňuje správu bezpečnostních tokenů používaných k ověřování v aplikaci Joomla API (vzdálený přístup k webu). Tyto tokeny jsou přísně osobní. Svůj vlastní token můžete zobrazit, ale tokeny ostatních uživatelů můžete pouze deaktivovat nebo resetovat.

![Formulář tokenu API Joomla uživatele](../../../en/images/plugins/plugin-group-user/02-joomla-api-token.png)

- **Povolené uživatelské skupiny** Vyberte jednu nebo více skupin, kterým povolíte používat tokeny Joomla k ověřování v aplikaci Joomla API.

### Uživatel – Joomla!

![Formulář Joomla uživatele](../../../en/images/plugins/plugin-group-user/03-joomla.png)

- **Automaticky vytvářet uživatele** Určuje, zda se mají podle možností automaticky vytvářet registrovaní uživatelé Joomla!. Výchozí hodnota je *Ano*.
- **Oznamovací e-mail uživateli** Když administrátor vytvoří uživatelský účet, určuje, zda bude uživateli odeslán e-mail obsahující jeho uživatelské jméno a heslo.
- **Vynutit odhlášení ze všech relací?** Nastavením na Ne tuto možnost deaktivujete.

### Uživatel – Profil

Tento plugin přidává webu funkci uživatelských profilů. Uživatelé webu budou moci vyplnit pole profilu povolená v části možností tohoto pluginu. Umožňuje určit, která pole profilu se zobrazí ve formuláři registrace nového uživatele a/nebo na obrazovce profilu každého uživatele, kterou lze upravovat. Chcete-li určit, která pole se zobrazí ve formuláři registrace nového uživatele, nastavte možnosti polí v části označené Informace uživatelského profilu vyžadované při registraci. U polí profilu zobrazených na obrazovce profilu uživatele, která lze po přihlášení upravovat, nastavte možnosti polí v části označené Požadované informace uživatelského profilu. Každé pole má následující možnosti:

- **Povinné** Pole je viditelné v uživatelských profilech a uživatelé jej musí vyplnit.
- **Volitelné** Pole je viditelné v uživatelských profilech, ale je volitelné a uživatelé jej nemusí vyplnit.
- **Zakázané** Pole je zakázané a v uživatelských profilech se nezobrazuje.

![Formulář profilu uživatele](../../../en/images/plugins/plugin-group-user/04-profile.png)

- **Všechna pole** Pro všechna pole jsou k dispozici tři možnosti s výjimkou pole Podmínky služby, které nabízí volbu mezi možnostmi *Povinné* a *Zakázané*.

### Uživatel – Podmínky použití

Tento plugin umožňuje shromažďovat souhlas uživatelů s podmínkami použití webu.

![Formulář podmínek použití uživatele](../../../en/images/plugins/plugin-group-user/05-terms-and-conditions.png)

- **Stručné podmínky použití** Umožňuje zadat shrnutí podmínek použití nebo použít výchozí jazyk.
- **Článek s podmínkami použití** Vyberte nebo vytvořte článek s podmínkami použití, na který bude odkazovat formulář uživatele.
*Přeložil openai.com*