# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.3 · **Soñki yañalanuv:** 2026-11-22

**Vaziyet:** barqarar · **Oflayn:** tam (tarmaq soralmaları yoq; sesli oquvcı cihazğa quruldırılğan seslerni qullana)

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Hayal / spekülâtsiya.** Edebiy eser; ilmiy añlatmalar izaat içün olıp, akademik menbalarnıñ yerini tutmay.

İp teoriyası aqqında 8 tilde (romen, ingliz, fransuz, nemis, ispan, portugal, italyan, macar) oqulabilgen, sesli oquvcılı ve erişilebilirlik imkânlı spekülâtiv hayal hikâyesi.

**Canlı:** https://chiuta.github.io/Nota-Zero/

![Ekran körünişi](screenshot.en.png)

## Hulâsa

Zara, on beş yaşında ve daima “amma nokta neredem çıqtı?” dep soralğan qız, babası, fizik Emil Voss, Büyük Kvant Kollayderinde yoq olğanda Ayğa seyahat ete. Kollayder zalındaki bir açıqlıqtan keçip, o, kosmik membranalar arasında buluna; orada Büyük Patlama bir nokta değil, eki ulu dünyanıñ bir-birine temesi olğanını — ve bizim “kâinatnıñ kâinatqa baqıvı” olğanımıznı öğrene.

### Parça (I bölük, “Yañlış sual”)

> Zara on beş yaşında edi ve eskirgen qapaqlı mavi bir defter tuta edi, oña cevapsız sualler yazıp toplay edi. Bazıları eki sözden ibaret edi. Digerleri bütün bir sayfa tola ve üç ünlem işareti ile bite edi. Olarnıñ ortaq tarafı şu edi: olarnı başqa kimse sorğan degil edi, ve o her soruğan sayın — sınıfta, aqşam aşta, babası ile telefonda — yaki uzun bir sükût, yaki şu mânâda bir tebessüm cevap ola edi: *ne qadar qızıqlı bala*. Zara o tebessümden usanğan edi.
>
> Daima, türlü şekillerde, soralğan sual hep aynı edi:
>
> “Amma nokta neredem çıqtı?”

(Hulâsa ve parça `index.html` içindeki hikâyeden alındı; romen tilinden başqa tercimeler yapay zekâ yardımı ile yapıldı.)

## Yükle: EPUB ve PDF

