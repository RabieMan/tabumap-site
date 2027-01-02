# TabuMap – site

**TabuMap by RabieMan Labs — Serverless Israeli Cadastre & Land Parcel Explorer**

Public landing page, privacy policy, terms and third-party notices for TabuMap, served by GitHub Pages.
TabuMap finds the land block (gush) and parcel (helka) you are standing on, by GPS or search, from the Survey of
Israel's open parcel layer. A private initiative by RabieMan Labs – not a government service.

The app code and data pipeline live in the private repo `RabieMan/tabumap-app`. This repo holds only what must be public.

**Status:** TabuMap 1.3.0 (land-use layer) is public on Google Play (8.12.2026) and the App Store (9.12.2026), Israel only. The app site https://tabumap.rabiemanlabs.com/ is served from this repo (custom domain since 14.12.2026, 23:37); the old address https://rabieman.github.io/tabumap-site/ redirects to it and keeps shared parcel links. From 6.12 to 14.12.2026 the domain was served from the bridge repo `RabieMan/tabumap-web`, kept for a week as the rollback. From 14.12.2026 the share tags (`og:url`, `og:image`) of all four pages point to the app site. Store badges on the landing page are live, with per-language links (App Store `?l=he/ar/en`, Google Play `&hl=iw/ar/en`).

- Home: https://tabumap.rabiemanlabs.com/
- Privacy policy: https://tabumap.rabiemanlabs.com/privacy.html
- Terms of use: https://tabumap.rabiemanlabs.com/terms.html
- Third-party notices: https://tabumap.rabiemanlabs.com/licenses.html
- Studio home page: https://rabiemanlabs.com/ (TabuMap card, tagged "in development")

## Contents (`main`)

| File | What it is |
| --- | --- |
| `index.html` | Landing page in the RabieMan Labs template: language switcher (Hebrew · Arabic · English, green), hero, promo video (YouTube `Ymk6WO-2OmI`, launch version; click-to-load, poster `img/promo-poster.jpg` = the launch YouTube thumbnail `tabumap-app/store/promo/youtube-thumbnail.jpg`), screenshots, feature cards |
| `privacy.html` | Privacy policy (he/ar/en, `?lang=he\|ar\|en` shows one), covering the web, Android and iOS: no sign-up, location used on the device only, external services listed (incl. the Street View link); followed-parcel plan checks only when the user opens the follow list or taps "Check now" (from app 1.2.1, 7.12.2026); the land-use layer sends only the map area on screen, after the user turns it on (from 1.3.0, 8.12.2026); from app 1.4.0 the XPLAN availability check (nothing about the user) and the backup copy loaded from the app website when XPLAN is down |
| `terms.html` | Terms of use (he/ar/en): not professional advice, boundaries are illustrative, data accuracy, liability; from app 1.4.0 the backup copy of land use and plans (shown only when XPLAN is down, with a notice and its date; may be out of date) |
| `licenses.html` | Third-party notices: MapLibre GL, PMTiles, mapbox-gl-rtl-text, Survey of Israel data, Israel Planning Administration XPLAN (CC BY, stated explicitly from 8.12.2026), OpenFreeMap/OSM, Esri; from 1.4.0 the XPLAN backup copy (same CC BY attribution) and the Capacitor plugins incl. Text Zoom and Capacitor App Update (MIT) |
| `img/` | App icon, RabieMan Labs logo, the same five screenshots in every language (`05-landuse` from 1.3.0, a real-device screenshot letterboxed to 540×960; replaced 8.12.2026 with a neutral area, Musmus / road 65 – no sensitive place names in store or site screenshots) (`00-hero` – the satellite hero image from `tabumap-app/store/hero-<lang>.png`, then `02-plans`, `03-measure`, `04-pins`, each `-he` / `-ar` / `-en`), taken from the store screenshots (the "Store screenshots" workflow in tabumap-app, branches `store-shots`, `store-shots-en`, `store-shots-ar`, `store-shots-hero`); an Esri credit line sits under the screenshots in every language; the gallery is one row of five on desktop and a swipe row (scroll-snap) on phones, so no screenshot is left alone on a row |
| `.github/workflows/publish-landing.yml` | Copies landing edits from `main` into `gh-pages` |

The note under the features was reworded on 23.12.2026: no user tracking, and only the parcel's location is sent to the Planning Administration. It no longer says "no personal data collected", which contradicted App Privacy (precise location).

Features listed on the landing page: GPS parcel lookup with nearby-parcel warning, block/parcel search, parcel card,
map and satellite, Street View button, Israeli Grid (ITM) coordinates, distance and area measurement; marked "soon": zoning plans and a Tabu extract analyzer.

`robots.txt` (26.12.2026) points search engines to the brand sitemap at https://rabiemanlabs.com/sitemap.xml, where this site is listed; the landing page carries a `canonical` link to its own address.

## Branches

- **`main`** – the pages above. Edit here; every push is copied to the live site (`gh-pages`) within a minute
  (workflow "Publish landing page changes").
- **`gh-pages`** – what Pages serves. Rebuilt by `tabumap-app` on demand and on the 3rd of every month:
  landing from `main` at the root, parcel data under `/app/data/` (read by the Android app), and at `/app/` a small page for shared parcel links.
  It also holds `CNAME` (the custom domain) and `.well-known/` (App Links, Universal Links), from `tabumap-app/web/domain/`.
  Force-pushed as a single commit, so the repo does not grow. **Do not edit it by hand** – it is overwritten on every build.

The app code is **not** published here: it ships only inside the Android app. A shared link such as `/app/#17157-41` opens the app when it is installed (Android App Links, verified by `https://rabieman.github.io/.well-known/assetlinks.json`); otherwise it shows the block/parcel, an "open in app" button and a link to the landing page.

## Contact

tabumap@rabiemanlabs.com

- Language switcher (עברית · العربية · English) at the top, in the app's colour, like the studio home page: one language at a time, remembered with the same `rl_lang` key as rabieman.github.io; `?lang=he|ar|en` or `#ar` / `#en` open a language directly, and the footer's legal links carry the chosen language.

- 30.12.2026 (Search Console): `licenses.html` מסומן `noindex` (נשאר נגיש ומקושר, לא מופיע בחיפוש); לכל דף `canonical` לכתובת שלו בלי `?lang=`, כך שגרסאות השפה נספרות כדף אחד.
- 31.12.2026 (נגישות): בדיקה אוטומטית (axe, WCAG 2.1 AA) ותיקון הממצאים: עיגול ה-Play בכפתור הסרטון הוא קישוט בלבד (לא כפתור בתוך כפתור), וגלריית צילומי המסך נגישה במקלדת עם שם בכל שפה. המראה לא השתנה.
- 1.1.2027: השנה בשורת הזכויות בתחתית מתעדכנת לבד ("© 2026–2027"): 2026 היא שנת הפרסום, והשנה הנוכחית נכתבת בסקריפט קצר בסוף `index.html`.
