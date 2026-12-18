<!--
{
    "source": "https://docs.joomla.org/Help4.x:Site_Global_Configuration",
    "title": "Glob\u00e1ln\u00ed konfigurace",
    "description": " ",
    "author": ""
}
-->

## Popis

Obrazovka Globální konfigurace umožňuje nakonfigurovat web Joomla
pomocí vašich osobních nastavení. Nastavení provedená na této obrazovce se
použijí pro celý web.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak se dostat na tuto stránku

- Na domovském panelu vyberte **Panel systému → Globální konfigurace**. Nebo...
- V nabídce administrátora vyberte **Systém → Panel nastavení → Globální konfigurace**.

## Snímek obrazovky

![karta webu globální konfigurace](../../../cs/images/site/site-global-configuration/01-site-tab.png)

## Pole formuláře

### Karta Web

#### Panel Web

- **Název webu** Zadejte název webu. Tento název se použije
  na různých místech (například v záhlaví prohlížeče v administraci a na
  stránkách při vypnutém webu).
- **Web offline** Vyberte, zda je dostupný přístup k frontendové části.
- **Zpráva při vypnutém webu**
    - *Skrýt*
    - *Použít vlastní zprávu* Zpráva používá hodnotu definovanou v poli
      *Vlastní zpráva*.
    - *Použít výchozí zprávu jazyka webu* Zpráva používá hodnotu
      definovanou v souboru ini jazyka webu.
- **Obrázek při vypnutém webu** Vyberte obrázek, který se zobrazí na stránce
    při vypnutém webu. Ujistěte se, že obrázek není širší než 400 px.
- **Úpravy ve frontendu** Vyberte úpravy modulů a položek nabídky.
- **Výchozí editor** Vyberte výchozí textový editor. Registrovaní uživatelé
  budou moci změnit své nastavení ve svých osobních údajích.
- **Výchozí CAPTCHA** Vyberte výchozí CAPTCHA pro svůj web. Možná
  budete muset zadat požadované informace v zásuvném modulu CAPTCHA.
- **Výchozí úroveň přístupu** Vyberte výchozí úroveň přístupu pro nové
  položky.
- **Výchozí limit seznamu** Nastavuje výchozí délku seznamů v
  administraci pro všechny uživatele.
- **Výchozí limit kanálu** Vyberte počet položek obsahu, které se mají
  zobrazit v kanálech.
- **E-mailová adresa kanálu** Zpravodajské kanály RSS a Atom obsahují
  e-mailovou adresu autora.
  - *E-mail autora* Zahrnout do kanálu e-mail autora článku z uživatelského profilu.
  - *E-mail webu* Zahrnout pro každý článek adresu *E-mail odesílatele* webu.

#### Panel Metadata

- **Meta popis webu** Zadejte popis celého webu, který mají používat
  vyhledávače.
- **Robots** Pokyny pro roboty.
  - *index, follow* Indexovat tuto stránku a sledovat odkazy na této stránce.
  - *noindex, follow* Neindexovat tuto stránku, ale nadále sledovat odkazy
    na stránce. Můžete to například použít u stránky mapy webu,
    kde chcete, aby byly odkazy indexovány, ale nechcete, aby se tato stránka
    zobrazovala ve vyhledávačích.
  - *index, nofollow* Indexovat tuto stránku, ale nesledovat žádné odkazy na
    stránce. Můžete to například použít u kalendáře událostí,
    kde chcete, aby se stránka zobrazovala ve vyhledávačích, ale nechcete
    indexovat jednotlivé události.
  - *noindex, nofollow* Neindexovat tuto stránku ani nesledovat žádné odkazy na
    stránce.
- **Práva k obsahu** Popište, jaká práva mají ostatní k použití tohoto
  obsahu. Vyhledávačům se tato informace předává pomocí meta značky `rights`
  v záhlaví HTML.
