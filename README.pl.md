# Nota Zero

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna · **Offline:** w pełni (bez żądań sieciowych; czytnik głosowy korzysta z głosów zainstalowanych na urządzeniu)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Fikcja / spekulacja.** Dzieło literackie; notatki naukowe mają służyć jako wyjaśnienie i nie zastępują źródeł akademickich.

Spekulatywne opowiadanie o teorii strun, do czytania w 8 językach (rumuński, angielski, francuski, niemiecki, hiszpański, portugalski, włoski, węgierski), z czytnikiem głosowym i opcjami dostępności.

**Na żywo:** https://chiuta.github.io/Nota-Zero/

![Zrzut ekranu](screenshot.en.png)

## Streszczenie

Zara, piętnastolatka, która wciąż pyta „ale skąd wziął się ten punkt?”, wyrusza na Księżyc, gdy jej ojciec, fizyk Emil Voss, znika wewnątrz Wielkiego Zderzacza Kwantowego. Przekroczywszy otwór w hali zderzacza, znajduje się między kosmicznymi membranami, gdzie dowiaduje się, że Wielki Wybuch nie był punktem, lecz dotknięciem dwóch ogromnych światów — i że jesteśmy „wszechświatem patrzącym na wszechświat”.

### Fragment (rozdział I, „Złe pytanie”)

> Zara miała piętnaście lat i prowadziła niebieski zeszyt o wytartej okładce, w którym zbierała pytania bez odpowiedzi. Niektóre miały dwa słowa. Inne ciągnęły się przez całą stronę i kończyły trzema wykrzyknikami. Łączyło je to, że nikt inny ich nie zadał i że za każdym razem, gdy je zadała — na lekcji, przy kolacji, przez telefon do ojca — dostawała w odpowiedzi albo długie milczenie, albo uśmiech, który znaczył: *cóż za ciekawe dziecko*. Zara miała dość tego uśmiechu.
>
> Pytanie, które zadawała bez przerwy, w różnych formach, było zawsze to samo:
>
> „Ale skąd wziął się ten punkt?”

(Streszczenie i fragment pochodzą z opowiadania w `index.html`; tłumaczenia inne niż rumuńskie powstały z pomocą sztucznej inteligencji.)

## Pobieranie: EPUB i PDF

- **EPUB (opowiadanie, 9 rozdziałów + notatki naukowe), jeden plik na język:** `carte/Nota-Zero-poveste-<lang>.epub`, gdzie `<lang>` = `ro`, `en`, `fr`, `it`, `es`, `pt`, `de`, `hu`. Generowany z tekstu w `index.html` poleceniem `python3 scripts/build_epub.py` (tylko biblioteka standardowa, bez sieci). Wersje włoska, hiszpańska, portugalska, niemiecka i węgierska to tłumaczenia wspomagane sztuczną inteligencją, niezweryfikowane przez rodzimych użytkowników języka.
- **PDF (pełna seria 41 tomów, po rumuńsku, 478 stron):** `carte/Nota-Zero-carte-completa-ro.pdf`.
- Uwaga: `index.md` to wcześniejsza wersja opowiadania w Markdownie i może się różnić od tekstu w `index.html`, który jest wzorcowy.
- **Z aplikacji:** przycisk 📖 na górnym pasku generuje i pobiera EPUB aktywnego języka bezpośrednio z tekstu strony (lokalnie, bez sieci, ręcznie pisany ZIP, bez biblioteki). Sprawdza to `tests/epub-in-app.test.mjs`: poprawny ZIP/XML i te same rozdziały co w `carte/`.

## Czym to jest

Nota Zero to opowiadanie Alexandru Ionuța Chiuțy (2026), zaprezentowane jako jednoplikowa strona do czytania (`index.html`). Według strony jest to „fikcja spekulatywna · teoria strun · 2087”, o czasie czytania około 18 minut, w ośmiu językach (RO · EN · FR · IT · ES · PT · DE · HU). Zaczyna się tak: „Przed Wielkim Wybuchem coś było. Nikt nie wie, co. Zara zamierza to odkryć.” Pełny tekst jest zawarty w pliku, wraz z notatkami naukowymi.

