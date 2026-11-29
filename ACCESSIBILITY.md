# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 92 / 100 (chybějící styly pro skip-link a focus) | 100 / 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 3 Alerts (prázdný alt u projektů) | 0 Errors, 0 Contrast Errors, 0 Alerts |
| Test klávesnicí | Skip-link byl stále viditelný, chyběl výrazný :focus-visible | Skip-link se zobrazí po stisku Tab, všechny odkazy mají jasný obrys |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Chybějící styly pro skip link a viditelné zaměření (`:focus-visible`) | Test klávesnicí a kontrola CSS | `b9ee5f0` | 2.4.1, 2.4.7 |
| Syntaktická chyba `bordex-box` a vodorovné přetečení při zvětšení | Validátor CSS a test přiblížení na 400 % | `2f7f149` | 1.4.10 |
| Prázdný atribut `alt` u ilustračních obrázků projektů a chybějící `.container` | WAVE (Alerts) a ruční kontrola HTML | `d97b6d9` | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí (`#121212`), světlý text (`#f1f1f1`) a tmavé posuvníky (`color-scheme: dark`) | Ano |
| prefers-contrast: more | Čistě bílé pozadí s černým písmem (kontrast AAA), silnější okraje prvků a odstraněné stíny | Ano |
| prefers-reduced-motion: reduce | Vypnuté animace karet (`fadeIn`), přechody při najetí i plynulé rolování stránky | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet a rozostření (`backdrop-filter`) se nahradí plnou barvou | Ano |
| forced-colors: active | Stránka převezme systémové barvy (`Canvas`, `CanvasText`, `LinkText`) a zobrazí výrazné okraje karet a fokusu | Ano |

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
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky v sekci O mně i Projekty mají výstižný atribut alt. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvukový ani video záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádné živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické prvky (header, nav, main, section, article, footer), nadpisy h1–h3 bez vynechání a tabulka s caption a th scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML kódu odpovídá logickému pořadí čtení na stránce. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a navigace se nespoléhají pouze na tvar, barvu, velikost nebo polohu. |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku bez uzamčení orientace displeje. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné formulářové prvky pro zadávání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou kromě barvy odlišeny také podtržením (text-decoration: underline). |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu vůči pozadí přesahuje 4,5:1 ve světlém (15,9:1) i tmavém režimu (16,7:1). |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma a mezer jsou v relativních jednotkách rem a při 200% zvětšení se nic neztratí. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý obsahový text je zapsán přímo v HTML, nikoli formou obrázků. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % se rozvržení přeskupí do jednoho sloupce bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet, buněk tabulky i rámeček :focus-visible mají dostatečný kontrast vůči pozadí. |
| 1.4.12 | Text Spacing | AA | Splněno | Při navýšení line-height, letter-spacing a word-spacing v DevTools nedochází k oříznutí ani překrytí textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší nebo zaměření nezobrazuje žádný dodatečný vyskakovací obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy v navigaci a kontaktu lze ovládat pouze klávesnicí (Tab, Shift+Tab, Enter). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus klávesnice nikde neuvízne a lze projít celou stránku od začátku až na konec i zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce neběží žádný automaticky se pohybující nebo aktualizující obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční odkaz .skip-link („Přejít na obsah“), který přeskočí hlavičku a navigaci. |
| 2.4.2 | Page Titled | A | Splněno | Dokument obsahuje výstižný element title se jménem a popisem stránky. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí přechodu fokusu při stisku klávesy Tab odpovídá logické struktuře stránky. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy (O mně, Projekty, Dovednosti, Kontakt, e-mail) dávají smysl i samy o sobě. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoli o rozsáhlý web s více samostatnými podstránkami. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce (h2) i jednotlivé karty projektů (h3) mají jasné a popisné nadpisy. |
| 2.4.7 | Focus Visible | AA | Splněno | Pravidlo :focus-visible vykresluje výrazný 3px rámeček kolem aktuálně zaměřeného prvku. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není fixní ani sticky hlavička, takže zaměřený prvek není nikdy ničím zakrytý. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani složitá gesta ukazatelem. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až při uvolnění kliknutí (událost click), akci lze zrušit odjetím kurzoru. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se přesně shoduje s jejich přístupným názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka neobsahuje funkce ovládané pohybem nebo nakláněním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané tažením (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají padding: 0.75rem a rozestupy gap, takže přesahují minimální velikost 24×24 px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Element html má nastavený atribut lang="cs". |
| 3.1.2 | Language of Parts | AA | Splněno | Text je psán česky a názvy projektů nevyžadují přepnutí jazyka čtečky. |
| 3.2.1 | On Focus | A | Splněno | Samotné zaměření prvku klávesnicí nevyvolá přesměrování ani jinou neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je umístěna jednotně v záhlaví stránky se stálým pořadím položek. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejnou funkcí (karty projektů, odkazy) mají jednotný vzhled i označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Na stránce není žádný prvek nápovědy ani podpory. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícekrokový proces s opakovaným zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není žádné přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny odkazy, nadpisy i tabulka používají nativní HTML prvky se správnou rolí a názvem. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy. |