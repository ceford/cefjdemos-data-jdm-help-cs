<!--
{
    "source": "https://docs.joomla.org/Chunk4x:Extensions_Plugin_Manager_Edit_System_Group",
    "title": "Syst\u00e9mov\u00e1 skupina",
    "description": " ",
    "author": ""
}
-->

## Popis skupiny

### Systém – Další funkce přístupnosti

Tento plugin přidá na váš web panel nástrojů přístupnosti s dalšími možnostmi přístupnosti.

![Formulář systému pro další funkce přístupnosti](../../../en/images/plugins/plugin-group-system/01-additional-accessibility-features.png)

### Systém – Ladění

Tento plugin poskytuje informace pro ladění. Protokol se zobrazuje pod hlavní obrazovkou frontendu a backendu instalace Joomla!.

#### Karta pluginu

![Formulář systému pro ladění – karta pluginu](../../../en/images/plugins/plugin-group-system/02-debug-plugin-tab.png)

- **Povolené skupiny** Uživatelské skupiny, které po povolení uvidí informace pro ladění.
- **Zobrazit profilování** Zda zobrazit informace o bodech profilování.
- **Zobrazit dotazy** Zda zahrnout protokol dotazů SQL do informací pro ladění.
- **Zobrazit využití paměti** Zda zahrnout údaje o využití paměti do informací pro ladění.

#### Karta jazyka

![Formulář systému pro ladění – karta jazyka](../../../en/images/plugins/plugin-group-system/03-debug-language-tab.png)

- **Zobrazit chyby při analýze jazykových souborů** Zda zobrazit seznam jazykových souborů s chybami způsobenými tím, že nejsou v souladu se specifikací jazykových souborů Joomla!.
- **Zobrazit jazykové soubory** Zda zobrazit jazykové soubory, které byly načteny pro vytvoření stránky.
- **Zobrazit jazykový řetězec** Zda zahrnout nedefinované jazykové řetězce do informací pro ladění.
- **Odebrat první slovo** Zda vždy odebrat první slovo z řetězců s více slovy.
- **Odebrat od začátku** Odebere zadaná slova ze začátku jazykového řetězce. U více slov oddělte každé slovo znakem svislé čáry ( | ), například: word1|word2
- **Odebrat od konce** Odebere zadaná slova z konce jazykového řetězce. U více slov oddělte každé slovo znakem svislé čáry ( | ), například: word1|word2

#### Karta protokolování

![Formulář systému pro ladění – karta protokolování](../../../en/images/plugins/plugin-group-system/04-debug-logging-tab.png)

### Systém – Pole

Plugin systémových polí, který je vyžadován pro zobrazení vlastních polí.

### Systém – HTTP hlavičky

Tento plugin může nastavovat bezpečnostní HTTP hlavičky. Další informace o tomto pluginu najdete v dokumentaci Správa HTTP hlaviček.

![Formulář systému pro HTTP hlavičky](../../../en/images/plugins/plugin-group-system/05-http-headers.png)

### Systém – Zvýraznění

Systémový plugin pro zvýraznění zadaných výrazů.

### Systém – Plánovač úloh

Tento plugin vyhledává úlohy pluginů, které je třeba spustit.

![Formulář systému pro plánovač úloh](../../../en/images/plugins/plugin-group-system/06-job-scheduler.png)

- **Frekvence (v minutách)** Nastavením hodnoty nula se úloha spustí při každém načtení stránky (pro testování).
- **Webcron** Nastavením hodnoty Ano se úloha spustí jako příkaz CLI. Další informace najdete v části Psaní aplikace CLI.
- **Aktivační klíč** Klíč, který se předává v příkazu Webcron.

### Systém – Statistiky Joomla!

![Formulář systému pro statistiky Joomla!](../../../en/images/plugins/plugin-group-system/07-joomla-statistics.png)

- **Jedinečné ID** Identifikátor, který projektu Joomla! umožňuje počítat jedinečné instalace pluginu. Odesílá se spolu se statistikami na server.
- **Interval (hodiny)** Statistiky se budou odesílat každých X hodin. Výchozí hodnota je 12.
- **Režim** Vyberte způsob, jakým chcete statistiky odesílat.

### Systém – Upozornění na aktualizaci Joomla!

![Formulář systému pro upozornění na aktualizaci Joomla!](../../../en/images/plugins/plugin-group-system/08-joomla-update-notification.png)

