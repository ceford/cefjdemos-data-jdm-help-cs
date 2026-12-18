<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update:_Options",
    "title": "Aktualizace Joomly: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka Aktualizace Joomly: Možnosti slouží k nastavení parametrů pro řízení 
procesu aktualizace jádra Joomly.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars)

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Panel aktualizací → Joomla**. Poté...
  - Na panelu nástrojů vyberte tlačítko **Možnosti**.

## Snímek obrazovky

![Možnosti aktualizace Joomly – zdroj aktualizací](../../../cs/images/joomla-update/joomla-update-options/01-update-source.png)

## Pole formuláře

### Karta Zdroj aktualizací

- **Kanál aktualizací**
  - **Výchozí** Toto nastavení způsobí, že Joomla zobrazí oznámení, když je pro aktuální hlavní verzi k dispozici nová 
  vedlejší verze nebo opravná verze. 
  - **Další Joomla** Toto nastavení způsobí, že Joomla zobrazí oznámení, když je k dispozici 
  nová stabilní hlavní verze a všechny existující vedlejší verze a rozšíření jsou aktuální.
  - **Vlastní URL** Pro vývojáře Joomly. Zobrazí se další pole.
- **Minimální stabilita** Minimální úroveň stability aktualizací rozšíření, 
  které chcete zobrazit. Vývojová verze je nejméně stabilní, stabilní verze má kvalitu pro produkční použití. Pokud rozšíření úroveň neurčí, 
  předpokládá se, že je stabilní.
  - **Vývojová** Pro weby vývojářů Joomly.
  - **Alfa** Pro weby s alfa testováním.
  - **Beta** Pro weby s beta testováním.
  - **Kandidát na vydání** Pro weby s testováním kandidátů na vydání.
  - **Stabilní** Pro produkční weby.
- **Vlastní URL** Pokud byl v poli Kanál aktualizací vybrán vlastní kanál, zobrazí se zde pole pro zadání URL.
- **Zaškrtávací políčko potenciálně nekompatibilních rozšíření** Zobrazí zaškrtávací políčko v 
  kontrole před aktualizací, pokud je některé z rozšíření nainstalovaných na vašem webu 
  potenciálně nekompatibilní s verzí Joomly, na kterou provádíte aktualizaci. 
  *Poznámka:* zaškrtávací políčko se zobrazí při aktualizaci na novou řadu verzí Joomly (vedlejší nebo hlavní verzi).
- **Zaškrtávací políčko Potvrdit zálohu** Zobrazí zaškrtávací políčko pro potvrzení, že jste vytvořili 
  zálohu a jste připraveni k aktualizaci v posledním kroku před skutečným provedením aktualizace. 

### Karta Automatické aktualizace

*Automatické aktualizace jsou od Joomly 5.4 k dispozici pro weby veřejně přístupné na internetu. Pokud je váš web za firewallem nebo není veřejně přístupný, například v místním testovacím prostředí, budete muset aktualizaci provést ručně.*

![Možnosti aktualizace Joomly – zdroj aktualizací](../../../cs/images/joomla-update/joomla-update-options/02-automated-updates.png)

- **Automatická aktualizace** Pokud je nastavena na *Ano*, váš web se automaticky aktualizuje na nejnovější vedlejší nebo opravnou verzi (včetně bezpečnostních oprav), jakmile bude k dispozici. Hlavní verze nejsou zahrnuty.
- **Token aktualizace** Jedná se o token, který identifikuje tento web. Vytváří jej vzdálený aktualizační server Joomly a uživatel jej nemůže změnit.
- **Poslední kontrola** Nejnovější datum, kdy váš web kontaktoval aktualizační server.
- **Odesílat e-maily skupinám uživatelů** Všichni uživatelé ve vybraných skupinách obdrží e-maily o úspěšných nebo neúspěšných automatických aktualizacích. Pokud nejsou nalezeni žádní uživatelé, e-maily se odešlou všem superuživatelům. Příjemci musí mít povolenou možnost Příjem systémových e-mailů.

Další podrobnosti získáte pomocí tlačítka *Přepnout vloženou nápovědu*.

*Přeloženo openai.com*