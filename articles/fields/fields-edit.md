<!--
{
    "source": "https://docs.joomla.org/Help4.x:Fields:_Edit",
    "title": "Komponenta: Upravit pole",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Komponenta: Upravit pole* je podobná pro všechny komponenty, které implementují
pole, ale název stránky se mění podle kontextu: *Články: Upravit pole*,
*Kontakty: Upravit pole* nebo *Uživatelé: Upravit pole*.

Karta **Obecné** se mění podle typu upravovaného pole a po
uložení pole již jeho typ nelze změnit. Pole lze však snadno
smazat a vytvořit nová.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak se dostat na tuto stránku

* V nabídce administrace vyberte **Obsah → Pole**. Nebo...
* V nabídce administrace vyberte **Kontakt → Pole**. Nebo...
* V nabídce administrace vyberte **Uživatelé → Pole**. Poté...
  * Chcete-li vytvořit nové pole, vyberte na panelu nástrojů tlačítko **Nové**. Nebo...
  * Chcete-li upravit existující pole, vyberte ze seznamu jeho **Název**.

**Poznámka:** K dispozici je rozevírací seznam, který umožňuje vytvářet pole pro
kategorii a e-mail v komponentě Kontakt. K přípravě vhodných přepisů šablon
jsou zapotřebí určité zkušenosti s programováním.

## Snímek obrazovky

![Úprava pole článků](../../../cs/images/fields/fields-edit/01-articles-edit-field.png)

## Pole formuláře

- **Název** Název tohoto pole.

### Karta Obecné

#### Levý panel

Parametry pro všechna pole:

- **Typ** Při vytváření pole můžete zvolit jeden ze 16 typů polí. Po
  uložení pole je tento typ trvalý.
- **Název** Název se použije k identifikaci pole. Ponechte toto pole
  prázdné a Joomla doplní výchozí hodnotu podle názvu.
- **Štítek** Jako štítek pole použijte popisný text pole. Tento text nelze
  přeložit. Pokud pro štítek nezadáte žádný text, jako text štítku se použije
  také text názvu.
- **Popis** Popis pole. Text, který se zobrazí jako nápověda, když uživatel
  při používání přesune kurzor myši nad textové pole v administraci při
  vytváření článku, kontaktu nebo v komponentě třetí strany, která podporuje pole.
  Tento text nelze přeložit. Tento popis se ve veřejné části webu nezobrazuje.
- **Povinné** Je toto pole povinné? V takovém případě musí být pole vyplněno
  před odesláním článku, kontaktu nebo formuláře komponenty třetí strany, která podporuje pole.

#### Pravý panel

- **Stav** Stav publikace tohoto pole.
  - *Publikováno* Pole je viditelné při úpravě článku nebo
    kontaktu. Je také viditelné ve veřejné části webu.
  - *Nepublikováno* Pole nebude uživatelům viditelné při úpravě
    článku nebo kontaktu.
  - *Archivováno* Pole se již nebude zobrazovat při úpravě článku nebo
    kontaktu. Po nastavení filtru na archivovaná pole jej můžete otevřít v sekci Pole.
  - *Přesunuto do koše* Pole je odstraněno, ale stále se nachází v databázi. Ze sekce Pole
    jej lze pomocí funkce Vyprázdnit koš trvale odstranit z databáze.
- **Skupina polí** Pole můžete přiřadit do skupiny polí.
- **Kategorie** Pole můžete přiřadit jedné nebo více kategoriím. Upozorňujeme,
  že výchozí možnost *Vše* nezahrnuje články *Nezařazené*.
- **Přístup** Vyberte úroveň přístupu pro zobrazení tohoto pole. Úrovně přístupu
  závisí na nastavení v části *Uživatelé: Úrovně přístupu*.
- **Jazyk** Vyberte jazyk tohoto pole. Pokud nepoužíváte vícejazyčnou funkci
  Joomly, ponechte výchozí možnost *Vše*.
- **Poznámka** Volitelné pole pro vaše osobní poznámky k poli.

### Karta Možnosti

![Možnosti úpravy pole článků](../../../cs/images/fields/fields-edit/02-options-tab.png)

#### Možnosti formuláře

- **Zástupný text** Text zástupného znaku, který se zobrazí uvnitř pole
  jako nápověda pro zadávání. Zástupný text je aktivní v administraci
  při vytváření článku, kontaktu nebo komponenty třetí strany, která
  podporuje pole. V prostředí front-endu jej neuvidíte.
- **Třída pole** Atributy třídy pole při jeho vykreslení. Pokud jsou
  potřeba různé třídy, uveďte je oddělené mezerami.
- **Třída popisku (formulář)** CSS třída, která se použije na popisek pole,
  když je v režimu úprav (zadávání vstupu do pole).
- **Upravitelné v** V které části webu se má pole zobrazit.
  V administraci, ve front-endu, nebo v obou?
- **Atribut Showon** Podmíněné zobrazení nebo skrytí pole v závislosti
  na hodnotě jiných polí. Syntaxe, kterou zde lze použít, například:
  `list-of-items:value1[OR]list-of-items:value2`
  - list-of-items: *název* již vytvořeného pole, na kterém bude
    zobrazení tohoto pole záviset.
  - value1: Hodnota potřebná k tomu, aby se pole, na kterém toto pole
    závisí, zobrazilo.
  - `[OR]`: Vytvoření volby mezi více poli. V tomto příkladu se toto
    pole zobrazí, když má pole *list-of-items* hodnotu:
    *value1* NEBO *value2*
  - `[AND]`: Kombinace více polí. Toto pole se zobrazí pouze tehdy,
    když má pole *list-of-items* hodnotu: *value1* A *value2*
  - Můžete také použít hodnotu *does not equal* jako v
    *list-of-items!:value1*. Tato syntaxe zobrazí toto pole pouze tehdy,
    když se *list-of-items* nerovná hodnotě *value1*
  - Chcete-li toto pole zobrazit, když bylo pole *list-of-items* vybráno a
    nemá prázdnou hodnotu, použijte syntaxi *list-of-items!:* (bez
    zadané hodnoty).

**Poznámka:** Pole podformuláře zpracovávají identifikátor *name* pole
*list-of-items* odlišně. Pokud vytvoříte vlastní pole podformuláře a
přidáte do něj toto podmíněné pole, musíte místo *list-of-items* použít
*field\[ID\]*, kde ID je ID pole *list-of-items*. Atribut *showon* pro
toto podmíněné pole, které vytváříte, proto musí být:
`field36:value1[OR]field36:value2`, kde 36 je ID pole „List of items“.

#### Možnosti zobrazení

- **Třída zobrazení** Třída kontejneru pole ve výstupu.
- **Třída hodnoty** Třída hodnoty pole ve výstupu.
- **Popisek** Zobrazit popisek při vykreslení pole.
- **Třída popisku (výstup)** CSS třída, která se použije na popisek pole,
  když je zobrazen (při zobrazování výstupu pole).
- **Automatické zobrazení** Joomla nabízí některé události obsahu, které se
  spouštějí během procesu vytváření obsahu. Zde se určuje, jak mají být
  pole integrována do obsahu. Můžete zvolit
  - Za nadpisem
  - Před zobrazením obsahu
  - Po zobrazení obsahu
  - Nezobrazovat automaticky
- **Prefix** Pevný text, který se zobrazí před polem, například &pound;.
- **Přípona** Pevný text, který se zobrazí za polem, například &euro;.
- **Rozvržení** Pokud existuje vlastní rozvržení, vybere se zde.
- **Zobrazit pouze pro čtení** Pokud je pole pouze pro čtení (uživatel
  například nemá požadovanou úroveň přístupu), má se pole zobrazit, nebo
  skrýt?

#### Chytré vyhledávání

- **Index vyhledávání**  Varování: Pokud je vybrána možnost *Učinit prohledávatelným*, obsah
  z pole se indexuje s oprávněními k zobrazení položky obsahu.
  To může vést k neočekávanému zpřístupnění informací.

*Přeložil openai.com*