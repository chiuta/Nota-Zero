# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam (ağ isteği yok; sesli okuyucu cihazda yüklü sesleri kullanır)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Kurgu / spekülasyon.** Edebi bir eserdir; bilimsel notlar açıklama amaçlıdır ve akademik kaynakların yerini tutmaz.

Sicim kuramı üzerine, 8 dilde (Rumence, İngilizce, Fransızca, Almanca, İspanyolca, Portekizce, İtalyanca, Macarca) okunabilen, sesli okuyucusu ve erişilebilirlik seçenekleri bulunan bir spekülatif kurgu öyküsü.

**Canlı:** https://chiuta.github.io/Nota-Zero/

![Ekran görüntüsü](screenshot.en.png)

## Özet

“Peki nokta nereden geldi?” diye durmadan soran on beş yaşındaki Zara, babası fizikçi Emil Voss Büyük Kuantum Çarpıştırıcısı’nın içinde kaybolunca Ay’a gider. Çarpıştırıcı salonundaki bir açıklıktan geçince kendini kozmik zarların arasında bulur; orada Büyük Patlama’nın bir nokta değil, iki uçsuz bucaksız dünyanın temasından ibaret olduğunu — ve bizim “evrenin evrene bakması” olduğumuzu öğrenir.

### Alıntı (I. bölüm, “Yanlış Soru”)

> Zara on beş yaşındaydı ve kapağı yıpranmış mavi bir defter tutardı; cevapsız sorularını oraya toplardı. Bazıları iki sözcüklüktü. Bazıları tam bir sayfa tutar ve üç ünlemle biterdi. Hepsinin ortak noktası, onları başka hiç kimsenin sormamış olması ve her sorduğunda — derste, akşam yemeğinde, babasıyla telefonda — karşılığında ya uzun bir sessizlik ya da şu anlama gelen bir gülümseme almasıydı: *ne ilginç bir çocuk*. Zara o gülümsemeden bıkmıştı.
>
> Farklı biçimlerde durmadan sorduğu soru hep aynıydı:
>
> “Peki nokta nereden geldi?”

(Özet ve alıntı, `index.html` içindeki öyküden alınmıştır; Rumence dışındaki çeviriler yapay zekâ destekli yapılmıştır.)

## İndirme: EPUB ve PDF

