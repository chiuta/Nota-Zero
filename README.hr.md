# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Zadnje ažuriranje:** 22. 11. 2026.

**Status:** stabilno · **Izvan mreže:** potpuno (bez mrežnih zahtjeva; čitač glasom koristi glasove instalirane na uređaju)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Fikcija / spekulacija.** Književno djelo; znanstvene bilješke služe kao objašnjenje i ne zamjenjuju akademske izvore.

Spekulativna kratka priča o teoriji struna, dostupna na 8 jezika (rumunjski, engleski, francuski, njemački, španjolski, portugalski, talijanski, mađarski), s čitačem glasom i mogućnostima pristupačnosti.

**Uživo:** https://chiuta.github.io/Nota-Zero/

![Snimka zaslona](screenshot.en.png)

## Sinopsis

Zara, petnaestogodišnjakinja koja stalno pita „ali odakle je došla točka?”, putuje na Mjesec kad njezin otac, fizičar Emil Voss, nestane u Velikom kvantnom sudaraču. Zakoračivši kroz otvor u dvorani sudarača, nađe se među kozmičkim membranama, gdje saznaje da Veliki prasak nije bio točka, nego dodir dvaju golemih svjetova — i da smo mi „svemir koji gleda svemir”.

### Ulomak (poglavlje I, „Pogrešno pitanje”)

> Zara je imala petnaest godina i vodila je plavu bilježnicu izlizanih korica u koju je skupljala pitanja bez odgovora. Neka su imala dvije riječi. Druga su se protezala na cijelu stranicu i završavala s tri uskličnika. Sva su imala zajedničko to što ih nitko drugi nije postavio i što bi svaki put kad ih je postavila — na satu, za večerom, telefonom ocu — dobila ili dugu šutnju ili osmijeh koji je značio: *kakvo zanimljivo dijete*. Zara je bila umorna od tog osmijeha.
>
> Pitanje koje je neprestano postavljala, u različitim oblicima, uvijek je bilo isto:
>
> „Ali odakle je došla točka?”

(Sinopsis i ulomak preuzeti su iz priče u `index.html`; prijevodi osim rumunjskog nastali su uz pomoć umjetne inteligencije.)

## Preuzimanje: EPUB i PDF