## Funkcje

- Interfejs i pełny tekst w 8 językach (RO, EN, FR, IT, ES, PT, DE, HU): opowiadanie (9 rozdziałów) i „Notatki naukowe” istnieją w każdym języku; tłumaczenia włoskie, hiszpańskie, portugalskie, niemieckie i węgierskie powstały z pomocą sztucznej inteligencji i nie zostały zweryfikowane przez rodzimych użytkowników języka; natychmiastowe przełączanie między językami.
- Rozdziały: I · Złe pytanie, Interludium · Ojciec, II · Muzyka przed dźwiękami, III · Membrana, IV · Przed pierwszą sekundą, V · Struny, VI · Zwierciadło wszechświata, VII · Powrót, Epilog · 17 maja 2087, oraz sekcja „Notatki naukowe”.
- Menu „Rozdziały” z bezpośrednią nawigacją; przycisk „↑” powrotu na górę; menu mobilne.
- Czytanie głosowe (🔊) przez syntezę mowy przeglądarki (Web Speech API): przycisk ▶ przy każdym rozdziale, odtwarzacz z pauzą, zatrzymaniem, przeskakiwaniem między fragmentami, prędkością (1×) i wyborem głosu.
- Drukowanie (🖨).
- „Wznów czytanie”: przy kolejnej wizycie, jeśli wcześniej doczytano dalej niż pierwszy rozdział, pojawia się dyskretny pasek „Skończyłeś na …” z przyciskami Kontynuuj i Zamknij (podąża za wybranym językiem).
- Panel dostępności (⚙): rozmiar tekstu (A− / A+), czcionka dla dysleksji (Atkinson Hyperlegible), odstępy między literami/słowami/wierszami/akapitami, cień tekstu, wąska kolumna, podkreślanie linków, wysoki kontrast, tryb jasny, tryb sepii (jasne beżowe tło z brązowym tekstem), bez animacji, linijka czytania, tryby dla daltonizmu (protanopia, deuteranopia, tritanopia) i „Zresetuj wszystkie preferencje”.
- Animacja w tle (canvas) w nagłówku, którą można wyłączyć opcją „Bez animacji”.

- **Żywe notatki (2.0.0):** pięć notatek naukowych (struny, skompaktyfikowane wymiary, zderzające się brany, grawiton, zasada holograficzna) otwiera się jako małe interaktywne symulacje obok fragmentu, który je przywołuje, oraz w sekcji notatek; ilustracje schematyczne, nie w skali. Tekst opowiadania pozostaje nietknięty.

## Inne pliki

- `index.md` — tekst opowiadania w formacie Markdown (wersja rumuńska).
- `recenzie.html` — „Wyczerpująca recenzja” dzieła, **wygenerowana przez model sztucznej inteligencji (Claude Sonnet 4.6)**, nie jest niezależną krytyką literacką; oceny (np. 9,4/10) są generowane automatycznie i nie zostały zatwierdzone przez człowieka-oceniającego. Etykieta „Recenzie generată de AI / AI-generated review” jest wyświetlana dwujęzycznie (RO/EN) w tytule, nagłówku, uwadze i stopce.
- Ograniczenia językowe: recenzja (`recenzie.html`) i indeks serii (`serie/index.html`) mają wybór języka (RO/EN/FR/IT/ES/PT/DE/HU; link `?lang=xx`; wybór jest współdzielony z aplikacją przez `nz-lang`), a przewodnik importu `punti/README.md` istnieje w 8 językach (kanoniczny jest angielski). Nadal **tylko po rumuńsku**: 41 tomów (`serie/vol-*.html`, aparat krytyczny, pliki uzupełniające i archiwum początkowe), `carte/` (książka, PDF), pliki danych w `punti/import/` oraz `index.md` (opowiadanie); indeks serii podaje to w pozostałych językach. Tłumaczenia recenzji i przewodnika importu są automatyczne, niezweryfikowane przez rodzimych użytkowników języka i wymagają przeglądu (ton krytyczny, terminy fizyczne takie jak ekpyrotyczny/bulk/brana). Recenzja opisuje aplikację w wersji v14 (RO/EN/FR) i nie została zaktualizowana do 8 języków aplikacji.

