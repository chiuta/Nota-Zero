# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm · **Jashtë linje:** plotësisht (pa kërkesa rrjeti; lexuesi me zë përdor zërat e instaluar në pajisje)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Fiksion / spekulim.** Vepër letrare; shënimet shkencore janë menduar si shpjegim dhe nuk zëvendësojnë burimet akademike.

Tregim i shkurtër fantastiko-spekulativ mbi teorinë e telave, i lexueshëm në 8 gjuhë (rumanisht, anglisht, frëngjisht, gjermanisht, spanjisht, portugalisht, italisht, hungarisht), me lexues me zë dhe opsione aksesueshmërie.

**Drejtpërdrejt:** https://chiuta.github.io/Nota-Zero/

![Pamje ekrani](screenshot.en.png)

## Sinopsis

Zara, një pesëmbëdhjetëvjeçare që pyet vazhdimisht “po pika nga erdhi?”, udhëton drejt Hënës kur babai i saj, fizikani Emil Voss, zhduket brenda Përplasësit të Madh Kuantik. Duke kaluar nëpër një hapje në sallën e përplasësit, ajo gjendet mes membranave kozmike, ku mëson se Big Bengu nuk ishte një pikë, por prekja e dy botëve të mëdha — dhe se ne jemi “universi që shikon universin”.

### Fragment (kapitulli I, “Pyetja e gabuar”)

> Zara ishte pesëmbëdhjetë vjeç dhe mbante një bllok blu me kopertinë të konsumuar, ku mblidhte pyetjet pa përgjigje. Disa ishin dy fjalë të gjata. Të tjera shtriheshin në një faqe të plotë dhe mbyllnin me tri pikëçuditëse. Ajo që kishin të përbashkët ishte se askush tjetër nuk i kishte bërë, dhe se sa herë i bënte — në klasë, në darkë, në telefon me të atin — merrte ose një heshtje të gjatë, ose një buzëqeshje që donte të thoshte: *çfarë fëmije interesant*. Zara ishte lodhur nga ajo buzëqeshje.
>
> Pyetja që bënte vazhdimisht, në forma të ndryshme, ishte gjithmonë e njëjta:
>
> “Po pika nga erdhi?”

(Sinopsisi dhe fragmenti janë marrë nga tregimi në `index.html`; përkthimet përveç rumanishtes janë të ndihmuara nga IA.)

## Shkarkim: EPUB dhe PDF

