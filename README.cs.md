# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní · **Offline:** plně (žádné síťové požadavky; hlasový čtenář používá hlasy nainstalované v zařízení)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Fikce / spekulace.** Literární dílo; vědecké poznámky mají sloužit jako vysvětlení a nenahrazují akademické zdroje.

Spekulativní povídka o teorii strun, čitelná v 8 jazycích (rumunština, angličtina, francouzština, němčina, španělština, portugalština, italština, maďarština), s hlasovým čtenářem a možnostmi přístupnosti.

**Živě:** https://chiuta.github.io/Nota-Zero/

![Snímek obrazovky](screenshot.en.png)

## Synopse

Zara, patnáctiletá dívka, která se pořád ptá „ale odkud se vzal ten bod?“, se vydává na Měsíc, když její otec, fyzik Emil Voss, zmizí uvnitř Velkého kvantového urychlovače. Když projde otvorem v sále urychlovače, ocitne se mezi kosmickými membránami, kde se dozví, že Velký třesk nebyl bod, ale dotyk dvou obrovských světů — a že jsme „vesmír, který se dívá na vesmír“.

### Ukázka (kapitola I, „Špatná otázka“)

> Zaře bylo patnáct a měla modrý sešit s ošoupanými deskami, do kterého sbírala nezodpovězené otázky. Některé měly dvě slova. Jiné se táhly přes celou stránku a končily třemi vykřičníky. Společné měly to, že je nikdo jiný nepoložil a že pokaždé, když je položila — ve třídě, u večeře, po telefonu otci — dostala zpět buď dlouhé ticho, nebo úsměv, který znamenal: *to je ale zajímavé dítě*. Zara toho úsměvu měla dost.
>
> Otázka, kterou kladla stále dokola, v různých podobách, byla vždycky táž:
>
> „Ale odkud se vzal ten bod?“

(Synopse a ukázka jsou převzaty z povídky v `index.html`; překlady kromě rumunštiny vznikly s pomocí umělé inteligence.)

## Stažení: EPUB a PDF

