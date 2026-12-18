<!--
{
    "source": "https://docs.joomla.org/Help4.x:Information:_Database",
    "title": "\u00dadr\u017eba: Datab\u00e1ze",
    "description": " ",
    "author": ""
}
-->

## Popis

Tato stránka kontroluje, zda je struktura databázových tabulek aktuální, a pokouší se 
opravit všechny nalezené problémy. Při běžné aktualizaci verze Joomla se změny 
struktury databázových tabulek (také nazývané `schéma`) provádějí automaticky,
aby byla verze databáze synchronizována s verzí Joomla. Pokud je aktualizace 
provedena ručně nebo pokud selže některá část automatické aktualizace, schéma 
databáze nemusí být aktualizováno tak, aby odpovídalo verzi programových souborů Joomla. 
V takovém případě stránka zobrazí všechny nalezené problémy databáze. Problémy lze často
opravit výběrem tlačítka *Aktualizovat strukturu*.

### Běžné prvky

Některé části této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Filtry seznamu](jdocmanual?article=help/common-elements/list-filters).
* [Záhlaví sloupců seznamu](jdocmanual?article=help/common-elements/list-column-headers).
* [Stránkování seznamu](jdocmanual?article=help/common-elements/list-pagination).

## Jak získat přístup

- V nabídce administrátora vyberte **Systém → Panel údržby → Databáze**.

## Snímek obrazovky

![Databáze údržby](../../../en/images/maintenance/maintenance-database/01-items-list.png)

## Záhlaví sloupců

- **Problémy** Zde budou uvedeny všechny problémy. Po najetí myší se
  zobrazí podrobnější informace v nápovědě.
- **Verze databáze** Číslo verze databáze.
- **Verze manifestu** Číslo verze Joomla nebo rozšíření.
- **Složka** Pokud je rozšířením zásuvný modul, podsložka adresáře
  zásuvných modulů instalace Joomla!, ve které se rozšíření nachází.

## Tipy

- Pokud během aktualizace dojde k problémům, pomocí této kontroly databáze ověřte, zda byla 
  databáze správně aktualizována.
- Důrazně se doporučuje k aktualizaci webu používat komponentu Aktualizace Joomla, aby
  byly změny databáze provedeny automaticky.

*Přeložil openai.com*