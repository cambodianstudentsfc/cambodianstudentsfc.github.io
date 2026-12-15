# Cambodian Students FC — Website V1.0

A responsive bilingual static website with a Google Sheets content feed. No build tools, server, authentication backend, or npm installation required.

## 1. Preview locally

Unzip the website package. Open `index.html` directly for a local preview with the bundled public data, or run this inside the project folder:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. Navigation uses URL fragments, so player links such as `#player/p14` work on GitHub Pages without server rewrites. The site includes all 22 entries from the updated roster, including the optional player #68; confirm the active roster and consent before publishing.

## 2. Prepare the public Google Sheets CMS

1. Upload the separate `CSFC_Website_CMS.xlsx` to Google Drive, open with Google Sheets, and save as a Google Sheets file. Alternatively create six tabs using the CSVs in `cms/`.
2. Confirm that all information is approved for public release. This workbook is PUBLIC WEBSITE CONTENT ONLY. Keep the private original player list, ratings, sizes, attendance responses, phone numbers, etc. in a completely separate unshared file. A `draft` status hides a row in the website UI, but **does not keep it private** in a published CSV.
3. Limit spreadsheet edit access to authorized committee members. Do not set public edit permission.
4. In Sheets, choose File > Share > Publish to web. Select the Players tab, choose CSV, then Publish. Copy the published URL (usually `https://docs.google.com/spreadsheets/d/e/.../pub?gid=...&single=true&output=csv`). Repeat for Events, News, Gallery, Sponsors and Settings. Enable automatic republishing.
5. Edit `js/config.js` once: paste the six published CSV links into the matching keys. Do not use ordinary edit/share links or credentials. A tab with only headers is valid. Leave an unused feed blank.
6. Visit the website. Change a harmless public field in Sheets and verify that it updates after republishing, a page refresh, or the five-minute background refresh. Google republishing can take a few minutes. The website keeps bundled data on initial failure and the last successful data during a session; if a feed fails, check the browser console. If removing a player for privacy, also remove them from `js/data.js`, `cms/players.csv`, and relevant repository history as appropriate, as these are public copies.

If live CSV retrieval is blocked by an account policy or CORS, first test the published URL in an incognito window and check browser developer tools. A GitHub Actions CSV-to-JSON sync is a possible fallback, not included in this version.

## 3. Everyday content editing (no coding)

Do not rename header columns or change IDs. `status` must be `published` for public display. All data in published tabs is publicly accessible even if a row is hidden by the UI. Keep unapproved sensitive drafts separately.

| Tab | Instructions |
| --- | --- |
| Players | Use a stable unique `id`, exact name and jersey number, `group` = Goalkeepers / Defenders / Midfielders / Forwards. Add `bio_en`, `bio_kh`, university, field and preferred foot when approved. Add an image URL or leave blank for jersey placeholder. |
| Events | Add one row per event. Use unique `id`, ISO date `YYYY-MM-DD` and time `HH:MM` (Korea time). Set `event_status` to upcoming / completed / postponed / cancelled, or leave blank to infer by date. Add scores for completed matches, opponent, location, bilingual descriptions, image and optional registration URL. |
| News | Add a unique ID, title, date, description, optional image and external link. |
| Gallery | Add one row per approved image with a unique ID and captions. |
| Sponsors | Name, bilingual description, logo URL, optional website. The bundled INCO image is extracted artwork; replace with sponsor-approved asset when available. |
| Settings | Fill values for facebook_url, join_url, contact_email, hero_photo_url. Only HTTPS links are accepted; the email should be a public club address. |

Use English and Khmer fields for translations. If one language is missing, the other is displayed. Names and football position codes are shared between languages. Dates should be formatted as plain text. Do not add real personal details without consent.

### Images

Upload approved photos to Cloudinary using its Media Library, copy the public HTTPS delivery URL and paste it into `photo_url` (or `hero_photo_url`). Alternatively use existing repository assets via `assets/filename.ext`. Google Sheets itself stores the links, not image files. Do not expose Cloudinary API secrets or credentials in the site. Remove EXIF metadata from photos before publication when necessary. The website shows a numbered kit illustration instead of missing player photographs.

### Events and registration

To create a public event, add a row in Events, fill the title/date/location and set status to `published`. For registrations, create a Google Form separately and paste its respondent URL in `registration_url`. Keep attendance responses private. Match results are stored in the Events tab rather than a separate Results tab. Google Calendar is optional for internal scheduling, not connected in this release.

## 4. Deploy to GitHub Pages

1. Create a GitHub organization or use a club-owned GitHub account. A repository named `<account-or-organization>.github.io` gives the root Pages URL; an ordinary project repository gives a URL under `/repository-name/`.
2. Create a public repository. Upload the **contents** of this folder to its root (including `.nojekyll`, `index.html`, `assets`, `css`, `js`, `cms`, `README.md`). Do not upload the original internal roster spreadsheet.
3. Repository Settings > Pages > Build and deployment > Source: Deploy from a branch. Select `main` and `/(root)`, Save.
4. When GitHub Pages provides the site URL, test the navigation, language switch, mobile layout, player links and Google Sheets feeds.

CLI alternative after creating the empty GitHub repository (replace the remote URL with your own):

```bash
git init -b main
git add .
git commit -m "Launch CSFC website V1.0"
git remote add origin https://github.com/YOUR-ORG/YOUR-REPO.git
git push -u origin main
```

## 5. Launch checklist

- Confirm roster, name spellings, numbers, leadership titles, and public consent; #68 was marked optional in the source.
- Ask players for approved photographs and biographies. No biography or photo was invented.
- Review Khmer UI translations with a fluent club member.
- Add real Facebook, registration and contact links; no fake links supplied.
- Use only approved event information and public images.
- Replace the kit concept reference with final production photos when available. The reference may still show older lettering in its small garment crest; the main website crest is the corrected uploaded image, not regenerated.
- Connect published CSV links and test actual updates before announcing the site.

Official setup references:
- https://docs.github.com/en/pages/quickstart
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://support.google.com/docs/answer/183965

No accounts have been connected or site deployed yet. No private ratings or jersey sizes are included in the website or public CMS template.
