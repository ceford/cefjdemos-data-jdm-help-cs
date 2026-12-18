<!--
{
    "source": "https://docs.joomla.org/Help4.x:Users:_Options",
    "title": "U\u017eivatel\u00e9: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Uživatelé: Možnosti* slouží k nastavení globálních možností pro všechny uživatele, 
včetně:

- Captcha,
- povolení registrace a typu registrace,
- výchozí uživatelské skupiny pro nové uživatele,
- počítadla obnovení hesla nebo uživatelského jména,
- e-mailového upozornění správce na registraci nového uživatele a dalších možností.

## Jak získat přístup

* Na *domovském panelu* vyberte **Web → Uživatelé**. Nebo...
* V nabídce správce vyberte **Uživatelé → Spravovat**. Poté...
* Vyberte tlačítko na panelu nástrojů **Možnosti**

## Snímek obrazovky

![záložka možností uživatelů](../../../cs/images/users/users-options/01-user-options-tab.png)

## Pole formuláře

### Záložka Možnosti uživatele

- **Povolit registraci uživatelů**
  - *Ano* Uživatelé se mohou registrovat z frontendu webu pomocí odkazu
    *Vytvořit účet* ve formuláři přihlášení.
  - *Ne* Odkaz *Vytvořit účet* se nezobrazí.
- **Skupina pro registraci nového uživatele** Skupina, do které jsou uživatelé
  při registraci na webu ve výchozím nastavení zařazeni. Výchozí hodnota je
  *Registrovaní*.
- **Skupina hostů** Skupina, do které jsou zařazeni hosté (hosté jsou
  návštěvníci webu, kteří nejsou přihlášeni). Na webu je možné vytvářet obsah,
  který je viditelný pro hosty, ale není viditelný pro přihlášené uživatele.
- **Odeslat heslo** Pokud je nastaveno na *Ano*, bude první heslo uživatele
  odesláno uživateli e-mailem jako součást registračního e-mailu.
- **Aktivace účtu nového uživatele**
  - *Žádná* Uživatelský účet bude aktivní okamžitě bez nutnosti provést jakoukoli akci.
  - *Vlastní* Uživatel obdrží e-mail s aktivačním odkazem. Účet bude aktivován,
    jakmile uživatel vybere aktivační odkaz.
  - *Správce* Uživatel obdrží e-mail s aktivačním odkazem. Jakmile uživatel
    tento odkaz vybere, bude správce webu informován e-mailem a požádán o
    aktivaci uživatelského účtu.
- **Odesílat e-maily správcům** Odesílat správcům e-mailová upozornění, pokud je
  **Aktivace účtu nového uživatele** nastavena na *Žádná* nebo *Vlastní*.
- **Captcha** Plugin Captcha pro registraci uživatelského účtu, připomenutí hesla
  uživatele a připomenutí uživatelského jména.
- **Parametry uživatele ve frontendu**
  - *Zobrazit* Uživatelé budou moci upravovat základní nastavení ve frontendu webu.
  - *Skrýt* Uživatel nebude moci tato nastavení změnit.
- **Jazyk frontendu** Zobrazit nebo skrýt jazyk webu. ...
- **Změnit uživatelské jméno** Povolit uživateli změnit uživatelské jméno.

### Záložka Možnosti e-mailových domén

![záložka e-mailových domén možností uživatelů](../../../cs/images/users/users-options/02-email-domain-options-tab.png)

- **Název domény** Zadejte seznam povolených a zakázaných e-mailových domén.
  Ve výchozím nastavení jsou povoleny všechny domény. Zástupné znaky (\*) jsou
  podporovány. Například:
  - \* (hvězdička): Povolí nebo zakáže všechny domény
  - \*.com: Povolí nebo zakáže všechny domény „.com“
  - \*.joomla.org: Povolí nebo zakáže všechny subdomény „joomla.org“.
- **Pravidlo** Vyberte, zda doménu povolit, nebo zakázat.

### Záložka Možnosti hesla

![záložka možností hesla uživatelů](../../../cs/images/users/users-options/03-password-options-tab.png)

- **Maximální počet obnovení** Maximální počet povolených obnovení hesla
  během daného časového období. Nula označuje neomezený počet.
- **Doba obnovení** Časové období v hodinách pro počítadlo obnovení.
- **Minimální délka** Nastavte minimální délku hesla.
- **Minimální počet číslic** Nastavte minimální počet číslic, které musí být
  v hesle obsaženy.
- **Minimální počet symbolů** Nastavte minimální počet symbolů (například !@#\$),
  které jsou v hesle vyžadovány.
- **Minimální počet velkých písmen** Nastavte minimální počet velkých
  abecedních znaků vyžadovaných v hesle.
- **Minimální počet malých písmen** Nastavte minimální počet malých
  abecedních znaků vyžadovaných v hesle.

### Karta Vícefaktorového ověřování

![users options multi factor authentication tab](../../../cs/images/users/users-options/04-multi-factor-authentication-tab.png)

- **Povolené pozice modulů ve frontendu** Při zobrazení stránky
  Vícefaktorové ověřování ve frontendu budou všechny moduly skryty kromě
  modulů v pozicích vybraných zde.
- **Zobrazit titulek ve frontendu** Zobrazit titulek na stránce ověření
  Vícefaktorového ověřování ve frontendu? Upozorňujeme, že titulek je vždy
  zobrazen v backendu. Pokud potřebujete titulek změnit, přepište jazykový
  klíč `COM_USERS_HEADING_MFA` pomocí funkce Jazyky: Přepsání.
- **Povolené pozice modulů v backendu** Při zobrazení stránky Vícefaktorového
  ověřování v backendu budou všechny moduly skryty kromě modulů v pozicích
  vybraných zde. Upozorňujeme, že moduly v pozici `title` jsou vždy
  zobrazeny: je to nutné k zobrazení ikony a titulku stránky backendu.
- **Zakázat vícefaktorové ověřování** Každý uživatel, který patří do *některé*
  z vybraných uživatelských skupin, bude vyjmut z Vícefaktorového ověřování.
  I když má nastavené metody Vícefaktorového ověřování, nebude vyzván k jejich
  použití při přihlašování a nebude je moci zobrazit, odstranit ani změnit
  jejich nastavení.
- **Vynutit vícefaktorové ověřování** Každý uživatel, který patří do *některé*
  z vybraných uživatelských skupin, bude muset povolit Vícefaktorové ověřování,
  než bude moci web používat.
- **Styl šablony frontendu** Vyberte styl šablony frontendu, který se má použít
  na stránce Vícefaktorového ověřování. Chcete-li použít výchozí styl šablony
  webu, vyberte *Použít výchozí*.
- **Vícefaktorové ověřování po tichém přihlášení** Musí uživatel projít
  Vícefaktorovým ověřováním po tichém přihlášení uživatele? Tichá přihlášení
  jsou ta, která nevyžadují uživatelské jméno a heslo, například funkce
  Zapamatovat si mě, WebAuthn atd.
- **Typy odpovědí ověřování při tichém přihlášení (pro experty)** Pro
  experty. Čárkami oddělený seznam typů odpovědí ověřování Joomla, které jsou
  považovány za tichá přihlášení. Výchozí hodnoty jsou `cookie` (funkce
  Zapamatovat si mě) a `passwordless` (WebAuthn).
- **Přivítat nové uživatele** Pokud uživatel dosud nenastavil Vícefaktorové
  ověřování a tato možnost je povolena, bude přesměrován na stránku nastavení
  Vícefaktorového ověřování nebo na vlastní URL, kterou nastavíte níže. Jedná
  se o jednoduchý způsob, jak uživatele informovat, že Vícefaktorové ověřování
  je na vašem webu k dispozici.
- **Vlastní URL pro přesměrování** Pokud není prázdná, přesměruje při povolení
  výše uvedené možnosti na tuto URL namísto na stránku nastavení Vícefaktorového
  ověřování. Upozornění: Musí jít o URL uvnitř vašeho webu. Nelze se přihlásit
  prostřednictvím externího odkazu ani do jiné subdomény.

### Karta Historie poznámek uživatelů

![users options user notes history tab](../../../cs/images/users/users-options/05-user-notes-history-tab.png)

- **Povolit verze** Ukládat historii verzí poznámek uživatelů.
- **Maximum verzí** Maximální počet verzí, které se mají uložit pro
  poznámku uživatele. Pokud je poznámka uživatele uložena a bylo dosaženo
  maximálního počtu verzí, nejstarší verze bude automaticky odstraněna. Pokud
  je nastaveno 0, verze se nikdy nebudou automaticky odstraňovat.

### Karta Hromadné zasílání e-mailů uživatelům

![users options mass mail users tab](../../../cs/images/users/users-options/06-mass-mail-users-tab.png)

- **Předpona předmětu** Zadejte volitelný text, který se automaticky vloží
  před předmět hromadného e-mailu.
- **Přípona těla e-mailu** Zadejte volitelný text, který se automaticky vloží
  za tělo e-mailu (například podpis).

### Karta Integrace

![users options integration tab](../../../cs/images/users/users-options/07-integration-tab.png)

- **Povolit vlastní pole** Povolit vytváření vlastních polí.

## Tipy

Pokud jste začínající uživatel, ponechte zde výchozí hodnoty,
dokud se více neseznámíte s používáním globálních možností.

*Přeložil openai.com*