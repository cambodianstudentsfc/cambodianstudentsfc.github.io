# Cambodian Students FC (CSFC) · Website V1.4 (stable)

This repository includes the V1.4.1 optimization patch. See the [development roadmap](ROADMAP.md) for future website and management features.

**ក្រុមបាល់ទាត់និស្សិតកម្ពុជា** · Established 2025 in South Korea · Official sponsor INCO
[Official website](https://cambodianstudentsfc.github.io/) · [Maintainer guide](AGENTS.md)

- **Motto** — Solidarity · Friendship · Health
- **Slogan** — One Team. One Family. One Heritage.
- **Tagline** — United by Football. Distinguished by Knowledge.

For V1.3 the owner reported passing desktop and iPhone tests, working English and Khmer support, live Google Sheets content, Cloudinary images, event management and membership registration. The separate **Club Management System V1.1** handles automatic response import, biography approval and synchronization, and jersey number management. Its private Sheets and Apps Script implementation is outside this repository.

## Run and check locally

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [localhost](http://127.0.0.1:8000/). No install or build is required. A normal preview requests the configured public feeds. Block requests to docs.google.com locally and reload to inspect bundled content.

With Node available, run `node --check js/data.js && node --check js/config.js && node --check js/app.js` for syntax. There is no automated test suite. Follow the [manual checks](AGENTS.md#verification-and-handoff) for behavior. GitHub Pages serves the static files directly. Preserve the root layout and `.nojekyll`. Deployment requires explicit owner approval.

## Architecture and features

`index.html` supplies the page shell, metadata, skip link, navigation controls and JavaScript entry points. It loads Google Fonts and `css/style.css`, including Khmer, responsive and reduced-motion rules. The V1.3 mobile rules also appear in the unlinked `mobile-hero.css`. The crest, INCO logo and kit concept are in `assets/`.

Scripts run in this order.

1. `js/data.js` defines `window.CSFC_DATA`, the bundled public snapshot.
2. `js/config.js` defines `window.CSFC_CONFIG` with six published Google Sheets CSV endpoints and a five-minute refresh interval.
3. `js/app.js` clones the snapshot, renders immediately, then fetches feeds concurrently on startup and periodically. It parses CSV, checks headers and replaces each successful dataset independently in memory. A changed dataset triggers rendering. While search has focus only the player list updates.

Routes use URL fragments without server rewrites. The language switch saves `en` or `km` in local storage under `csfc-language` when available.

| Route | Features |
| --- | --- |
| `#home` | Hero, squad count, up to three upcoming activities and three latest stories, community photo, values, kit and sponsors |
| `#about` | Mission, vision, identity, values and leadership |
| `#team` | Jersey-number order, group filters, search by name, jersey name, number (including Khmer digits) or position |
| `#player/<id>` | Direct profile links, approved details, biography, numbered shirt fallback and unavailable-profile state |
| `#events` | Status filters, fixtures, results, optional lineups and upcoming registration links |
| `#news`, `#gallery` | Dated stories with optional external links, kit concept and captioned photos |
| `#contact` | Membership form, Facebook, Messenger, public club email and sponsors |

## Public CMS

Edit approved content in the existing public Google Sheets tabs. Keep editing restricted to authorized maintainers. For a replacement feed, publish only the intended tab as CSV with automatic republishing. Use its published HTTPS `docs.google.com/.../pub?...&output=csv` link in the matching config key. Preserve working URLs. Verify the published output signed out, then check the browser Network panel and console after republishing.

**Every published cell is public.** Only rows with `status` equal to `published` after trimming and lowercasing are displayed in content lists. Settings have no status filter. Keep private drafts and administration data separate. Google Forms collect membership and event responses privately. The site links to respondent forms and never needs response-sheet access.

The six files in `cms/` are templates and snapshots. The browser never fetches them. They omit some supported fields. The table lists case-sensitive headers checked by `required` in `js/app.js`. Validation checks column presence, not row completeness or uniqueness.

| Feed | Required headers | Additional supported columns |
| --- | --- | --- |
| players | `id, name, number, positions, group, status` | `name_kh, jersey_name, role, university, field, profession, motto, preferred_foot, bio_en, bio_kh, photo_url` |
| events | `id, title_en, date, status` | `title_kh, category, start_time, end_time, location, opponent, opponent_logo_url, description_en, description_kh, photo_url, registration_url, event_status, score, formation, starting_ids, substitute_ids` |
| news | `id, title_en, status` | `title_kh, date, description_en, description_kh, photo_url, link_url` |
| gallery | `id, photo_url, status` | `title_en, title_kh` |
| sponsors | `id, name, status` | `description_en, description_kh, photo_url, website_url` |
| settings | `key, value` | One row per key. Later duplicates override earlier rows. |

### Editing rules

- Use unique stable IDs. Supply both languages for titles, descriptions and biographies. Missing translations fall back to the other language. Players use `name` and optional `name_kh`.
- Use exact groups `Goalkeepers`, `Defenders`, `Midfielders` or `Forwards`. Leadership uses `Captain` and `Assistant`. Preferred foot labels support `right`, `left` and `both`.
- Store dates as plain text `YYYY-MM-DD` and times as `HH:MM` in Korea Standard Time. Event categories with translated labels include training, match, friendly, tournament, community and event. Results use `score` on the same event.
- Set `event_status` to `upcoming`, `completed`, `postponed` or `cancelled`. Blank or unrecognized values infer completed for dates before today in Seoul and upcoming otherwise. Explicit states take precedence even after the date passes. Only upcoming events show a valid registration link.
- For a lineup use `formation` = `4-2-3-1` and 11 distinct published player IDs in `starting_ids`, ordered GK, LB, CB, CB, RB, CM, CDM, LW, CAM, RW, ST. Use comma-separated IDs in one cell for starters and separately for `substitute_ids`. Quote these cells in raw CSV. Invalid starters hide the lineup. Unknown, duplicate or starting players are omitted from the bench.
- Settings keys are `facebook_url`, `messenger_url`, `join_url`, `contact_email` (public club address only), `hero_photo_url` and `team_photo_url`. Use HTTPS links. Images accept public Cloudinary delivery URLs or safe local `assets/` paths. Confirm consent and remove sensitive metadata before upload.

### Failure and removal behavior

A blank endpoint leaves bundled data in place. Failed requests, ten-second timeouts, parsing errors or missing required headers retain the last available dataset for that tab and log a warning. A valid header-only CSV **clears** that dataset. Successful updates do not persist across reloads. The bundled snapshot contains 22 players, one sponsor, four blank settings and no events, news or gallery rows.

Live edits do not update public repository copies. For removals, review the published tab, `js/data.js`, `cms/`, linked media and historical exposure with the owner. A stale snapshot can appear on every initial load or during outages. Never rewrite history without approval.

## V1.4.1 performance and accessibility

Keep the original PNGs for branding and structured data. The header, footer, fixtures and favicon use the 240px WebP crest. The homepage selects a 240px or 640px crest by display size and density. The bundled INCO image uses a 480px WebP. To regenerate these derivatives, run the following from the root with cwebp installed.

```sh
for width in 240 640; do
  cwebp -m 6 -sharp_yuv -q 92 -resize "$width" 0 assets/crest.png -o "assets/crest-$width.webp"
done
cwebp -m 6 -sharp_yuv -q 92 -resize 480 0 assets/inco.png -o assets/inco-480.webp
```

At render time, plain versioned Cloudinary uploads use automatic format and quality with a width cap of 800px on mobile, 1280px for wider hero and community photos, or 960px for other desktop photos. Signed URLs, existing transformations and query strings bypass this optimization. If an optimized CMS image fails, the original URL is retried before the existing fallback. Gallery links still open the original. Only the large values numerals use darker gold on white for contrast.

Local Lighthouse 13 homepage comparison against V1.4 commit `e0628d1` using separate localhost previews and default mobile and desktop presets, one run each. Mobile performance rose from 74 to 99 and desktop from 97 to 100. Accessibility rose from 95 to 100 on both. Recheck on production after approved deployment. Keep the existing Google verification file in the published root.

## Launch checklist

The static head in `index.html` supplies the official title, description, canonical URL, Open Graph and X cards, plus linked SportsTeam and WebSite JSON-LD. Only add `sameAs` after confirming official account ownership. The 1200 × 630 [share card](assets/csfc-share.jpg) uses the original crest. Keep the preview URL absolute and update its metadata when replacing the image.

The initial HTML includes bilingual club information. JavaScript renders the full interface, keeps the official homepage title and changes titles on other views. All fragment routes request the same document. Search engines and sharing tools may see only the homepage. Keep the canonical root as the sole sitemap entry. If individual profiles or articles need unique previews later, generate static HTML at stable paths with distinct metadata and retain existing hash links for compatibility.

The hero loads eagerly, secondary images use lazy loading where appropriate and the kit reserves its aspect ratio. Google Fonts use preconnect and swap. CSS and app script URLs carry V1.4.1 cache keys. Hosting controls response caching. Public CSV requests retain their existing no-store policy. Recheck performance with a cold mobile browser after launch, especially font swaps and layout changes when live data replaces bundled rows.

### Google Search Console

1. In [Search Console](https://search.google.com/search-console), add a URL-prefix property for `https://cambodianstudentsfc.github.io/`. Choose one [ownership verification method](https://support.google.com/webmasters/answer/9008080?hl=en).
2. **HTML file** — Download Google's file. Place it unchanged beside `index.html` in the published repository root. After approved deployment, open the exact verification URL signed out and check the file contents.
3. **HTML tag** — Alternatively, copy Google's complete verification meta tag into the static `<head>` of `index.html`, immediately after the canonical link. After approved deployment, confirm it appears in the homepage source.
4. Select **Verify** and retain the file or tag for future checks. Submit `sitemap.xml` under Sitemaps. Inspect the canonical homepage using URL Inspection, test the live URL and request indexing if appropriate. Verification and indexing are separate.

### Social preview and release checks

After an approved deployment, open [the public JPEG](https://cambodianstudentsfc.github.io/assets/csfc-share.jpg) signed out. In [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/), enter the canonical root, select **Debug**, then **Scrape Again** to refresh cached metadata. Check the final URL, club title, description and uncropped crest and lettering. If an old image persists, check the deployed page source and image cache before changing URLs.

Confirm the published [robots rules](https://cambodianstudentsfc.github.io/robots.txt) and [sitemap](https://cambodianstudentsfc.github.io/sitemap.xml). Recheck the site on a physical iPhone, with keyboard navigation and with a screen reader. No verification token, analytics or tracking is included.
