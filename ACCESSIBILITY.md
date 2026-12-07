# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 86 | 100 |
| WAVE (Errors a Contrast Errors) | 1 Error, 2 Contrast Errors | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Chybějící popis odkazu na GitHub | Průchod celou stránkou bez problémů |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Chybějící atribut `alt` u obrázku třetího projektu (`img/donutt.jpg`) | WAVE / Lighthouse | `7f9669b` | 1.1.1 |
| Nevýstižný text odkazu „kliknete zde“ v sekci Kontakt | WAVE / kontrola odkazů | `35d0d91` | 2.4.4 |
| Nízký kontrast šedého textu (`#999999`) v sekci Kontakt | WAVE (Contrast Errors) | `ce83219` | 1.4.3 |
| Nízký kontrast odkazu při najetí myší (`a:hover` barva `#8ab4f8`) | DevTools (stav `:hover`) | `eddbe50` | 1.4.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka i posuvníky se přepnuly do tmavého pozadí se světlým textem a dostatečným kontrastem. | Ano |
| prefers-contrast: more | Nastavil se nejvyšší černobílý kontrast, výrazné okraje prvků a podtržení všech odkazů. | Ano |
| prefers-reduced-motion: reduce | Animace i plynulé přechody odkazů a rolování se vypnuly. | Ano |
| prefers-reduced-transparency: reduce | Průhledné pozadí karet se nahradilo plnou neprůhlednou barvou. | Ano |
| forced-colors: active | Stránka převzala systémové barvy a stíny nahradila viditelnými okraji. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (`ja.jpg`, `donut.jpg` až `projektwithcer.jpg`) mají výstižný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný zvukový ani video záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Struktura je tvořena sémantickými značkami (`header`, `nav`, `main`, `section`, `article`, `footer`), správnou hierarchií nadpisů `h1`–`h3` a tabulkou s `caption` a `<th scope="col/row">`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému a vizuálnímu pořadí čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a popisy na stránce nespoléhají pouze na tvar, barvu nebo polohu prvku. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje na výšku i na šířku bez omezení orientace obrazovky. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné vstupní formulářové prvky. |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným nositelem informace, odkazy jsou odlišeny i podtržením a kontextem. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Veškerý text i odkazy (včetně `:hover` a tmavého režimu) mají kontrastní poměr alespoň 4,5 : 1. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti a rozestupy jsou definovány v relativních jednotkách (`em`, `rem`) a text lze zvětšit na 200 % bez ztráty obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je zapsán přímo v HTML, nepoužívají se obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Stránka se přizpůsobí šířce 320 px i přiblížení na 400 % bez vodorovného posouvání. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet, tabulky a indikátor fokusu mají dostatečný kontrast vůči pozadí (alespoň 3 : 1). |
| 1.4.12 | Text Spacing | AA | Splněno | Při úpravě řádkování a rozestupů písmen či slov nedochází k oříznutí ani překrývání textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí myší nebo zaměření se na stránce nezobrazuje žádný dodatečný vyskakovací obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a skip link lze plně ovládat pomocí klávesnice (`Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus klávesnice nikde neuvízne a lze se volně pohybovat vpřed i vzad (`Shift + Tab`). |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící nebo blikající obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční odkaz `.skip-link` („Přejít na obsah“) pro přeskočení navigace. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má výstižný titulek `<title>` se jménem autora a označením osobní stránky. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí zaměření klávesnicí sleduje logické pořadí sekcí od hlavičky po patičku. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty všech odkazů (navigace, e-mail, profil na GitHubu) jasně popisují svůj cíl. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoli o web složený z více samostatných stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy `h1`–`h3` a popisky sekcí přesně vystihují obsah jednotlivých částí. |
| 2.4.7 | Focus Visible | AA | Splněno | Při ovládání klávesnicí je aktuálně zaměřený odkaz vždy zřetelně viditelný. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není žádná pevně ukotvená lišta (`position: sticky` ani `fixed`), která by mohla zakrýt prvek se zaměřením. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani složitá gesta ukazatelem. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až při uvolnění tlačítka myši nebo dotyku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty všech odkazů odpovídají jejich přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka se neovládá pohybem ani nakláněním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetahováním (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají dostatečné mezery (`gap`) a velikost klikací plochy splňuje minimum 24 × 24 px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Jazyk dokumentu je správně nastaven v atributu `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Celý obsah stránky je psán jednotně v českém jazyce. |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku nevyvolává žádnou neočekávanou změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky měnící nastavení. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je umístěna v hlavičce ve stálém pořadí položek. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy a sekce jsou na celé stránce označeny a stylovány jednotně. |
| 3.2.6 | Consistent Help (nové) | A | Splněno | Kontaktní údaje (e-mail a odkaz na GitHub) jsou přehledně dostupné v sekci Kontakt. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce nejsou žádné vstupní formuláře. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky vyžadující zadání dat. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce nejsou žádné vstupní formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná právní ani finanční data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový formulář ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje žádné přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Všechny prvky používají nativní sémantické značky HTML se správnou rolí a názvem. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy. |