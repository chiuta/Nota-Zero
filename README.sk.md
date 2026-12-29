# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Posledná aktualizácia:** 22. 11. 2026

**Stav:** stabilná · **Offline:** úplne (žiadne sieťové požiadavky; hlasový čitateľ používa hlasy nainštalované v zariadení)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Fikcia / špekulácia.** Literárne dielo; vedecké poznámky majú slúžiť ako vysvetlenie a nenahrádzajú akademické zdroje.

Špekulatívna poviedka o teórii strún, čitateľná v 8 jazykoch (rumunčina, angličtina, francúzština, nemčina, španielčina, portugalčina, taliančina, maďarčina), s hlasovým čitateľom a možnosťami prístupnosti.

**Naživo:** https://chiuta.github.io/Nota-Zero/

![Snímka obrazovky](screenshot.en.png)

## Zhrnutie

Zara, pätnásťročné dievča, ktoré sa stále pýta „ale odkiaľ sa vzal bod?“, cestuje na Mesiac, keď jej otec, fyzik Emil Voss, zmizne vo Veľkom kvantovom urýchľovači. Keď prejde otvorom v hale urýchľovača, ocitne sa medzi kozmickými membránami, kde sa dozvie, že Veľký tresk nebol bod, ale dotyk dvoch obrovských svetov — a že my sme „vesmír, ktorý sa pozerá na vesmír“.

### Ukážka (kapitola I, „Zlá otázka“)

> Zare bolo pätnásť a mala modrý zošit s ošúchanou väzbou, do ktorého zapisovala nezodpovedané otázky. Niektoré mali dve slová. Iné zaberali celú stranu a končili tromi výkričníkmi. Spoločné mali to, že ich nikto iný nekládol, a že zakaždým, keď ich položila — v škole, pri večeri, v telefóne s otcom — dostala buď dlhé ticho, alebo úsmev, ktorý znamenal: *aké zaujímavé dieťa*. Zara bola z toho úsmevu unavená.
>
> Otázka, ktorú kládla v rôznych podobách, bola vždy tá istá:
>
> „Ale odkiaľ sa vzal bod?“

(Zhrnutie a ukážka sú prevzaté z poviedky v `index.html`; preklady okrem rumunčiny vznikli s pomocou umelej inteligencie.)

## Stiahnutie: EPUB a PDF

