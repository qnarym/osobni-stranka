# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors / Contrast Errors) | 0 / 0 (ruční kontrola) | 0 / 0 (ruční kontrola) |
| Test klávesnicí | Skip link nebyl při Tab viditelný (focus padal na navigaci), bez jiných chyb | Skip link se zobrazí na první Tab, fokus je viditelný na všech odkazech, pořadí je logické |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Skip link měl v tmavém režimu nedostatečný kontrast textu (bílá na světle modrém pozadí, poměr cca 2,1:1) | Ruční kontrola při testu klávesnice a výpočtu kontrastu v DevTools | `cd0fd62` | 1.4.3 |
| Skip link se při ovládání klávesnicí nezobrazil jako první aktivní prvek, protože fokus nebyl spolehlivě zachycen | Test klávesnicí (Tab po načtení stránky) | `cd0fd62` | 2.4.1 |
| Obrázky projektu měly původně jen zástupné komentáře bez vložených `<img>` a alt textů | Kontrola HTML a Lighthouse | `cd0fd62` | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadí, text, odkazy a okraje se přepnou na tmavou paletu, kontrast zůstává čitelný | Ano |
| prefers-contrast: more | Barvy přejdou na černou/bílou, okraje a podtržení zesílí, stíny zmizí | Ano |
| prefers-reduced-motion: reduce | Plynulé scrollování a přechody/animace se vypnou, hover neposouvá kartu | Ano |
| prefers-reduced-transparency: reduce | Poloprůhlednost a blur na kartách zmizí, pozadí je plné | Ano |
| forced-colors: active | Použijí se systémové barvy, okraje, odkazy a fokus zůstávají viditelné | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (`img` v O mně a v projektech) mají výstižný atribut `alt`; favicon je dekorativní v kontextu hlavičky prohlížeče. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé audio/video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Struktura je vyjádřena sémanticky: `header`, `nav`, `main`, `section`, `article`, `footer`, nadpisy, tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá vizuálnímu a logickému pořadí obsahu. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny ani význam se nespolehají jen na barvu, tvar nebo polohu. |
| 1.3.4 | Orientation | AA | Nevztahuje se | Stránka neomezuje orientaci zařízení. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro údaje o uživateli. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišené také podtržením, ne jen barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává audio. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text a odkazy používají barevné tokeny s dostatečným kontrastem ve světlém i tmavém režimu; skip link má kontrast 9,01:1. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti jsou v `rem`/`em`/`clamp`, stránka je použitelná při zvětšení na 200 %. |
| 1.4.5 | Images of Text | AA | Splněno | Text je vykreslený jako text, ne jako obrázek. |
| 1.4.10 | Reflow | AA | Splněno | Na šířce 320 CSS px nevzniká vodorovný posuv; obsah se přizpůsobí. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet/tabulky, focus outline a ovládací prvky mají kontrast alespoň 3:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Rozestupy textu lze upravit bez ztráty obsahu (bez pevné výšky kontejnerů). |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Obsah se při hover/focus neobjevuje ani neschovává způsobem, který by nebylo možné ovládat. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a skip link jsou ovladatelné klávesnicí (Tab/Shift+Tab/Enter). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus se na stránce nezachytává, lze projít celou stránku. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje jednoklávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující nebo blikající obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikání. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je skip link „Přejít na obsah“ vedoucí na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má smysluplný titulek „Tomáš Špalek – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí obsahu: skip link, navigace, odkazy v obsahu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jsou srozumitelné (názvy sekcí, e-mail, GitHub, Instagram, zdrojový kód hry). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkový web s jednou stránkou a navigací na sekce. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky (caption tabulky, aria-label navigace) popisují obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | Fokus je viditelný přes `:focus-visible` outline. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá sticky prvky překrývající fokus. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani gestová ovládání. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Interakce jsou standardní odkazy bez vlastních pointer handlerů. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nevyužívá ovládání pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nevyžaduje tažení. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají minimální výšku 2,75rem a dostatečný padding. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `html` má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Stránka neobsahuje delší pasáže v jiném jazyce. |
| 3.2.1 | On Focus | A | Splněno | Přesun fokusu nespouští neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jednu stránku bez opakované navigace mezi stránkami. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky (odkazy, karty, sekce) jsou použité konzistentně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neposkytuje mechanismy nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formulářové ověření. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formulářové ověření. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní/finanční/data transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokový formulář. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlášení ani autentizaci. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použité prvky jsou nativní HTML (`a`, `nav`, `table`, `img`), názvy a role jsou dostupné. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje stavové zprávy bez přesunu fokusu. |
