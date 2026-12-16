# CSFC maintainer guide

Maintain the official Cambodian Students FC website. Read [README.md](README.md) for the current versions, routes, public CMS schema and operational boundaries. V1.4 is the stable member release, including the V1.4.1 optimization patch. Keep future plans in [ROADMAP.md](ROADMAP.md). Roadmap entries require separate approval before implementation. Preserve original branding PNGs and regenerate WebP copies using the README when artwork changes. Check the README launch checklist before an approved release. Keep homepage metadata and JSON-LD static, and exclude fragment routes from the sitemap.

## Before editing

- Check `git status --short` and preserve unrelated work. Trace the affected route, data source, translations and styles before changing them.
- Keep GitHub Pages compatible with the static root and `.nojekyll`. Prefer incremental HTML, CSS and vanilla JS edits. Avoid unnecessary dependencies, build steps and broad reformatting of compact files.
- Preserve the load order in `index.html`. Follow the existing functions and template literals in `js/app.js`. Check later overrides in `css/style.css`, especially the appended mobile rules. The root `mobile-hero.css` is an unlinked copy.

## Public data and privacy

- Preserve all six published feed URLs, settings and refresh behavior. Leave `js/config.js` untouched unless a configuration change is specifically needed. Never replace it with a template.
- Keep new fields optional for existing sheets and bundled rows. Preserve header names, player IDs, jersey numbers, lineup references and `#player/<id>` links. Handle CSV strings and numeric fallback numbers.
- Treat every published cell, asset and tracked file as public, including drafts and hidden columns. Never include private member data, personal contacts, responses, sizes, ratings, payment data, private spreadsheets, edit links or secrets in code, fixtures, logs or documentation. Use synthetic test records.
- Keep private Forms responses, Sheets and Apps Script workflows separate. Only approved public fields may cross into the CMS. Use public respondent links and approved Cloudinary delivery URLs.
- Treat CMS values as untrusted. Use `esc` for HTML, `safeUrl`, `link` and `photo` for URLs and `encodeURIComponent` for player IDs. Preserve publication filtering, failure handling and image fallbacks.

## Interface

- Preserve the official crest, INCO artwork and kit assets. Keep the minimalist club identity and official palette of deep navy `#0B234A`, crimson red `#E6002B`, champagne gold `#C5A46D` and white `#FFFFFF`.
- Provide English and Khmer for every new interface feature, including accessible names, errors and empty states. Reuse `words`/`w`, `t`, `loc` and `playerName`. Use `km` for browser language and `_kh` for CMS translations.
- Preserve keyboard navigation, focus, skip link, menu state, reduced motion and Khmer readability. Check desktop, tablet and mobile layouts.

## Verification and handoff

1. Run the README checks relevant to the change. For UI work, preview over HTTP in both languages, including narrow screens around 360px, the 720px menu breakpoint and tablet widths. Check reloads, back navigation and the console.
2. Exercise affected paths, including team search, profile deep links, event filters, lineups and form destinations as applicable. Avoid submitting live forms. For CMS work simulate successful, empty, malformed and unavailable feeds locally. Verify last-good data and missing-image behavior.
3. Document important architectural decisions and schema changes. Update version information for an approved release. Keep website and management versions independent.
4. Review `git status --short`, `git diff --check`, unstaged and staged diffs and new files. Report changes, checks performed, limitations and risks. Never commit, push or deploy without explicit owner approval.