- **EPUB (hikâye, 9 bölük + ilmiy añlatmalar), her tilge bir fayl:** `carte/Nota-Zero-poveste-<lang>.epub`, `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. `index.html` içindeki metinden `python3 scripts/build_epub.py` ile yaratıla (yalıñız standart kitaphane, tarmaqsız). İtalyan, ispan, portugal, nemis ve macar nusqaları yapay zekâ yardımı ile yapılğan tercimeler olıp, ana til sahipleri tarafından tekşerilmegen.
- **PDF (tam 41 ciltlik seriya, romen tilinde, 478 sayfa):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Not: `index.md` hikâyeniñ evelki Markdown nusqası olıp, `index.html` içindeki metinden farqlı ola bile; esas olaraq `index.html` alına.
- **Ilâvecikten:** yuqarı çubuqtaki 📖 töymesi aktiv tilniñ EPUB'ını doğrudan sayfa metninden yaratıp indire (yerli, tarmaqsız, qolnen yazılğan ZIP, kitaphanesiz). `tests/epub-in-app.test.mjs` ile tekşerile: yaraqlı ZIP/XML ve `carte/` içindeki ile aynı bölükler.

## Bu nedir

Nota Zero — Alexandru Ionuț Chiuță'nıñ (2026) qısqa hikâyesi olıp, bir faylğa sığğan oquv sayfası (`index.html`) şeklinde taqdim etile. Sayfağa köre, bu “spekülâtiv hayal · ip teoriyası · 2087” olıp, oquv vaqıtı tahminen 18 daqqa, sekiz tilde (RO · EN · FR · IT · ES · PT · DE · HU). Bu söz ile başlana: “Büyük Patlamadan evel bir şey bar edi. Kimse bilmey ne. Zara bulmaqnı niyet ete.” Tam metin fayl içinde, ilmiy añlatmalar ile bile beraber buluna.

## İmkânlar

- Interfeys ve tam metin 8 tilde (RO, EN, FR, IT, ES, PT, DE, HU): hikâye (9 bölük) ve “İlmiy añlatmalar” er tilde bar; italyan, ispan, portugal, nemis ve macar tercimeleri yapay zekâ yardımı ile yapılğan olıp, ana til sahipleri tarafından tekşerilmegen; tiller arası tez almaşuv.
- Bölüklar: I · Yañlış sual, Ara bölük · Baba, II · Sesten evelki musiqi, III · Membrana, IV · Birinci saniyeden evel, V · İplär, VI · Kâinatnıñ ayna, VII · Qaytış, Epilog · 17 mayıs 2087, ve “İlmiy añlatmalar” bölügi.
- Doğrudan keçiş içün “Bölüklar” menyusı; yuqarığa qaytmaq içün “↑” töymesi; telefon menyusı.
- Brauzerniñ ses sintezi (Web Speech API) ile sesli oqumaq (🔊): er bölükte ▶ töymesi, pauza, toqtatuv, parçalar arası atlav, tezlik (1×) ve ses saylavı olğan oynatıcı.
- Basmaq (🖨).
- “Oqumaqnı devam ettir”: yañı ziyarette, evelce birinci bölükten ilerige oqığan olsañız, “... yerinde toqtadıñız” degen añlaşıqlı bir çubuq Devam et ve Qapat töymeleri ile peyda ola (saylanğan tilni ta’qip ete).
- Erişilebilirlik paneli (⚙): metin ölçüsi (A− / A+), disleksiya şrifti (Atkinson Hyperlegible), arif/söz/satır/abzas aralığı, metin kölgesi, dar sütun, bağlantılarnıñ altını çizmek, yüksek kontrast, açıq rejim, sepiya rejimi (qaverengi metinli açıq bej fon), animatsiyasız, oqumaq qılavuzı, renk körlügi rejimleri (protanopiya, deyteranopiya, tritanopiya) ve “Bütün sazlamalarnı sıfırla”.
- Başlıqtaki fon animatsiyası (canvas), “Animatsiyasız” ile ağlatıla bile.

- **Canlı añlatmalar (2.0.0):** beş ilmiy añlatma (iplär, kompaktlaştırılğan ölçemler, çarpışqan branalar, graviton, golografik prensip) olarnı hatırlatqan parça yanında ve añlatmalar bölügınde küçük interaktiv simulâtsiyalar olıp açıla; şematik resimler, masştabsız. Hikâye metni deñiştirilmedi.

## Diger fayllar

- `index.md` — hikâye metni Markdown formatında (romen nusqası).
- `recenzie.html` — eserniñ “Tam tenqit” sayfası, **bir yapay zekâ modeli (Claude Sonnet 4.6) tarafından yaratılğan** olıp, serbest edebiy tenqit degil; balllar (meselâ 9.4/10) avtomatik yaratıla ve insan degerlendirüvcisi tarafından tasdıqlanmadı. “Recenzie generată de AI / AI-generated review” yazısı sernâmede, başlıqta, nottä ve altlıqta eki tilli (RO/EN) kösterile.
- Til çeklemeleri: tenqit (`recenzie.html`) ve seriya fihristi (`serie/index.html`) til saylavcısına malik (RO/EN/FR/IT/ES/PT/DE/HU; `?lang=xx` bağlantısı; saylav ilâvecik ile `nz-lang` vasıtasıyla ortaq), ve içeri alıv qılavuzı `punti/README.md` 8 tilde bar (esas nusqa ingliz tilinde). Alâ da **yalıñız romen tilinde** qalğanlar: 41 cilt (`serie/vol-*.html`, tenqidiy apparat, tolduruv fayllar ve ilk arhiv), `carte/` (kitap, PDF), `punti/import/` içindeki malümat fayllar ve `index.md` (hikâye); seriya fihristi bunı diger tillerde bildire. Tenqit ve içeri alıv qılavuzınıñ tercimeleri avtomatik olıp, ana til sahipleri tarafından tekşerilmegen ve gözden keçirilmesi kerek (tenqidiy ton, ekpirotik/bulk/brana kibi fizika terminleri). Tenqit ilâvecikniñ 14-nci nusqasını (RO/EN/FR) tasvirley ve ilâvecikniñ 8 tiline yañartılmadı.

## Tam seriya (41 cilt)

`index.html` içindeki hikâyeden (I cilt) başqa, repozitoriyada *Nota Zero* seriyası romen tilinde bar:

- `serie/` — soñki neşir (19 fayl, 41 cilt), mündericeli `serie/index.html` ile. `serie/index.html` ğa başlana.
- `serie/arhiva-initiala/` — mevzuğa köre cildlerli ilk seriya ve 10 tenqidiy tahlil (yapay zekâ modeli tarafından yaratılğan).
- `serie/suplimentare/` — *Nota Muzicii* (XVII-A cilt), on nesir saası, 2400 senesinden hayalî bir tenqit ve tatbiq qılavuzı.
- `serie/COMPARATIE.md` — soñki neşir ile tam seriyanıñ qıyaslanması ve nelerniñ birleştirilgeni.
- `carte/Nota-Zero-carte-completa-ro.pdf` — tam kitap, 478 sayfa, A5 formatı; `carte/Nota-Zero-carte-completa-ro.md` — PDF'niñ bütün metni, Markdown'da.

`serie/` içindeki sayfalar statik olıp, yalıñız küçük yerli skriptler (fon animatsiyaları, ilerleyiş çubuğı) bar, tarmaq soralmaları yoq, bir istisna ile: arhivdeki eki tahlil (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) grafikler içün cdnjs.cloudflare.com'dan Chart.js yükley (metin onsız oqulıp ola). Eç bir sayfa tış şriftlerni yüklemey. Metinler Claude (Anthropic) ile beraber yazılğan hayaldır; tenqitler ve sıralamalar bir yapay zekâ modeli tarafından yaratıla ve serbest tenqit degil.

## Qullanıcı qılavuzı

1. Sayfanı açıñız ve tilni yuqarı çubuqtaki **RO / EN / FR / IT / ES / PT / DE / HU** töymeleri ile (yaki telefonda ☰ menyusından) saylañız.
2. Aqıtıp oquñız yaki “Bölüklar” menyusından bir bölükke keçiñiz; “Ilim” sizni “İlmiy añlatmalar”ğa alıp bara.
3. Dinlemek içün: çubuqtaki 🔊 yaki bölük başlığı yanındaki ▶ töymesine basıñız. Oynatuv devam etken ekende **Boşluq** toqtata/devam ettire ve **Esc** toqtata.
4. ⚙ Erişilebilirlikten metin ölçüsini, şriftni, aralıqnı, kontrastnı, renk rejimlerini ve ğayrısını sazlaysıñız; sazlamalar avtomatik saqlana.
5. Metinni basmaq içün 🖨 qullanıñız.
6. Açılğan menyularda ↑ / ↓ oqları saylavnı kóçire, Esc qapata, Tab menyuni qapata.

## Mahremiyet ve tarmaq

- **Yerli saqlav (localStorage):** til (`nz-lang`), metin ölçüsi (`nz-fz`), erişilebilirlik sazlamaları (`nz-a11y-*`, `nz-cb`), yetilgen soñki bölük (`nz-pos`), oquv tezligi ve ses (`nz-tts-speed`, `nz-tts-voice-*`). Metin ve diger şahsiy malümat saqlanmay. Özüñiz yazğan notlar (📝) istisnadır: olar yalıñız brauzeriñizde saqlana (açar `fff.nota-zero.notes`), silinip ola ve yalıñız siz soraşanıñızda eksport etile.
- **Tarmaq:** `fetch`/XHR soralmaları ve tış serverlerden yüklengen skriptler yaki şriftler tapılmadı. centrulstring.ro, alexio.tf, Buy Me a Coffee ve chiuta.github.io bağlantıları yalıñız basılğanda açıla.
- Sesli oqumaq brauzerde/sistemde quruldırılğan seslerni qullana; bazı brauzerler, saylanğan seske köre, metinni öz ses hızmetine ceberebile (bu brauzerniñ davranışıdır, ilâvecikniñ degil).

## Yerli / oflayn çalıştırmaq

`index.html` faylını indiriñiz ve brauzerde açıñız; metin, erişilebilirlik ve basmaq içün internet kerekmey. Sesli oquvcı brauzerde/sistemde yerli mevcut seslerge bağlı.

## Ruhsat

MIT — LICENSE faylına baqıñız

## Tekşerüv

Tekşerüv: 2026-10-10 (yañalanuv 2026-10-11) — `fetch`/XHR/CDN yoq; yalıñız tarmaqqa çıqış bağlantılarğa basqanda. Erişilebilirlik tüzetmeleri (erişilebilirlik panelindeki almaştırğıçlar içün etiketler, açıq temalarda kontrast, açıq rejimde qara fonlı paneller).

## Qıdıruv ve notlar (v1.1.0'dan berli)

- **Metinde yerli qıdıruv** (🔎 töymesi, FFF.search): aktiv tildeki bölük abzaslarında (ro, en, fr, it, es, pt, de, hu) diakritikasız ve küçük yañlışlarnen qıdıra, soñra parçağa keçe. Tarmaqsız.
- **Alamatlar ve notlar** (📝 töymesi): parça saylaysıñız, not qoşasıñız; olar yalıñız brauzerde saqlana, silinip ola, Markdown olaraq eksport etile ve .fff.json yedeklemesine ("Açıqlıq"dan) kire.
- Bölüklarnı sesli oqumaq evelki kibi deñişmey qala; ortaq küt (core, label, bundle, tts, search).
- Yañı metinler ilâvecikniñ 8 tilinde bar (ro, en, fr, it, es, pt, de, hu); avtomatik tercimeler ana til sahipleri tarafından tekşerilmegen.
- Testler: `tests/fff-r8.test.mjs` (tarmaq bloklanğan, 1280 ve 360 px, dialoglar açıq ekende axe 0 qaide bozuv, notlar qoşulğan/saqlanğan/silinğen/eksport etilgen).

## Tarih / Deñişiklik jurnalı

### 1.4.8 — 2026-10-23

- Sosial ön körüniş: `og:image` bar olmağan faylğa (`og-image.jpg`, HTTP 404) işaret ete edi; endi `screenshot.png`ğa işaret ete.

### 1.4.7 — 2026-10-23

- Dialoglar: yerli `alert`/`confirm`/`prompt` qutuları erişilebilir, tercime etilgen `FFF.dialog` dialogları ile (klaviatura, fokus tuzağı, Escape) deñiştirildi, davranış aynı (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: tuşuv maqsatları ve eñ az metin ölçüsi; tuşuv maqsatları ve metin ölçüsi tüzetildi.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteratsiya, clickjacking'ge qarşı qorav
- **2026 senesi 21 oktyabr (1.4.1 nusqası):** `recenzie.html` ve `serie/index.html` til saylavcısı aldı (8 til, `?lang=xx`, ortaq `nz-lang` açarı) ve `punti/README.md` 8 tilde mevcut; bu sayfalarda qatı CSP; seriyağa altlıq bağlantısı cari tilni ta’qip ete. 41 cilt romen tilinde qala.
- **2026 senesi 19 oktyabr (1.4.0 nusqası):** yuqarıda tasvirlengen yerli qıdıruv ve alamatlar/notlar (1.1.0'da kirsetilgen) cari nusqada bar: olar evelki temizlikte yañlışlıqnen çıqarılğan edi ve yañıdan yapıldı (8 tilniñ barısında qıdıruv; Markdown eksportlı ve `.fff.json` yedeklemesine qoşulğan notlar; testler `tests/fff-r8.test.mjs` içinde). Hikâye (9 bölük), “İlmiy añlatmalar” ve interfeys romen, ingliz ve fransuz tillerine italyan, ispan, portugal, nemis ve macar tilleri qoşulıp 8 tilde mevcut.

- **2026 senesi 19 oktyabr (1.2.0 nusqası):** “İlmiy añlatmalar”da Horizons'ğa (Tevir etken kâinat, Kosmik mikrodalğa fon radiyatsiyası) ve Universul-Observabil-3D'ge bağlantılar; ro/en/fr metinleri.

- **2026 senesi 18 oktyabr:** tam seriya (`serie/`), ilk arhiv, tolduruv materialları ve kitapnıñ PDF'i qoşuldı; soñki neşirde II–V kitaplar hulâsa yerine tam metinge malik (baqıñız `serie/COMPARATIE.md`). `index.html` içindeki ilâvecik deñişmedi.

- **2026 senesi 18 oktyabr:** `?cap=1…7`, `?cap=epilog` ve `?cap=science` doğrudan bağlantıları (`#capN`ge deñ; hash ögünlikke malik; yaraqsız qıymetler közge alınmay). `serie/` içinde “Diger ilâveciklerge köprüler” bölügi ve `punti/` içinde içeri alıv fayllar. CSP: hash yañıdan esaplandı.
- **2026 senesi 18 oktyabr (1.1.1 nusqası):** `?cap=1b` (Ara bölük) ve `?cap=` ile maqsat bölükke fokus; `serie/` içindeki TerRa/ORARIUM köprüleri içün dürüst etiketler (mısal yer ve vaqıt, orbital vaqıt), I cildde Yer'niñ “Ay köginde yuqarıda” olmaqı (≈31° yüksekligi), arhiv notu, köprüler → GitHub bağlantısı; tüzetilgen içeri alıv fayllar (BorderlessMelodies, Akasha, CalmWaves ≤ 8 hazır sazlama).
- **2026 senesi 14 oktyabr (1.1.0 nusqası):** metinde yerli qıdıruv, eksport etilebilgen alamatlar ve notlar, ortaq küt, testler.

