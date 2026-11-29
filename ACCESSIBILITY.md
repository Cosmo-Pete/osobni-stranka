# Zpráva o přístupnosti

Zpráva shrnuje testování přístupnosti osobní stránky: výsledky nástrojů, nalezené
problémy s hashi commitů, které je opravily, test media rules a kritéria WCAG 2.2.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 (měřeno lokálně v Chrome před opravami) | 100 (24/24 úspěšných kontrol, 0 selhání) |
| WAVE (Errors a Contrast Errors) | neměřeno, nálezy jsem našel vlastní kontrolou | 0 Errors, 0 Contrast Errors, 2 Alerts (Long alternative text u dvou delších popisů obrázků, záměrně ponecháno), AIM Score 10/10 |
| Test klávesnicí | Po Enteru na skip linku se fokus nepřesunul na obsah (nález `b2dc6fe`); tabulka při 320 px nešla posouvat (nález `2520d1f`) | Skip link se po prvním Tabu zobrazí a přesune fokus na obsah, všechny odkazy mají viditelný žlutý rámeček fokusu, tabulka se při 320 px dá posouvat šipkami, fokus se nikde nezasekne |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Kontrast barvy odkazů byl jen 4,0 až 4,2 : 1 (potřeba 4,5 : 1) | Vlastní výpočet kontrastu barev odkazů vůči pozadí | `977e0b9` | 1.4.3 |
| Cíl skip linku (`<main>`) nebylo možné fokusovat, takže po Enteru se fokus nepřesunul | Test klávesnicí a kontrola cíle odkazu | `b2dc6fe` | 2.4.1, 2.4.3 |
| Tabulka při zoomu 400 % (320 px) lámala slova uprostřed a obsah se nevešel | Test šířky 320 px a zoomu 400 % | `2520d1f` | 1.4.10 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, světlejší modré odkazy, tmavé karty | V pořádku, kontrast textu a odkazů zůstává dostatečný |
| prefers-contrast: more | Čistě černý text na bílé, tmavší modré odkazy, černé 2px okraje karet, karty bez průhlednosti a rozmazání | V pořádku, okraje a text jsou výrazně čitelnější |
| prefers-reduced-motion: reduce | Karty se při načtení neanimují a stránka se při kliknutí na odkaz v menu neposouvá plynule, ale skočí rovnou | V pořádku |
| prefers-reduced-transparency: reduce | Karty v Projektech mají plné neprůsvitné pozadí a bez rozmazání | V pořádku, text na kartách je dobře čitelný |
| forced-colors: active | Barvy převezme systém (černý text na bílém, okraje karet a odkazy v systémových barvách) | V pořádku, obsah zůstává čitelný |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Ve sloupci Stav je u každého kritéria jedno ze dvou slov:

- **Splněno**: v posledním sloupci je uvedeno, kde a jak je kritérium splněno.
- **Nevztahuje se**: v posledním sloupci je uvedeno, proč se kritérium na stránku nevztahuje.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny 4 obrázky mají popisný `alt`; ikony ani dekorace na stránce nejsou. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou videa se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou videa. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce nejsou živé přenosy. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou videa. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky `header`, `nav`, `main`, `section`, `footer`, nadpisy h1 až h3, seznamy `ul`, tabulka s `caption` a `th`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá vizuálnímu pořadí (úvod, O mně, Projekty, Dovednosti, Kontakt). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny se nespoléhají na tvar, barvu ani polohu, žádné takové pokyny na stránce nejsou. |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku, orientaci nezamyká. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář ani pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy se odlišují i podtržením, nejen barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu a odkazů je alespoň 4,5 : 1 ve světlém i tmavém režimu (oprava `977e0b9`), Lighthouse i WAVE hlásí 0 chyb kontrastu. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti jsou v `rem` a `em`, text jde zvětšit na 200 % bez ztráty obsahu a bez vodorovného posuvníku. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je skutečný text, ilustrace neobsahují text. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px není vodorovný posuv stránky, tabulka se posouvá v obalu (oprava `2520d1f`). |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus má obrys s dostatečným kontrastem a okraje karet se při vyšším kontrastu zesilují, na stránce nejsou ovládací prvky bez obrysu. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvětšených mezerách (řádek 1,5, písmena 0,12 em, slova 0,16 em) se nic neořezává ani nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Na stránce se při najetí ani fokusu nezobrazuje žádný doplňkový obsah (tooltipy). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Vše je ovladatelné klávesnicí, tabulka s posuvem má `tabindex="0"`. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při testu klávesnicí se fokus nikde nezasekne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná animace karet proběhne jednou při načtení a při `prefers-reduced-motion` se vypíná; nic se nepohybuje trvale. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nic nebliká. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přeskočit na obsah“ vede na `main`, které je fokusovatelné (oprava `b2dc6fe`). |
| 2.4.2 | Page Titled | A | Splněno | Stránka má `<title>` „Petr Pospíchal – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí obsahu: skip link, navigace, obsah. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy v navigaci mají srozumitelný text (O mně, Projekty, Dovednosti, Kontakt) a e-mailový odkaz je popsán textem. |
| 2.4.5 | Multiple Ways | AA | Splněno | Navigace s odkazy na všechny sekce a skip link. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky jsou stručné a popisují obsah sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | Každý prvek má při fokusu výrazný černý obrys se žlutým halo (`:focus-visible`). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Hlavička ani jiné prvky nejsou připnuté (`sticky`/`fixed`), takže fokus nic nezakrývá. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícebodová ani tahová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardním kliknutím (až při uvolnění tlačítka), nic se nespouští při stisku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nepoužívá ovládání pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádná funkce vyžadující tažení. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Cíle klepnutí mají dostatečnou velikost a rozestupy, Lighthouse tuto kontrolu splnil. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Celý text je česky, názvy projektů jsou vlastní jména. |
| 3.2.1 | On Focus | A | Splněno | Fokus na prvek nevyvolá změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou vstupní pole ani formuláře. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Je jen jedna stránka s jednou navigací. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky se chovají a vypadají stejně, např. všechny karty projektů. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka je jediná a nemá opakovanou nápovědu ani kontaktní mechanismus napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou formuláře. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou formuláře. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Na stránce se neodesílají žádná právní ani finanční data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce se nezadávají žádné údaje opakovaně. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se nativní prvky (odkazy, tabulka), vlastní ovládací prvky nejsou. Obal tabulky má `role="region"` a název. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují stavové zprávy. |
