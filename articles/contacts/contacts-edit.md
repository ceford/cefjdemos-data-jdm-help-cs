<!--
{
    "source": "https://docs.joomla.org/Help5.x:Contacts:_Edit",
    "title": "Kontakty: Upravit",
    "description": " ",
    "author": ""
}
-->

## Popis

*Formulář Kontakty: Upravit* slouží k přidání nového kontaktu nebo k úpravě existujícího kontaktu.

**Upozornění:** Pokud má kontakt položku nabídky, nastavení nabídky kontaktu
přepíše některá nastavení dostupná zde. Dávejte pozor, abyste omylem
nezveřejnili osobní údaje!

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Schéma](jdocmanual?article=help/common-elements/edit-schema).
* [Karta Publikování](jdocmanual?article=help/common-elements/edit-publishing).
* [Karta Asociace](jdocmanual?article=help/common-elements/edit-associations).
* [Vyskakovací okno Historie verzí](jdocmanual?article=help/common-elements/edit-version-history).

## Jak získat přístup

- V nabídce administrace vyberte **Komponenty → Kontakty → Kontakty**.
- Chcete-li **Přidat** nový kontakt:
  - Na panelu nástrojů vyberte tlačítko **Nový**.
- Chcete-li **Upravit** existující kontakt:
  - Ve sloupci **Název** vyberte název kontaktu.

## Snímek obrazovky

![Karta úpravy kontaktu](../../../cs/images/contacts/contacts-edit/01-contact-tab.png)

## Pole formuláře

V této části můžete zadat informace o kontaktu, například jméno,
adresu, e-mail a podobně. Možnosti umožňují řídit nastavení,
například jaké informace se zobrazí u jednotlivých kontaktů.

- **Název** Celé jméno kontaktu.
- **Alias** Interní název položky. Obvykle můžete toto pole ponechat
  prázdné a Joomla doplní výchozí hodnotu Název malými písmeny
  a s pomlčkami namísto mezer.

### Karta Upravit kontakt

Zde zadáváte základní informace o kontaktu.

- **Propojený uživatel** Pokud je tento kontakt propojen s uživatelem, vyberte ikonu *Vybrat uživatele*,
  čímž zobrazíte vyskakovací formulář, ve kterém můžete vybrat jednoho z registrovaných uživatelů.
  Propojeného uživatele lze odstranit tlačítkem *- Žádný uživatel -* ve vyskakovacím formuláři
  Vybrat uživatele.
- **Obrázek** Obrázek, který se zobrazí u tohoto kontaktu. Z rozevíracího seznamu
  vyberte soubor obrázku. Seznam obsahuje obrázky ve složce „images/stories“.
  Obrázky lze nahrávat pomocí komponenty Média.
- **Pozice:** Aktuální pozice kontaktu.
- **E-mail** E-mailová adresa kontaktu. Upozorňujeme, že e-mailové adresy
  v Joomle! lze chránit před „spamovacími roboty“ povolením pluginu
  „Content-Email Cloaking“. Ve výchozím nastavení je povolen.
- **Adresa** Uliční adresa kontaktu.
- **Město nebo předměstí** Město nebo předměstí kontaktu.
- **Stát nebo provincie** Stát nebo okres kontaktu.
- **PSČ / ZIP** Poštovní směrovací číslo kontaktu.
- **Země** Země kontaktu.
- **Telefon** Telefonní číslo kontaktu.
- **Mobilní telefon** Číslo mobilního telefonu kontaktu.
- **Fax** Faxové číslo kontaktu.
- **Webová stránka** Adresa webové stránky kontaktu.
- **Řadicí pole** Chcete-li povolit řadicí pole pro seznamy kategorií, přejděte na obrazovku
  **Kontakty → Možnosti** a nastavte **Rozvržení seznamu → Řadit podle**
  na **Řadicí název**. Poté je nutné pro řazení použít skutečná slova.
  Například u prvního kontaktu nastavte První řadicí pole na **Novák**
  a druhé pole na **Jan**; u druhého kontaktu nastavte První řadicí pole
  na **Novák** a druhé pole na **Jana**. Třetí pole se v tomto případě nepoužívá.
  Řadicí pole jsou znaková pole, takže pokud chcete řadit podle věku,
  musíte u věku pod 10 let zadat 0x, například 08.
  - **První řadicí pole** Název, který se použije jako první řadicí pole.
  - **Druhé řadicí pole** Název, který se použije jako druhé řadicí pole.
  - **Třetí řadicí pole** Název, který se použije jako třetí řadicí pole.