- **E-maily superuživatelů** Čárkami oddělený seznam e-mailových adres, na které se budou odesílat e-maily s upozorněním na aktualizaci. Adresy v seznamu MUSÍ patřit existujícím uživatelům vašeho webu, kteří mají oprávnění superuživatele. Pokud žádná z uvedených e-mailových adres nepatří superuživateli nebo pokud je pole prázdné, e-mail s upozorněním na aktualizaci obdrží všichni superuživatelé tohoto webu.
- **Jazyk e-mailu** Pokud zvolíte možnost Automaticky (výchozí), bude e-mail s upozorněním na aktualizaci pro superuživatele v jazyce webu platném v okamžiku spuštění pluginu. Výběrem jazyka zde vynutíte odesílání e-mailů s upozorněním na aktualizaci v tomto konkrétním jazyce.

### Systém – Kód jazyka

Umožňuje změnit kód jazyka ve vygenerovaném dokumentu HTML a zlepšit tak SEO. Pole se zobrazí po povolení a uložení pluginu. Další informace najdete na W3.org.

### Systém – Jazykový filtr

![Formulář filtru jazyka systému](../../../en/images/plugins/plugin-group-system/09-language-filter.png)

- **Výběr jazyka pro nové návštěvníky** Určuje, zda se má zvolit výchozí jazyk webu, nebo automaticky detekovat nastavení prohlížeče.
- **Automatická změna jazyka** Tato možnost automaticky změní jazyk obsahu použitý ve frontendu, když uživatel změní jazyk webu.
- **Asociace** Umožňuje asociaci položek při přepínání z jednoho jazyka do druhého.
- **Přidat alternativní metaznačky** Přidá alternativní metaznačky pro položky nabídky s asociovanými položkami nabídky v jiných jazycích.
- **Přidat metaznačku x-default** Přidá metaznačku x-default pro zlepšení SEO.
- **Jazyk x-default** Zvolte jazyk x-default.
- **Odstranit kód jazyka z URL** Určuje, zda se má odstranit definovaný kód jazyka v URL (např. your_domain_name/en) jazyka obsahu, který odpovídá výchozímu jazyku webu, pokud je SEF URL nastaveno na *Ano*.
- **Platnost cookie** Platnost jazykových cookies lze nastavit do konce *relace* nebo po dobu *jednoho roku*.

### Systém – Rotace protokolů

![Formulář rotace protokolů systému](../../../en/images/plugins/plugin-group-system/10-log-rotation.png)

- **Rotace protokolů (ve dnech)** Jak často se mají protokoly rotovat.
- **Maximum protokolů** Maximální počet starých protokolů, které se mají uchovávat.

### Systém – Odhlášení

Plugin odhlášení systému umožňuje systému Joomla přesměrovat uživatele na domovskou stránku, pokud se rozhodnou odhlásit na stránce s omezeným přístupem.

### Systém – Mezipaměť stránek

Tento plugin umožňuje ukládání stránek do mezipaměti. Ukládání stránek do mezipaměti umožňuje webovému serveru ukládat snímky stránek a používat je při poskytování webových stránek. Zlepšuje to výkon webu a snižuje zatížení serveru. Tento plugin má následující možnosti:

![Formulář mezipaměti stránek systému](../../../en/images/plugins/plugin-group-system/11-page-cache.png)

- **Používat mezipaměť prohlížeče** Určuje, zda se má použít mechanismus pro ukládání mezipaměti stránek v místním prohlížeči. Výchozí hodnota je *Ne*.
- **Vyloučit položky nabídky** Vyberte položky nabídky, které chcete vyloučit z ukládání do mezipaměti.

### Systém – Souhlas s ochranou osobních údajů

Tento plugin umožňuje získávat souhlas uživatelů se zásadami ochrany osobních údajů webu a spravovat platnost tohoto souhlasu.

![Formulář souhlasu s ochranou osobních údajů systému](../../../en/images/plugins/plugin-group-system/12-privacy-consent.png)

- **Stručné zásady ochrany osobních údajů** Umožňuje zadat shrnutí zásad ochrany osobních údajů nebo ponechat stávající zásady.
- **Typ zásad ochrany osobních údajů** Zvolte mezi článkem a položkou nabídky. V závislosti na volbě bude k dispozici jedno z následujících dvou polí.
- **Článek se zásadami ochrany osobních údajů** Vyberte nebo vytvořte článek se zásadami ochrany osobních údajů, na který bude odkazovat formulář uživatele.
- **Položka nabídky se zásadami ochrany osobních údajů** Vyberte nebo vytvořte položku nabídky odkazující na článek obsahující zásady ochrany osobních údajů.
    - *Poznámka:* U vícejazyčných webů věnujte zvýšenou pozornost. Nejlepší je zajistit, aby se článek nebo položka nabídky vyskytovaly jako asociace ve všech jazycích.
- **Zpráva při přesměrování** Zpráva, která se zobrazí při přesměrování. Zadejte vlastní zprávu nebo ponechte stávající.