- **EPUB (povídka, 9 kapitol + vědecké poznámky), jeden soubor na jazyk:** `carte/Nota-Zero-poveste-<lang>.epub`, kde `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. Generuje se z textu v `index.html` příkazem `python3 scripts/build_epub.py` (pouze standardní knihovna, bez sítě). Italská, španělská, portugalská, německá a maďarská verze jsou překlady s pomocí umělé inteligence, neověřené rodilými mluvčími.
- **PDF (kompletní série o 41 svazcích, rumunsky, 478 stran):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Poznámka: `index.md` je dřívější verze povídky v Markdownu a může se lišit od textu v `index.html`, který je referenční.
- **Z aplikace:** tlačítko 📖 v horní liště vygeneruje a stáhne EPUB aktivního jazyka přímo z textu stránky (lokálně, bez sítě, ručně psaný ZIP, bez knihovny). Kontroluje to `tests/epub-in-app.test.mjs`: platný ZIP/XML a stejné kapitoly jako v `carte/`.

## Co to je

Nota Zero je povídka Alexandru Ionuț Chiuțy (2026), prezentovaná jako čtecí stránka v jediném souboru (`index.html`). Podle stránky jde o „spekulativní fikci · teorii strun · 2087“ s dobou čtení asi 18 minut, v osmi jazycích (RO · EN · FR · IT · ES · PT · DE · HU). Začíná slovy: „Před Velkým třeskem něco bylo. Nikdo neví co. Zara to hodlá zjistit.“ Úplný text je součástí souboru spolu s vědeckými poznámkami.

## Funkce

- Rozhraní a úplný text v 8 jazycích (RO, EN, FR, IT, ES, PT, DE, HU): povídka (9 kapitol) a „Vědecké poznámky“ existují v každém jazyce; italský, španělský, portugalský, německý a maďarský překlad vznikly s pomocí umělé inteligence a nebyly ověřeny rodilými mluvčími; okamžité přepínání mezi jazyky.
- Kapitoly: I · Špatná otázka, Intermezzo · Otec, II · Hudba před zvuky, III · Membrána, IV · Před první sekundou, V · Struny, VI · Zrcadlo vesmíru, VII · Návrat, Epilog · 17. května 2087, plus sekce „Vědecké poznámky“.
- Nabídka „Kapitoly“ s přímou navigací; tlačítko „↑“ pro návrat nahoru; mobilní nabídka.
- Hlasové čtení (🔊) pomocí syntézy řeči prohlížeče (Web Speech API): tlačítko ▶ u každé kapitoly, přehrávač s pozastavením, zastavením, přeskakováním mezi pasážemi, rychlostí (1×) a výběrem hlasu.
- Tisk (🖨).
- „Pokračovat ve čtení“: při další návštěvě, pokud jste dříve četli dál než první kapitolu, se objeví nenápadný pruh „Skončili jste u …“ s tlačítky Pokračovat a Zavřít (řídí se zvoleným jazykem).
- Panel přístupnosti (⚙): velikost textu (A− / A+), písmo pro dyslexii (Atkinson Hyperlegible), mezery mezi písmeny/slovy/řádky/odstavci, stín textu, úzký sloupec, podtržení odkazů, vysoký kontrast, světlý režim, sépiový režim (světle béžové pozadí s hnědým textem), bez animací, čtecí vodítko, režimy pro barvoslepost (protanopie, deuteranopie, tritanopie) a „Obnovit všechna nastavení“.
- Animace na pozadí (canvas) v záhlaví, kterou lze vypnout volbou „Bez animací“.

- **Živé poznámky (2.0.0):** pět vědeckých poznámek (struny, kompaktifikované dimenze, srážející se brány, graviton, holografický princip) se otevírá jako malé interaktivní simulace vedle pasáže, která je evokuje, i v sekci poznámek; schematické ilustrace, nikoli v měřítku. Text povídky zůstává nedotčen.

## Další soubory

- `index.md` — text povídky ve formátu Markdown (rumunská verze).
- `recenzie.html` — „Vyčerpávající recenze“ díla, **vygenerovaná modelem umělé inteligence (Claude Sonnet 4.6)**, nikoli nezávislá literární kritika; hodnocení (např. 9,4/10) se generují automaticky a nebyla ověřena lidským hodnotitelem. Označení „Recenzie generată de AI / AI-generated review“ je zobrazeno dvojjazyčně (RO/EN) v titulku, v záhlaví, v poznámce i v zápatí.
- Jazyková omezení: recenze (`recenzie.html`) a rejstřík série (`serie/index.html`) mají volbu jazyka (RO/EN/FR/IT/ES/PT/DE/HU; odkaz `?lang=xx`; volba je sdílena s aplikací přes `nz-lang`) a průvodce importem `punti/README.md` existuje v 8 jazycích (kanonická je angličtina). Stále **pouze v rumunštině**: 41 svazků (`serie/vol-*.html`, kritický aparát, doplňkové soubory a původní archiv), `carte/` (kniha, PDF), datové soubory v `punti/import/` a `index.md` (povídka); rejstřík série to v ostatních jazycích uvádí. Překlady recenze a průvodce importem jsou automatické, neověřené rodilými mluvčími a potřebují revizi (kritický tón, fyzikální termíny jako ekpyrotický/bulk/brána). Recenze popisuje aplikaci v14 (RO/EN/FR) a nebyla aktualizována na 8 jazyků aplikace.

## Kompletní série (41 svazků)

Kromě povídky v `index.html` (svazek I) obsahuje repozitář sérii *Nota Zero* v rumunštině:

- `serie/` — konečné vydání (19 souborů, 41 svazků) s `index.html` jako obsahem. Začíná u `serie/index.html`.
- `serie/arhiva-initiala/` — původní série se svazky podle témat a 10 kritických analýz (vygenerovaných modelem umělé inteligence).
- `serie/suplimentare/` — *Nota Muzicii* (sv. XVII-A), deset próz, fiktivní recenze z roku 2400 a průvodce implementací.
- `serie/COMPARATIE.md` — porovnání konečného vydání s kompletní sérií a co bylo sloučeno.
- `carte/Nota-Zero-carte-completa-ro.pdf` — kompletní kniha, 478 stran, formát A5; `carte/Nota-Zero-carte-completa-ro.md` — veškerý text PDF v Markdownu.

Stránky v `serie/` jsou statické, jen s malými lokálními skripty (animace na pozadí, ukazatel postupu), bez síťových volání, s jednou výjimkou: dvě analýzy v archivu (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) načítají pro grafy Chart.js z cdnjs.cloudflare.com (text lze číst i bez něj). Žádná stránka nenačítá externí písma. Texty jsou fikce psaná ve spolupráci s Claudem (Anthropic); recenze a žebříčky generuje model umělé inteligence a nejde o nezávislou kritiku.

## Uživatelská příručka

1. Otevřete stránku a zvolte jazyk tlačítky **RO / EN / FR / IT / ES / PT / DE / HU** v horní liště (nebo z nabídky ☰ v mobilu).
2. Čtěte posouváním, nebo přeskočte na kapitolu z nabídky „Kapitoly“; „Věda“ vás přenese k „Vědeckým poznámkám“.
3. K poslechu: stiskněte 🔊 v liště nebo ▶ vedle názvu kapitoly. Během přehrávání **mezerník** pozastaví/obnoví a **Esc** zastaví.
4. V ⚙ Přístupnost nastavíte velikost textu, písmo, mezery, kontrast, barevné režimy a další; nastavení se ukládají automaticky.
5. Pomocí 🖨 vytisknete text.
6. V rozbalovacích nabídkách šipky ↑ / ↓ posouvají výběr, Esc zavírá, Tab zavře nabídku.

## Soukromí a síť

- **Lokální úložiště (localStorage):** jazyk (`nz-lang`), velikost textu (`nz-fz`), nastavení přístupnosti (`nz-a11y-*`, `nz-cb`), poslední dosažená kapitola (`nz-pos`), rychlost a hlas čtení (`nz-tts-speed`, `nz-tts-voice-*`). Text a další osobní údaje se neukládají. Výjimkou jsou poznámky, které si sami píšete (📝): uchovávají se pouze ve vašem prohlížeči (klíč `fff.nota-zero.notes`), lze je smazat a exportují se jen na požádání.
- **Síť:** nenašel jsem žádná volání `fetch`/XHR ani skripty či písma načítané z externích serverů. Odkazy na centrulstring.ro, alexio.tf, Buy Me a Coffee a chiuta.github.io se otevírají jen po kliknutí.
- Hlasové čtení používá hlasy nainstalované v prohlížeči/systému; některé prohlížeče mohou podle zvoleného hlasu posílat text své vlastní hlasové službě (chování prohlížeče, nikoli aplikace).

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; text, přístupnost a tisk nepotřebují internet. Hlasový čtenář závisí na hlasech dostupných lokálně v prohlížeči/systému.

## Licence

MIT — viz soubor LICENSE

## Audit

Audit: 2026-10-10 (aktualizováno 2026-10-11) — bez `fetch`/XHR/CDN; jediný výstup do sítě je kliknutí na odkazy. Opravy přístupnosti (popisky přepínačů v panelu přístupnosti, kontrast ve světlých motivech, panely s tmavým pozadím ve světlém režimu).

## Hledání a poznámky (od v1.1.0)

- **Lokální hledání v textu** (tlačítko 🔎, FFF.search): prohledává odstavce kapitol v aktivním jazyce (ro, en, fr, it, es, pt, de, hu), bez diakritiky a s drobnými překlepy, poté přeskočí na pasáž. Bez sítě.
- **Záložky a poznámky** (tlačítko 📝): vyberete pasáž, přidáte poznámku; uchovávají se pouze v prohlížeči, lze je smazat, exportovat jako Markdown a jsou součástí zálohy .fff.json (z „Transparentnosti“).
- Hlasité čtení kapitol zůstává beze změny; sdílená sada (core, label, bundle, tts, search).
- Nové texty jsou ve všech 8 jazycích aplikace (ro, en, fr, it, es, pt, de, hu); automatické překlady nebyly ověřeny rodilými mluvčími.
- Testy: `tests/fff-r8.test.mjs` (síť zablokována, 1280 a 360 px, axe 0 porušení s otevřenými dialogy, poznámky přidány/uchovány/smazány/exportovány).

## Historie / Seznam změn

### 1.4.8 — 2026-10-23

- Náhled pro sociální sítě: `og:image` odkazoval na neexistující soubor (`og-image.jpg`, HTTP 404); nyní odkazuje na `screenshot.png`.

### 1.4.7 — 2026-10-23

- Dialogy: nativní okna `alert`/`confirm`/`prompt` byla nahrazena přístupnými, přeloženými dialogy `FFF.dialog` (klávesnice, past na fokus, Escape) se stejným chováním (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: dotykové cíle a minimální velikost textu; dotykové cíle a velikost textu opraveny.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu
- **21. října 2026 (verze 1.4.1):** `recenzie.html` a `serie/index.html` získávají volbu jazyka (8 jazyků, `?lang=xx`, sdílený klíč `nz-lang`) a `punti/README.md` je dostupný v 8 jazycích; přísná CSP na těchto stránkách; odkaz v zápatí na sérii sleduje aktuální jazyk. 41 svazků zůstává v rumunštině.
- **19. října 2026 (verze 1.4.0):** lokální hledání a záložky/poznámky popsané výše (zavedené ve verzi 1.1.0) jsou přítomny v aktuální verzi: při dřívějším úklidu byly omylem odstraněny a byly znovu implementovány (hledání napříč všemi 8 jazyky; poznámky s exportem do Markdownu a zahrnutím do zálohy `.fff.json`; testy v `tests/fff-r8.test.mjs`). Povídka (9 kapitol), „Vědecké poznámky“ a rozhraní jsou dostupné v 8 jazycích (italština, španělština, portugalština, němčina a maďarština přidány k rumunštině, angličtině a francouzštině).

- **19. října 2026 (verze 1.2.0):** ve „Vědeckých poznámkách“ odkazy na Horizons (Cyklický vesmír, Reliktní záření) a Universul-Observabil-3D; texty ro/en/fr.

- **18. října 2026:** přidána kompletní série (`serie/`), původní archiv, doplňkové materiály a PDF knihy; v konečném vydání mají knihy II–V plný text místo shrnutí (viz `serie/COMPARATIE.md`). Aplikace v `index.html` se nezměnila.

- **18. října 2026:** hluboké odkazy `?cap=1…7`, `?cap=epilog` a `?cap=science` (ekvivalent `#capN`; hash má přednost; neplatné hodnoty se ignorují). Sekce „Mosty k dalším aplikacím“ v `serie/` a importní soubory v `punti/`. CSP: hash přepočítán.
- **18. října 2026 (verze 1.1.1):** `?cap=1b` (Intermezzo) a fokus na cílovou kapitolu při `?cap=`; poctivé popisky pro mosty TerRa/ORARIUM v `serie/` (ilustrativní místo a čas, orbitální čas), Země „vysoko na měsíční obloze“ (≈31° nad obzorem) ve sv. I, poznámka k archivu, odkaz mosty → GitHub; opravené importní soubory (BorderlessMelodies, Akasha, CalmWaves ≤ 8 předvoleb).
- **14. října 2026 (verze 1.1.0):** lokální hledání v textu, exportovatelné záložky a poznámky, sdílená sada, testy.