- **EPUB (öykü, 9 bölüm + bilimsel notlar), her dil için bir dosya:** `carte/Nota-Zero-poveste-<lang>.epub`; `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. `index.html` içindeki metinden `python3 scripts/build_epub.py` ile üretilir (yalnızca standart kütüphane, ağ yok). İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca sürümler, anadili konuşanlarca doğrulanmamış, yapay zekâ destekli çevirilerdir.
- **PDF (41 ciltlik eksiksiz dizi, Rumence, 478 sayfa):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Not: `index.md`, öykünün daha eski bir Markdown sürümüdür ve başvuru kaynağı olan `index.html` içindeki metinden farklı olabilir.
- **Uygulamadan:** üst çubuktaki 📖 düğmesi, etkin dilin EPUB’unu doğrudan sayfa metninden üretir ve indirir (yerel, ağ yok, elle yazılmış ZIP, kütüphane yok). `tests/epub-in-app.test.mjs` ile denetlenir: geçerli ZIP/XML ve `carte/` içindekiyle aynı bölümler.

## Nedir

Nota Zero, Alexandru Ionuț Chiuță’nın (2026) tek dosyalık bir okuma sayfası (`index.html`) olarak sunulan kısa bir öyküsüdür. Sayfaya göre “spekülatif kurgu · sicim kuramı · 2087” türündedir, okuma süresi yaklaşık 18 dakikadır ve sekiz dildedir (RO · EN · FR · IT · ES · PT · DE · HU). Şöyle başlar: “Büyük Patlama’dan önce bir şey vardı. Kimse ne olduğunu bilmiyor. Zara öğrenmeye kararlı.” Metnin tamamı, bilimsel notlarla birlikte dosyanın içindedir.

## Özellikler

- 8 dilde (RO, EN, FR, IT, ES, PT, DE, HU) arayüz ve tam metin: öykü (9 bölüm) ve “Bilimsel Notlar” her dilde vardır; İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca çeviriler yapay zekâ yardımıyla üretilmiştir ve anadili konuşanlarca doğrulanmamıştır; diller arasında anında geçiş.
- Bölümler: I · Yanlış Soru, Ara Bölüm · Baba, II · Seslerden Önceki Müzik, III · Zar, IV · İlk Saniyeden Önce, V · Sicimler, VI · Evrenin Aynası, VII · Dönüş, Sonsöz · 17 Mayıs 2087 ve “Bilimsel Notlar” bölümü.
- Doğrudan gezinmeli bir “Bölümler” menüsü; başa dönmek için bir “↑” düğmesi; mobil menü.
- Tarayıcının konuşma sentezi (Web Speech API) ile sesli okuma (🔊): her bölümde bir ▶ düğmesi; duraklatma, durdurma, bölümler arasında atlama, hız (1×) ve ses seçimi bulunan bir oynatıcı.
- Yazdırma (🖨).
- “Okumaya devam et”: yeni bir ziyarette, daha önce ilk bölümden öteye okuduysanız, Devam ve Kapat düğmeli, “Kaldığınız yer …” yazan gösterişsiz bir çubuk belirir (seçilen dili izler).
- Erişilebilirlik paneli (⚙): metin boyutu (A− / A+), disleksi yazı tipi (Atkinson Hyperlegible), harf/sözcük/satır/paragraf aralığı, metin gölgesi, dar sütun, bağlantı altı çizgisi, yüksek karşıtlık, açık mod, sepya modu (kahverengi metinli açık bej arka plan), animasyonsuz, okuma kılavuzu, renk körlüğü modları (protanopi, döteranopi, tritanopi) ve “Tüm tercihleri sıfırla”.
- Başlıkta, “Animasyonsuz” ile kapatılabilen bir arka plan animasyonu (canvas).

- **Yaşayan notlar (2.0.0):** bilimsel notlardan beşi (sicimler, sıkıştırılmış boyutlar, çarpışan brane’ler, graviton, holografik ilke) onları çağrıştıran pasajın yanında ve notlar bölümünde küçük etkileşimli simülasyonlar olarak açılır; şematik çizimlerdir, ölçekli değildir. Öykünün metnine dokunulmamıştır.

## Diğer dosyalar

- `index.md` — öykünün Markdown biçimindeki metni (Rumence sürüm).
- `recenzie.html` — eserin “Kapsamlı incelemesi”; **bir yapay zekâ modeli (Claude Sonnet 4.6) tarafından üretilmiştir**, bağımsız edebi eleştiri değildir; puanlar (örn. 9,4/10) otomatik üretilmiştir ve bir insan değerlendirici tarafından doğrulanmamıştır. “Recenzie generată de AI / AI-generated review” etiketi başlıkta, üst bilgide, notta ve alt bilgide iki dilli (RO/EN) gösterilir.
- Dil sınırları: inceleme (`recenzie.html`) ve dizi dizini (`serie/index.html`) bir dil seçiciye sahiptir (RO/EN/FR/IT/ES/PT/DE/HU; `?lang=xx` bağlantısı; seçim uygulamayla `nz-lang` üzerinden paylaşılır) ve içe aktarma kılavuzu `punti/README.md` 8 dilde bulunur (kanonik olan İngilizcedir). Hâlâ **yalnızca Rumence**: 41 cilt (`serie/vol-*.html`, eleştirel aygıt, ek dosyalar ve ilk arşiv), `carte/` (kitap, PDF), `punti/import/` içindeki veri dosyaları ve `index.md` (öykü); dizi dizini bunu diğer dillerde belirtir. İncelemenin ve içe aktarma kılavuzunun çevirileri otomatiktir, anadili konuşanlarca doğrulanmamıştır ve gözden geçirilmesi gerekir (eleştirel ton; ekpirotik/bulk/brane gibi fizik terimleri). İnceleme, uygulamanın v14 sürümünü (RO/EN/FR) anlatır ve uygulamanın 8 diline göre güncellenmemiştir.

## Eksiksiz dizi (41 cilt)

`index.html` içindeki öykünün (I. cilt) yanı sıra, depo Rumence *Nota Zero* dizisini içerir:

- `serie/` — son baskı (19 dosya, 41 cilt); içindekiler `index.html`’dir. `serie/index.html` ile başlar.
- `serie/arhiva-initiala/` — konulara göre ciltlerden oluşan ilk dizi ve 10 eleştirel çözümleme (bir yapay zekâ modelince üretilmiştir).
- `serie/suplimentare/` — *Nota Muzicii* (Cilt XVII-A), on düzyazı sahne, 2400 yılından kurgusal bir inceleme ve uygulama kılavuzu.
- `serie/COMPARATIE.md` — son baskı ile eksiksiz dizinin karşılaştırması ve nelerin birleştirildiği.
- `carte/Nota-Zero-carte-completa-ro.pdf` — eksiksiz kitap, 478 sayfa, A5 boyut; `carte/Nota-Zero-carte-completa-ro.md` — PDF’nin tüm metni, Markdown olarak.

`serie/` içindeki sayfalar statiktir, yalnızca küçük yerel betikler içerir (arka plan animasyonları, ilerleme çubuğu) ve ağ çağrısı yapmaz; tek bir istisna vardır: arşivdeki iki çözümleme (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) grafikler için cdnjs.cloudflare.com’dan Chart.js yükler (metin onsuz da okunabilir). Hiçbir sayfa harici yazı tipi yüklemez. Metinler, Claude (Anthropic) ile iş birliği içinde yazılmış kurgudur; incelemeler ve sıralamalar bir yapay zekâ modelince üretilmiştir ve bağımsız eleştiri değildir.

## Kullanım kılavuzu

1. Sayfayı açın ve üst çubuktaki **RO / EN / FR / IT / ES / PT / DE / HU** düğmeleriyle (mobilde ☰ menüsünden) dili seçin.
2. Kaydırarak okuyun ya da “Bölümler” menüsünden bir bölüme atlayın; “Bilim” sizi “Bilimsel Notlar”a götürür.
3. Dinlemek için: çubuktaki 🔊 ya da bir bölüm başlığının yanındaki ▶ düğmesine basın. Oynatma sürerken **Boşluk** duraklatır/sürdürür, **Esc** durdurur.
4. ⚙ Erişilebilirlik’ten metin boyutunu, yazı tipini, aralıkları, karşıtlığı, renk modlarını ve daha fazlasını ayarlarsınız; tercihler otomatik kaydedilir.
5. Metni yazdırmak için 🖨 kullanın.
6. Açılır menülerde ↑ / ↓ okları seçimi taşır, Esc kapatır, Tab menüyü kapatır.

## Gizlilik ve ağ

- **Yerel depolama (localStorage):** dil (`nz-lang`), metin boyutu (`nz-fz`), erişilebilirlik tercihleri (`nz-a11y-*`, `nz-cb`), ulaşılan son bölüm (`nz-pos`), okuma hızı ve ses (`nz-tts-speed`, `nz-tts-voice-*`). Metin ve diğer kişisel veriler saklanmaz. Kendi yazdığınız notlar (📝) bunun istisnasıdır: yalnızca tarayıcınızda tutulur (anahtar `fff.nota-zero.notes`), silinebilir ve yalnızca siz isterseniz dışa aktarılır.
- **Ağ:** `fetch`/XHR çağrısı ve harici sunuculardan yüklenen betik ya da yazı tipi bulamadım. centrulstring.ro, alexio.tf, Buy Me a Coffee ve chiuta.github.io bağlantıları yalnızca tıklanınca açılır.
- Sesli okuma, tarayıcıda/sistemde yüklü sesleri kullanır; bazı tarayıcılar, seçilen sese bağlı olarak metni kendi ses hizmetine gönderebilir (tarayıcının davranışıdır, uygulamanın değil).

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; metin, erişilebilirlik ve yazdırma için internet gerekmez. Sesli okuyucu, tarayıcıda/sistemde yerel olarak bulunan seslere bağlıdır.

## Lisans

MIT — LICENSE dosyasına bakın

## Denetim

Denetim: 2026-10-10 (2026-10-11’de güncellendi) — `fetch`/XHR/CDN yok; tek ağ çıkışı bağlantılara tıklamadır. Erişilebilirlik düzeltmeleri (erişilebilirlik panelindeki anahtarlar için etiketler, açık temalarda karşıtlık, açık modda koyu arka planlı paneller).

## Arama ve notlar (v1.1.0’dan beri)

- **Metinde yerel arama** (🔎 düğmesi, FFF.search): etkin dildeki (ro, en, fr, it, es, pt, de, hu) bölüm paragraflarında, aksansız ve küçük yazım hatalarını göz ardı ederek arar, ardından pasaja atlar. Ağ yok.
- **Yer imleri ve notlar** (📝 düğmesi): bir pasaj seçersiniz, not eklersiniz; yalnızca tarayıcıda tutulur, silinebilir, Markdown olarak dışa aktarılabilir ve .fff.json yedeğine (“Şeffaflık”tan) dahildir.
- Bölümlerin sesli okunması, eskisi gibi değişmeden kalır; ortak takım (core, label, bundle, tts, search).
- Yeni metinler uygulamanın 8 dilinin hepsinde vardır (ro, en, fr, it, es, pt, de, hu); otomatik çeviriler anadili konuşanlarca doğrulanmamıştır.
- Testler: `tests/fff-r8.test.mjs` (ağ engelli, 1280 ve 360 px, açık iletişim kutularıyla axe 0 ihlal, notlar eklendi/kalıcı/silindi/dışa aktarıldı).

## Geçmiş / Değişiklik günlüğü

### 1.4.8 — 2026-10-23

- Sosyal önizleme: `og:image` var olmayan bir dosyayı gösteriyordu (`og-image.jpg`, HTTP 404); artık `screenshot.png` dosyasını gösteriyor.

### 1.4.7 — 2026-10-23

- İletişim kutuları: yerel `alert`/`confirm`/`prompt` kutuları, aynı davranışla erişilebilir, çevrilmiş `FFF.dialog` iletişim kutularıyla (klavye, odak tuzağı, Escape) değiştirildi (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu; dokunma hedefleri ve metin boyutu düzeltildi.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 yineleme, clickjacking koruması
- **21 Ekim 2026 (sürüm 1.4.1):** `recenzie.html` ve `serie/index.html` bir dil seçici kazandı (8 dil, `?lang=xx`, ortak `nz-lang` anahtarı) ve `punti/README.md` 8 dilde mevcut; bu sayfalarda sıkı CSP; alt bilgideki diziye bağlantı geçerli dili izler. 41 cilt Rumence kalır.
- **19 Ekim 2026 (sürüm 1.4.0):** yukarıda açıklanan yerel arama ve yer imleri/notlar (1.1.0’da getirilmişti) geçerli sürümde bulunur: önceki bir temizlikte yanlışlıkla kaldırılmışlardı ve yeniden uygulandı (8 dilin hepsinde arama; Markdown dışa aktarmalı ve `.fff.json` yedeğine dahil notlar; `tests/fff-r8.test.mjs` içinde testler). Öykü (9 bölüm), “Bilimsel Notlar” ve arayüz 8 dilde bulunur (Rumence, İngilizce ve Fransızcaya İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca eklendi).

- **19 Ekim 2026 (sürüm 1.2.0):** “Bilimsel Notlar”da Horizons (Döngüsel evren, Kozmik mikrodalga artalan) ve Universul-Observabil-3D bağlantıları; ro/en/fr metinleri.

- **18 Ekim 2026:** eksiksiz dizi (`serie/`), ilk arşiv, ek materyaller ve kitabın PDF’si eklendi; son baskıda II–V. kitaplar özetler yerine tam metne sahip (bkz. `serie/COMPARATIE.md`). `index.html` içindeki uygulama değişmedi.

- **18 Ekim 2026:** `?cap=1…7`, `?cap=epilog` ve `?cap=science` derin bağlantıları (`#capN`’ye eşdeğer; karma öncelikli; geçersiz değerler yok sayılır). `serie/` içinde “Diğer uygulamalara köprüler” bölümü ve `punti/` içinde içe aktarma dosyaları. CSP: karma yeniden hesaplandı.
- **18 Ekim 2026 (sürüm 1.1.1):** `?cap=1b` (Ara Bölüm) ve `?cap=` ile hedef bölüme odaklanma; `serie/` içindeki TerRa/ORARIUM köprüleri için dürüst etiketler (örnek yer ve zaman, yörünge zamanı), I. ciltte Dünya’nın “Ay göğünde yüksekte” olması (≈31° yükseklik), arşiv notu, köprüler → GitHub bağlantısı; düzeltilmiş içe aktarma dosyaları (BorderlessMelodies, Akasha, CalmWaves ≤ 8 ön ayar).
- **14 Ekim 2026 (sürüm 1.1.0):** metinde yerel arama, dışa aktarılabilir yer imleri ve notlar, ortak takım, testler.