- **EPUB (priča, 9 poglavlja + znanstvene bilješke), jedna datoteka po jeziku:** `carte/Nota-Zero-poveste-<lang>.epub` pri čemu je `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. Generira se iz teksta u `index.html` naredbom `python3 scripts/build_epub.py` (samo standardna biblioteka, bez mreže). Talijanska, španjolska, portugalska, njemačka i mađarska verzija prijevodi su uz pomoć umjetne inteligencije, koje izvorni govornici nisu provjerili.
- **PDF (cjelovita serija od 41 sveska, rumunjski, 478 stranica):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Napomena: `index.md` je ranija Markdown verzija priče i može se razlikovati od teksta u `index.html`, koji je mjerodavan.
- **Iz aplikacije:** gumb 📖 u gornjoj traci generira i preuzima EPUB aktivnog jezika izravno iz teksta stranice (lokalno, bez mreže, ručno pisan ZIP, bez biblioteke). Provjerava ga `tests/epub-in-app.test.mjs`: valjan ZIP/XML i ista poglavlja kao u `carte/`.

## Što je to

Nota Zero kratka je priča Alexandrua Ionuța Chiuțe (2026.), predstavljena kao čitateljska stranica u jednoj datoteci (`index.html`). Prema stranici, riječ je o „spekulativnoj fikciji · teoriji struna · 2087.”, s vremenom čitanja od oko 18 minuta, na osam jezika (RO · EN · FR · IT · ES · PT · DE · HU). Počinje ovako: „Prije Velikog praska bilo je nešto. Nitko ne zna što. Zara namjerava saznati.” Cjelovit tekst nalazi se u datoteci, uz znanstvene bilješke.

## Značajke

- Sučelje i cjelovit tekst na 8 jezika (RO, EN, FR, IT, ES, PT, DE, HU): priča (9 poglavlja) i „Znanstvene bilješke” postoje na svakom jeziku; talijanski, španjolski, portugalski, njemački i mađarski prijevod nastali su uz pomoć umjetne inteligencije i izvorni govornici ih nisu provjerili; trenutačno prebacivanje između jezika.
- Poglavlja: I · Pogrešno pitanje, Interludij · Otac, II · Glazba prije zvukova, III · Membrana, IV · Prije prve sekunde, V · Strune, VI · Zrcalo svemira, VII · Povratak, Epilog · 17. svibnja 2087., plus odjeljak „Znanstvene bilješke”.
- Izbornik „Poglavlja” s izravnom navigacijom; gumb „↑” za povratak na vrh; mobilni izbornik.
- Čitanje glasom (🔊) putem sinteze govora preglednika (Web Speech API): gumb ▶ uz svako poglavlje, player s pauzom, zaustavljanjem, preskakanjem između odlomaka, brzinom (1×) i odabirom glasa.
- Ispis (🖨).
- „Nastavi čitanje”: pri novom posjetu, ako ste ranije pročitali dalje od prvog poglavlja, pojavljuje se diskretna traka „Stali ste na …” s gumbima Nastavi i Zatvori (prati odabrani jezik).
- Ploča pristupačnosti (⚙): veličina teksta (A− / A+), font za disleksiju (Atkinson Hyperlegible), razmak slova/riječi/redaka/odlomaka, sjena teksta, uski stupac, podcrtavanje poveznica, visoki kontrast, svijetli način, sepija način (svijetla bež pozadina s smeđim tekstom), bez animacija, vodilica za čitanje, načini za sljepoću za boje (protanopija, deuteranopija, tritanopija) i „Vrati sve postavke”.
- Animacija u pozadini (canvas) u zaglavlju, koja se može isključiti opcijom „Bez animacija”.

- **Žive bilješke (2.0.0):** pet znanstvenih bilješki (strune, kompaktificirane dimenzije, sudar brana, graviton, holografski princip) otvaraju se kao male interaktivne simulacije pokraj odlomka koji ih dočarava i u odjeljku bilješki; shematske ilustracije, nisu u mjerilu. Tekst priče ostaje netaknut.

## Ostale datoteke

- `index.md` — tekst priče u formatu Markdown (rumunjska verzija).
- `recenzie.html` — „Iscrpna recenzija” djela, **koju je generirao model umjetne inteligencije (Claude Sonnet 4.6)**, a ne neovisna književna kritika; ocjene (npr. 9,4/10) generiraju se automatski i nije ih potvrdio ljudski ocjenjivač. Oznaka „Recenzie generată de AI / AI-generated review” prikazuje se dvojezično (RO/EN) u naslovu, zaglavlju, napomeni i podnožju.
- Jezična ograničenja: recenzija (`recenzie.html`) i kazalo serije (`serie/index.html`) imaju izbornik jezika (RO/EN/FR/IT/ES/PT/DE/HU; poveznica `?lang=xx`; odabir se dijeli s aplikacijom putem `nz-lang`), a vodič za uvoz `punti/README.md` postoji na 8 jezika (engleski je kanonski). Još **samo na rumunjskom**: 41 svezak (`serie/vol-*.html`, kritički aparat, dodatne datoteke i početna arhiva), `carte/` (knjiga, PDF), podatkovne datoteke u `punti/import/` i `index.md` (priča); kazalo serije to navodi na ostalim jezicima. Prijevodi recenzije i vodiča za uvoz su automatski, nisu ih provjerili izvorni govornici i trebaju reviziju (kritički ton, fizikalni pojmovi poput ekpirotički/bulk/brana). Recenzija opisuje aplikaciju v14 (RO/EN/FR) i nije ažurirana na 8 jezika aplikacije.

## Cjelovita serija (41 svezak)

Osim priče u `index.html` (svezak I), repozitorij sadrži seriju *Nota Zero* na rumunjskom:

- `serie/` — završno izdanje (19 datoteka, 41 svezak), s `index.html` kao sadržajem. Počinje na `serie/index.html`.
- `serie/arhiva-initiala/` — početna serija, sa svescima po temama, i 10 kritičkih analiza (generirao ih je model umjetne inteligencije).
- `serie/suplimentare/` — *Nota Muzicii* (sv. XVII-A), deset proznih scena, izmišljena recenzija iz 2400. i vodič za implementaciju.
- `serie/COMPARATIE.md` — usporedba završnog izdanja i cjelovite serije te što je spojeno.
- `carte/Nota-Zero-carte-completa-ro.pdf` — cjelovita knjiga, 478 stranica, format A5; `carte/Nota-Zero-carte-completa-ro.md` — sav tekst PDF-a u formatu Markdown.

Stranice u `serie/` statične su, s tek malim lokalnim skriptama (animacije u pozadini, traka napretka), bez mrežnih poziva, uz jednu iznimku: dvije analize u arhivi (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) učitavaju Chart.js s cdnjs.cloudflare.com za grafikone (tekst se može čitati i bez njega). Nijedna stranica ne učitava vanjske fontove. Tekstovi su fikcija napisana u suradnji s Claudeom (Anthropic); recenzije i ljestvice generira model umjetne inteligencije i nisu neovisna kritika.

## Korisnički vodič

1. Otvorite stranicu i odaberite jezik gumbima **RO / EN / FR / IT / ES / PT / DE / HU** u gornjoj traci (ili iz izbornika ☰ na mobitelu).
2. Čitajte pomicanjem ili skočite na poglavlje iz izbornika „Poglavlja”; „Znanost” vodi do „Znanstvenih bilješki”.
3. Za slušanje: pritisnite 🔊 u traci ili ▶ pokraj naslova poglavlja. Dok reprodukcija traje, **Razmaknica** pauzira/nastavlja, a **Esc** zaustavlja.
4. U ⚙ Pristupačnost postavljate veličinu teksta, font, razmake, kontrast, načine boja i drugo; postavke se spremaju automatski.
5. Koristite 🖨 za ispis teksta.
6. U padajućim izbornicima strelice ↑ / ↓ pomiču odabir, Esc zatvara, Tab zatvara izbornik.

## Privatnost i mreža

- **Lokalna pohrana (localStorage):** jezik (`nz-lang`), veličina teksta (`nz-fz`), postavke pristupačnosti (`nz-a11y-*`, `nz-cb`), zadnje dosegnuto poglavlje (`nz-pos`), brzina i glas čitanja (`nz-tts-speed`, `nz-tts-voice-*`). Tekst i drugi osobni podaci se ne pohranjuju. Iznimka su bilješke koje sami pišete (📝): čuvaju se samo u vašem pregledniku (ključ `fff.nota-zero.notes`), mogu se izbrisati i izvoze se samo ako to zatražite.
- **Mreža:** nisam našao pozive `fetch`/XHR niti skripte ili fontove učitane s vanjskih poslužitelja. Poveznice na centrulstring.ro, alexio.tf, Buy Me a Coffee i chiuta.github.io otvaraju se tek klikom.
- Čitanje glasom koristi glasove instalirane u pregledniku/sustavu; neki preglednici mogu, ovisno o odabranom glasu, slati tekst vlastitoj usluzi govora (ponašanje preglednika, ne aplikacije).

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; tekst, pristupačnost i ispis ne trebaju internet. Čitač glasom ovisi o glasovima dostupnima lokalno u pregledniku/sustavu.

## Licenca

MIT — vidi datoteku LICENSE

## Revizija

Revizija: 2026-10-10 (ažurirano 2026-10-11) — bez `fetch`/XHR/CDN; jedini izlaz na mrežu je klik na poveznice. Ispravci pristupačnosti (oznake za prekidače u ploči pristupačnosti, kontrast u svijetlim temama, ploče tamne pozadine u svijetlom načinu).

## Pretraga i bilješke (od v1.1.0)

- **Lokalna pretraga u tekstu** (gumb 🔎, FFF.search): pretražuje odlomke poglavlja na aktivnom jeziku (ro, en, fr, it, es, pt, de, hu), bez dijakritika i uz manje tipfelere, zatim skače na odlomak. Bez mreže.
- **Oznake i bilješke** (gumb 📝): odaberete odlomak, dodate bilješku; čuvaju se samo u pregledniku, mogu se izbrisati, izvesti kao Markdown i uključene su u sigurnosnu kopiju .fff.json (iz „Transparentnosti”).
- Čitanje poglavlja naglas, kao i prije, ostaje nepromijenjeno; zajednički komplet (core, label, bundle, tts, search).
- Novi tekstovi postoje na svih 8 jezika aplikacije (ro, en, fr, it, es, pt, de, hu); automatske prijevode izvorni govornici nisu provjerili.
- Testovi: `tests/fff-r8.test.mjs` (mreža blokirana, 1280 i 360 px, axe 0 povreda uz otvorene dijaloge, bilješke dodane/trajno spremljene/izbrisane/izvezene).

## Povijest / Dnevnik promjena

### 1.4.8 — 2026-10-23

- Društveni pretpregled: `og:image` upućivao je na nepostojeću datoteku (`og-image.jpg`, HTTP 404); sada upućuje na `screenshot.png`.

### 1.4.7 — 2026-10-23

- Dijalozi: izvorni okviri `alert`/`confirm`/`prompt` zamijenjeni su pristupačnim, prevedenim dijalozima `FFF.dialog` (tipkovnica, zamka fokusa, Escape) s istim ponašanjem (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: ciljevi dodira i najmanja veličina teksta; ciljevi dodira i veličina teksta ispravljeni.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracija, zaštita od clickjackinga
- **21. listopada 2026. (verzija 1.4.1):** `recenzie.html` i `serie/index.html` dobivaju izbornik jezika (8 jezika, `?lang=xx`, zajednički ključ `nz-lang`), a `punti/README.md` dostupan je na 8 jezika; stroga CSP na tim stranicama; poveznica u podnožju prema seriji prati trenutačni jezik. 41 svezak ostaje na rumunjskom.
- **19. listopada 2026. (verzija 1.4.0):** lokalna pretraga i oznake/bilješke opisane gore (uvedene u 1.1.0) prisutne su u trenutačnoj verziji: bile su pogreškom uklonjene u ranijem čišćenju i ponovno su implementirane (pretraga na svih 8 jezika; bilješke s izvozom u Markdown i uključivanjem u sigurnosnu kopiju `.fff.json`; testovi u `tests/fff-r8.test.mjs`). Priča (9 poglavlja), „Znanstvene bilješke” i sučelje dostupni su na 8 jezika (talijanski, španjolski, portugalski, njemački i mađarski dodani su rumunjskom, engleskom i francuskom).

- **19. listopada 2026. (verzija 1.2.0):** u „Znanstvenim bilješkama” poveznice na Horizons (Ciklički svemir, Kozmičko mikrovalno pozadinsko zračenje) i Universul-Observabil-3D; tekstovi ro/en/fr.

- **18. listopada 2026.:** dodana cjelovita serija (`serie/`), početna arhiva, dodatni materijali i PDF knjige; u završnom izdanju knjige II–V imaju cjelovit tekst umjesto sažetaka (vidi `serie/COMPARATIE.md`). Aplikacija u `index.html` nije se promijenila.

- **18. listopada 2026.:** duboke poveznice `?cap=1…7`, `?cap=epilog` i `?cap=science` (ekvivalent `#capN`; hash ima prednost; nevaljane vrijednosti se zanemaruju). Odjeljak „Mostovi prema drugim aplikacijama” u `serie/` i datoteke za uvoz u `punti/`. CSP: hash ponovno izračunat.
- **18. listopada 2026. (verzija 1.1.1):** `?cap=1b` (Interludij) i fokus na ciljno poglavlje pri `?cap=`; poštene oznake za mostove TerRa/ORARIUM u `serie/` (ilustrativno mjesto i vrijeme, orbitalno vrijeme), Zemlja „visoko na mjesečevu nebu” (≈31° elevacije) u sv. I, napomena o arhivi, poveznica mostovi → GitHub; ispravljene datoteke za uvoz (BorderlessMelodies, Akasha, CalmWaves ≤ 8 presetova).
- **14. listopada 2026. (verzija 1.1.0):** lokalna pretraga u tekstu, izvozive oznake i bilješke, zajednički komplet, testovi.