- **Meta značka autora** Při zobrazení článků zobrazit meta značku autora.
- **Verze Joomla** Určuje, zda meta značka `generator` v záhlaví
  HTML dokumentu ve frontendu a v kanálech Atom obsahuje
  přesnou verzi webu Joomla. Z bezpečnostních důvodů se doporučuje ji skrýt.

#### Panel SEO

- **URL vhodné pro vyhledávače** Vyberte, zda jsou URL optimalizována pro
  vyhledávače.
- **Použít přepisování URL**
  - *Apache a Litespeed* Přejmenujte `htaccess.txt` na `.htaccess`.
  - *IIS* Přejmenujte `web.config.txt` na `web.config`.
  - *NginX* Server musíte nakonfigurovat.
  - *Jiné* Pokud si nejste jisti, obraťte se na svou hostingovou společnost.
- **Přidat příponu k URL** Pokud ano, systém přidá k URL příponu
  podle typu dokumentu.
- **Unicode aliasy** Vyberte mezi transliterovanými a unicode
  aliasy. Výchozí je transliterace.
- **Název webu v titulcích stránek** Začínat nebo končit všechny titulky stránek
  názvem webu (například *Název mého webu – Název mého článku*).

#### Panel Cookies

- **Doména cookies** Doména, která se použije při nastavování relačních cookies. Pokud má být cookie platná pro všechny subdomény, uveďte před doménou znak „.“.
- **Cesta cookies** Cesta, pro kterou má být cookie platná.

### Karta Systém

![karta systému globální konfigurace](../../../cs/images/site/site-global-configuration/02-system-tab.png)

#### Panel ladění

- **Systémové ladění** Pokud je povoleno, zobrazí se diagnostické informace, překlady jazyků a případné chyby SQL. Tyto informace se zobrazí v dolní části každé stránky, kterou si prohlížíte v prostředí Joomla Backend a Frontend. Při provozu ostrého webu se nedoporučuje ponechávat režim ladění aktivovaný.
- **Ladění jazyka** Povolte, chcete-li ve výstupu stránky zobrazit indikátory ladění `**...**` nebo `??...??` na místech, kde se soubory jazyka Joomla používají k překladu klíčů řetězců na jejich přeložené hodnoty. První formát označuje, že řetězec byl úspěšně přeložen. Druhý označuje, že text byl zadán v běžném jazyce a nelze jej přeložit.
  - **Zobrazení jazyka** Vyberte, zda se má při ladění jazykových řetězců zobrazovat jazyková konstanta, nebo hodnota jazyka.

#### Panel mezipaměti

- **Systémová mezipaměť** Povolte ukládání do mezipaměti a nastavte jeho úroveň.
  - *Konzervativní úroveň* menší systémová mezipaměť.
  - *Progresivní úroveň* rychlejší a větší systémová mezipaměť, včetně mezipaměti vykreslovačů modulů. Nevhodné pro velmi rozsáhlé weby.
  - **Obslužný program mezipaměti**
    - *Soubor* Nativní mechanismus ukládání do mezipaměti je založený na souborech. Ujistěte se, že je možné do složek mezipaměti zapisovat.
  - **Ukládání do mezipaměti specifické pro platformu** Povolte, pokud se výstup HTML na mobilních zařízeních liší od výstupu na jiných zařízeních.
  - **Doba platnosti mezipaměti (minuty)** Maximální doba v minutách, po kterou se soubor mezipaměti uchovává, než se obnoví.
  - **Cesta ke složce mezipaměti** Zadejte složku, do které lze zapisovat a v níž se mají ukládat soubory mezipaměti, pokud nechcete používat výchozí složku.

#### Panel relace