- **Stav**: Stav zveřejnění položky. Možné hodnoty jsou:
  - *Zveřejněno*: Položka je zveřejněna. Toto je jediný stav, který
    umožní běžným návštěvníkům webu zobrazit tuto položku.
  - *Nezveřejněno*: Položka není zveřejněna.
  - *Archivováno*: Položka byla archivována.
  - *V koši*: Položka byla přesunuta do koše.
- **Kategorie** Kategorie, do které tato položka patří.
- **Doporučené** Určuje, zda se položka zobrazí v doporučeném zobrazení.
- **Přístup** Úroveň přístupu pro zobrazení této položky.
- **Jazyk** Jazyk položky.
- **Štítky** Zadejte jeden nebo více volitelných štítků pro tuto položku. Existující štítky
  můžete vybrat zadáním prvních několika písmen. Zde můžete také vytvořit nové štítky.
  Štítky umožňují zobrazit seznamy souvisejících položek napříč typy obsahu
  (například články, kontakty a kategorie).
- **Poznámka k verzi** Volitelné pole k identifikaci této verze položky
  v okně Historie verzí položky.

### Karta Další informace

![Karta úpravy kontaktu](../../../cs/images/contacts/contacts-edit/02-miscellaneous-tab.png)

Další informace o tomto kontaktu lze zadat pomocí editoru.

### Karta Zobrazení

![Kontakty – karta úprav kontaktu](../../../cs/images/contacts/contacts-edit/03-display-tab.png)

- **Zobrazit kategorii** Zobrazí nebo skryje kategorii kontaktu.
- **Zobrazit seznam kontaktů** Zobrazí nebo skryje seznam kontaktů.
- **Formát zobrazení** Určuje styl použitý k zobrazení sekcí formuláře kontaktu.
- **Štítky** Určuje, zda se u této položky skryjí nebo zobrazí štítky.
- **Kontaktní informace** Zobrazí nebo skryje kontaktní informace.
- **Různé informace** Zobrazí nebo skryje různé informace.
- **vCard** Zobrazí nebo skryje odkaz vCard pro tento kontakt.
- **Zobrazit články uživatele** Pokud je tento kontakt propojen s uživatelem a je nastaveno Zobrazit, zobrazí se seznam článků vytvořených tímto uživatelem.
- **Počet článků k zobrazení** Počet článků k zobrazení.
- **Profil uživatele** Pokud je tento kontakt propojen s uživatelem a je nastaveno Zobrazit, zobrazí se profil tohoto uživatele.
- **Zobrazit skupiny vlastních polí uživatele** Zobrazí vlastní pole uživatele, která patří do všech nebo pouze vybraných skupin polí.
- **Odkazy kontaktu** Zobrazí nebo skryje odkazy kontaktu.
- **Popisek odkazu A** Popisek dalšího odkazu pro tento kontakt.
- **URL odkazu A** URL dalšího odkazu pro tento kontakt.
- **Popisek odkazu B** Popisek dalšího odkazu pro tento kontakt.
- **URL odkazu B** URL dalšího odkazu pro tento kontakt.
- **Popisek odkazu C** Popisek dalšího odkazu pro tento kontakt.
- **URL odkazu C** URL dalšího odkazu pro tento kontakt.
- **Popisek odkazu D** Popisek dalšího odkazu pro tento kontakt.
- **URL odkazu D** URL dalšího odkazu pro tento kontakt.
- **Popisek odkazu E** Popisek dalšího odkazu pro tento kontakt.
- **URL odkazu E** URL dalšího odkazu pro tento kontakt.
- **Rozvržení** Použije jiné rozvržení než rozvržení dodané v zobrazení komponenty nebo přepsané v šablonách.

### Karta Formulář

![Kontakty – karta úprav kontaktu](../../../cs/images/contacts/contacts-edit/04-form-tab.png)

- **Kontaktní formulář** Zobrazí nebo skryje e-mailový formulář. Pokud je vybrána možnost Zobrazit, zobrazí se formulář, který uživateli umožní odeslat e-mail kontaktu z webu.
- **Odeslat kopii odesílateli** Zobrazí nebo skryje zaškrtávací políčko:
  *E-mailem odeslat kopii této zprávy na vlastní adresu.*
- **Kontrola relace** Ověří existenci souboru cookie relace. To znamená, že uživatelé, kteří mají zakázané soubory cookie, nebudou moci odesílat e-maily.
- **Vlastní odpověď** Vypne automatickou odpověď a umožní pluginům zpracovat integraci s jinými systémy.
- **Přesměrování kontaktu** Zadejte alternativní URL, na kterou bude uživatel po odeslání e-mailu přesměrován.

*Přeložil openai.com*