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
| prefers-color-scheme: dark | TODO | TODO |
| prefers-contrast: more | TODO | TODO |
| prefers-reduced-motion: reduce | TODO | TODO |
| prefers-reduced-transparency: reduce | TODO | TODO |
| forced-colors: active | TODO | TODO |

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
| 2.1.1 | Keyboard | A | TODO | TODO |
| 2.1.2 | No Keyboard Trap | A | TODO | TODO |
| 2.1.4 | Character Key Shortcuts | A | TODO | TODO |
| 2.2.1 | Timing Adjustable | A | TODO | TODO |
| 2.2.2 | Pause, Stop, Hide | A | TODO | TODO |
| 2.3.1 | Three Flashes or Below Threshold | A | TODO | TODO |
| 2.4.1 | Bypass Blocks | A | TODO | TODO |
| 2.4.2 | Page Titled | A | TODO | TODO |
| 2.4.3 | Focus Order | A | TODO | TODO |
| 2.4.4 | Link Purpose (In Context) | A | TODO | TODO |
| 2.4.5 | Multiple Ways | AA | TODO | TODO |
| 2.4.6 | Headings and Labels | AA | TODO | TODO |
| 2.4.7 | Focus Visible | AA | TODO | TODO |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | TODO | TODO |
| 2.5.1 | Pointer Gestures | A | TODO | TODO |
| 2.5.2 | Pointer Cancellation | A | TODO | TODO |
| 2.5.3 | Label in Name | A | TODO | TODO |
| 2.5.4 | Motion Actuation | A | TODO | TODO |
| 2.5.7 | Dragging Movements (nové) | AA | TODO | TODO |
| 2.5.8 | Target Size (Minimum) (nové) | AA | TODO | TODO |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | TODO | TODO |
| 3.1.2 | Language of Parts | AA | TODO | TODO |
| 3.2.1 | On Focus | A | TODO | TODO |
| 3.2.2 | On Input | A | TODO | TODO |
| 3.2.3 | Consistent Navigation | AA | TODO | TODO |
| 3.2.4 | Consistent Identification | AA | TODO | TODO |
| 3.2.6 | Consistent Help (nové) | A | TODO | TODO |
| 3.3.1 | Error Identification | A | TODO | TODO |
| 3.3.2 | Labels or Instructions | A | TODO | TODO |
| 3.3.3 | Error Suggestion | AA | TODO | TODO |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | TODO | TODO |
| 3.3.7 | Redundant Entry (nové) | A | TODO | TODO |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | TODO | TODO |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | TODO | TODO |
| 4.1.3 | Status Messages | AA | TODO | TODO |
