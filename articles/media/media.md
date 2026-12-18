<!--
{
    "source": "https://docs.joomla.org/Help4.x:Media",
    "title": "M\u00e9dia: \u00davod",
    "description": " ",
    "author": ""
}
-->

## Popis

Komponenta Média je nástroj pro správu souborů ve složce obrázků a
dalších místních složkách definovaných uživatelem. Dostupné akce zahrnují:

- Nahrání nového obrázku (nebo dokumentu)
- Smazání existujícího obrázku
- Přejmenování obrázku
- Úpravu obrázku
- Získání odkazu na obrázek
- Vytvoření nové složky

### Běžné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).

## Jak získat přístup

- **Nástěnka Domů → Web → Média**.

## Snímek obrazovky

![Média](../../../cs/images/media/media/01-media-list.png)

## Oblast zobrazení obrázků

### Místní

Tato oblast zobrazuje strukturu místních složek webu, ve výchozím nastavení
složku *images*.

Aktuálně vybraná složka se zobrazuje v *drobečkové navigaci* nad
oblastí zobrazení obrázků.

### Horní panel

- **Zaškrtávací políčko** Vybere nebo zruší výběr všech obrázků. Po výběru lze jednotlivé obrázky z výběru opět odebrat.
- **Drobečková navigace** Výběrem položky drobečkové navigace se vrátíte v hierarchii složek.
- **Hledat**. Do vyhledávacího pole zadejte část názvu obrázku. Filtr funguje průběžně – například zadáním písmene `k` do vyhledávacího pole se okamžitě zúží zobrazení obrázků na ty, které obsahují písmeno `k`.
- **Ikony lupy** Zmenší nebo zvětší viditelnou velikost náhledů obrázků.
- **Ikony zobrazení seznamu nebo náhledů** Přepínají mezi zobrazením náhledů a seznamu – ikona se podle toho změní.
- **Ikona informací** Zobrazuje informace o vybrané položce. Pokud je vybrán obrázek, zobrazí název souboru, cestu ke složce, velikost a různé další vlastnosti. Výběrem ikony otevřete nebo zavřete panel informací.

### Akce

Umístěte kurzor nad obrázek a vyberte tlačítko nabídky označené třemi tečkami (...).
Zobrazí se šest ikon s následujícími akcemi:

1.  **Náhled** Výběrem ikony lupy se obrázek zobrazí v dialogovém okně v plné velikosti.
2.  **Upravit** Výběrem ikony tužky otevřete okno úprav médií. Umožňuje oříznout, změnit velikost nebo otočit obrázek.
3.  **Stáhnout** Výběrem ikony stažení počítač zobrazí dotaz, co chcete se staženým souborem provést. Soubor se také může jednoduše uložit nebo otevřít v aplikaci pro zobrazování obrázků.
4.  **Získat odkaz ke sdílení** Výběrem ikony odkazu získáte odkaz na obrázek, který lze použít ke sdílení. Dialogové okno umožňuje zkopírovat odkaz do schránky a vložit jej do e-mailu nebo dokumentu.
5.  **Přejmenovat** Výběrem ikony přejmenování otevřete dialogové okno, ve kterém lze obrázek přejmenovat.
6.  **Smazat** Výběrem ikony odpadkového koše obrázek smažete. Budete vyzváni k potvrzení. Po smazání je obrázek navždy pryč! Lze ji také použít ke smazání složky.

## Tipy

- Pokud chcete uchovávat obrázky a dokumenty v oddělených místních složkách:
  1.  vytvořte v kořenu webu složku, například **files**
  2.  přejděte do zásuvného modulu Filesystem - Local a přidejte **files** 
      v části **Vybrat adresáře**.
  3.  Po návratu do komponenty Média uvidíte v panelu Místní položky *images* a *files* jako samostatné položky.
- Maximální velikost nahrávaných souborů v komponentě Média lze v nastavení médií změnit z hodnoty `10 MB` na jinou.
- Můžete nahrát nebo smazat více souborů současně.

*Přeložil openai.com*