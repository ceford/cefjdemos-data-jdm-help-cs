<!--
{
    "source": "https://docs.joomla.org/Help4.x:Media:_Options",
    "title": "M\u00e9dia: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Popis

Stránka *Média: Možnosti* slouží k nastavení globálních parametrů médií.

### Společné prvky

Některé aspekty této stránky jsou popsány v samostatných článcích nápovědy:

* [Panely nástrojů](jdocmanual?article=help/common-elements/toolbars).
* [Karta Oprávnění](jdocmanual?article=help/common-elements/edit-permissions).

## Jak získat přístup

- V nabídce administrátora vyberte **Obsah → Média**.
- Na panelu nástrojů vyberte tlačítko **Možnosti**.

## Snímek obrazovky

![Možnosti médií](../../../cs/images/media/media-options/01-media-tab.png)

## Pole formuláře

### Média

- **Maximální velikost (v MB)** Pro neomezenou velikost použijte nulu. Poznámka:
  Server má nastavený maximální limit.
- **Cesta ke složce se soubory** Zadejte cestu ke složce se soubory
  relativně ke kořenové složce vašeho webového prostoru. Nezačínejte cestu
  lomítkem. Změna na jinou cestu než výchozí *images* může narušit vaše odkazy. 
- **Cesta ke složce s obrázky** Zadejte cestu ke složce s obrázky
  relativně ke kořenové složce vašeho webového prostoru. Nezačínejte cestu lomítkem.
- **Omezit nahrávání** Omezí nahrávání pro uživatele s oprávněními nižšími než
  správce na obrázky, pokud není nainstalována komponenta `Fileinfo` nebo `MIME Magic`.
  - **Povolené přípony** Omezí nahrávání pro uživatele s oprávněními nižšími než správce
    na soubory uvedené v seznamu.
  - **Kontrolovat typy MIME** Použije `Fileinfo` nebo `MIME Magic` k pokusu o
    ověření souborů. Pokud se zobrazují chyby neplatného typu MIME, zkuste tuto možnost vypnout.
- **Povolené přípony obrázků (typy souborů)** Přípony obrázků (typy souborů),
  které můžete nahrávat (oddělené čárkami). Používají se ke kontrole platných
  hlaviček obrázků a k výběru obrázků.
- **Povolené přípony zvukových souborů (typy souborů)** Přípony zvukových souborů
  (typy souborů), které můžete nahrávat (oddělené čárkami). Používají se ke kontrole
  platných hlaviček zvukových souborů a k výběru zvukových souborů.
- **Povolené přípony videosouborů (typy souborů)** Přípony videosouborů (typy souborů),
  které můžete nahrávat (oddělené čárkami). Používají se ke kontrole platných
  hlaviček videosouborů a k výběru videí.
- **Povolené přípony dokumentů (typy souborů)** Přípony dokumentů (typy souborů),
  které můžete nahrávat (oddělené čárkami). Používají se ke kontrole platných
  hlaviček dokumentů a k výběru dokumentů.
- **Ignorované přípony** Ignorované přípony souborů pro kontrolu typu MIME
  a omezené nahrávání.
- **Povolené typy MIME** Čárkami oddělený seznam povolených typů MIME k nahrávání.

## Tipy

- Pokud jste začátečník, můžete zde ponechat výchozí hodnoty,
  dokud se nedozvíte více o používání globálních možností.
- Pokud jste pokročilý uživatel, můžete ušetřit čas vytvořením vhodných
  výchozích hodnot zde.

*Přeloženo openai.com*