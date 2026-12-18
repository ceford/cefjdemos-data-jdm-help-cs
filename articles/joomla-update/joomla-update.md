<!--
{
    "source": "https://docs.joomla.org/Help4.x:Joomla_Update",
    "title": "Aktualizace Joomla: \u00davod",
    "description": " ",
    "author": ""
}
-->

## Popis

Tato stránka umožňuje aktualizaci Joomla! pomocí aktualizačního balíčku z
repozitáře kódu Joomla!. Nejlepší a nejbezpečnější je nechat Joomla aktualizovat
se tímto způsobem.

## Jak získat přístup

V **Domovský panel → Panel oznámení** bude ikona Joomla obsahovat jednu ze dvou zpráv:
- **Joomla je aktuální**
- **X.Y.Z je k dispozici – Aktualizovat nyní!**

Vyberte ikonu.

Také **Systém → Panel aktualizací → Joomla** zobrazí zaškrtnutí, které znamená,
že je Joomla aktuální, nebo číslo verze, které znamená, že je k dispozici nová
verze.

## Snímek obrazovky

Pokud je váš web aktuální, uvidíte tuto obrazovku:

![Nahrát a aktualizovat – aktuální](../../../en/images/joomla-update/joomla-update/01-upload-update-up-to-date.png)

Pokud je k dispozici aktualizace, uvidíte tuto obrazovku:

![Nahrát a aktualizovat – aktualizace je k dispozici](../../../en/images/joomla-update/joomla-update/02-upload-update-available.png)

Pokud aktualizujete hlavní nebo vedlejší verzi, zobrazí se obrazovka kontroly před aktualizací:

![Nahrát a aktualizovat – kontrola před aktualizací](../../../en/images/joomla-update/joomla-update/03-upload-update-pre-update-check.png)

Výběrem každé ze tří položek nabídky zjistíte, zda je třeba něco vyřešit.

## Zahájit aktualizaci

Pokud nepoužíváte nejnovější verzi Joomla, můžete z této stránky nainstalovat
nejnovější aktualizaci. Nejprve se ujistěte, že jste vytvořili zálohu, a zaškrtnutím
políčka **Jsem si vědom(a)...** potvrďte, že jste tak učinili. Poté
vyberte tlačítko **Zahájit aktualizaci** a Joomla nainstaluje nejnovější verzi.

Obrazovka aktualizace během jejího průběhu zobrazuje ukazatel průběhu.

### Nahrát a aktualizovat

Toto tlačítko můžete použít k aktualizaci Joomla, pokud je váš server za
firewallem nebo z jiného důvodu nemůže kontaktovat aktualizační servery. Nejprve
stáhněte aktualizační balíček Joomla ve formátu ZIP z oficiální
stránky pro stahování Joomla.

Musíte mít nastavené hodnoty PHP *upload_max_filesize* a *post_max_size* na 64 Mb
a limit paměti PHP na 256 Mb. V opačném případě může aktualizace selhat. To je
jeden z dobrých důvodů pro vytvoření zálohy!

![Nahrát a aktualizovat – nahrání a instalace](../../../en/images/joomla-update/joomla-update/04-upload-update-upload-install.png)

## Možnosti aktualizace

Tlačítko **Možnosti** na panelu nástrojů umožňuje vybrat typ aktualizace:

- **Výchozí** Používá se pro weby nastavené tak, aby zůstaly u nainstalované verze.
- **Joomla Next** Používá se pro weby, které obvykle přecházejí na další hlavní
  verzi, jakmile je vydána stabilní verze.
- **Vlastní URL** Pro vývojáře k výběru zdroje aktualizací.

*Přeložil openai.com*