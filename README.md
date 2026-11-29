# Osobní stránka

Jednoduchý responzivní osobní web vytvořený v čistém HTML5 a CSS v souladu se standardem WCAG 2.2 na úrovni AA.

## Nasazená verze

Stránka je dostupná na GitHub Pages: **https://kuznarsky.github.io/osobni-stranka/**

## Přehled použitých CSS Media rules

| Media rule | Co se mění a proč |
| :--- | :--- |
| `@media (min-width: 40em / 60em / 80em)` | Přeskupuje navigaci a karty z jednoho sloupce do více sloupců (mobile-first), aby se rozvržení přizpůsobilo šířce displeje bez vodorovného posuvníku. |
| `@media (prefers-color-scheme: dark)` | Přepíná CSS proměnné barev na tmavé pozadí a světlý text, aby stránka neoslňovala uživatele s nastaveným tmavým režimem systému. |
| `@media (prefers-contrast: more)` | Zvyšuje kontrast barev na úroveň AAA, zesiluje okraje a odstraňuje stíny i obrázky na pozadí pro lepší čitelnost. |
| `@media (prefers-reduced-motion: reduce)` | Vypíná animace karet, přechody odkazů a plynulé rolování, aby pohyb nevyvolával nevolnost u citlivých uživatelů. |
| `@media (prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledné pozadí karet a `backdrop-filter` plnou barvou, aby byl text za všech okolností dobře čitelný. |
| `@media (forced-colors: active)` | Nastavuje systémové barvy (`Canvas`, `CanvasText`, `LinkText`, `Highlight`) a viditelné okraje i fokus pro režim vysokého kontrastu ve Windows. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Zajišťuje, že při současném zapnutí tmavého režimu a vyššího kontrastu zůstane pozadí černé s bílým písmem místo přepnutí do světlého režimu. |

## Zpráva o přístupnosti

Podrobné vyhodnocení kritérií WCAG 2.2 úrovně A a AA a záznam opravených nálezů naleznete v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).