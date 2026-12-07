# Osobní stránka

Osobní stránka Tomáše Jana Špalka (student IT, SPŠE Ječná).

#  odkaz na stranku

https://qnarym.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění | Proč |
| --- | --- | --- |
| Šířka okna (`min-width`) | Na úzkém displeji je obsah v jednom sloupci a navigace se zalamuje; od `40em` je hlavička ve dvou sloupcích, od `60em` jsou projekty ve 2 sloupcích a od `80em` ve 3 sloupcích. | Mobile-first rozvržení zůstane čitelné bez vodorovného posuvu na malém telefonu i na širokém monitoru. |
| Tmavý režim (`prefers-color-scheme: dark`) | Přepnou se barvy pozadí, textu, odkazů a okrajů přes CSS proměnné; `color-scheme: light dark` je nastavené v CSS i v HTML. | Ve tmavém prostředí se stránka přizpůsobí a zachová dostatečný kontrast textu i prvků rozhraní. |
| Vyšší kontrast (`prefers-contrast: more`) | Barvy přejdou na černou a bílou, okraje a podtržení odkazů zesílí a stíny zmizí. | Text a ovládací prvky jsou lépe čitelné a rozeznatelné při požadavku na vyšší kontrast. |
| Omezený pohyb (`prefers-reduced-motion: reduce`) | Plynulé scrollování, přechody a animace se vypnou, včetně hover posunu karty. | Omezuje nevyžádaný pohyb; žádná informace není předávaná jen pohybem. |
| Průhlednost (`prefers-reduced-transparency: reduce`) | Poloprůhledné pozadí a rozostření za kartami se nahradí plnou barvou a stíny zmizí. | Obsah zůstává čitelný i tam, kde průhlednost nebo rozostření snižují čitelnost. |
| Vynucené barvy (`forced-colors: active`) | Barvy a stíny přebírají systémové barvy, okraje a focus zůstávají viditelné. | Ve vysokém kontrastu Windows zůstane rozhraní použitelné a čitelné. |
| Kombinace (tmavý režim + vyšší kontrast) | Při současném `prefers-color-scheme: dark` a `prefers-contrast: more` se použije tmavá černobílá paleta s výraznými okraji. | Obě nastavení platí zároveň bez zhoršení kontrastu nebo čitelnosti. |
