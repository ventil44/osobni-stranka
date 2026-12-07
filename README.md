# Osobní stránka

Osobní webová stranka

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `@media (min-width: 40em / 60em / 80em)` | Srovná menu do řádku, rozdělí projekty do sloupců a omezí šířku stránky, aby se web dobře četl na mobilu i velkém monitoru. |
| `@media (prefers-color-scheme: dark)` | Přepne stránku i posuvníky do tmavých barev, aby ve tmě neoslňovala. |
| `@media (prefers-contrast: more)` | Nastaví nejvyšší černobílý kontrast, zvýrazní rámečky a podtrhne odkazy pro snadnější čtení. |
| `@media (prefers-reduced-motion: reduce)` | Vypne animace a plynulé posouvání, aby pohyb na stránce nerušil citlivé uživatele. |
| `@media (prefers-reduced-transparency: reduce)` | Nahradí průhledné pozadí karet plnou barvou, aby byl text vždy jasně čitelný. |
| `@media (forced-colors: active)` | Přepne web do systémových barev a nahradí stíny viditelnými okraji pro režim vysokého kontrastu ve Windows. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Spojí tmavé pozadí s čistě bílým textem a silnými rámečky pro maximální čitelnost ve tmavém režimu. |