- **EPUB (poviedka, 9 kapitol + vedecké poznámky), jeden súbor na jazyk:** `carte/Nota-Zero-poveste-<lang>.epub`, kde `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. Vytvára sa z textu v `index.html` príkazom `python3 scripts/build_epub.py` (iba štandardná knižnica, bez siete). Talianska, španielska, portugalská, nemecká a maďarská verzia sú preklady s pomocou umelej inteligencie, nekontrolované rodenými hovorcami.
- **PDF (kompletná séria 41 zväzkov, rumunsky, 478 strán):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Poznámka: `index.md` je staršia verzia poviedky v Markdowne a môže sa líšiť od textu v `index.html`, ktorý je smerodajný.
- **Z aplikácie:** tlačidlo 📖 v hornej lište vytvorí a stiahne EPUB aktívneho jazyka priamo z textu stránky (lokálne, bez siete, ručne zapísaný ZIP, bez knižnice). Overuje to `tests/epub-in-app.test.mjs`: platný ZIP/XML a rovnaké kapitoly ako v `carte/`.

## Čo to je

Nota Zero je poviedka Alexandru Ionuț Chiuță (2026), predstavená ako čitateľská stránka v jedinom súbore (`index.html`). Podľa stránky ide o „špekulatívnu fikciu · teóriu strún · 2087“ s časom čítania asi 18 minút, v ôsmich jazykoch (RO · EN · FR · IT · ES · PT · DE · HU). Začína slovami: „Pred Veľkým treskom bolo niečo. Nikto nevie, čo. Zara to chce zistiť.“ Celý text je zahrnutý v súbore spolu s vedeckými poznámkami.

## Funkcie

- Rozhranie a celý text v 8 jazykoch (RO, EN, FR, IT, ES, PT, DE, HU): poviedka (9 kapitol) a „Vedecké poznámky“ existujú v každom jazyku; talianske, španielske, portugalské, nemecké a maďarské preklady vznikli s pomocou umelej inteligencie a neboli overené rodenými hovorcami; okamžité prepínanie medzi jazykmi.
- Kapitoly: I · Zlá otázka, Medzihra · Otec, II · Hudba pred zvukmi, III · Membrána, IV · Pred prvou sekundou, V · Struny, VI · Zrkadlo vesmíru, VII · Návrat, Epilóg · 17. máj 2087, plus časť „Vedecké poznámky“.
- Ponuka „Kapitoly“ s priamou navigáciou; tlačidlo „↑“ na návrat na začiatok; mobilné menu.
- Hlasové čítanie (🔊) cez syntézu reči prehliadača (Web Speech API): tlačidlo ▶ pri každej kapitole, prehrávač s pozastavením, zastavením, preskakovaním medzi pasážami, rýchlosťou (1×) a výberom hlasu.
- Tlač (🖨).
- „Pokračovať v čítaní“: pri novej návšteve, ak ste predtým čítali ďalej než prvú kapitolu, sa zobrazí nenápadný pruh „Skončili ste pri …“ s tlačidlami Pokračovať a Zavrieť (riadi sa zvoleným jazykom).
- Panel prístupnosti (⚙): veľkosť textu (A− / A+), písmo pre dyslexiu (Atkinson Hyperlegible), medzery medzi písmenami/slovami/riadkami/odsekmi, tieň textu, úzky stĺpec, podčiarknutie odkazov, vysoký kontrast, svetlý režim, sépiový režim (svetlobéžové pozadie s hnedým textom), bez animácií, čítacie pravítko, režimy pre farbosleposť (protanopia, deuteranopia, tritanopia) a „Obnoviť všetky nastavenia“.
- Animácia na pozadí (canvas) v hlavičke, ktorú možno vypnúť voľbou „Bez animácií“.

- **Živé poznámky (2.0.0):** päť vedeckých poznámok (struny, kompaktifikované rozmery, zrážajúce sa brány, gravitón, holografický princíp) sa otvára ako malé interaktívne simulácie vedľa pasáže, ktorá ich evokuje, a v časti poznámok; schematické ilustrácie, nie v mierke. Text poviedky zostáva nedotknutý.

## Ďalšie súbory

- `index.md` — text poviedky vo formáte Markdown (rumunská verzia).
- `recenzie.html` — „Vyčerpávajúca recenzia“ diela, **vytvorená modelom umelej inteligencie (Claude Sonnet 4.6)**, nie nezávislá literárna kritika; hodnotenia (napr. 9,4/10) sa generujú automaticky a neoveril ich ľudský hodnotiteľ. Označenie „Recenzie generată de AI / AI-generated review“ sa zobrazuje dvojjazyčne (RO/EN) v titulku, v hlavičke, v poznámke a v pätičke.
- Jazykové obmedzenia: recenzia (`recenzie.html`) a index série (`serie/index.html`) majú výber jazyka (RO/EN/FR/IT/ES/PT/DE/HU; odkaz `?lang=xx`; voľba sa zdieľa s aplikáciou cez `nz-lang`) a sprievodca importom `punti/README.md` existuje v 8 jazykoch (kanonická je angličtina). Stále **iba v rumunčine**: 41 zväzkov (`serie/vol-*.html`, kritický aparát, doplnkové súbory a pôvodný archív), `carte/` (kniha, PDF), dátové súbory v `punti/import/` a `index.md` (poviedka); index série to v ostatných jazykoch uvádza. Preklady recenzie a sprievodcu importom sú automatické, neoverené rodenými hovorcami a potrebujú revíziu (kritický tón, fyzikálne pojmy ako ekpyrotický/bulk/brána). Recenzia opisuje aplikáciu v14 (RO/EN/FR) a nebola aktualizovaná na 8 jazykov aplikácie.

## Kompletná séria (41 zväzkov)

Okrem poviedky v `index.html` (zväzok I) obsahuje repozitár sériu *Nota Zero* v rumunčine:

- `serie/` — konečné vydanie (19 súborov, 41 zväzkov), s `index.html` ako obsahom. Začína sa v `serie/index.html`.
- `serie/arhiva-initiala/` — pôvodná séria so zväzkami podľa tém a 10 kritických analýz (vytvorených modelom umelej inteligencie).
- `serie/suplimentare/` — *Nota Muzicii* (zväzok XVII-A), desať prozaických scén, fiktívna recenzia z roku 2400 a sprievodca implementáciou.
- `serie/COMPARATIE.md` — porovnanie konečného vydania s kompletnou sériou a čo bolo zlúčené.
- `carte/Nota-Zero-carte-completa-ro.pdf` — kompletná kniha, 478 strán, formát A5; `carte/Nota-Zero-carte-completa-ro.md` — celý text PDF v Markdowne.

Stránky v `serie/` sú statické, len s malými lokálnymi skriptami (animácie na pozadí, ukazovateľ priebehu), bez sieťových volaní, s jednou výnimkou: dve analýzy v archíve (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) načítavajú Chart.js z cdnjs.cloudflare.com pre grafy (text sa dá čítať aj bez neho). Žiadna stránka nenačítava externé písma. Texty sú fikcia napísaná v spolupráci s Claude (Anthropic); recenzie a rebríčky vytvára model umelej inteligencie a nie sú nezávislou kritikou.

## Používateľská príručka

1. Otvorte stránku a zvoľte jazyk tlačidlami **RO / EN / FR / IT / ES / PT / DE / HU** v hornej lište (alebo z ponuky ☰ na mobile).
2. Čítajte posúvaním alebo preskočte na kapitolu z ponuky „Kapitoly“; „Veda“ vás prenesie na „Vedecké poznámky“.
3. Na počúvanie: stlačte 🔊 v lište alebo ▶ vedľa názvu kapitoly. Počas prehrávania **medzerník** pozastaví/obnoví a **Esc** zastaví.
4. V ⚙ Prístupnosť nastavíte veľkosť textu, písmo, medzery, kontrast, farebné režimy a ďalšie; predvoľby sa ukladajú automaticky.
5. Na vytlačenie textu použite 🖨.
6. V rozbaľovacích ponukách šípky ↑ / ↓ posúvajú výber, Esc zatvára, Tab zatvára ponuku.

## Súkromie a sieť

- **Lokálne úložisko (localStorage):** jazyk (`nz-lang`), veľkosť textu (`nz-fz`), predvoľby prístupnosti (`nz-a11y-*`, `nz-cb`), posledná dosiahnutá kapitola (`nz-pos`), rýchlosť čítania a hlas (`nz-tts-speed`, `nz-tts-voice-*`). Text ani iné osobné údaje sa neukladajú. Výnimkou sú poznámky, ktoré si sami píšete (📝): uchovávajú sa iba vo vašom prehliadači (kľúč `fff.nota-zero.notes`), možno ich vymazať a exportujú sa iba na vašu žiadosť.
- **Sieť:** nenašiel som žiadne volania `fetch`/XHR ani skripty či písma načítavané z externých serverov. Odkazy na centrulstring.ro, alexio.tf, Buy Me a Coffee a chiuta.github.io sa otvoria až po kliknutí.
- Hlasové čítanie používa hlasy nainštalované v prehliadači/systéme; niektoré prehliadače môžu podľa zvoleného hlasu odoslať text vlastnej hlasovej službe (správanie prehliadača, nie aplikácie).

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; text, prístupnosť a tlač nepotrebujú internet. Hlasový čitateľ závisí od hlasov dostupných lokálne v prehliadači/systéme.

## Licencia

MIT — pozri súbor LICENSE

## Audit

Audit: 2026-10-10 (aktualizovaný 2026-10-11) — bez `fetch`/XHR/CDN; jediný výstup do siete je kliknutie na odkazy. Opravy prístupnosti (popisky prepínačov v paneli prístupnosti, kontrast vo svetlých témach, panely s tmavým pozadím vo svetlom režime).

## Vyhľadávanie a poznámky (od v1.1.0)

- **Lokálne vyhľadávanie v texte** (tlačidlo 🔎, FFF.search): prehľadáva odseky kapitol v aktívnom jazyku (ro, en, fr, it, es, pt, de, hu), bez diakritiky a s malými preklepmi, potom skočí na pasáž. Bez siete.
- **Záložky a poznámky** (tlačidlo 📝): vyberiete pasáž, pridáte poznámku; uchovávajú sa iba v prehliadači, možno ich vymazať, exportovať ako Markdown a sú zahrnuté v zálohe .fff.json (z „Transparentnosti“).
- Čítanie kapitol nahlas zostáva ako predtým; spoločná súprava (core, label, bundle, tts, search).
- Nové texty sú vo všetkých 8 jazykoch aplikácie (ro, en, fr, it, es, pt, de, hu); automatické preklady neboli overené rodenými hovorcami.
- Testy: `tests/fff-r8.test.mjs` (sieť zablokovaná, 1280 a 360 px, axe 0 porušení s otvorenými dialógmi, poznámky pridané/uložené/vymazané/exportované).

## História / Zoznam zmien

### 1.4.8 — 2026-10-23

- Náhľad na sociálnych sieťach: `og:image` ukazoval na neexistujúci súbor (`og-image.jpg`, HTTP 404); teraz ukazuje na `screenshot.png`.

### 1.4.7 — 2026-10-23

- Dialógy: natívne okná `alert`/`confirm`/`prompt` boli nahradené prístupnými, preloženými dialógmi `FFF.dialog` (klávesnica, pasca fokusu, Escape) s rovnakým správaním (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu; dotykové plochy a veľkosť textu opravené.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu
- **21. októbra 2026 (verzia 1.4.1):** `recenzie.html` a `serie/index.html` dostávajú výber jazyka (8 jazykov, `?lang=xx`, zdieľaný kľúč `nz-lang`) a `punti/README.md` je dostupný v 8 jazykoch; prísna CSP na týchto stránkach; odkaz v pätičke na sériu sleduje aktuálny jazyk. 41 zväzkov zostáva v rumunčine.
- **19. októbra 2026 (verzia 1.4.0):** lokálne vyhľadávanie a záložky/poznámky opísané vyššie (zavedené v 1.1.0) sú prítomné v aktuálnej verzii: pri staršom čistení boli omylom odstránené a znovu implementované (vyhľadávanie vo všetkých 8 jazykoch; poznámky s exportom do Markdownu a zahrnutím do zálohy `.fff.json`; testy v `tests/fff-r8.test.mjs`). Poviedka (9 kapitol), „Vedecké poznámky“ a rozhranie sú dostupné v 8 jazykoch (taliančina, španielčina, portugalčina, nemčina a maďarčina pridané k rumunčine, angličtine a francúzštine).

- **19. októbra 2026 (verzia 1.2.0):** vo „Vedeckých poznámkach“ odkazy na Horizons (Cyklický vesmír, Kozmické mikrovlnné žiarenie pozadia) a Universul-Observabil-3D; texty ro/en/fr.

- **18. októbra 2026:** pridaná kompletná séria (`serie/`), pôvodný archív, doplnkové materiály a PDF knihy; v konečnom vydaní majú knihy II–V plný text namiesto zhrnutí (pozri `serie/COMPARATIE.md`). Aplikácia v `index.html` sa nezmenila.

- **18. októbra 2026:** hlboké odkazy `?cap=1…7`, `?cap=epilog` a `?cap=science` (ekvivalentné `#capN`; hash má prednosť; neplatné hodnoty sa ignorujú). Časť „Mosty k iným aplikáciám“ v `serie/` a importné súbory v `punti/`. CSP: hash prepočítaný.
- **18. októbra 2026 (verzia 1.1.1):** `?cap=1b` (Medzihra) a fokus na cieľovú kapitolu pri `?cap=`; čestné popisky mostov TerRa/ORARIUM v `serie/` (ilustračné miesto a čas, orbitálny čas), Zem „vysoko na lunárnej oblohe“ (≈31° nad horizontom) v zväzku I, poznámka o archíve, odkaz mosty → GitHub; opravené importné súbory (BorderlessMelodies, Akasha, CalmWaves ≤ 8 predvolieb).
- **14. októbra 2026 (verzia 1.1.0):** lokálne vyhľadávanie v texte, exportovateľné záložky a poznámky, spoločná súprava, testy.