- **Obslužný program relace** Mechanismus, pomocí kterého Joomla identifikuje uživatele po jeho připojení k webu pomocí trvalých souborů cookie.
  - *Databáze* Obslužný program databázových relací je výchozí, protože je jediný, který může Joomla plně konfigurovat a spravovat samostatně.
  - *Systém souborů* Obslužný program systému souborů je o něco výkonnější než databázový obslužný program, ale vyžaduje správnou konfiguraci PHP. V opačném případě dojde k selhání a Joomla bude zcela nepoužitelná.
    - *Cesta pro ukládání relací* Zadejte úplnou cestu v systému souborů. Ujistěte se, že má cesta odpovídající oprávnění, aby z ní PHP mohlo číst a zapisovat soubory a aby z ní mohlo soubory mazat, pokud je povoleno `session garbage collection`. Pokud tato cesta není nastavena, Joomla použije konfiguraci PHP `session.save_path INI` nebo jako záložní možnost dočasný systémový adresář (definovaný funkcí PHP sys_get_temp_dir()). Pokud není nakonfigurována ani jedna z těchto cest nebo jsou oprávnění nesprávná, vše přestane fungovat. Pro obnovení upravte soubor configuration.php a nastavte `$session_handler = 'database'`.
  - *Ostatní obslužné programy* APCu, Memcached, Redis a WinCache jsou závislé na volitelných rozšířeních PHP a mohou být k dispozici, pokud je váš systém podporuje. APCu nebo WinCache nemusí být lepší než *běžná* možnost systému souborů. Obslužné programy Memcached a Redis jsou v typickém prostředí sdíleného hostingu pro Joomlu zbytečné. Tyto typy obslužných programů jsou užitečné, pokud nasazujete Joomlu v prostředí s vyvažováním zátěže, kde se používá více serverů a potřebujete, aby byla data relací aplikaci dostupná na všech serverech.
- **Doba platnosti relace (minuty)** Po automatickém odhlášení uživatele, pokud byl po zadaný počet minut neaktivní. Nenastavujte příliš vysokou hodnotu.
- **Sdílené relace** Je-li tato možnost povolena, relace uživatele je sdílena mezi částmi webu Frontend a Backend. Upozorňujeme, že změna této hodnoty zneplatní všechny existující relace na webu. Tato možnost není dostupná, pokud je možnost *Vynutit HTTPS* nastavena na *Pouze administrátor*.
- **Sledovat metadata relace**
  - *Ano* Do databázové tabulky relací se budou zaznamenávat další metadata o relaci uživatele (včetně jeho uživatelského jména, ID uživatele a aplikace, do které je přihlášen).
  - *Ne* Funkce závislé na těchto datech nebudou dostupné.

### Karta Server

![globální konfigurace – karta Server](../../../cs/images/site/site-global-configuration/03-server-tab.png)

#### Panel serveru

- **Cesta ke složce Temp** Zadejte zapisovatelnou složku pro ukládání
  dočasných souborů.
- **Komprese stránek pomocí Gzip**
  - *Ano* Automaticky komprimuje vygenerované stránky HTML pomocí Gzip,
    čímž se zmenší jejich velikost a zvýší skóre rychlosti vašeho webu.
  - *Ne* Pokud to za vás již provádí váš server nebo pokud je tato funkce
    v konfliktu s rozšířeními třetích stran.
- **Hlášení chyb** Tento parametr nastavuje úroveň hlášení chyb,
  kterou má PHP na webu Joomla používat.
  - *Výchozí systému* Přenechá úroveň hlášení chyb nastavení
    na serveru.
  - *Žádné* Vypne hlášení chyb.
  - *Jednoduché* Přepíše nastavení serveru a nastaví základní úroveň hlášení.
  - *Maximální* Přepíše nastavení serveru a povolí hlášení všech
    chyb. Pokud by váš web Joomla selhal natolik, že není
    možné použít stránku administrace k aktivaci hlášení chyb,
    můžete úplné hlášení chyb zapnout úpravou souboru
    `configuration.php`. Nastavení `$error_reporting = 'maximum'` je 
    ekvivalentní nastavení *Hlášení chyb* na *Maximální*.
