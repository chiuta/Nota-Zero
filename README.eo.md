# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plene (neniuj retaj petoj; la voĉlegilo uzas voĉojn instalitajn en la aparato)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Fikcio / spekulado.** Literatura verko; la sciencaj notoj celas esti klarigo kaj ne anstataŭas akademiajn fontojn.

Spekulativa fikcia novelo pri la teorio de kordoj, legebla en 8 lingvoj (rumana, angla, franca, germana, hispana, portugala, itala, hungara), kun voĉlegilo kaj alirebleco-opcioj.

**Vive:** https://chiuta.github.io/Nota-Zero/

![Ekrankopio](screenshot.en.png)

## Sinopso

Zara, dekkvinjarulino kiu senĉese demandas “sed de kie venis la punkto?”, vojaĝas al la Luno kiam ŝia patro, la fizikisto Emil Voss, malaperas en la Granda Kvantuma Kolizoro. Paŝante tra malfermaĵo en la halo de la kolizoro, ŝi trovas sin inter kosmaj membranoj, kie ŝi lernas ke la Praeksplodo ne estis punkto, sed tuŝo de du vastaj mondoj — kaj ke ni estas “la universo rigardanta la universon”.

### Eltiraĵo (ĉapitro I, “La malĝusta demando”)

> Zara estis dekkvinjara kaj posedis bluan kajeron kun eluzita kovrilo, kie ŝi kolektis neresponditajn demandojn. Kelkaj havis nur du vortojn. Aliaj plenigis tutan paĝon kaj finiĝis per tri krisignoj. Kio ĉiuj komunis estis ke neniu alia iam demandis ilin, kaj ke ĉiufoje kiam ŝi demandis — en la klaso, ĉe la vespermanĝo, telefone kun sia patro — ŝi ricevis aŭ longan silenton, aŭ rideton kiu signifis: *kia interesa infano*. Zara estis laca de tiu rideto.
>
> La demando kiun ŝi daŭre faris, en diversaj formoj, estis ĉiam la sama:
>
> “Sed de kie venis la punkto?”

(La sinopso kaj la eltiraĵo estas prenitaj el la novelo en `index.html`; la tradukoj krom la rumana estas helpataj de AI.)

## Elŝuto: EPUB kaj PDF