## Pełna seria (41 tomów)

Poza opowiadaniem w `index.html` (tom I) repozytorium zawiera serię *Nota Zero* po rumuńsku:

- `serie/` — wydanie ostateczne (19 plików, 41 tomów), ze spisem treści w `index.html`. Zaczyna się od `serie/index.html`.
- `serie/arhiva-initiala/` — seria początkowa, z tomami wg tematów, oraz 10 analiz krytycznych (wygenerowanych przez model sztucznej inteligencji).
- `serie/suplimentare/` — *Nota Muzicii* (tom XVII-A), dziesięć scen prozatorskich, fikcyjna recenzja z roku 2400 i przewodnik wdrożenia.
- `serie/COMPARATIE.md` — porównanie wydania ostatecznego z pełną serią i informacja, co scalono.
- `carte/Nota-Zero-carte-completa-ro.pdf` — pełna książka, 478 stron, format A5; `carte/Nota-Zero-carte-completa-ro.md` — cały tekst PDF w Markdownie.

Strony w `serie/` są statyczne, z jedynie małymi skryptami lokalnymi (animacje w tle, pasek postępu), bez wywołań sieciowych, z jednym wyjątkiem: dwie analizy w archiwum (`ANALIZA-clasamente-72-indicatori.html`, `ANALIZA-recenzie-titlologica.html`) ładują Chart.js z cdnjs.cloudflare.com dla wykresów (tekst można czytać bez niego). Żadna strona nie ładuje zewnętrznych czcionek. Teksty są fikcją napisaną we współpracy z Claude (Anthropic); recenzje i rankingi są generowane przez model sztucznej inteligencji i nie są niezależną krytyką.

## Instrukcja użytkownika

1. Otwórz stronę i wybierz język przyciskami **RO / EN / FR / IT / ES / PT / DE / HU** na górnym pasku (lub z menu ☰ na telefonie).
2. Czytaj, przewijając, albo przejdź do rozdziału z menu „Rozdziały”; „Nauka” prowadzi do „Notatek naukowych”.
3. Aby słuchać: naciśnij 🔊 na pasku lub ▶ obok tytułu rozdziału. Podczas odtwarzania **Spacja** wstrzymuje/wznawia, a **Esc** zatrzymuje.
4. W ⚙ Dostępność ustawiasz rozmiar tekstu, czcionkę, odstępy, kontrast, tryby kolorów i więcej; preferencje zapisują się automatycznie.
5. Użyj 🖨, aby wydrukować tekst.
6. W menu rozwijanych strzałki ↑ / ↓ przesuwają wybór, Esc zamyka, Tab zamyka menu.

## Prywatność i sieć

- **Pamięć lokalna (localStorage):** język (`nz-lang`), rozmiar tekstu (`nz-fz`), preferencje dostępności (`nz-a11y-*`, `nz-cb`), ostatnio osiągnięty rozdział (`nz-pos`), prędkość i głos czytania (`nz-tts-speed`, `nz-tts-voice-*`). Tekst i inne dane osobowe nie są zapisywane. Wyjątkiem są notatki, które piszesz samodzielnie (📝): są przechowywane tylko w Twojej przeglądarce (klucz `fff.nota-zero.notes`), można je usunąć i są eksportowane tylko na Twoją prośbę.
- **Sieć:** nie znalazłem wywołań `fetch`/XHR ani skryptów czy czcionek ładowanych z zewnętrznych serwerów. Linki do centrulstring.ro, alexio.tf, Buy Me a Coffee i chiuta.github.io otwierają się dopiero po kliknięciu.
- Czytanie głosowe korzysta z głosów zainstalowanych w przeglądarce/systemie; niektóre przeglądarki mogą, zależnie od wybranego głosu, wysyłać tekst do własnej usługi głosowej (zachowanie przeglądarki, nie aplikacji).

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; tekst, dostępność i drukowanie nie wymagają internetu. Czytnik głosowy zależy od głosów dostępnych lokalnie w przeglądarce/systemie.

## Licencja

MIT — zob. plik LICENSE

## Audyt