- **Vynutit HTTPS** Vynutí přístup na web ve vybraných oblastech pouze
  pomocí HTTPS (šifrovaných připojení HTTP s předponou protokolu https://)
  a také vynutí používání zabezpečených souborů cookie. Upozorňujeme, že
  pro použití této možnosti musí být na vašem serveru povoleno HTTPS.

#### Panel umístění

- **Časové pásmo webu** Výběrem města ze seznamu nastavíte datum
  a čas pro zobrazení.

#### Panel webových služeb

- **Povolit CORS** Sdílení prostředků mezi zdroji neboli
  [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 
  umožňuje skriptům spuštěným v prohlížeči pracovat s prostředky z 
  jiného zdroje.
  - **Access-Control-Allow-Origin** Určuje zdroj, kterému je povolen
    přístup k webovým službám na tomto webu; tato hodnota se odesílá
    v odpovědi na předběžný požadavek. Výchozí hodnota: `*` (=všechny).
  - **Access-Control-Allow-Headers** Určuje záhlaví odesílaná
    v odpovědi na předběžný požadavek. Výchozí hodnota: `Content-Type,X-Joomla-Token`.
  - **Access-Control-Allow-Methods** Určuje metody webové služby,
    kterým je povolen přístup na tomto webu; tato hodnota se odesílá
    v odpovědi na předběžný požadavek. Výchozí hodnota: všechny metody
    dostupné pro požadovanou trasu.

#### Panel proxy

- **Za nástrojem pro vyvažování zátěže** Pokud se váš web nachází za nástrojem
  pro vyvažování zátěže nebo reverzní proxy, povolte toto nastavení,
  aby adresy IP a další konfigurace v Joomla tuto skutečnost automaticky
  zohledňovaly.
- **Povolit odchozí proxy** Někteří poskytovatelé hostingu ve výchozím nastavení
  nepovolují webu žádný síťový přístup do vnějšího světa a vyžadují
  ruční konfiguraci odchozí proxy.
  - **Hostitel odchozí proxy** Název hostitele (doména) nebo adresa IP.
  - **Port odchozí proxy**
  - **Uživatelské jméno odchozí proxy** Ponechte prázdné, pokud odchozí proxy
    nevyžaduje ověření.
  - **Heslo odchozí proxy**

#### Panel databáze

- **Typ databáze** Typ používané databáze vybraný během procesu
  instalace. Toto pole neupravujte, pokud to není nezbytně nutné
  (například při přenosu databáze k novému poskytovateli hostingu).
- **Hostitel** Název hostitele databáze zadaný během procesu
  instalace. Toto pole neupravujte, pokud to není nezbytně nutné
  (například při přenosu databáze k novému poskytovateli hostingu).
- **Uživatelské jméno databáze** Uživatelské jméno pro přístup k databázi
  zadané během procesu instalace. Toto pole neupravujte, pokud to není
  nezbytně nutné (například při přenosu databáze k novému poskytovateli
  hostingu).
- **Heslo databáze** Heslo používané pro přístup k databázi. Toto pole
  neupravujte, pokud to není nezbytně nutné (například při přenosu
  databáze k novému poskytovateli hostingu).
- **Název databáze** Název databáze zadaný během procesu instalace.
  Toto pole neupravujte, pokud to není nezbytně nutné (například při
  přenosu databáze k novému poskytovateli hostingu).
- **Prefix tabulek databáze** Prefix používaný pro tabulky databáze,
  vytvořený během procesu instalace. Toto pole neupravujte, pokud to není
  nezbytně nutné (například při přenosu databáze k novému poskytovateli
  hostingu).
- **Šifrování připojení**
  - Výchozí (řízené serverem)
  - Jednosměrné ověřování
    - **Ověřit certifikát serveru**
      - **Cesta k souboru CA** Cesta v systému souborů.
  - Obousměrné ověřování
    - **Cesta k souboru soukromého klíče** Umístění v systému souborů.
    - **Cesta k souboru certifikátu** Umístění v systému souborů.
    - **Ověřit certifikát serveru**
      - **Cesta k souboru CA** Cesta v systému souborů.
    - **Podporovaná šifrovací sada (volitelné)** Není nutné nic zadávat
      (doporučeno pouze zkušeným uživatelům). Další informace najdete
      v dokumentaci k vaší databázi.

#### Panel pošty

- **Odesílání pošty**
  - *Ano* Zapne odesílání pošty.
  - *Ne* Vypne odesílání pošty. Při deaktivaci funkce pošty se
    doporučuje uvést web do režimu offline.
- **Zakázat hromadnou poštu**
  - *Ano* Zakáže funkci Hromadná pošta uživatelům.
  - *Ne* Aktivuje funkci Hromadná pošta uživatelům.
- **E-mail odesílatele** E-mailová adresa, která bude použita k odesílání
  e-mailů webu.
- **Jméno odesílatele** Text zobrazený v poli hlavičky *Od:* při odesílání
  e-mailu webu. Obvykle název webu.
- **E-mail pro odpověď** E-mailová adresa, na kterou budou přijímány
  odpovědi koncových uživatelů.
- **Jméno pro odpověď** Text zobrazený v poli hlavičky *Komu:* při odpovědi
  koncových uživatelů na přijatý e-mail.
- **Mailer** Vyberte mailer, který se použije k doručování e-mailů webu.

### Karta Protokolování

![karta globální konfigurace protokolování](../../../cs/images/site/site-global-configuration/04-logging-tab.png)

#### Panel protokolování

- **Cesta ke složce s protokoly** Joomla může volitelně uchovávat soubor
  protokolu vlastních operací a operací rozšíření třetích stran. Zadejte
  absolutní cestu ke složce, do které může PHP zapisovat; pokud chybí nebo
  do ní nelze zapisovat, Joomla se vůbec nenačte. Z bezpečnostních důvodů
  nesmíte použít složku s celosystémovým přístupem, například `/tmp`.
- **Protokolovat téměř vše** Protokoluje vše kromě zastaralých API.
- **Protokolovat zastaralé API** Protokoluje zastaralá API.

#### Panel vlastního protokolování

- **Priority protokolů** Lze použít ke správě vlastního protokolování.
  Vyberte události, které chcete zobrazit v souboru protokolu. Výchozí
  hodnota je *Vše*. Položky lze vybrat nebo zrušit jejich výběr kliknutím
  na rozevírací seznam.
- **Kategorie protokolů** Čárkami oddělovaný seznam kategorií protokolů,
  které mají být zahrnuty nebo vyloučeny. Mezi běžné kategorie protokolů
  patří mimo jiné: `database`, `databasequery`, `database-error`, `deprecated`
  a `jerror`. Pokud je prázdný, vlastní protokolování je zakázáno.
- **Režim kategorií protokolů** Nastavuje režim pro výše uvedený seznam
  kategorií protokolů.

### Karta Textové filtry

![karta globální konfigurace textových filtrů](../../../cs/images/site/site-global-configuration/05-text-filters-tab.png)

Tato nastavení textových filtrů budou použita na všechna pole textového
editoru odeslaná uživateli ve vybraných skupinách.

Tyto možnosti filtrování poskytují větší kontrolu nad HTML kódem, který
poskytovatelé obsahu odesílají. Můžete být tak přísní nebo benevolentní,
jak vyžadují potřeby vašeho webu. Filtrování je volitelné a výchozí
nastavení poskytuje dobrou ochranu před značkami běžně spojovanými
s útoky na webové stránky.

## Tipy

- Většinu těchto nastavení lze nastavit jednou a poté je ponechat beze změny.
- Pokud je třeba provést zásadní úpravy, zvažte uvedení webu do režimu
  offline, abyste jej mohli otestovat a ujistit se, že vše funguje správně.
- Nastavení jsou uložena v souboru `configuration.php` v kořenové složce
  webu. Oprávnění tohoto souboru jsou po provedení změn prostřednictvím
  stránky Globální konfigurace nastavena pouze pro čtení (444) a před
  úpravami v textovém editoru je nutné vlastníkovi přidělit oprávnění
  k zápisu (644).

*Přeloženo openai.com*