- **2026 senesi 12 oktyabr (1.0.0 nusqası):** 1.0.0 — 2026-10-12: nusqa ve soñki yañalanuv tarihı ilâvecikte kösterile (altlıq, RO/EN/FR tercime etilgen).

- **2026 senesi 11 oktyabr (3-nci tüzetme):** başlıqtaki sitatanıñ müellifi endi masaüstünde MÜELLİF/SENE satırına temas etmey (sitata altında boşluq); ilerleyiş çubuğı bundan ğayrı tahmin etilgen qalğan vaqıtnı bildire (`aria-valuetext`, cemi ~18 daqqa, RO/EN/FR) ve aqıtuvsız sayfalarda artıq NaN çıqarmay. CSP: hash yañıdan esaplandı.
- **2026 senesi 11 oktyabr (2-nci tüzetme):** 82 satıriçi `onclick`/`onchange` işleyicisi delegat dispetçerge (`data-onclick`/`data-onchange`, sabit argumentler, funktsiyalarnıñ aq cedveli) deñiştirildi; CSP endi hashlı `script-src`ke malik ve `'unsafe-inline'` yoq. Metin ölçüsi (A−/A+) ≥1100 px'te ve telefonda bölük abzaslarında yalıñız qısmen qullanıla edi; endi er yerde ölçeklene. Bir seçenekni (meselâ disleksiya) aktivleştirüv artıq temanı açıqtan (sistem) qaranğığa almaştırmay. Yañı: “Oqumaqnı devam ettir”.
- **2026 senesi 11 oktyabr:** sepiya rejimi qaranğı fon (rgb(26,20,16)) bere edi; endi sıcaq açıq temadır (fon #f4e8d0, qaverengi metin #3b2a14). İlerleyiş çubuğı ve destek töymeleri endi ARIA landmark'larında (`complementary`), şuña köre axe-core 1280 ve 360 px'te 0 qaide bozuv bildire (`region` qaidesi). Deñişmegen: 82 satıriçi `onclick` işleyicisi (CSP `'unsafe-inline'`ni saqlay). “Alâ da belli olmağan şeyler · mayıs 2026” bölügi öz tarihını saqlay; bu tarihte ip teoriyasınıñ, gravitonnıñ yaki qoşma ölçemlerniñ yañı tecribeviy tasdıqını tapmadım.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, aloqa: alexio@trom.tf. Sayfa Centrul STRING'ke (centrulstring.ro) bağlantı bere.

## İngliz tilinde hulâsa

Nota Zero — Alexandru Ionuț Chiuță'nıñ ip teoriyası aqqında spekülâtiv hayal qısqa hikâyesi olıp, 8 tilde (romen, ingliz, fransuz, nemis, ispan, portugal, italyan, macar) bir faylğa sığğan oquv sayfası şeklinde taqdim etile (tahminen 18 daqqa). Bölüklar boyunca keçiş, ilmiy añlatmalar, brauzerniñ metinni sesleştirüvi ile oqumaq, basmaq ve keniş erişilebilirlik paneli (disleksiya şrifti, aralıq, kontrast, sepiya, renk körlügi rejimleri) bar. Sazlamalar localStorage'da saqlana; tarmaq soralmaları yoq. MIT ruhsatı.

### 1.4.3 — 2026-10-22
- Oqumaqnı devam ettir çubuğı, telefon menyusı ve basmaq töymesi endi cari tilde etiketlengen, ve sesli oqumaqtaki “şimdi oqula” bölük başlığı romen tilindeki degil, saylanğan tilni ta’qip ete.

### 1.4.2 — 2026-10-22
- Sesli oqumaq idare elementleri (panel, töymeler, ses saylavcısı, bildirüvler) ve altlıqtaki hayal ihtarı endi 8 tilniñ barısına tercime etilgen.

