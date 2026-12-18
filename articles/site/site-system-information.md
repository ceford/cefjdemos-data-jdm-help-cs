<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_System_Information",
    "title": "Syst\u00e9mov\u00e9 informace",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Systémové informace* poskytuje informace o prostředí hostitelského
serveru. Obsahuje pět různých panelů karet: Systémové informace,
Nastavení PHP, Konfigurační soubor, Oprávnění složek a Informace o PHP.
Každý panel poskytuje podrobné informace o příslušné části webu.
Je užitečný při řešení problémů s nastavením.

- Upozorňujeme, že žádné z těchto nastavení nelze změnit z těchto panelů.
  To je nutné provést na různých místech instalace Joomla!
  v závislosti na konkrétním nastavení.
- Některá nastavení lze změnit na stránce Globální konfigurace. Jiná
  závisí na konfiguraci hostitelského serveru a nelze je změnit z prostředí
  Joomla!.

### Společné prvky

Některé části této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak se dostat na stránku

- V nabídce administrátora vyberte **Systém → Panel informací → Systémové informace**.

## Snímek obrazovky

![domovský ovládací panel](../../../en/images/site/site-system-information/01-system-information-tab.png)

## Karty formuláře

### Karta Systémové informace

- **PHP vytvořeno na** Poskytuje podrobnosti o hlavním operačním systému, na kterém běží webový server, na němž je spuštěna Joomla.
- **Typ databáze** Poskytuje typ databáze používané instalací Joomla.
- **Verze databáze** Poskytuje aktuální verzi databáze MySQL používané instalací Joomla.
- **Řazení databáze** Způsob, jakým je databáze MySQL strukturována pro informace používané systémem Joomla!.
- **Řazení připojení k databázi** Znaková sada a řazení databáze.
- **Verze PHP** Poskytuje aktuální verzi skriptu PHP na straně serveru, který je používán touto instalací Joomla.
- **Webový server** Poskytuje aktuální typ a verzi webového serveru, na kterém běží instalace Joomla!.
- **Rozhraní webového serveru a PHP** Skript, který umožňuje interakci mezi webovým serverem (ve většině případů Apache) a skriptovacím jazykem PHP.
- **Verze Joomla!** Poskytuje aktuální verzi Joomla!. Doporučuje se vždy používat aktuální stabilní vydání.
- **Uživatelský agent** Souhrn informací o operačním systému a prohlížeči místního počítače aktuálního uživatele, který se používá k vytvoření jedinečného ID relace pro přístup a funkce v rámci webu Joomla!.

### Karta Nastavení PHP

![domovský ovládací panel](../../../en/images/site/site-system-information/02-php-settings-tab.png)

Tato obrazovka zobrazuje informace o nastavení PHP. Pokud je některé
z nich označeno jako nesprávné, mělo by být opraveno.

- **Safe Mode** Doporučené nastavení: VYPNUTO
- **Open basedir** Doporučené nastavení: Závisí na webu
- **Display Errors** Doporučené nastavení: VYPNUTO
- **Short Open Tags** Doporučené nastavení: ZAPNUTO
- **File Uploads** Doporučené nastavení: ZAPNUTO
- **Magic Quotes** Doporučené nastavení: VYPNUTO
- **Register Globals** Doporučené nastavení: VYPNUTO
- **Output Buffering** Doporučené nastavení: VYPNUTO
- **Session Save Path** Doporučené nastavení: Závisí na webu
- **Session Auto Start** Doporučené nastavení: 0
- **XML Enabled** Doporučené nastavení: ANO
- **Zlib Enabled** Doporučené nastavení: ANO
- **Native ZIP Enabled** Doporučené nastavení: ANO
- **Disabled Functions** Doporučené nastavení: Závisí na webu
- **Multibyte String (mbstring) Enabled** Doporučené nastavení: ANO
- **Iconv Available** Doporučené nastavení: ANO
- **Maximum Input Variables** Doporučené nastavení: 2500

### Karta Konfigurační soubor

![domovský ovládací panel](../../../en/images/site/site-system-information/03-configuration-file-tab.png)

Tato karta zobrazuje obsah aktuálního souboru Joomla! *configuration.php*,
který je uložen v adresáři `path-to-joomla-root`. Tento soubor se pro vás
automaticky vytvoří při první instalaci Joomla! a zaznamenává se do něj
většina změn v části Globální konfigurace Joomla!. Upozorňujeme,
že žádné z nastavení nelze změnit z této stránky. Pomocí Globální
konfigurace můžete zobrazit další informace o těchto nastaveních a provádět změny.

### Karta Oprávnění složek

![domovský ovládací panel](../../../en/images/site/site-system-information/04-folder-permissions-tab.png)

Tato karta zobrazuje seznam adresářů, do kterých by měl mít webový server
přístup pro zápis. Upozorňujeme, že všechny adresáře uvedené na této
stránce by měly být označeny jako **Zapisovatelné**. Pokud tomu tak není,
možná budete muset změnit oprávnění, abyste mohli Joomla! úspěšně
instalovat a používat. Soubor configuration.php je zahrnut a zobrazen jako
**Nezapisovatelný**.

### Karta Informace o PHP

![úvodní panel](../../../en/images/site/site-system-information/05-php-information-tab.png)

Tato karta zobrazuje konfigurační nastavení skriptovacího jazyka PHP na straně serveru, který Joomla! používá, spolu se všemi souvisejícími systémovými informacemi, jež přispívají k vytvoření webového serveru. Jedná se o výstup integrovaného skriptu php.info zabudovaného do systému Joomla!.

PHP je nainstalováno a běží na serveru (odtud označení „na straně serveru“ výše), a proto se všechna nastavení provádějí na serveru. Návštěvník webu nemusí mít na svém lokálním počítači spuštěno nic speciálního, aby mohl zobrazit nebo používat jakoukoli dodatečnou funkcionalitu, kterou PHP webu poskytuje.

Zde jsou zobrazena všechna nastavení, která mohou být zapotřebí. Veškeré požadované změny by se prováděly v souboru *php.ini* a dalších konfiguračních souborech webového serveru.

Míra kontroly, kterou má vlastník webu nad těmito informacemi, závisí na tom, zda server vlastní, nebo zda je poskytovatel serveru flexibilní ve svém přístupu k zákazníkům.

Je dobrým zvykem znát omezení konkrétní instalace serveru. Výstup této obrazovky slouží k nalezení podrobných informací o tom, jak je PHP na serveru implementováno.

Úplné podrobnosti o informacích obsažených na kartě Informace o PHP naleznete na adrese: [http://php.net/phpinfo](http://php.net/phpinfo).

## Tipy

- Pokud máte problémy s instalací rozšíření, nahráváním souborů nebo změnou konfiguračních možností, zkontrolujte kartu Oprávnění adresářů a ujistěte se, že máte oprávnění k zápisu do souborů na webovém serveru. *Stav* adresářů by měl být *Zapisovatelný*. Pokud tomu tak není, možná nebudete moci do těchto adresářů nahrávat ani v nich upravovat soubory.
- Pokud hledáte pomoc s problémy při nastavení, například na webovém fóru Joomla!, je velmi užitečné zveřejnit konkrétní informace o instalaci Joomla!. Tato stránka představuje snadný způsob, jak všechny tyto informace najít na jednom místě. Ještě lepší je použít nástroj **Forum Post Assistant**, který je popsán v horní části jednotlivých stránek fór Joomla, například ve fóru [Obecné dotazy](https://forum.joomla.org/viewforum.php?f=834).

*Přeložil openai.com*