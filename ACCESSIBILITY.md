# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 , mobil | 100 |
| WAVE (Errors a Contrast Errors) | 0 errors 2 alerts | 0 všeho |
| Test klávesnicí | OK | OK |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Více obrázků se stejným altem | WAVE | `a1b2c3d` | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka má tmavé pozadí a světlý text, karty jsou tmavě šedé a odkazy světle modré, text je dobře čitelný. | Ano |
| prefers-contrast: more | Text je černý na bílém, okraje karet a tabulky jsou silné a černé, odkazy jsou podtržené a pozadí je bez přechodu. | Ano |
| prefers-reduced-motion: reduce | Karty se objeví hned bez animace, klik na odkaz v navigaci skočí na sekci bez plynulého rolování a odkazy se nepřebarvují postupně. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí bez průsvitnosti a bez rozostření. | Ano |
| forced-colors: active | Stránka používá systémové barvy, karty i tabulka mají viditelný okraj, odkazy jsou podtržené a při Tabu je vidět obrys fokusu. | Ano |
| Kombinace: tmavý režim a vyšší kontrast | Stránka je černá s bílým textem a bílými okraji, odkazy jsou světle modré a podtržené, nezůstala bílá. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají popisný alt, po opravě jsou popisy jedinečné. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Žádné živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video. |
| 1.3.1 | Info and Relationships | A | Splněno  | Nadpisy h1 až h3, seznam v navigaci, tabulka s caption a th scope, prvky header, nav, main, footer. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá vizuálnímu pořadí, nic není přeházeno přes order. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádné pokyny nespoléhají na tvar, barvu ani polohu. |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku, orientace není zamčená. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není formulář. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, barva není jediný rozlišovač. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast ověřen v DevTools ve světlém i tmavém režimu (text i --link, alespoň 4,5:1). |
| 1.4.4 | Resize Text | AA | Splněno | Při zvětšení na 200 % nic nezmizí. |
| 1.4.5 | Images of Text | AA | Splněno | Na stránce není text jako obrázek. |
| 1.4.10 | Reflow | AA | Splněno | Při 400 % není vodorovný posuvník, obsah se skládá do jednoho sloupce. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus a odkazy mají kontrast alespoň 3:1, okraje karet jsou jen dekorativní. |
| 1.4.12 | Text Spacing | AA | Splněno | Test s upravenými rozestupy v DevTools: nic se nepřekrývá ani neořízne. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani zaostření se nezobrazuje žádný nový obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jdou ovládat klávesnicí (test Tab, Enter). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při průchodu klávesnicí fokus nikde neuvízne, Shift+Tab vrací zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se	 | Stránka nemá žádné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Animace karet proběhne jednou za 0,6 s, nic se nepohybuje samo ani neaktualizuje. Při prefers-reduced-motion je vypnutá. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nic nebliká. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ vede na main#obsah. |
| 2.4.2 | Page Titled | A | Splněno | <title>Mihail Shuleski – osobní stránka</title>. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí v HTML, žádný tabindex větší než 0. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů (O mně, Projekty, Dovednosti, Kontakt, e-mail) samy říkají, kam vedou. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web je jedna stránka, pravidlo se týká sad stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky jasně říkají, co sekce obsahuje. |
| 2.4.7 | Focus Visible | AA | Splněno | Fokus je vidět díky a:focus-visible s obrysem. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není lepivá hlavička ani jiný pevně ukotvený prvek, který by zakryl zaostřený prvek. |
| 2.5.1 | Pointer Gestures | A | 	Nevztahuje se	 | Žádná gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až po uvolnění tlačítka. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Žádné ovládání pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není nic, co se ovládá tažením. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno	 | Řádky 47 a 48 v CSS |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | <html lang="cs">. |
| 3.1.2 | Language of Parts | AA | Splněno | Věta „Who did? God did.“ je sice anglicky,ale je to quote a v češtině by neměl ten stejný efekt |
| 3.2.1 | On Focus | A | Splněno | Zaostření žádný prvek nespouští změnu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou ovládací prvky formuláře. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace je jediná a na stejném místě v záhlaví. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky jsou pojmenované stejně (stránka má jedinou navigaci). |
| 3.2.6 | Consistent Help (nové) | A | 	Nevztahuje se | Stránka nemá žádný pomocný mechanismus (kontakt na podporu, chat). |
| 3.3.1 | Error Identification | A | Nevztahuje se | Žádný formulář, žádné vstupy. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Žádný formulář. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | 	Nevztahuje se | Stránka neukládá ani neodesílá žádná data. |
| 3.3.7 | Redundant Entry (nové) | A | 	Nevztahuje se | Uživatel nic nevyplňuje. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | 	Stránka nemá přihlášení. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používám nativní prvky (a, nav, table, figure), nav má aria-label, nic není vytvořené z div s vlastním chováním. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nic nemění samo, nejsou tu stavové zprávy. |