![Karta platnosti souhlasu s ochranou osobních údajů systému](../../../en/images/plugins/plugin-group-system/13-consent-expiration.png)

- **Povolit** (Ano/Ne) Platnost je ve výchozím nastavení zakázána. Povolte ji, pokud chcete provádět kontroly platnosti souhlasů s ochranou osobních údajů.
- **Pravidelná kontrola (dny)** (0 až 120 dní) Ve výchozím nastavení 30 dní. Pokud je platnost povolena, definujte počet dní, po kterých se má kontrola provádět.
- **Platnost** (180 až 720 dní) Ve výchozím nastavení 360 dní. Pokud je platnost povolena, definujte počet dní, po kterých souhlas s ochranou osobních údajů vyprší.
- **Připomenout** (0 až 120 dní) Ve výchozím nastavení 30 dní. Pokud je platnost povolena, definujte počet dní před vypršením souhlasu s ochranou osobních údajů, kdy se má odeslat připomenutí.

### Systém – Přesměrování

![Formulář přesměrování systému](../../../en/images/plugins/plugin-group-system/14-redirect.png)

- **Shromažďovat URL** Tato možnost řídí shromažďování URL. Je užitečná pro zabránění zbytečnému zatížení databáze.
- **Zahrnout název domény do URL s prošlou platností** Uloží URL s prošlou platností jako absolutní (včetně domény) nebo relativní (bez domény).
- **Vyloučit URL** Definujte regulární výrazy nebo výrazy, které mají být při ukládání vyloučeny.

### Systém – Zapamatovat si mě

Tento plugin poskytuje funkci *Zapamatovat si mě*. Umožňuje webu *zapamatovat si* vaše uživatelské jméno a heslo, abyste se po návratu na web mohli automaticky přihlásit. Tento plugin nemá žádné možnosti.

### Systém – SEF

Tento plugin přidává podporu SEF pro odkazy v dokumentu. Pracuje přímo s HTML a nevyžaduje speciální značku. Má následující možnosti:

![Formulář SEF systému](../../../en/images/plugins/plugin-group-system/15-sef.png)

- **Doména webu** Pokud je váš web přístupný prostřednictvím více domén, zadejte zde preferovanou doménu (někdy označovanou jako kanonická). Poznámka: https://example.com a https://www.example.com jsou různé domény.

### Systém – Vyčištění dat relací

![Formulář vyčištění dat relací systému](../../../en/images/plugins/plugin-group-system/16-session-data-purge.png)

- **Povolit vyčištění dat relací** Pokud je tato možnost povolena, tento plugin se pokusí odstranit data relací, jejichž platnost vypršela, na základě frekvence vypočítané pomocí pravděpodobnosti a dělitele.
- **Povolit vyčištění metadat relací** Pokud je tato možnost povolena, tento plugin vyčistí volitelná metadata relací z databáze. Upozorňujeme, že tato operace se nespustí, pokud se používá obslužná rutina databáze, protože tato data jsou vymazána v rámci operace vyčištění dat relací.
- **Pravděpodobnost** Tato dvě pole se v kombinaci s polem dělitele používají k určení frekvence spuštění operace vyčištění dat relací při požadavku.
- **Dělitel** Tato dvě pole se v kombinaci s polem pravděpodobnosti používají k určení frekvence spuštění operace vyčištění dat relací při požadavku. Pravděpodobnost se vypočítá jako pravděpodobnost/dělitel, např. 1/100 znamená, že při každém požadavku existuje 1% šance, že se proces spustí.

### Systém – Přeskočit na navigaci

Plugin vytvoří rozbalovací nabídku obsahující odkazy na důležitá místa na dané webové stránce. Uživatelům klávesnice a čteček obrazovky to usnadňuje rychlý přechod na požadované místo jeho výběrem ze seznamu možností.

![Formulář systému pro přeskočení na navigaci](../../../en/images/plugins/plugin-group-system/17-skip-to-navigation.png)

### Systém – Protokol akcí uživatelů

![Formulář protokolu akcí uživatelů systému](../../../en/images/plugins/plugin-group-system/18-user-actions-log.png)

- **Počet dní, po kterých se mají protokoly odstranit** Zadejte, kolik dní mají být protokoly uchovávány, než budou odstraněny. Pokud protokoly nechcete odstraňovat, zadejte hodnotu 0.

### Systém – Protokol uživatele

![Formulář protokolu uživatele systému](../../../en/images/plugins/plugin-group-system/19-user-log.png)

- **Protokolovat uživatelská jména** Tato možnost zaznamená uživatelské jméno použité při neúspěšném ověření.

*Přeložil openai.com*