- **EPUB (tregimi, 9 kapituj + shënime shkencore), një skedar për gjuhë:** `carte/Nota-Zero-poveste-<lang>.epub` me `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. Gjenerohet nga teksti në `index.html` me `python3 scripts/build_epub.py` (vetëm biblioteka standarde, pa rrjet). Versionet në italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht janë përkthime të ndihmuara nga IA, të pakontrolluara nga folës amtarë.
- **PDF (seria e plotë me 41 vëllime, rumanisht, 478 faqe):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Shënim: `index.md` është një version më i hershëm Markdown i tregimit dhe mund të ndryshojë nga teksti në `index.html`, i cili është reference.
- **Nga aplikacioni:** butoni 📖 në shiritin e sipërm gjeneron dhe shkarkon EPUB-in e gjuhës aktive drejtpërdrejt nga teksti i faqes (lokalisht, pa rrjet, ZIP i shkruar me dorë, pa bibliotekë). Kontrolluar nga `tests/epub-in-app.test.mjs`: ZIP/XML i vlefshëm dhe të njëjtët kapituj si në `carte/`.

## Çfarë është

Nota Zero është një tregim i shkurtër i Alexandru Ionuț Chiuță (2026), i paraqitur si një faqe leximi me një skedar të vetëm (`index.html`). Sipas faqes, është “fiksion spekulativ · teoria e telave · 2087”, me kohë leximi rreth 18 minuta, në tetë gjuhë (RO · EN · FR · IT · ES · PT · DE · HU). Fillon kështu: “Para Big Bengut kishte diçka. Askush nuk e di çfarë. Zara synon ta zbulojë.” Teksti i plotë përfshihet në skedar, së bashku me shënimet shkencore.

## Veçoritë

- Ndërfaqja dhe teksti i plotë në 8 gjuhë (RO, EN, FR, IT, ES, PT, DE, HU): tregimi (9 kapituj) dhe “Shënimet shkencore” ekzistojnë në çdo gjuhë; përkthimet në italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht janë bërë me ndihmën e IA-së dhe nuk janë kontrolluar nga folës amtarë; kalim i çastit mes gjuhëve.
- Kapitujt: I · Pyetja e gabuar, Interlud · Ati, II · Muzika para tingujve, III · Membrana, IV · Para sekondës së parë, V · Telat, VI · Pasqyra e universit, VII · Kthimi, Epilog · 17 maj 2087, plus pjesa “Shënimet shkencore”.
- Një meny “Kapitujt” me navigim të drejtpërdrejtë; një buton “↑” për t’u kthyer në krye; meny për celular.
- Lexim me zë (🔊) përmes sintezës së të folurit të shfletuesit (Web Speech API): një buton ▶ te çdo kapitull, një lexues me pauzë, ndalim, kalim mes pjesëve, shpejtësi (1×) dhe zgjedhje zëri.
- Printim (🖨).
- “Vazhdo leximin”: në një vizitë të re, nëse keni lexuar më tej se kapitulli i parë, shfaqet një shirit diskret “U ndalët te …” me butonat Vazhdo dhe Mbyll (ndjek gjuhën e zgjedhur).
- Paneli i aksesueshmërisë (⚙): madhësia e tekstit (A− / A+), shkronja për disleksinë (Atkinson Hyperlegible), hapësira mes shkronjave/fjalëve/rreshtave/paragrafëve, hije teksti, kolonë e ngushtë, nënvizim lidhjesh, kontrast i lartë, mënyra e çelët, mënyra sepia (sfond bezhë i çelët me tekst kafe), pa animacione, udhëzues leximi, mënyra për verbëri ngjyrash (protanopi, deuteranopi, tritanopi) dhe “Rivendos të gjitha preferencat”.
- Një animacion sfondi (canvas) në kokë, që mund të çaktivizohet nga “Pa animacione”.

- **Shënime të gjalla (2.0.0):** pesë nga shënimet shkencore (telat, dimensionet e kompaktuara, brana që përplasen, gravitoni, parimi holografik) hapen si simulime të vogla interaktive pranë pasazhit që i përmend dhe në pjesën e shënimeve; ilustrime skematike, jo në shkallë. Teksti i tregimit nuk është prekur.

## Skedarë të tjerë

- `index.md` — teksti i tregimit në format Markdown (versioni rumanisht).
- `recenzie.html` — një “Recension shterues” i veprës, **gjeneruar nga një model IA (Claude Sonnet 4.6)**, jo kritikë letrare e pavarur; vlerësimet (p.sh. 9.4/10) gjenerohen automatikisht dhe nuk janë validuar nga një vlerësues njerëzor. Etiketa “Recenzie generată de AI / AI-generated review” shfaqet dygjuhësh (RO/EN) në titull, në kokë, në shënim dhe në fund.
- Kufizimet gjuhësore: recensioni (`recenzie.html`) dhe indeksi i serisë (`serie/index.html`) kanë zgjedhës gjuhe (RO/EN/FR/IT/ES/PT/DE/HU; lidhja `?lang=xx`; zgjedhja ndahet me aplikacionin përmes `nz-lang`), dhe udhëzuesi i importit `punti/README.md` ekziston në 8 gjuhë (anglishtja kanonike). Ende **vetëm në rumanisht**: 41 vëllimet (`serie/vol-*.html`, aparati kritik, skedarët plotësues dhe arkivi fillestar), `carte/` (libri, PDF), skedarët e të dhënave në `punti/import/` dhe `index.md` (tregimi); indeksi i serisë e thotë këtë në gjuhët e tjera. Përkthimet e recensionit dhe të udhëzuesit të importit janë automatike, të pakontrolluara nga folës amtarë, dhe kanë nevojë për rishikim (toni kritik, terma fizikë si ekpirotik/bulk/branë). Recensioni përshkruan aplikacionin v14 (RO/EN/FR) dhe nuk u përditësua për 8 gjuhët e aplikacionit.

## Seria e plotë (41 vëllime)

Përveç tregimit në `index.html` (vëllimi I), depoja përmban serinë *Nota Zero* në rumanisht:

- `serie/` — botimi përfundimtar (19 skedarë, 41 vëllime), me `index.html` si tabelë përmbajtjeje. Fillon te `serie/index.html`.
- `serie/arhiva-initiala/` — seria fillestare, me vëllimet sipas temave, dhe 10 analizat kritike (gjeneruar nga një model IA).
- `serie/suplimentare/` — *Nota Muzicii* (Vëll. XVII-A), dhjetë skena në prozë, një recension fiktiv nga viti 2400 dhe udhëzuesi i zbatimit.
- `serie/COMPARATIE.md` — krahasimi mes botimit përfundimtar dhe serisë së plotë dhe çfarë u bashkua.
- `carte/Nota-Zero-carte-completa-ro.pdf` — libri i plotë, 478 faqe, format A5; `carte/Nota-Zero-carte-completa-ro.md` — i gjithë teksti i PDF-së, në Markdown.

Faqet në `serie/` janë statike, vetëm me skripte të vogla lokale (animacione sfondi, shirit përparimi), pa thirrje rrjeti, me një përjashtim: dy analiza në arkiv (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) ngarkojnë Chart.js nga cdnjs.cloudflare.com për grafikët (teksti mund të lexohet pa të). Asnjë faqe nuk ngarkon shkronja të jashtme. Tekstet janë fiksion i shkruar në bashkëpunim me Claude (Anthropic); recensionet dhe renditjet gjenerohen nga një model IA dhe nuk janë kritikë e pavarur.

## Udhëzues përdorimi

1. Hapni faqen dhe zgjidhni gjuhën me butonat **RO / EN / FR / IT / ES / PT / DE / HU** në shiritin e sipërm (ose nga menyja ☰ në celular).
2. Lexoni duke lëvizur, ose kaloni te një kapitull nga menyja “Kapitujt”; “Shkenca” ju çon te “Shënimet shkencore”.
3. Për dëgjim: shtypni 🔊 në shirit ose ▶ pranë titullit të një kapitulli. Gjatë riprodhimit, **Space** bën pauzë/vazhdon dhe **Esc** ndalon.
4. Nga ⚙ Aksesueshmëria rregulloni madhësinë e tekstit, shkronjat, hapësirat, kontrastin, mënyrat e ngjyrave e më shumë; preferencat ruhen automatikisht.
5. Përdorni 🖨 për të printuar tekstin.
6. Në menytë rënëse, shigjetat ↑ / ↓ lëvizin përzgjedhjen, Esc mbyll, Tab mbyll menynë.

## Privatësia dhe rrjeti

- **Ruajtja lokale (localStorage):** gjuha (`nz-lang`), madhësia e tekstit (`nz-fz`), preferencat e aksesueshmërisë (`nz-a11y-*`, `nz-cb`), kapitulli i fundit i arritur (`nz-pos`), shpejtësia e leximit dhe zëri (`nz-tts-speed`, `nz-tts-voice-*`). Teksti dhe të dhëna të tjera personale nuk ruhen. Përjashtim bëjnë shënimet që shkruani vetë (📝): ato ruhen vetëm në shfletuesin tuaj (çelësi `fff.nota-zero.notes`), mund të fshihen dhe eksportohen vetëm nëse e kërkoni.
- **Rrjeti:** nuk gjeta thirrje `fetch`/XHR dhe as skripte apo shkronja të ngarkuara nga serverë të jashtëm. Lidhjet te centrulstring.ro, alexio.tf, Buy Me a Coffee dhe chiuta.github.io hapen vetëm me klikim.
- Leximi me zë përdor zërat e instaluar në shfletues/sistem; disa shfletues mund t’i dërgojnë tekstin shërbimit të tyre të zërit, në varësi të zërit të zgjedhur (sjellje e shfletuesit, jo e aplikacionit).

## Ekzekutimi lokal / jashtë linje

Shkarkoni `index.html` dhe hapeni në një shfletues; teksti, aksesueshmëria dhe printimi nuk kanë nevojë për internet. Lexuesi me zë varet nga zërat e disponueshëm lokalisht në shfletues/sistem.

## Licenca

MIT — shihni skedarin LICENSE

## Auditimi

Auditim: 2026-10-10 (përditësuar 2026-10-11) — pa `fetch`/XHR/CDN; e vetmja dalje në rrjet është me klikimin e lidhjeve. Rregullime aksesueshmërie (etiketa për ndërruesit në panelin e aksesueshmërisë, kontrasti në temat e çelëta, panele me sfond të errët në mënyrën e çelët).

## Kërkim dhe shënime (nga v1.1.0)

- **Kërkim lokal në tekst** (butoni 🔎, FFF.search): kërkon në paragrafët e kapitujve në gjuhën aktive (ro, en, fr, it, es, pt, de, hu), pa diakritikë dhe me gabime të vogla, pastaj kalon te pasazhi. Pa rrjet.
- **Faqeshënues dhe shënime** (butoni 📝): zgjidhni një pasazh, shtoni një shënim; ruhen vetëm në shfletues, mund të fshihen, të eksportohen si Markdown dhe përfshihen në kopjen rezervë .fff.json (nga “Transparenca”).
- Leximi me zë i kapitujve, si më parë, mbetet i pandryshuar; paketë e përbashkët (core, label, bundle, tts, search).
- Tekstet e reja janë në të 8 gjuhët e aplikacionit (ro, en, fr, it, es, pt, de, hu); përkthimet automatike nuk janë kontrolluar nga folës amtarë.
- Teste: `tests/fff-r8.test.mjs` (rrjeti i bllokuar, 1280 dhe 360 px, axe 0 shkelje me dialogët të hapur, shënime të shtuara/ruajtura/fshira/eksportuara).

## Historiku / Ditari i ndryshimeve

### 1.4.8 — 2026-10-23

- Paraparja sociale: `og:image` tregonte një skedar që nuk ekziston (`og-image.jpg`, HTTP 404); tani tregon `screenshot.png`.

### 1.4.7 — 2026-10-23

- Dialogët: kutitë native `alert`/`confirm`/`prompt` u zëvendësuan me dialogë `FFF.dialog` të aksesueshëm dhe të përkthyer (tastierë, kurth fokusi, Escape) me të njëjtën sjellje (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit; objektivat e prekjes dhe madhësia e tekstit u korrigjuan.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 me 600 000 iteracione, mbrojtje kundër clickjacking
- **21 tetor 2026 (versioni 1.4.1):** `recenzie.html` dhe `serie/index.html` marrin një zgjedhës gjuhe (8 gjuhë, `?lang=xx`, çelës i përbashkët `nz-lang`) dhe `punti/README.md` është i disponueshëm në 8 gjuhë; CSP e rreptë në këto faqe; lidhja në fund për te seria ndjek gjuhën aktuale. 41 vëllimet mbeten në rumanisht.
- **19 tetor 2026 (versioni 1.4.0):** kërkimi lokal dhe faqeshënuesit/shënimet e përshkruara më sipër (të futura në 1.1.0) janë të pranishme në versionin aktual: ishin hequr gabimisht në një pastrim të mëparshëm dhe u ri-implementuan (kërkim në të 8 gjuhët; shënime me eksport Markdown dhe përfshirje në kopjen rezervë `.fff.json`; teste në `tests/fff-r8.test.mjs`). Tregimi (9 kapituj), “Shënimet shkencore” dhe ndërfaqja janë të disponueshme në 8 gjuhë (italishtja, spanjishtja, portugalishtja, gjermanishtja dhe hungarishtja u shtuan te rumanishtja, anglishtja dhe frëngjishtja).

- **19 tetor 2026 (versioni 1.2.0):** te “Shënimet shkencore”, lidhje me Horizons (Universi ciklik, Sfondi kozmik me mikrovalë) dhe Universul-Observabil-3D; tekste ro/en/fr.

- **18 tetor 2026:** u shtuan seria e plotë (`serie/`), arkivi fillestar, materialet plotësuese dhe PDF-ja e librit; në botimin përfundimtar, librat II–V kanë tekstin e plotë në vend të përmbledhjeve (shihni `serie/COMPARATIE.md`). Aplikacioni në `index.html` nuk ndryshoi.

- **18 tetor 2026:** lidhje të thella `?cap=1…7`, `?cap=epilog` dhe `?cap=science` (ekuivalente me `#capN`; hash-i ka përparësi; vlerat e pavlefshme injorohen). Një pjesë “Ura drejt aplikacioneve të tjera” në `serie/` dhe skedarë importi në `punti/`. CSP: hash-i u rillogarit.
- **18 tetor 2026 (versioni 1.1.1):** `?cap=1b` (Interlud) dhe fokus te kapitulli i synuar te `?cap=`; etiketa të ndershme për urat TerRa/ORARIUM në `serie/` (vend dhe kohë ilustruese, kohë orbitale), Toka “lart në qiellin hënor” (≈31° lartësi) në Vëll. I, shënimi i arkivit, lidhja urat → GitHub; skedarë importi të korrigjuar (BorderlessMelodies, Akasha, CalmWaves ≤ 8 paravendosje).
- **14 tetor 2026 (versioni 1.1.0):** kërkim lokal në tekst, faqeshënues dhe shënime të eksportueshme, paketë e përbashkët, teste.