Audyt: 2026-10-10 (zaktualizowano 2026-10-11) — brak `fetch`/XHR/CDN; jedyne wyjście do sieci następuje po kliknięciu linków. Poprawki dostępności (etykiety przełączników w panelu dostępności, kontrast w jasnych motywach, panele o ciemnym tle w trybie jasnym).

## Wyszukiwanie i notatki (od v1.1.0)

- **Lokalne wyszukiwanie w tekście** (przycisk 🔎, FFF.search): przeszukuje akapity rozdziałów w aktywnym języku (ro, en, fr, it, es, pt, de, hu), bez znaków diakrytycznych i z drobnymi literówkami, po czym przechodzi do fragmentu. Bez sieci.
- **Zakładki i notatki** (przycisk 📝): zaznaczasz fragment, dodajesz notatkę; są przechowywane tylko w przeglądarce, można je usuwać, eksportować jako Markdown i są włączone do kopii zapasowej .fff.json (z „Przejrzystości”).
- Czytanie rozdziałów na głos, jak dotąd, pozostaje bez zmian; wspólny zestaw (core, label, bundle, tts, search).
- Nowe teksty są we wszystkich 8 językach aplikacji (ro, en, fr, it, es, pt, de, hu); tłumaczenia automatyczne nie zostały zweryfikowane przez rodzimych użytkowników języka.
- Testy: `tests/fff-r8.test.mjs` (sieć zablokowana, 1280 i 360 px, axe 0 naruszeń przy otwartych oknach dialogowych, notatki dodane/zachowane/usunięte/wyeksportowane).

## Historia / Dziennik zmian

### 1.4.8 — 2026-10-23

- Podgląd w mediach społecznościowych: `og:image` wskazywał nieistniejący plik (`og-image.jpg`, HTTP 404); teraz wskazuje `screenshot.png`.

### 1.4.7 — 2026-10-23

- Okna dialogowe: natywne okna `alert`/`confirm`/`prompt` zastąpiono dostępnymi, przetłumaczonymi oknami `FFF.dialog` (klawiatura, pułapka fokusu, Escape) o tym samym zachowaniu (fff-kit 1.2.0).

### 1.4.5 — 2026-10-22

fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu; cele dotykowe i rozmiar tekstu poprawione.

- 1.4.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem
- **21 października 2026 (wersja 1.4.1):** `recenzie.html` i `serie/index.html` zyskują wybór języka (8 języków, `?lang=xx`, wspólny klucz `nz-lang`), a `punti/README.md` jest dostępny w 8 językach; ścisła CSP na tych stronach; link w stopce do serii podąża za bieżącym językiem. 41 tomów pozostaje po rumuńsku.
- **19 października 2026 (wersja 1.4.0):** lokalne wyszukiwanie oraz zakładki/notatki opisane powyżej (wprowadzone w 1.1.0) są obecne w bieżącej wersji: zostały omyłkowo usunięte podczas wcześniejszego porządkowania i wdrożone ponownie (wyszukiwanie we wszystkich 8 językach; notatki z eksportem do Markdown i włączeniem do kopii zapasowej `.fff.json`; testy w `tests/fff-r8.test.mjs`). Opowiadanie (9 rozdziałów), „Notatki naukowe” i interfejs są dostępne w 8 językach (włoski, hiszpański, portugalski, niemiecki i węgierski dodane do rumuńskiego, angielskiego i francuskiego).

- **19 października 2026 (wersja 1.2.0):** w „Notatkach naukowych” linki do Horizons (Wszechświat cykliczny, Mikrofalowe promieniowanie tła) i Universul-Observabil-3D; teksty ro/en/fr.

- **18 października 2026:** dodano pełną serię (`serie/`), archiwum początkowe, materiały uzupełniające i PDF książki; w wydaniu ostatecznym księgi II–V mają pełny tekst zamiast streszczeń (zob. `serie/COMPARATIE.md`). Aplikacja w `index.html` nie zmieniła się.

