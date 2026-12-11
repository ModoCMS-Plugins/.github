# Modo CMS — wtyczki / plugins

[Polska wersja](#polska-wersja) · [English version](#english-version)

---

## Polska wersja

Darmowe wtyczki do [Modo CMS](https://modocms.top/), rozwijane w tej organizacji. Każda wtyczka ma **własne repozytorium**, więc pobierasz tylko tę, której naprawdę potrzebujesz — bez klonowania całości i bez szukania plików w archiwum zbiorczym.

**Zasady organizacji**

- **Jedna wtyczka = jedno repozytorium**, nazwane `plugin-<id>` (np. `plugin-modo-watermark`).
- Nazwa repozytorium = nazwa katalogu wtyczki = nazwa pliku głównego (`plugin-modo-watermark` → `modo-watermark/modo-watermark.php`).
- **Zero zależności zewnętrznych** — bez CDN, bez Composera. Wgranie katalogu wystarcza.
- Licencja **MIT**, interfejs po polsku i angielsku (słownik `assets/lang/`).
- Kod jest tym samym kodem, który działa na stronie — bez ukrytego zdalnego wywołania.

**Instalacja wtyczki**

1. Wejdź w repozytorium wtyczki i kliknij **Code → Download ZIP**.
2. Skopiuj **zawartość** archiwum do `plugins/<id>/` w instalacji Modo.
3. Panel → **Wtyczki** → włącz wtyczkę.
4. Wyczyść cache (Panel → Cache), jeśli jest włączony.

**Dostępne wtyczki**

| Wtyczka | Co robi | Wersja | PHP |
| --- | --- | --- | --- |
| [Modo Watermark](https://github.com/ModoCMS-Plugins/plugin-modo-watermark) | Znak wodny na zdjęciach nakładany **w przeglądarce** — pliki obrazów pozostają nietknięte. Obejmuje treści stron i wpisów, Modo Gallery, meta-galerie z pól niestandardowych, Modo Carousel / slider, lightbox oraz zwykłe obrazy w motywie (pola niestandardowe typu obraz lub galeria). Automatycznie pomija logo, nagłówek, stopkę, nawigację i awatary; każde zdjęcie można też wykluczyć klasą `mwm-skip`, atrybutem `data-no-watermark` lub własnym selektorem CSS. | 1.1.0 | 8.0+ |
| [Modo Comments](https://github.com/ModoCMS-Plugins/plugin-modo-comments) | Komentarze do wpisów i stron: odpowiedzi w wątkach, moderacja, bezpieczna wbudowana captcha obrazkowa (GD, fallback matematyczny), opcjonalna akceptacja polityki prywatności, hCaptcha, reCAPTCHA, Turnstile, powiadomienia e-mail, antyspam i narzędzia prywatności (RODO). | 1.2.0 | 8.0+ |
| [Modo TOC](https://github.com/ModoCMS-Plugins/plugin-modo-toc) | Automatyczny lub ręczny spis treści z nagłówków H2–H4: unikalne anchory, numeracja, sticky, płynne przewijanie i podświetlanie aktywnej sekcji. | 1.0.0 | 8.0+ |
| [Modo SEO](https://github.com/ModoCMS-Plugins/plugin-modo-seo) | Audyt SEO treści, meta robots, Twitter Cards i schema.org JSON-LD; panel w edytorze, ocena 0–100, widget pulpitu. | 1.0.0 | 8.0+ |
| [Modo FAQ](https://github.com/ModoCMS-Plugins/plugin-modo-faq) | Zestawy pytań i odpowiedzi: dostępne `<details>/<summary>`, shortcode, JSON-LD FAQPage, import/eksport JSON. | 1.0.0 | 8.0+ |
| [Modo Tables](https://github.com/ModoCMS-Plugins/plugin-modo-tables) | Semantyczne tabele: nagłówek, podpis, przewijanie/stos, paski, obramowanie, import/eksport CSV. | 1.0.0 | 8.0+ |
| [Modo Events](https://github.com/ModoCMS-Plugins/plugin-modo-events) | Kalendarz wydarzeń: lista, siatka, widok miesięczny, cykliczność, kategorie, ICS i JSON-LD Event. | 1.0.0 | 8.0+ |
| [Modo DeepL](https://github.com/ModoCMS-Plugins/plugin-modo-deepl) | Tłumaczenia przez DeepL: nowe szkice w tej samej grupie językowej, kolejka zadań, panel w edytorze i bezpieczny klucz API. | 1.0.0 | 8.0+ |
| [Modo Newsletter](https://github.com/ModoCMS-Plugins/plugin-modo-newsletter) | Newsletter: podwójne potwierdzenie, kampanie HTML, kolejka wysyłki, eksport CSV, RODO i cron. | 1.0.1 | 8.0+ |
| [Modo Ratings](https://github.com/ModoCMS-Plugins/plugin-modo-ratings) | Gwiazdki, kciuki i plus/minus: głosowanie gości, cooldown, limit IP, AJAX, fallback bez JS i AggregateRating JSON-LD. | 1.0.0 | 8.0+ |
| [Modo Polls](https://github.com/ModoCMS-Plugins/plugin-modo-polls) | Ankiety i sondy: wiele pytań, jednokrotny/wielokrotny wybór, wyniki, harmonogram, limit IP i eksport CSV. | 1.0.0 | 8.0+ |
| [Modo Click Counter](https://github.com/ModoCMS-Plugins/plugin-modo-click-counter) | Śledzenie kliknięć w linki, przyciski i `data-modo-click`: statystyki 7/30 dni, limit IP, retencja i eksport CSV. | 1.0.0 | 8.0+ |
| [Modo Content Scheduler](https://github.com/ModoCMS-Plugins/plugin-modo-content-scheduler) | Bloki treści z harmonogramem: shortcode zarządzany i inline, daty start/koniec, status i czyszczenie cache. | 1.0.1 | 8.0+ |
| [Modo VCard](https://github.com/ModoCMS-Plugins/plugin-modo-vcard) | Cyfrowe wizytówki: dane kontaktowe, linki społecznościowe, awatar i pobieranie pliku vCard 3.0. | 1.0.0 | 8.0+ |
| [Modo Share](https://github.com/ModoCMS-Plugins/plugin-modo-share) | Przyciski udostępniania bez skryptów firm trzecich: Facebook, X, LinkedIn, WhatsApp, Telegram, e-mail i kopiowanie linku. | 1.0.0 | 8.0+ |
| [Modo Accessibility](https://github.com/ModoCMS-Plugins/plugin-modo-accessibility) | Lokalny widget dostępności: rozmiar tekstu, kontrast, skala szarości, podkreślone linki, czytelna czcionka i ograniczenie animacji. | 1.0.0 | 8.0+ |
| [Modo Traffic](https://github.com/ModoCMS-Plugins/plugin-modo-traffic) | Raporty ruchu z core’owej tabeli visits: strony, przeglądarki, systemy i urządzenia; bez nowego trackera. | 1.0.0 | 8.0+ |

**Inspiracje i autorzy** — wtyczki inspirowane rozwiązaniami spoza Modo CMS mają w README sekcję „Inspiracja” oraz pole `credits` w `plugin.json` z nazwą, autorem i linkiem do oryginału. Implementacje są niezależne i nie kopiują kodu źródłowego.

**Zgłaszanie błędów i nowe wtyczki**

Błąd, brakującą funkcję albo propozycję nowej wtyczki zgłoś w **issue** repozytorium, którego to dotyczy — pełna dokumentacja każdej wtyczki (instalacja, wszystkie opcje, lista zmian) jest w jej README. Nowa wtyczka powstaje jako osobne repozytorium `plugin-<id>` w tej organizacji, zgodne z zasadami powyżej.

**Wsparcie:** ☕ [ko-fi.com/multicolorplugins](https://ko-fi.com/multicolorplugins) — jeśli wtyczka się przydała, postaw kawę.

---

## English version

Free plugins for [Modo CMS](https://modocms.top/), developed in this organization. Every plugin lives in **its own repository**, so you download only the one you need — no cloning everything, no digging through a bundle archive.

**Organization rules**

- **One plugin = one repository**, named `plugin-<id>` (e.g. `plugin-modo-watermark`).
- Repository name = plugin folder name = main file name (`plugin-modo-watermark` → `modo-watermark/modo-watermark.php`).
- **No external dependencies** — no CDN, no Composer. Dropping the folder in is enough.
- **MIT** license, admin interface in Polish and English (dictionary in `assets/lang/`).
- The code is exactly what runs on your site — no hidden remote calls.

**Installing a plugin**

1. Open the plugin's repository and click **Code → Download ZIP**.
2. Copy the **contents** of the archive into `plugins/<id>/` of your Modo installation.
3. In the admin open **Plugins** and enable the plugin.
4. Clear the cache (Admin → Cache) if caching is enabled.

**Available plugins**

| Plugin | What it does | Version | PHP |
| --- | --- | --- | --- |
| [Modo Watermark](https://github.com/ModoCMS-Plugins/plugin-modo-watermark) | Watermark on images drawn **in the browser** — image files stay untouched. Covers page and post content, Modo Gallery, custom-field meta galleries, Modo Carousel / slider, the lightbox and plain images anywhere in the theme (image or gallery custom fields). It skips logos, header, footer, navigation and avatars automatically; any image can also be excluded with the `mwm-skip` class, a `data-no-watermark` attribute or a custom CSS selector. | 1.1.0 | 8.0+ |
| [Modo Comments](https://github.com/ModoCMS-Plugins/plugin-modo-comments) | Comments for posts and pages: threaded replies, moderation, a secure built-in image captcha (GD, math fallback), optional privacy policy acceptance, hCaptcha, reCAPTCHA, Turnstile, e-mail notifications, anti-spam and privacy (GDPR) tools. | 1.2.0 | 8.0+ |
| [Modo TOC](https://github.com/ModoCMS-Plugins/plugin-modo-toc) | Automatic or manual table of contents from H2–H4 headings: unique anchors, numbering, sticky mode, smooth scrolling and active section highlighting. | 1.0.0 | 8.0+ |
| [Modo SEO](https://github.com/ModoCMS-Plugins/plugin-modo-seo) | Content SEO audit, meta robots, Twitter Cards and schema.org JSON-LD; editor panel, 0–100 score, dashboard widget. | 1.0.0 | 8.0+ |
| [Modo FAQ](https://github.com/ModoCMS-Plugins/plugin-modo-faq) | FAQ sets: accessible `<details>/<summary>`, shortcode, FAQPage JSON-LD, JSON import/export. | 1.0.0 | 8.0+ |
| [Modo Tables](https://github.com/ModoCMS-Plugins/plugin-modo-tables) | Semantic tables: header, caption, scroll/stack, striping, borders, CSV import/export. | 1.0.0 | 8.0+ |
| [Modo Events](https://github.com/ModoCMS-Plugins/plugin-modo-events) | Events calendar: list, grid, month view, recurrence, categories, ICS and Event JSON-LD. | 1.0.0 | 8.0+ |
| [Modo DeepL](https://github.com/ModoCMS-Plugins/plugin-modo-deepl) | DeepL translations: new drafts in the same language group, job queue, editor panel and safe API-key handling. | 1.0.0 | 8.0+ |
| [Modo Newsletter](https://github.com/ModoCMS-Plugins/plugin-modo-newsletter) | Newsletter: double opt-in, HTML campaigns, delivery queue, CSV export, GDPR and cron. | 1.0.1 | 8.0+ |
| [Modo Ratings](https://github.com/ModoCMS-Plugins/plugin-modo-ratings) | Stars, thumbs and plus/minus: guest voting, cooldown, IP limit, AJAX, no-JS fallback and AggregateRating JSON-LD. | 1.0.0 | 8.0+ |
| [Modo Polls](https://github.com/ModoCMS-Plugins/plugin-modo-polls) | Polls and surveys: multiple questions, single/multiple choice, results, scheduling, IP limit and CSV export. | 1.0.0 | 8.0+ |
| [Modo Click Counter](https://github.com/ModoCMS-Plugins/plugin-modo-click-counter) | Track clicks on links, buttons and `data-modo-click`: 7/30-day stats, IP limit, retention and CSV export. | 1.0.0 | 8.0+ |
| [Modo Content Scheduler](https://github.com/ModoCMS-Plugins/plugin-modo-content-scheduler) | Scheduled content blocks: managed and inline shortcodes, start/end dates, status and cache purge. | 1.0.1 | 8.0+ |
| [Modo VCard](https://github.com/ModoCMS-Plugins/plugin-modo-vcard) | Digital business cards: contact details, social links, avatar and vCard 3.0 download. | 1.0.0 | 8.0+ |
| [Modo Share](https://github.com/ModoCMS-Plugins/plugin-modo-share) | Share buttons without third-party scripts: Facebook, X, LinkedIn, WhatsApp, Telegram, e-mail and copy link. | 1.0.0 | 8.0+ |
| [Modo Accessibility](https://github.com/ModoCMS-Plugins/plugin-modo-accessibility) | Local accessibility toolbar: text size, contrast, grayscale, underline, readable font and reduced motion. | 1.0.0 | 8.0+ |
| [Modo Traffic](https://github.com/ModoCMS-Plugins/plugin-modo-traffic) | Traffic reports from the core visits table: pages, browsers, systems and devices; no new tracker. | 1.0.0 | 8.0+ |

**Credits** — plugins inspired by solutions outside Modo CMS include a “Credits” section in the README and a `credits` field in `plugin.json` with the original name, author and link. The implementations are independent and do not copy the original source code.

**Bug reports and new plugins**

Report bugs, missing features or ideas for a new plugin in the **issue tracker** of the repository they concern — each plugin's README holds its full documentation (installation, every option, changelog). A new plugin becomes its own `plugin-<id>` repository in this organization, following the rules above.

**Support:** ☕ [ko-fi.com/multicolorplugins](https://ko-fi.com/multicolorplugins) — if a plugin helped you, buy me a coffee.

---

Licencja / License: MIT
