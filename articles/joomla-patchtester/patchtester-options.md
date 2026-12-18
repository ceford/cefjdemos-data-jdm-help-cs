<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Patch_Tester_Options",
    "title": "Mo\u017enosti testovac\u00edho n\u00e1stroje patch\u016f",
    "description": " ",
    "author": ""
}
-->

## Popis

*Testovací nástroj patchů Joomla!* používají testeři ke kontrole, zda opravy kódu
vytvořené vývojáři skutečně provádějí to, co mají, bez nežádoucích vedlejších
účinků. Stránka *Možnosti* slouží k nastavení připojení ke službě GitHub.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

Další informace: [Průvodce testováním chyb v Joomla pro začátečníky](https://brian.teeman.net/joomla/873-a-dummies-guide-to-joomla-bug-testing)

## Jak se dostat na tuto stránku

- V nabídce administrátora vyberte **Komponenty → Testovací nástroj patchů**.
  - Na panelu nástrojů vyberte tlačítko *Možnosti*.

## Snímek obrazovky

![Formulář možností testovacího nástroje patchů](../../../cs/images/joomla-patchtester/patchtester-options/01-github-repository-tab.png)

## Pole formuláře

### Karta úložiště GitHub

- **Úložiště GitHub** Výchozí hodnota je `Joomla! CMS`. Použijte ji.

### Karta ověřování GitHub

Potřebujete účet GitHub a token GitHub. Vše je zdarma – podrobnosti najdete
na kartě Ověřování GitHub.

![Karta ověřování GitHub v možnostech testovacího nástroje patchů](../../../cs/images/joomla-patchtester/patchtester-options/02-github-authentication-tab.png)

- **Metoda ověřování GitHub** Zvolte metodu tokenu. Metoda přihlašovacích
  údajů nebude od září 2020 fungovat.
- **Token GitHub** Vložte token získaný ze služby GitHub.

### Karta nastavení serveru CI

Tato nastavení se používají pro automatizované testování. Pro ruční testování
ponechte výchozí hodnoty.

![Karta nastavení serveru CI GitHub v možnostech testovacího nástroje patchů](../../../cs/images/joomla-patchtester/patchtester-options/03-ci-server-settings-tab.png)

- **Adresa serveru CI** Výchozí: `https://ci.joomla.org`
- **Přepnout integraci CI** Výchozí: vypnuto

*Přeložil openai.com*