- **18 października 2026:** głębokie linki `?cap=1…7`, `?cap=epilog` i `?cap=science` (odpowiednik `#capN`; hash ma pierwszeństwo; nieprawidłowe wartości są ignorowane). Sekcja „Mosty do innych aplikacji” w `serie/` i pliki importu w `punti/`. CSP: hash przeliczony ponownie.
- **18 października 2026 (wersja 1.1.1):** `?cap=1b` (Interludium) i fokus na rozdziale docelowym przy `?cap=`; uczciwe etykiety dla mostów TerRa/ORARIUM w `serie/` (miejsce i czas ilustracyjne, czas orbitalny), Ziemia „wysoko na księżycowym niebie” (≈31° wysokości) w tomie I, uwaga o archiwum, link mosty → GitHub; poprawione pliki importu (BorderlessMelodies, Akasha, CalmWaves ≤ 8 presetów).
- **14 października 2026 (wersja 1.1.0):** lokalne wyszukiwanie w tekście, eksportowalne zakładki i notatki, wspólny zestaw, testy.

- **12 października 2026 (wersja 1.0.0):** 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są pokazywane w aplikacji (stopka, przetłumaczone RO/EN/FR).

- **11 października 2026 (rev. 3):** przypisanie cytatu w nagłówku nie zachodzi już na wiersz AUTOR/ROK na komputerze (margines pod cytatem); pasek postępu udostępnia też szacowany pozostały czas (`aria-valuetext`, łącznie ~18 min, RO/EN/FR) i nie generuje już NaN na stronach bez przewijania. CSP: hash przeliczony ponownie.
- **11 października 2026 (rev. 2):** 82 wbudowane procedury obsługi `onclick`/`onchange` zastąpiono delegowanym dyspozytorem (`data-onclick`/`data-onchange`, argumenty dosłowne, biała lista funkcji); CSP ma teraz `script-src` z hashem i bez `'unsafe-inline'`. Rozmiar tekstu (A−/A+) był stosowany tylko częściowo w akapitach rozdziałów przy ≥1100 px i na telefonie; teraz skaluje się wszędzie. Włączenie opcji (np. dysleksji) nie przełącza już motywu z jasnego (systemowego) na ciemny. Nowość: „Wznów czytanie”.
- **11 października 2026:** tryb sepii dawał ciemne tło (rgb(26,20,16)); teraz jest to ciepły jasny motyw (tło #f4e8d0, brązowy tekst #3b2a14). Pasek postępu i przyciski wsparcia znajdują się teraz w punktach orientacyjnych ARIA (`complementary`), dzięki czemu axe-core zgłasza 0 naruszeń (reguła `region`) przy 1280 i 360 px. Bez zmian: 82 wbudowane procedury `onclick` (CSP zachowuje `'unsafe-inline'`). Sekcja „Co pozostaje nieznane · maj 2026” zachowuje swoją datę; nie znalazłem na tę datę nowego potwierdzenia doświadczalnego teorii strun, grawitonu ani dodatkowych wymiarów.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Strona odsyła do Centrul STRING (centrulstring.ro).

## Streszczenie angielskie

Nota Zero to spekulatywne opowiadanie o teorii strun autorstwa Alexandru Ionuța Chiuțy, zaprezentowane jako jednoplikowa strona do czytania w 8 językach (rumuński, angielski, francuski, niemiecki, hiszpański, portugalski, włoski, węgierski) (około 18 minut). Ma nawigację po rozdziałach, notatki naukowe, czytanie z użyciem syntezy mowy przeglądarki, drukowanie i rozbudowany panel dostępności (czcionka dla dysleksji, odstępy, kontrast, sepia, tryby dla daltonizmu). Preferencje są przechowywane w localStorage; bez żądań sieciowych. Licencja MIT.

### 1.4.3 — 2026-10-22
- Pasek wznowienia, menu mobilne i przycisk drukowania mają teraz etykiety w bieżącym języku, a tytuł rozdziału „teraz czytany” w odczycie dźwiękowym podąża za wybranym językiem zamiast być rumuński.

### 1.4.2 — 2026-10-22
- Elementy sterujące czytaniem dźwiękowym (panel, przyciski, wybór głosu, komunikaty) i uwaga o fikcji w stopce są teraz przetłumaczone na wszystkie 8 języków.