- **12 Ekim 2026 (sürüm 1.0.0):** 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir (alt bilgi, RO/EN/FR çevrilmiş).

- **11 Ekim 2026 (rev. 3):** üst bilgideki alıntının künyesi artık masaüstünde YAZAR/YIL satırına değmiyor (alıntının altında boşluk); ilerleme çubuğu tahmini kalan süreyi de sunar (`aria-valuetext`, toplam ~18 dk, RO/EN/FR) ve kaydırmasız sayfalarda artık NaN üretmez. CSP: karma yeniden hesaplandı.
- **11 Ekim 2026 (rev. 2):** 82 satır içi `onclick`/`onchange` işleyicisi, yetki devredilmiş bir dağıtıcıyla (`data-onclick`/`data-onchange`, değişmez bağımsız değişkenler, işlev beyaz listesi) değiştirildi; CSP artık karmalı ve `'unsafe-inline'` olmayan bir `script-src` içeriyor. Metin boyutu (A−/A+), ≥1100 px’te ve mobilde bölüm paragraflarına yalnızca kısmen uygulanıyordu; artık her yerde ölçekleniyor. Bir seçeneği (örn. disleksi) etkinleştirmek artık temayı açıktan (sistem) koyuya geçirmiyor. Yeni: “Okumaya devam et”.
- **11 Ekim 2026:** sepya modu koyu bir arka plan veriyordu (rgb(26,20,16)); artık sıcak bir açık tema (arka plan #f4e8d0, kahverengi metin #3b2a14). İlerleme çubuğu ve destek düğmeleri artık ARIA işaret noktalarında (`complementary`); böylece axe-core 1280 ve 360 px’te 0 ihlal bildiriyor (`region` kuralı). Değişmeyen: 82 satır içi `onclick` işleyicisi (CSP `'unsafe-inline'` değerini koruyor). “Bilinmeyenler · Mayıs 2026” bölümü tarihini korur; bu tarihte sicim kuramının, gravitonun veya ek boyutların yeni bir deneysel doğrulamasını bulamadım.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf. Sayfa Centrul STRING’e (centrulstring.ro) bağlanır.

## İngilizce özet

Nota Zero, Alexandru Ionuț Chiuță’nın sicim kuramı üzerine spekülatif kurgu türünde kısa bir öyküsüdür; 8 dilde (Rumence, İngilizce, Fransızca, Almanca, İspanyolca, Portekizce, İtalyanca, Macarca) tek dosyalık bir okuma sayfası olarak sunulur (yaklaşık 18 dakika). Bölüm gezintisi, bilimsel notlar, tarayıcı metin okuma (TTS), yazdırma ve geniş bir erişilebilirlik paneli (disleksi yazı tipi, aralıklar, karşıtlık, sepya, renk körlüğü modları) içerir. Tercihler localStorage’da tutulur; ağ isteği yok. MIT lisansı.

### 1.4.3 — 2026-10-22
- Okumaya devam çubuğu, mobil menü ve yazdırma düğmesi artık geçerli dilde etiketleniyor ve sesli “şimdi okunan” bölüm başlığı Rumence yerine seçilen dili izliyor.

### 1.4.2 — 2026-10-22
- Sesli okuma denetimleri (panel, düğmeler, ses seçici, duyurular) ve alt bilgideki kurgu uyarısı artık 8 dilin hepsine çevrildi.