- **12. října 2026 (verze 1.0.0):** 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci (zápatí, přeloženo RO/EN/FR).

- **11. října 2026 (rev. 3):** přiřazení citátu v záhlaví se na počítači už nedotýká řádku AUTOR/ROK (okraj pod citátem); ukazatel postupu nyní zpřístupňuje i odhadovaný zbývající čas (`aria-valuetext`, celkem ~18 min, RO/EN/FR) a už nevytváří NaN na stránkách bez posouvání. CSP: hash přepočítán.
- **11. října 2026 (rev. 2):** 82 vložených obslužných funkcí `onclick`/`onchange` bylo nahrazeno delegovaným dispečerem (`data-onclick`/`data-onchange`, doslovné argumenty, seznam povolených funkcí); CSP má nyní `script-src` s hashem a bez `'unsafe-inline'`. Velikost textu (A−/A+) se v odstavcích kapitol uplatňovala jen částečně při ≥1100 px a v mobilu; nyní se škáluje všude. Aktivace volby (např. dyslexie) už nepřepíná motiv ze světlého (systémového) na tmavý. Nově: „Pokračovat ve čtení“.
- **11. října 2026:** sépiový režim dával tmavé pozadí (rgb(26,20,16)); nyní je to teplý světlý motiv (pozadí #f4e8d0, hnědý text #3b2a14). Ukazatel postupu a podpůrná tlačítka jsou nyní v ARIA landmarcích (`complementary`), takže axe-core hlásí 0 porušení (pravidlo `region`) při 1280 a 360 px. Beze změny: 82 vložených obslužných funkcí `onclick` (CSP ponechává `'unsafe-inline'`). Sekce „Co zůstává neznámé · květen 2026“ si zachovává své datum; k tomuto datu jsem nenašel žádné nové experimentální potvrzení teorie strun, gravitonu ani dalších dimenzí.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Stránka odkazuje na Centrul STRING (centrulstring.ro).

## Anglické shrnutí

Nota Zero je spekulativní povídka o teorii strun od Alexandru Ionuț Chiuțy, prezentovaná jako čtecí stránka v jediném souboru v 8 jazycích (rumunština, angličtina, francouzština, němčina, španělština, portugalština, italština, maďarština) (asi 18 minut). Má navigaci po kapitolách, vědecké poznámky, čtení pomocí syntézy řeči prohlížeče, tisk a rozsáhlý panel přístupnosti (písmo pro dyslexii, mezery, kontrast, sépie, režimy pro barvoslepost). Nastavení se ukládají v localStorage; žádné síťové požadavky. Licence MIT.

### 1.4.3 — 2026-10-22
- Pruh pro pokračování, mobilní nabídka a tlačítko tisku mají nyní popisky v aktuálním jazyce a název kapitoly „právě se čte“ u zvukového čtení sleduje zvolený jazyk místo rumunštiny.

### 1.4.2 — 2026-10-22
- Ovládací prvky zvukového čtení (panel, tlačítka, výběr hlasu, oznámení) a upozornění na fikci v zápatí jsou nyní přeloženy do všech 8 jazyků.