- **12 tetor 2026 (versioni 1.0.0):** 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion (në fund, të përkthyera RO/EN/FR).

- **11 tetor 2026 (rev. 3):** atribuimi i citatit në kokë nuk prek më rreshtin AUTORI/VITI në desktop (hapësirë nën citat); shiriti i përparimit shfaq edhe kohën e vlerësuar të mbetur (`aria-valuetext`, ~18 min gjithsej, RO/EN/FR) dhe nuk jep më NaN në faqet pa lëvizje. CSP: hash-i u rillogarit.
- **11 tetor 2026 (rev. 2):** 82 mbajtësit inline `onclick`/`onchange` u zëvendësuan me një shpërndarës të deleguar (`data-onclick`/`data-onchange`, argumente të drejtpërdrejta, listë e bardhë funksionesh); CSP tani ka `script-src` me hash dhe pa `'unsafe-inline'`. Madhësia e tekstit (A−/A+) zbatohej vetëm pjesërisht në paragrafët e kapitujve në ≥1100 px dhe në celular; tani shkallëzohet kudo. Aktivizimi i një opsioni (p.sh. disleksia) nuk e kalon më temën nga e çelët (sistemi) në të errët. E re: “Vazhdo leximin”.
- **11 tetor 2026:** mënyra sepia jepte sfond të errët (rgb(26,20,16)); tani është temë e ngrohtë e çelët (sfondi #f4e8d0, teksti kafe #3b2a14). Shiriti i përparimit dhe butonat e mbështetjes tani janë në pika referimi ARIA (`complementary`), kështu axe-core raporton 0 shkelje (rregulli `region`) në 1280 dhe 360 px. Të pandryshuara: 82 mbajtësit inline `onclick` (CSP mban `'unsafe-inline'`). Pjesa “Çfarë mbetet e panjohur · maj 2026” mban datën e vet; në këtë datë nuk gjeta konfirmim të ri eksperimental të teorisë së telave, gravitonit apo dimensioneve shtesë.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Faqja lidhet me Centrul STRING (centrulstring.ro).

## Përmbledhje në anglisht

Nota Zero është një tregim i shkurtër fantastiko-spekulativ mbi teorinë e telave nga Alexandru Ionuț Chiuță, i paraqitur si një faqe leximi me një skedar të vetëm në 8 gjuhë (rumanisht, anglisht, frëngjisht, gjermanisht, spanjisht, portugalisht, italisht, hungarisht) (rreth 18 minuta). Ka navigim kapitujsh, shënime shkencore, lexim me zë nga shfletuesi, printim dhe një panel të gjerë aksesueshmërie (shkronja për disleksinë, hapësira, kontrast, sepia, mënyra për verbëri ngjyrash). Preferencat ruhen në localStorage; pa kërkesa rrjeti. Licenca MIT.

### 1.4.3 — 2026-10-22
- Shiriti i vazhdimit, menyja e celularit dhe butoni i printimit tani janë etiketuar në gjuhën aktuale, dhe titulli i kapitullit “po lexohet tani” në audio ndjek gjuhën e zgjedhur në vend të rumanishtes.

### 1.4.2 — 2026-10-22
- Kontrollet e leximit audio (paneli, butonat, zgjedhësi i zërit, njoftimet) dhe njoftimi i fiksionit në fund tani janë përkthyer në të 8 gjuhët.