- **12. októbra 2026 (verzia 1.0.0):** 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (pätička, preložené RO/EN/FR).

- **11. októbra 2026 (rev. 3):** uvedenie autora citátu v hlavičke sa už na desktope nedotýka riadku AUTOR/ROK (okraj pod citátom); ukazovateľ priebehu tiež sprístupňuje odhadovaný zostávajúci čas (`aria-valuetext`, spolu ~18 min, RO/EN/FR) a už nevytvára NaN na stránkach bez posúvania. CSP: hash prepočítaný.
- **11. októbra 2026 (rev. 2):** 82 vložených obslužných funkcií `onclick`/`onchange` bolo nahradených delegovaným dispečerom (`data-onclick`/`data-onchange`, literálne argumenty, zoznam povolených funkcií); CSP má teraz `script-src` s hashom a bez `'unsafe-inline'`. Veľkosť textu (A−/A+) sa uplatňovala v odsekoch kapitol len čiastočne pri ≥1100 px a na mobile; teraz sa mení všade. Aktivácia možnosti (napr. dyslexia) už neprepína tému zo svetlej (systémovej) na tmavú. Nové: „Pokračovať v čítaní“.
- **11. októbra 2026:** sépiový režim dával tmavé pozadie (rgb(26,20,16)); teraz je to teplá svetlá téma (pozadie #f4e8d0, hnedý text #3b2a14). Ukazovateľ priebehu a tlačidlá podpory sú teraz v orientačných bodoch ARIA (`complementary`), takže axe-core hlási 0 porušení (pravidlo `region`) pri 1280 a 360 px. Bez zmeny: 82 vložených obslužných funkcií `onclick` (CSP ponecháva `'unsafe-inline'`). Časť „Čo zostáva neznáme · máj 2026“ si ponecháva dátum; k tomuto dátumu som nenašiel nové experimentálne potvrdenie teórie strún, gravitónu ani extra rozmerov.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Stránka odkazuje na Centrul STRING (centrulstring.ro).

## Anglické zhrnutie

Nota Zero je špekulatívna poviedka o teórii strún od Alexandru Ionuț Chiuță, predstavená ako čitateľská stránka v jedinom súbore v 8 jazykoch (rumunčina, angličtina, francúzština, nemčina, španielčina, portugalčina, taliančina, maďarčina) (asi 18 minút). Má navigáciu po kapitolách, vedecké poznámky, čítanie nahlas syntézou reči prehliadača, tlač a rozsiahly panel prístupnosti (písmo pre dyslexiu, medzery, kontrast, sépia, režimy pre farbosleposť). Predvoľby sa ukladajú do localStorage; žiadne sieťové požiadavky. Licencia MIT.

### 1.4.3 — 2026-10-22
- Pruh pokračovania v čítaní, mobilné menu a tlačidlo tlače sú teraz označené v aktuálnom jazyku a názov kapitoly „teraz sa číta“ pri zvukovom čítaní sleduje zvolený jazyk namiesto rumunského.

### 1.4.2 — 2026-10-22
- Ovládacie prvky hlasového čítania (panel, tlačidlá, výber hlasu, oznamy) a upozornenie na fikciu v pätičke sú teraz preložené do všetkých 8 jazykov.

