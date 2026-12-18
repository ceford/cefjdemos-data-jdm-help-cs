<!--
{
    "source": "https://docs.joomla.org/Help4.x:Privacy_Dashboard",
    "title": "Panel ochrany soukrom\u00ed",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Panel ochrany soukromí* uvádí typ, stav a 
počet žádostí uživatelů týkajících se ochrany soukromí.

### Výukové programy

- [Přehled ochrany soukromí – obsah a pracovní postup](https://docs.joomla.org/Help4.x:Components_Privacy_Outline/en)
- [Sada nástrojů ochrany soukromí](https://docs.joomla.org/J3.x:Privacy/en)
  (podrobný výukový program z Joomly 3)
- [Pracovní postup žádosti o informace](https://docs.joomla.org/J3.x:Information_Request_Workflow_in_Privacy_Component/en)
  (podrobný výukový program z Joomly 3)

## Jak získat přístup

- V nabídce administrátora vyberte **Uživatelé → ikona Panelu ochrany soukromí**.

## Snímek obrazovky

![panel ochrany soukromí](../../../cs/images/privacy/privacy-dashboard/01-information.png)

## Panely řídicího panelu

### Stav ochrany soukromí

- **Publikované zásady ochrany soukromí** Zda jsou k dispozici zásady ochrany soukromí. Přejděte na
  *Pluginy → Systém – Souhlas s ochranou soukromí* a vyberte článek se zásadami ochrany soukromí.
  Po publikování můžete článek se zásadami ochrany soukromí upravit z této stránky.
- **Publikovaná položka nabídky formuláře žádosti**  Zda je položka nabídky (která umožňuje
  uživatelům odesílat žádosti) publikována, nebo nepublikována. Chcete-li ji vytvořit, přejděte do nabídky
  → Přidat novou položku nabídky → Typ položky nabídky: Vytvořit žádost. Po
  publikování můžete položku nabídky upravit z této obrazovky.
- **Nevyřízené naléhavé žádosti** Počet naléhavých žádostí, které jsou
  starší než počet dní nastavený v možnostech komponenty (10 až 29 dní).
- **Odesílání e-mailů povoleno**
- **Šifrování připojení k databázi**

### Žádosti o ochranu soukromí

- **Typ žádosti** Zobrazuje dva různé typy žádostí
  - *Export* když uživatel odeslal žádost o export svých údajů
  - *Odstranění* když uživatel odeslal žádost o odstranění.
- **Stav** Zobrazuje stav žádosti
  - *Neplatná* superuživatel označil žádost za neplatnou
  - *Čeká na vyřízení* když uživatel odeslal žádost, ale ještě ji
    nepotvrdil. Uživatelé mají 2 možnosti potvrzení: navštívit adresu URL
    uvedenou v e-mailu odeslaném uživateli, nebo zkopírovat token z
    e-mailu a vložit jej do formuláře na uvedené adrese URL. Token je
    platný 24 hodin.
  - *Potvrzená* uživatel potvrdil svou žádost.
  - *Dokončená* superuživatel žádost dokončil
- **Počet žádostí** Zobrazuje počet žádostí pro každý typ. Tento
  blok také zobrazuje celkový počet žádostí a počet aktivních žádostí

## Tipy

- Výběrem typu žádosti zobrazíte seznam žádostí daného typu.

*Přeložil openai.com*