- **12. listopada 2026. (verzija 1.0.0):** 1.0.0 — 2026-10-12: verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji (podnožje, prevedeno RO/EN/FR).

- **11. listopada 2026. (rev. 3):** atribucija citata u zaglavlju više ne dodiruje redak AUTOR/GODINA na računalu (margina ispod citata); traka napretka sada izlaže i procijenjeno preostalo vrijeme (`aria-valuetext`, ukupno ~18 min, RO/EN/FR) i više ne daje NaN na stranicama bez pomicanja. CSP: hash ponovno izračunat.
- **11. listopada 2026. (rev. 2):** 82 umetnuta rukovatelja `onclick`/`onchange` zamijenjena su delegiranim dispečerom (`data-onclick`/`data-onchange`, doslovni argumenti, popis dopuštenih funkcija); CSP sada ima `script-src` s hashom i bez `'unsafe-inline'`. Veličina teksta (A−/A+) primjenjivala se samo djelomično u odlomcima poglavlja pri ≥1100 px i na mobitelu; sada se skalira posvuda. Aktiviranje opcije (npr. disleksija) više ne prebacuje temu sa svijetle (sustavske) na tamnu. Novo: „Nastavi čitanje”.
- **11. listopada 2026.:** sepija način davao je tamnu pozadinu (rgb(26,20,16)); sada je topla svijetla tema (pozadina #f4e8d0, smeđi tekst #3b2a14). Traka napretka i gumbi za podršku sada su u ARIA orijentirima (`complementary`), pa axe-core prijavljuje 0 povreda (pravilo `region`) pri 1280 i 360 px. Nepromijenjeno: 82 umetnuta rukovatelja `onclick` (CSP zadržava `'unsafe-inline'`). Odjeljak „Što ostaje nepoznato · svibanj 2026.” zadržava svoj datum; nisam našao novu eksperimentalnu potvrdu teorije struna, gravitona ili dodatnih dimenzija na taj datum.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Stranica upućuje na Centrul STRING (centrulstring.ro).

## Sažetak na engleskom

Nota Zero spekulativna je kratka priča o teoriji struna Alexandrua Ionuța Chiuțe, predstavljena kao čitateljska stranica u jednoj datoteci na 8 jezika (rumunjski, engleski, francuski, njemački, španjolski, portugalski, talijanski, mađarski) (oko 18 minuta). Ima navigaciju po poglavljima, znanstvene bilješke, čitanje glasom putem sinteze govora preglednika, ispis i široku ploču pristupačnosti (font za disleksiju, razmaci, kontrast, sepija, načini za sljepoću za boje). Postavke se čuvaju u localStorage; bez mrežnih zahtjeva. Licenca MIT.

### 1.4.3 — 2026-10-22
- Traka nastavka, mobilni izbornik i gumb za ispis sada su označeni na trenutačnom jeziku, a naslov poglavlja „sada se čita” u zvuku prati odabrani jezik umjesto rumunjskog.

### 1.4.2 — 2026-10-22
- Kontrole zvučnog čitanja (ploča, gumbi, izbornik glasa, obavijesti) i napomena o fikciji u podnožju sada su prevedeni na svih 8 jezika.

