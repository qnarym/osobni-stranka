# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors / Contrast Errors) | 0 / 0 (kontrola v rozšíření WAVE) | 0 / 0 |
| Test klávesnicí | Skip link fungoval, ale fokus po přeskočení nebyl jednoznačně na hlavním obsahu; bez dalších pastí | Skip link přenese fokus na `main`, pořadí Tab je logické, fokus je viditelný, bez pasti |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Cíl skip linku (`main`) neměl `tabindex="-1"`, fokus se po přeskočení nespolehlivě přesunul na obsah | Test klávesnicí (Tab, Enter na skip link) | `e9efeda` | 2.4.1 |
| Alternativní text portrétu byl jen jméno, málo popisný | Kontrola `alt` u obrázků | `1dd492f` | 1.1.1 |
| Odkaz „Zdrojový kód hry na GitHubu“ byl mimo kontext málo konkrétní | Kontrola srozumitelnosti odkazů | `4134165` | 2.4.4 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadí, text, odkazy a okraje se přepnou na tmavou paletu; kontrast zůstává dostatečný | Ano |
| prefers-contrast: more | Barvy přejdou na černou/bílou, okraje a podtržení zesílí, stíny zmizí | Ano |
| prefers-reduced-motion: reduce | Plynulé scrollování a přechody/animace se vypnou, hover neposouvá kartu | Ano |
| prefers-reduced-transparency: reduce | Poloprůhlednost a blur na kartách zmizí, pozadí je plné | Ano |
| forced-colors: active | Použijí se systémové barvy, okraje, odkazy a fokus zůstávají viditelné | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obsahové obrázky mají výstižný `alt` (`img/tomas-spalek.jpg`, `img/opravar-matrixu.jpg`, `img/akcni-kamera.jpg`, `img/tomino-jumper.jpg`). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé audio/video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantika: `header`, `nav`, `main`, `section`, `article`, `footer`, jeden `h1`, `h2/h3` bez přeskoku, tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | DOM pořadí odpovídá vizuálnímu pořadí (hlavička, obsah, projekty, dovednosti, kontakt, patička). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Nic se nespoléhá jen na barvu/tvar/polohu; odkazy jsou podtržené, sekce mají textové nadpisy. |
| 1.3.4 | Orientation | AA | Nevztahuje se | Orientace není omezena (responzivní layout). |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Nejsou zde formulářová pole sbírající údaje o uživateli. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou rozpoznatelné i podtržením (`text-decoration`), ne jen barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává audio. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu a odkazů splňuje AA v light i dark režimu (ověřeno výpočtem/Lighthouse; skip link 9,01:1). |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti jsou v `rem/em/clamp`, layout je použitelný při 200 % zoomu. |
| 1.4.5 | Images of Text | AA | Splněno | Text je vykreslen jako HTML text, ne jako obrázek textu. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 CSS px nevzniká vodorovný posuv. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet/tabulky, focus outline a interaktivní prvky mají dostatečný kontrast (>= 3:1). |
| 1.4.12 | Text Spacing | AA | Splněno | Text používá pružné rozestupy a kontejnery bez pevné výšky; obsah se nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Při hover/focus se nezobrazuje další překryvný obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky (skip link, navigace, odkazy v kontaktu/projektu) jsou dostupné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus se nezachytává v žádné části stránky. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Nejsou zde časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Není zde automaticky se měnící/blikající obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Žádné blikání. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link `Přejít na obsah` vede na `#obsah`; `main` má `tabindex="-1"` pro spolehlivý přesun fokusu. |
| 2.4.2 | Page Titled | A | Splněno | `<title>Tomáš Jan Špalek – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí Tab odpovídá vizuálnímu/logickému pořadí DOM. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy mají srozumitelný text (sekce, mailto, GitHub profil, Instagram, zdrojový kód hry Tomino Jumper). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jednostránkový web (jedna URL) s navigací na kotvy. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy sekcí a `caption` tabulky popisují obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` má výrazný outline. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Žádný sticky/fixed prvek nepřekrývá fokusovaný prvek. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Nejsou vyžadována gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Interakce jsou nativní odkazy (standardní chování). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nevyužívá se ovládání pohybem. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Žádné přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají minimální výšku 2.75rem a padding. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Obsah je česky, bez delších cizojazyčných částí. |
| 3.2.1 | On Focus | A | Splněno | Fokus nemění kontext. |
| 3.2.2 | On Input | A | Nevztahuje se | Žádné formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jedna stránka. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné komponenty (karty, odkazy, sekce) jsou použité konzistentně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neposkytuje mechanismy pomoci. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Žádný formulář. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Žádné právní/finanční/datové odesílání. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Žádný vícekrokový proces. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Žádná autentizace. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní HTML prvky nesou jméno/roli/hodnotu; odkazy a obrázky mají přístupné názvy. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Nejsou zobrazovány stavové zprávy. |