- **EPUB (la novelo, 9 ĉapitroj + sciencaj notoj), unu dosiero por lingvo:** `carte/Nota-Zero-poveste-<lang>.epub` kun `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. Generita el la teksto en `index.html` per `python3 scripts/build_epub.py` (nur norma biblioteko, sen reto). La italaj, hispanaj, portugalaj, germanaj kaj hungaraj versioj estas AI-helpataj tradukoj, nekontrolitaj de denaskaj parolantoj.
- **PDF (la plena serio de 41 volumoj, rumane, 478 paĝoj):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Noto: `index.md` estas pli frua Markdown-versio de la novelo kaj povas diferenci de la teksto en `index.html`, kiu estas la referenco.
- **El la aplikaĵo:** la butono 📖 en la supra breto generas kaj elŝutas la EPUB-on de la aktiva lingvo rekte el la paĝa teksto (loke, sen reto, mane verkita ZIP, sen biblioteko). Kontrolita de `tests/epub-in-app.test.mjs`: valida ZIP/XML kaj samaj ĉapitroj kiel en `carte/`.

## Kio ĝi estas

Nota Zero estas novelo de Alexandru Ionuț Chiuță (2026), prezentita kiel unu-dosiera legopaĝo (`index.html`). Laŭ la paĝo, ĝi estas “spekulativa fikcio · teorio de kordoj · 2087”, kun legotempo de proksimume 18 minutoj, en ok lingvoj (RO · EN · FR · IT · ES · PT · DE · HU). Ĝi komenciĝas: “Antaŭ la Praeksplodo estis io. Neniu scias kio. Zara intencas eltrovi.” La plena teksto estas inkluzivita en la dosiero, kune kun sciencaj notoj.

## Funkcioj

- Interfaco kaj plena teksto en 8 lingvoj (RO, EN, FR, IT, ES, PT, DE, HU): la novelo (9 ĉapitroj) kaj la “Sciencaj notoj” ekzistas en ĉiu lingvo; la italaj, hispanaj, portugalaj, germanaj kaj hungaraj tradukoj estis faritaj kun helpo de AI kaj ne estas kontrolitaj de denaskaj parolantoj; tuja ŝanĝo inter lingvoj.
- Ĉapitroj: I · La malĝusta demando, Intermezo · La patro, II · La muziko antaŭ la sonoj, III · La membrano, IV · Antaŭ la unua sekundo, V · La kordoj, VI · La spegulo de la universo, VII · La reveno, Epilogo · 17 majo 2087, plus la sekcio “Sciencaj notoj”.
- Menuo “Ĉapitroj” kun rekta navigado; butono “↑” por reiri supren; poŝtelefona menuo.
- Voĉlegado (🔊) per la parolsintezo de la retumilo (Web Speech API): butono ▶ ĉe ĉiu ĉapitro, ludilo kun paŭzo, halto, saltado inter pasaĵoj, rapideco (1×) kaj elekto de voĉo.
- Presado (🖨).
- “Daŭrigi legadon”: ĉe nova vizito, se vi antaŭe legis pli ol la unuan ĉapitron, aperas diskreta breto “Vi haltis ĉe …” kun butonoj Daŭrigi kaj Fermi (ĝi sekvas la elektitan lingvon).
- Alireblo-panelo (⚙): teksta grando (A− / A+), dislekcia tiparo (Atkinson Hyperlegible), interspaco de literoj/vortoj/linioj/alineoj, teksta ombro, mallarĝa kolumno, substrekado de ligiloj, alta kontrasto, hela reĝimo, sepia reĝimo (hela bruna fono kun malhelbruna teksto), sen animacioj, legogvidilo, reĝimoj por kolorblindeco (protanopio, deŭteranopio, tritanopio) kaj “Restarigi ĉiujn preferojn”.
- Fona animacio (canvas) en la kapo, kiu povas esti malŝaltita per “Sen animacioj”.

- **Vivaj notoj (2.0.0):** kvin el la sciencaj notoj (kordoj, kompaktigitaj dimensioj, koliziantaj branoj, la gravitono, la holografia principo) malfermiĝas kiel malgrandaj interagaj simuladoj apud la pasaĵo kiu ilin evokas kaj en la sekcio de notoj; skemaj ilustraĵoj, ne laŭ skalo. La teksto de la novelo restas netuŝita.

## Aliaj dosieroj

- `index.md` — la teksto de la novelo en Markdown-formato (rumana versio).
- `recenzie.html` — “Plena recenzo” de la verko, **generita de AI-modelo (Claude Sonnet 4.6)**, ne sendependa literatura kritiko; la poentoj (ekz. 9.4/10) estas aŭtomate generitaj kaj ne estis validigitaj de homa taksanto. La etikedo “Recenzie generată de AI / AI-generated review” estas montrata dulingve (RO/EN) en la titolo, en la kapo, en la noto kaj en la piedo.
- Lingvaj limoj: la recenzo (`recenzie.html`) kaj la indekso de la serio (`serie/index.html`) havas lingvoelektilon (RO/EN/FR/IT/ES/PT/DE/HU; ligilo `?lang=xx`; la elekto estas dividata kun la aplikaĵo per `nz-lang`), kaj la importa gvidilo `punti/README.md` ekzistas en 8 lingvoj (la angla estas kanona). Ankoraŭ **nur en la rumana**: la 41 volumoj (`serie/vol-*.html`, la kritika aparato, la suplementaj dosieroj kaj la komenca arkivo), `carte/` (la libro, PDF), la datumdosieroj en `punti/import/` kaj `index.md` (la novelo); la indekso de la serio tion deklaras en la aliaj lingvoj. La tradukoj de la recenzo kaj de la importa gvidilo estas aŭtomataj, nekontrolitaj de denaskaj parolantoj, kaj bezonas revizion (kritika tono, fizikaj terminoj kiel ekpiroza/bulk/brano). La recenzo priskribas la aplikaĵon v14 (RO/EN/FR) kaj ne estis ĝisdatigita por la 8 lingvoj de la aplikaĵo.

## La plena serio (41 volumoj)

Krom la novelo en `index.html` (volumo I), la deponejo enhavas la serion *Nota Zero* en la rumana:

- `serie/` — la fina eldono (19 dosieroj, 41 volumoj), kun `index.html` kiel enhavtabelo. Ĝi komenciĝas ĉe `serie/index.html`.
- `serie/arhiva-initiala/` — la komenca serio, kun la volumoj laŭ temoj, kaj la 10 kritikaj analizoj (generitaj de AI-modelo).
- `serie/suplimentare/` — *Nota Muzicii* (Vol. XVII-A), dek prozaj scenoj, fikcia recenzo el la jaro 2400 kaj la realiga gvidilo.
- `serie/COMPARATIE.md` — la komparo inter la fina eldono kaj la plena serio kaj kio estis kunfandita.
- `carte/Nota-Zero-carte-completa-ro.pdf` — la plena libro, 478 paĝoj, formato A5; `carte/Nota-Zero-carte-completa-ro.md` — la tuta teksto de la PDF, en Markdown.

La paĝoj en `serie/` estas statikaj, kun nur malgrandaj lokaj skriptoj (fonaj animacioj, progresbreto), sen retaj vokoj, kun unu escepto: du analizoj en la arkivo (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) ŝargas Chart.js de cdnjs.cloudflare.com por diagramoj (la teksto legeblas sen ĝi). Neniu paĝo ŝargas eksterajn tiparojn. La tekstoj estas fikcio verkita en kunlaboro kun Claude (Anthropic); la recenzoj kaj rangotabeloj estas generitaj de AI-modelo kaj ne estas sendependa kritiko.

## Uzogvidilo

1. Malfermu la paĝon kaj elektu la lingvon per la butonoj **RO / EN / FR / IT / ES / PT / DE / HU** en la supra breto (aŭ el la menuo ☰ en poŝtelefono).
2. Legu rulante, aŭ saltu al ĉapitro el la menuo “Ĉapitroj”; “Scienco” kondukas vin al la “Sciencaj notoj”.
3. Por aŭskulti: premu 🔊 en la breto aŭ ▶ apud la titolo de ĉapitro. Dum la ludado, **Space** paŭzigas/daŭrigas kaj **Esc** haltigas.
4. El ⚙ Alireblo vi agordas la tekstan grandon, tiparon, interspacojn, kontraston, kolorreĝimojn kaj pli; la preferoj estas konservataj aŭtomate.
5. Uzu 🖨 por presi la tekston.
6. En la ŝprucmenuoj, la sagoj ↑ / ↓ movas la elekton, Esc fermas, Tab fermas la menuon.

## Privateco kaj reto

- **Loka konservejo (localStorage):** la lingvo (`nz-lang`), la teksta grando (`nz-fz`), la alireblo-preferoj (`nz-a11y-*`, `nz-cb`), la laste atingita ĉapitro (`nz-pos`), la legorapideco kaj voĉo (`nz-tts-speed`, `nz-tts-voice-*`). La teksto kaj aliaj personaj datumoj ne estas konservataj. La notoj kiujn vi mem skribas (📝) estas escepto: ili estas konservataj nur en via retumilo (ŝlosilo `fff.nota-zero.notes`), povas esti forigitaj kaj estas eksportataj nur se vi petas tion.
- **Reto:** mi trovis neniujn vokojn `fetch`/XHR kaj neniujn skriptojn aŭ tiparojn ŝargitajn de eksteraj serviloj. La ligiloj al centrulstring.ro, alexio.tf, Buy Me a Coffee kaj chiuta.github.io malfermiĝas nur per klako.
- La voĉlegado uzas la voĉojn instalitajn en la retumilo/sistemo; kelkaj retumiloj povas sendi la tekston al sia propra voĉa servo, depende de la elektita voĉo (konduto de la retumilo, ne de la aplikaĵo).

## Ruli loke / senrete

Elŝutu `index.html` kaj malfermu ĝin en retumilo; la teksto, la alireblo kaj la presado ne bezonas interreton. La voĉlegilo dependas de la voĉoj loke disponeblaj en la retumilo/sistemo.

## Licenco

MIT — vidu la dosieron LICENSE

## Revizio

Revizio: 2026-10-10 (ĝisdatigita 2026-10-11) — sen `fetch`/XHR/CDN; la sola reta eliro estas ĉe klako sur ligiloj. Korektoj pri alireblo (etikedoj por la ŝaltiloj en la alireblo-panelo, kontrasto en helaj temoj, paneloj kun malhela fono en hela reĝimo).

## Serĉo kaj notoj (ekde v1.1.0)

- **Loka serĉo en la teksto** (la butono 🔎, FFF.search): serĉas en la alineoj de la ĉapitroj en la aktiva lingvo (ro, en, fr, it, es, pt, de, hu), sen supersignoj kaj kun etaj eraroj, poste saltas al la pasaĵo. Sen reto.
- **Legosignoj kaj notoj** (la butono 📝): vi elektas pasaĵon, aldonas noton; ili estas konservataj nur en la retumilo, povas esti forigitaj, eksportitaj kiel Markdown kaj estas inkluzivitaj en la rezerva kopio .fff.json (el “Travidebleco”).
- La voĉlegado de ĉapitroj, kiel antaŭe, restas neŝanĝita; komuna ilaro (core, label, bundle, tts, search).
- La novaj tekstoj estas en ĉiuj 8 lingvoj de la aplikaĵo (ro, en, fr, it, es, pt, de, hu); la aŭtomataj tradukoj ne estas kontrolitaj de denaskaj parolantoj.
- Testoj: `tests/fff-r8.test.mjs` (reto blokita, 1280 kaj 360 px, axe 0 malobservoj kun malfermitaj dialogoj, notoj aldonitaj/konservitaj/forigitaj/eksportitaj).

## Historio / Ŝanĝprotokolo

### 1.4.8 — 2026-10-23

- Socia antaŭrigardo: `og:image` montris al neekzistanta dosiero (`og-image.jpg`, HTTP 404); nun ĝi montras al `screenshot.png`.

### 1.4.7 — 2026-10-23

- Dialogoj: la denaskaj skatoloj `alert`/`confirm`/`prompt` estis anstataŭitaj per alireblaj, tradukitaj dialogoj `FFF.dialog` (klavaro, fokusa kaptilo, Escape) kun sama konduto (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: tuŝcelaĵoj kaj minimuma teksta grando; la tuŝcelaĵoj kaj la teksta grando estis korektitaj.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking
- **21 oktobro 2026 (versio 1.4.1):** `recenzie.html` kaj `serie/index.html` ricevas lingvoelektilon (8 lingvoj, `?lang=xx`, komuna ŝlosilo `nz-lang`) kaj `punti/README.md` disponeblas en 8 lingvoj; strikta CSP en ĉi tiuj paĝoj; la piedlinka ligilo al la serio sekvas la nunan lingvon. La 41 volumoj restas en la rumana.
- **19 oktobro 2026 (versio 1.4.0):** la loka serĉo kaj la legosignoj/notoj priskribitaj supre (enkondukitaj en 1.1.0) ĉeestas en la nuna versio: ili estis forigitaj erare en pli frua purigado kaj estis reimplementitaj (serĉo en ĉiuj 8 lingvoj; notoj kun Markdown-eksporto kaj inkludo en la rezerva kopio `.fff.json`; testoj en `tests/fff-r8.test.mjs`). La novelo (9 ĉapitroj), la “Sciencaj notoj” kaj la interfaco disponeblas en 8 lingvoj (la itala, hispana, portugala, germana kaj hungara aldonitaj al la rumana, angla kaj franca).

- **19 oktobro 2026 (versio 1.2.0):** en “Sciencaj notoj”, ligiloj al Horizons (Cikla universo, Kosma mikroonda fono) kaj Universul-Observabil-3D; tekstoj ro/en/fr.

- **18 oktobro 2026:** aldonitaj la plena serio (`serie/`), la komenca arkivo, la suplementaj materialoj kaj la PDF de la libro; en la fina eldono, la libroj II–V havas la plenan tekston anstataŭ resumoj (vidu `serie/COMPARATIE.md`). La aplikaĵo en `index.html` ne ŝanĝiĝis.

- **18 oktobro 2026:** profundaj ligiloj `?cap=1…7`, `?cap=epilog` kaj `?cap=science` (ekvivalentaj al `#capN`; la haŝo havas prioritaton; malvalidaj valoroj estas ignorataj). Sekcio “Pontoj al aliaj aplikaĵoj” en `serie/` kaj importaj dosieroj en `punti/`. CSP: haŝo rekalkulita.
- **18 oktobro 2026 (versio 1.1.1):** `?cap=1b` (Intermezo) kaj fokuso sur la cela ĉapitro ĉe `?cap=`; honestaj etikedoj por la pontoj TerRa/ORARIUM en `serie/` (ilustra loko kaj tempo, orbita tempo), la Tero “alte en la luna ĉielo” (≈31° alteco) en Vol. I, la arkiva noto, la ligilo pontoj → GitHub; korektitaj importaj dosieroj (BorderlessMelodies, Akasha, CalmWaves ≤ 8 antaŭagordoj).
- **14 oktobro 2026 (versio 1.1.0):** loka serĉo en la teksto, eksporteblaj legosignoj kaj notoj, komuna ilaro, testoj.

