<!--
{
    "source": "https://docs.joomla.org/Help4.x:Redirects:_New_or_Edit",
    "title": "P\u0159esm\u011brov\u00e1n\u00ed: Nov\u00e9 nebo upravit",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Přesměrování: Nové nebo upravit* slouží k přidání nového přesměrování nebo úpravě
existujícího. URL, ze kterého chcete přesměrovávat, nesmí být na vašem webu funkční a
nesmí skutečně načítat webovou stránku. Může se jednat o URL webové stránky,
kterou jste deaktivovali v administrátorském rozhraní Joomla!. Zdrojová URL,
kterou zadáte při vytváření přesměrování, by měla být úplná
URL, jakou byste zadali do webového prohlížeče. Cílová URL, kterou
zadáte při vytváření přesměrování, musí být rovněž úplná URL.

### Běžné prvky

Některé prvky této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Přesměrování**. Poté...
  - Chcete-li vytvořit nové přesměrování, klikněte na tlačítko **Nové** na panelu nástrojů. Nebo...
  - Chcete-li upravit existující přesměrování, klikněte na jeho odkaz ve sloupci
    **Vypršelá URL**.

## Snímek obrazovky

![Odkazy přesměrování](../../../cs/images/redirects/redirects-new-or-edit/01-redirects-edit.png)

## Pole formuláře

### Karta Upravit/Nový odkaz \#1

- **Vypršelá URL** URL, na kterou se má přesměrovat.
- **Nová URL** URL, na kterou se má přesměrovat.
- **Stav** Stav publikace položky. Možné hodnoty jsou:
  - *Povoleno* Položka je povolena. Toto je jediný stav, který
    umožní běžným uživatelům webu tuto položku zobrazit.
  - *Zakázáno* Položka je zakázána.
  - *Archivováno* Položka byla archivována.
  - *V koši* Položka byla přesunuta do koše.
- **Komentář** Komentář, který může zobrazit pouze administrátor. Je
  určen především pouze pro potřeby administrátora.
- **ID** Jedná se o jedinečné identifikační číslo této položky, které
  Joomla automaticky přiřadila. Slouží k interní identifikaci položky
  a toto číslo nelze změnit. Při vytváření nové položky se v tomto
  poli zobrazuje „0“, dokud nový záznam neuložíte. Poté je mu přiřazeno nové
  ID.
- **Datum vytvoření** Datum, kdy byla položka (článek, kategorie atd.) vytvořena.
- **Datum poslední aktualizace** Zobrazuje datum, kdy byla položka naposledy změněna.

## Jak vytvořit přesměrování

1.  Nejprve se ujistěte, že jste v možnostech globální konfigurace
    instalace Joomla! povolili volbu *Používat přepisování URL*. Upozorňujeme,
    že samotné povolení volby *Používat přepisování URL* nestačí. Musíte
    také provést další krok a přejmenovat soubor `htaccess.txt` v adresáři webového serveru,
    kam jste nainstalovali Joomla!, na `.htaccess` nebo na libovolný název souboru,
    který váš webový server Apache vyžaduje pro další konfigurační direktivy.
    V konfiguračním souboru Apache se toto nastavení nazývá
    `AccessFileName` a ve výchozím nastavení je nastaveno na `.htaccess`.
2.  Poté otevřete stránku *Přesměrování: Odkazy* a vyberte tlačítko *Nové* na panelu nástrojů.
3.  Na stránce *Přesměrování: Nové* zadejte informace o přesměrování. Při
    zadávání URL do polí *Vypršelá URL* a *Nová URL* zadejte
    úplnou URL, jakou byste zadali do webového prohlížeče pro její zobrazení.
    *Vypršelá URL* by měla být URL, která neodkazuje na žádnou platnou
    webovou stránku na vašem webu. Můžete zadat zdrojovou URL webové stránky Joomla!,
    kterou jste v administrátorském rozhraní zakázali. Ujistěte se, že je volba *Stav*
    nastavena na **Povoleno**.
4.  Kliknutím na tlačítko **Uložit a zavřít** na panelu nástrojů uložte nové přesměrování
    a uveďte je v platnost.

## Tipy

- Při zadávání URL do polí *Vypršelá/zdrojová URL* a *Nová/cílová
  URL* zadejte úplnou URL, jakou byste zadali do webového
  prohlížeče pro zobrazení webové stránky.

*Přeložil openai.com*