- **12 oktobro 2026 (versio 1.0.0):** 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo (piedo, tradukita RO/EN/FR).

- **11 oktobro 2026 (rev. 3):** la atribuo de la citaĵo en la kapo ne plu tuŝas la vicon AŬTORO/JARO sur labortablo (marĝeno sub la citaĵo); la progresbreto ankaŭ elmontras la taksitan restantan tempon (`aria-valuetext`, ~18 min entute, RO/EN/FR) kaj ne plu produktas NaN en paĝoj sen rulado. CSP: haŝo rekalkulita.
- **11 oktobro 2026 (rev. 2):** la 82 enliniaj traktiloj `onclick`/`onchange` estis anstataŭitaj per delegita dispeĉero (`data-onclick`/`data-onchange`, laŭliteraj argumentoj, blanka listo de funkcioj); la CSP nun havas `script-src` kun haŝo kaj sen `'unsafe-inline'`. La teksta grando (A−/A+) estis aplikata nur parte en la ĉapitraj alineoj je ≥1100 px kaj en poŝtelefono; nun ĝi skaliĝas ĉie. Aktivigo de opcio (ekz. dislekcio) ne plu ŝanĝas la temon de hela (sistema) al malhela. Nova: “Daŭrigi legadon”.
- **11 oktobro 2026:** la sepia reĝimo donis malhelan fonon (rgb(26,20,16)); nun ĝi estas varma hela temo (fono #f4e8d0, bruna teksto #3b2a14). La progresbreto kaj la subtenaj butonoj nun estas en ARIA-orientiloj (`complementary`), do axe-core raportas 0 malobservojn (la regulo `region`) je 1280 kaj 360 px. Neŝanĝite: 82 enliniaj traktiloj `onclick` (la CSP konservas `'unsafe-inline'`). La sekcio “Kio restas nekonata · majo 2026” konservas sian daton; je ĉi tiu dato mi trovis neniun novan eksperimentan konfirmon de la teorio de kordoj, la gravitono aŭ la ekstraj dimensioj.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf. La paĝo ligas al Centrul STRING (centrulstring.ro).

## Angla resumo

Nota Zero estas spekulativa fikcia novelo pri la teorio de kordoj de Alexandru Ionuț Chiuță, prezentita kiel unu-dosiera legopaĝo en 8 lingvoj (rumana, angla, franca, germana, hispana, portugala, itala, hungara) (ĉirkaŭ 18 minutoj). Ĝi havas ĉapitran navigadon, sciencajn notojn, retumilan voĉlegadon, presadon kaj ampleksan alireblo-panelon (dislekcia tiparo, interspacoj, kontrasto, sepio, reĝimoj por kolorblindeco). Preferoj estas konservataj en localStorage; neniuj retaj petoj. MIT-licenco.

### 1.4.3 — 2026-10-22
- La daŭrig-breto, la poŝtelefona menuo kaj la presa butono nun estas etikeditaj en la nuna lingvo, kaj la titolo de la ĉapitro “nun legata” en la sono sekvas la elektitan lingvon anstataŭ la rumana.

### 1.4.2 — 2026-10-22
- La kontroliloj de sonlegado (panelo, butonoj, voĉelektilo, anoncoj) kaj la fikcia noto en la piedo nun estas tradukitaj en ĉiujn 8 lingvojn.

