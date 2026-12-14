# Cadence website

Since 2026-12-11 this repository holds only Cadence's public concept site. The app's source is private; references below to the product documents (DECISIONS, PRODUCT, BACKLOG, SPRINT) and to the app repository's tools name documents in that private repository. The site is published by `.github/workflows/pages.yml` and checked by `tools/check_website.cjs`.


A static introduction to Cadence in Japanese, English and Chinese. Cadence is a general-purpose time planner for work, learning and everyday life, planned for the Web and Windows. The design uses pure white (#FFFFFF), graphite and a burgundy accent, with Cadence's independent C mark. A product preview leads the page; serif accents, fine rules and the original color artwork keep the journal identity. No school identity, university affiliation or particular occupation defines the site's copy. Under ADR-022, Kyushu University students are the main audience for design and testing, each by their own choice; Cadence stays general and independent, with no official status.

The product is in development. Since 2026-12-12 Web 1.0 is the Web MVP. It was finished on 2026-12-12; guest use was removed on 2026-12-13, so the Web edition needs sign-in first. Much of 1.1 is built: the timetable, overlaps and free time, search, restoring an export, the holidays of several countries, tasks under a class and plans linked to a task. All of it is tried only by its developer with made-up data, and nobody else is invited to the Web edition before 2.0 or later. Since the evening of 2026-12-14 the Web edition comes first: next are signing in with an email address and a Cadence password, then connected mailboxes that keep the latest 30 messages of each. The local Windows edition, with data in one file on that computer and no sign-in or server, was decided the same day and then paused until after the Web edition. The website uses fictional Today, Week and Tasks views to show the intended direction; it is not a working planner. Calls to action open the preview, product design or roadmap. Do not add download or released-feature claims without a verified release.

## Hosting status

Since 2026-12-11 the site has its own public repository, `lorendw7/Cadence`. It took that name when the app repository became the private `lorendw7/cadence-app`; before then the site lived in the app repository's `website/` folder. GitHub Pages serves it at https://lorendw7.github.io/Cadence/ under ADR-016. `.github/workflows/pages.yml` runs `tools/check_website.cjs` on every push and pull request, and deploys on pushes to `main` or a manual run; only `index.html`, `privacy.html` and `assets/` are published. The site was offline from 2026-11-15 to 2026-11-27, while the app repository was private. It stays a concept presentation: it has no download link and claims no released feature. Earlier publication decisions are in the [historical revisions](#publication-decisions-before-2026-11-27).

## Product direction

Since 2026-12-07, ADR-017 and ADR-018 set the route. Cadence is a planner for work, study and daily life with two release targets from one Flutter codebase: the Web edition first, then the Windows edition through the Microsoft Store. The Web edition saves data on one Cadence server written in Java. Sign-in uses Google and, from story B113 (planned), an email address with a Cadence password stored only as an Argon2id hash. Since 2026-12-13 there is no guest mode: the Web edition needs sign-in before anything else. Since 2026-12-14 the Windows edition is local: its data stays on that computer, with no sign-in and no server. It is paused until after the Web edition. Since 2026-12-08 (ADR-022), 1.0 contains tasks, plans with bounded weekly repeats, single-occurrence corrections and class periods the person defines, Today, Week, sign-in, saving, export and account deletion. Phone browsers are a full 1.0 target, and the Web edition can be added to the home screen. Import and the focus countdown come after 1.0. The Web edition, the first Windows release and this site stay free and ad-free.

School use and connections follow the staged route in ADR-019. Under ADR-020, any later university connection is read-only and never replaces or writes to an academic system. ADR-024 adds optional personal academic records after 1.0 and keeps an official record module as a long-term direction; the site does not describe either until it is scheduled. Public copy describes the aim as a better experience for students and does not criticize any university's systems. Nothing has been applied for. The static concept site and the future Web edition have separate purposes. See the product scope, the roadmap and the product design.

## Page structure

The home page follows one path: what Cadence is, how it should feel, how data will be handled, where the project stands, and common questions. The header links use the same order.

| Section | Anchor | What it says |
|---|---|---|
| Hero and preview | `#preview` | The headline, the Web edition as the edition all work goes into, three short plans (in the browser on a computer or phone, free with no ads, in Japanese, English and Chinese), one note that the features shown are planned, and the fictional Today, Week and Tasks preview |
| Concept | `#essentials` | The three views as design intent. What works today is left to the progress section |
| Every kind of day | none | The illustration and four kinds of time: work, learning, errands and rest |
| Your data | `#your-data` | Sign-in first on the Web, with Google or an email address and a password stored only as a hash, saved only when the server confirms, and export, restore or deletion; the later Windows edition keeps data on the computer. The section says once, at its start, that this is the design in development |
| Progress | `#progress` | In development (Web 1.0, finished, and the parts of 1.1 already built), next (email sign-in, connected mailboxes, then the rest of 1.1), further on (1.2 to 2.0, the phone apps after 2.0, and the Windows edition after the Web); then the QREC selection line, QREC's credit sentences and the note that this is a concept site |
| FAQ | `#faq` | Free use, phones, offline use, saving in the preview, data sent, and university systems |

The privacy page has seven numbered sections: the website today; the two editions, sign-in (with how passwords and codes are stored) and saving on the Web, and export, restore and deletion, each marked in development; then outside services, school connections and reporting a problem.

## Writing the copy

Write each language as a native speaker would, not word for word from another language. Keep the three languages saying the same facts.

- Use one name for the product in each language, the one used in `hero.lead` (planner in English), and one name for the Web edition in development, the one used in `scope.now.label`.
- Say once per section that something is planned. Do not repeat "not implemented" in every sentence, and never write a planned feature as if it works.
- Describe what works today only in the progress section and the FAQ. Keep it in line with what the app does now.
- Section labels (the small capitals above headings) stay in English in all three languages, as part of the design.
- Keep QREC's two credit sentences exactly as QREC wrote them, in English, in all three languages.
- Edit `assets/content.js` first. Then copy the Japanese text into the matching elements of the HTML, so the page reads correctly without JavaScript. The website check compares the two. Raise the `?v=` version string on both pages so browsers load the new files.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Landing page, fictional preview, planned data choices, development stages and FAQ |
| `privacy.html` | Current website behavior, separate from planned application storage and connections |
| `assets/site.css` | Responsive layout, focus styles and reduced-motion handling |
| `assets/content.js` | All three translations, including metadata and accessible labels |
| `assets/lang.js` | Language choice, text-only rendering, metadata and local links |
| `assets/preview.js` | Keyboard-accessible tabs, temporary task completion and reset |
| `assets/icon-v2.svg` | Cadence C mark, matching the artwork master |
| `assets/icons/` | Local SVG feature icons |
| `assets/journal-editorial-*.webp` | Responsive 480, 960 and 1536 px illustration exports |
| `assets/journal-editorial.png` | Original illustration and PNG fallback |
| `assets/social-card.png` | 1200 × 630 sharing card marked in development |
| Browser icon files | Favicon and bookmark icons |

Editable masters, generation scripts and the catalogue are in the artwork library. The website needs no build step, remote font, third-party script, analytics or runtime service. The current source is ready for local preview.

## Local preview

From the repository root:

```sh
python -m http.server 8000 --directory website --bind 127.0.0.1
```

Open `http://127.0.0.1:8000`. Check both pages in all three languages at wide and narrow widths. Japanese remains readable with JavaScript disabled. In that case, the page hides inactive language and preview controls, keeps the static Today example and explains that it is static.

Language selection uses `?lang=` first, then a saved explicit choice, then Japanese. It does not infer a language from the browser. The preference uses the `cadence-lang` localStorage key. Translations use `textContent`, never HTML insertion.

Test preview tabs with clicks, arrow keys and Home/End, including visible focus. Task completion changes the count in Today and Tasks. The counter handles zero, one and multiple unfinished tasks. A language change keeps the temporary checkbox state. Reset restores the sample tasks without changing the selected view. Reloading also restores the sample. The preview never saves tasks.

Week shows all seven days, Monday through Sunday. Today and Week share the same fictional Thursday: focus time at 09:00, a project catch-up at 13:00 and reading at 17:00. Saturday has time with a friend; Sunday has a slow morning. The grid keeps readable columns at a minimum width of 680 px and scrolls inside its panel when needed, without widening the page. The local illustration uses responsive WebP sources and a PNG fallback, with explicit dimensions and lazy loading below the product preview.

## Data and claims

The website code stores only a language preference. It accepts fictional preview interactions. Explain the website's behavior separately from the application's storage and account behavior. The privacy text describes the current GitHub Pages host; review it again if the host changes.

The app behavior on the site follows sign-in and the real-data checklist. The Web edition needs sign-in before anything else; there is no guest mode. The Windows edition keeps its data on that computer and sends nothing to a Cadence server. Saved appears only after the server confirms a save, and a failed save keeps the input. A signed-in person can export all records as one JSON file and restore such a file, which adds only the records the account does not have. Account deletion removes live records at once; backups that still hold them expire after about 30 days, and exported files cannot be recalled. These are built in the development version but not released; the site marks them as in development and never as available. Real personal data waits for a reviewed privacy notice and a production-ready server. Any later cloud AI help needs separate consent and cost review. Keep these claims aligned with implemented behavior.

## Checks and publication

```sh
node tools/check_website.cjs
```

Run this from the repository root. It checks translation keys and placeholders, HTML bindings and metadata, that the static HTML text matches the Japanese copy, IDs and ARIA references, links, responsive assets and JavaScript syntax. It does not replace browser checks of layout, focus, language changes and task interaction.

The Pages workflow publishes `website/` through GitHub Pages. It runs on main-branch pushes that change the website. Keep the three translations and privacy text aligned before each push.

## Historical revisions

The dated entries below describe earlier revisions and checks. They do not override the current product direction above.

### Publication decisions before 2026-11-27

Publication update (2026-11-27). The maintainer asked to make the source open again and put the concept site back online. Under ADR-016, the site is served by GitHub Pages from this repository. This replaces the 2026-11-18 wait for Android acceptance. The site stays a concept presentation: it has no download link and claims no released feature. The maintainer made the repository public and re-enabled Pages on 2026-11-27.

Earlier publication decision (2026-11-18), now replaced. Keep the main site offline until Cadence is usable on Android under the planning acceptance gate. Revisit publication after the maintainer can plan ordinary work on the phone, keep confirmed records after a restart and restore a backup. The website stays a separate release. A download link needs an accepted package that readers can actually install.

Earlier planning update (2026-11-15), now replaced by ADR-017 and ADR-018 (see [Product direction](#product-direction)): ADR-015 selected Android self-use first with ads deferred. ADR-014 retains the later desktop purchase hypothesis and excludes desktop/Web/site ads. Current public copy is still a concept presentation. Review any permanent all-platform-free or public-source promises in all three languages before a commercial offer is approved. This planning update does not publish site changes or change the existing Pages deployment.

### Hosting plan from the Android route

Older plan, kept for reference. It was written for the Android route. Hosting for the Web edition and the Cadence server now follows the real-data checklist. Do not rent a server or buy a domain without a separate request.

#### Publish the static site first

1. Confirm the usable Android build and the scope of the public site. Before publishing, replace the old Pages canonical and share URLs with the selected public hostname. Links to the private GitHub repository or its documents need an approved public destination or a short public summary in the site. Keep Japanese, English and Chinese copy aligned. Update website privacy text for the chosen host. The app privacy policy is a separate document. If Play preparation needs its public URL sooner, review that narrow publication separately from the homepage.
2. For a site-only launch, consider managed static hosting. Cloudflare Pages Direct Upload is one option. Prepare a local folder with the approved public HTML and assets from `website/`, with `index.html` at the root. Keep the README, private documents and Git files outside the upload. Select the intended public hostname before starting. For a custom subdomain, add the domain in Pages first, then add the DNS record with the current DNS provider if needed. See [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) and [custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/).
3. Run the repository checks and review the website locally. After the approved deployment, verify HTTPS, homepage, privacy and support links, the three language variants, narrow and wide layouts, and the social preview. Verify download links with the actual public package. Save the deployed commit and last working site folder for rollback.

#### Rent a server for a service when required

A virtual private server (VPS) is a rented Linux machine. For the later sync pilot, the maintainer can select a region, a monthly plan and a supported Linux image. Review the total charge, contract term, domain renewal and separate backup cost before ordering. Sakura's official 2 GB Linux monthly plans checked on 2026-11-18 list JPY 1,738 for Ishikari and JPY 1,958 for Tokyo. The cloud budget uses JPY 2,500 per month as a planning allowance. See [Sakura prices](https://vps.sakura.ad.jp/specification/).

If the later deployment uses one VPS, serve the public site and API from separate hostnames, such as `www.example.com` and `api.example.com`. A maintained HTTPS proxy such as Caddy can serve static files and pass API requests to a local process. Use a separate deploy account with key-based access, restrict administrative access, keep PostgreSQL private and keep secrets out of the public site and Git. Test the service with fictional records, monitor it and restore an off-server backup before a real sync pilot. See [Caddy HTTPS](https://caddyserver.com/docs/automatic-https) and the sync acceptance checks.

The current plan is local preparation only. When a deployment is selected, use one practice release to learn how files move from the repository to the public hostname. Keep a short deployment check and a tested rollback path for repeat releases.

### 2026-11-11 design update

The site now leads with local, free and simple use. The progress section separates working memory-only tasks, the planned first local release and optional import help. Screenshot and table import remain plans. AI help is optional and uses the user's own API key. Web and sync are considered only when a school connection needs them. The existing journal style, artwork, three languages and preview controls are unchanged.

Browser checks on this copy covered all three languages on the home and privacy pages, language links between pages, task completion and reset, state kept during a language change, and arrow-key tab switching. Desktop home views and a 390 px narrow view were inspected. The narrow Chinese home and Japanese privacy page had no page-wide horizontal overflow. This is a focused check, not a full browser or accessibility audit. JavaScript-disabled behavior and Home/End keyboard handling were not rechecked in this pass.

### 2026-11-12 visual simplification

The home and privacy pages share a quieter palette and more space between sections. The home page uses a 1120 px content limit; privacy text uses a 720 px reading width. The header scrolls with the page. Colored section bands, colored sample events, the stacked preview shadow and large decorative marks were removed. The illustration and small feature icons appear in grayscale through CSS; their original files are unchanged. Translations, product claims and preview behavior are unchanged.

Browser checks covered all three languages on the home page at 320, 390, 600, 601, 850, 851, 1100, 1101 and 1440 px. No page or header overflow was found. Privacy pages were checked in all three languages at 390 and 1280 px. Task completion, reset, state kept during a language change, arrow-key and Home/End tab navigation, FAQ expansion and language links were checked. The narrow Week view scrolls inside its panel. These checks do not replace a full accessibility audit. JavaScript-disabled behavior was not rechecked in a browser.

The repository, website and artwork checks passed. This update changes the concept website only; it does not release planner features.

### 2026-11-12 white page redesign

This revision replaces the earlier grayscale layout. Pure white page surfaces frame the original color illustration in the hero. The image keeps its original paper texture; it has no grayscale filter. Original artwork and exports are unchanged. The hero image loads eagerly with high priority and responsive WebP sources.

A dedicated wide preview follows the hero. Three short captions explain the views. The repeated principle strip, life section and closing pitch are merged into the remaining content. Japanese, English and Chinese hero and feature text are shorter. The data choices, current progress, FAQ and privacy page still distinguish working behavior from plans.

The structure draws on the concise product introduction on [Things](https://culturedcode.com/things/) and the image-led presentation on [Craft](https://www.craft.do/). Cadence retains its own artwork, serif headings and identity. No third-party assets or services were added.

Checks passed: repository links and scripts, website translations and markup, artwork consistency, and Git whitespace checks. Browser checks confirmed pure white backgrounds and color images. Home layouts in all three languages had no page overflow at 320, 390, 600, 850 and 1028 CSS pixels. Wide desktop layouts were also inspected. Privacy layouts passed in all three languages at 390 and 1440 pixels. Tasks, reset, state across language changes, arrow keys, Home/End, FAQ expansion and the privacy return link worked. The 390 px Week view scrolls inside its panel. A stalled browser tab was replaced to finish the checks. JavaScript-disabled behavior and other browser engines were not rechecked.

### 2026-11-12 product preview and local focus

This revision leads with a centered introduction and an interactive desktop concept. The preview uses a vertical tab list above 600 px and a horizontal tab list at smaller widths. Its orientation is exposed to assistive technology; Up/Down works in the vertical layout, with Left/Right and Home/End retained. The original color editorial image now sits below the feature explanation and loads lazily. Original artwork and exports are unchanged.

Wine remains the primary accent on a pure white page. Pale wine, sage and ochre distinguish fictional schedule blocks. Short entrance, tab and hover transitions add feedback; reduced-motion styles remove the motion. The design draws on the direct product presentation of [Todoist](https://www.todoist.com/) and [Things](https://culturedcode.com/things/) while keeping Cadence's identity. No external library, font, tracking script or animation service was added.

The three translations and privacy page reflect ADR-009. External academic systems, school login, automatic timetable retrieval, Web delivery and sync are outside the current plan. The roadmap prioritizes local tasks, personal plans, saving and recovery, followed by usability. The preview remains fictional and does not save edits. This update changes the website and documentation only, not Flutter code.

Browser checks covered the three languages at 320, 390, 600, 601, 850, 1100 and 1440 CSS pixels without page-wide horizontal overflow. Privacy pages passed at 390 and 1440 pixels in all three languages. Checks covered vertical and horizontal tab navigation, Home/End, task completion, state kept during language changes, reset, FAQ expansion and the privacy return link. Week scrolls within a 333 px panel at a 390 px viewport. The original illustration loaded in color. One closed preview tab was replaced to complete inspection.

Repository, website and artwork checks passed. JavaScript-disabled rendering and reduced-motion behavior were inspected in source, not rechecked with browser settings. Screen-reader announcements and other browser engines remain unverified. These are website checks, not product release acceptance.

### 2026-12-07 program selection note

The progress section now has one short line in all three languages. It says that Kyushu University's Robert T. Huang Entrepreneurship Center (QREC) selected Cadence for Idea Challenge 2nd in December 2026. It also says that a small study with users is planned, and that Cadence stays an independent personal project, not an official university app. The line names no grant amount, adviser or school connection. Product claims, the preview and the privacy page are unchanged. See the roadmap note for the program limits.

Repository, website and artwork checks passed. In a browser, the English line was checked at 1024 px, and the Japanese and Chinese lines at 375 px, with no page-wide horizontal overflow. Other widths, JavaScript-disabled rendering and screen readers were not rechecked.

Later the same day, a credit line was added under it. QREC's rules for selected projects require two credit sentences on every web page or social media post about the project. The wording is QREC's own, so it stays in English in all three languages. The maintainer sends the page link to the QREC office. Keep the credit while the page mentions the program.

On 2026-12-08 the QREC office asked for new wording and said the selection line can stay as it is. The credit now reads: "This project is supported by the Kyushu University Fund." and "Endorsed by the Robert T. Huang Entrepreneurship Center of Kyushu University (QREC)". The first wording, "Funded by the Kyushu University Foundation." and "Sponsored by Robert T. Huang Entrepreneurship center QREC of Kyushu University", is no longer used.

### 2026-12-08 plan update

The maintainer asked to bring the site in line with the current plan so the faculty adviser can review it. The copy now follows ADR-017 to ADR-020 in all three languages and replaces the local, Android-first description.

- The hero says the Web edition comes first, then Windows. The three short promises are: on the Web, then Windows; free and ad-free, planned; try it without an account.
- The data section explains planned guest use, sign-in to save, and export or account deletion. Each step says it is planned.
- The progress stages describe 1.0 on the Web, then Windows, and the work that comes after 1.0.
- A fifth FAQ asks whether Cadence connects to a university's systems. The answer: not in the first release; later only with that university's permission and through an official, read-only route; no school passwords; nothing applied for. The wording does not judge any university's systems.
- The privacy page now covers guest use, sign-in and saving, export and deletion, outside services and school connections, all as plans. Its date is 8 December 2026.
- The QREC line says "the planner" instead of "local planning". The credit sentences are unchanged.
- Script and style links use a new version string, `20261208-plan`, so browsers load the new copy.

The preview, layout and artwork are unchanged. The website and repository checks passed. In a browser, both pages loaded in all three languages with no empty text and no page-wide horizontal overflow at 320, 375, 600, 850, 1100 and 1440 CSS pixels. The English data section and the narrow Japanese progress section and FAQ were inspected by eye. Language switching, preview tabs, task interaction, JavaScript-disabled rendering and screen readers were not rechecked in this pass.

### 2026-12-08 copy revision

The maintainer asked to reorganize the site and make its language more natural. The facts did not change, except where the copy lagged behind ADR-022.

- All three languages were rewritten for natural reading. Each language now uses one product name and one name for the learning app. "Planned" is said once per section instead of in almost every sentence.
- The hero note now says that the features shown are planned. The three short promises no longer repeat that on their own.
- The concept section describes the three views as design intent. The status of the learning app moved out of it and into the progress section, which now also names title copying and that the app runs on Windows.
- The maintainer asked that the Web edition read as the main edition. The hero, the first short promise, the 1.0 stage and the page description now lead with the Web edition in computer and phone browsers, with Windows after it.
- Following ADR-022, the Week text names single-occurrence changes, the 1.0 stage names phone browsers, and a new FAQ answers whether Cadence works on a phone: Safari on iPhone and Chrome on Android, Add to Home Screen, no offline mode and no store phone app.
- The FAQ has an anchor, `#faq`, and a header link. Its questions run from product questions to site and data questions, then university systems. The header links follow the page order.
- The privacy page marks planned sections with "(planned)" in the heading. The note on optional AI help moved from school connections to outside services.
- The Chinese section labels now stay in English, like the Japanese ones. Six unused keys were removed: the three hero detail lines and the old closing section.
- The QREC selection line was smoothed in all three languages; its meaning is unchanged. QREC's credit sentences are unchanged.
- Japanese text avoids breaking inside phrases, and paragraphs avoid one-word last lines, in browsers that support it. The header gap is smaller below 600 px, so the language buttons fit at 320 px even with a classic scrollbar.
- The website check now compares the static HTML text with the Japanese copy. Script and style links use the version string `20261208-copy`.

Checks: the website and repository checks passed. In a Chromium browser, both pages loaded in all three languages at 320, 375, 600, 601, 850, 851, 1024, 1100, 1101 and 1440 CSS pixels with no empty text and no horizontal overflow, with FAQ answers open. The home page was inspected by eye at 1280 px in all three languages and at 375 px in Japanese, and the Chinese privacy page at 375 px. Preview tabs, the Home key, task counts for zero, one and two tasks, status messages, a language change that keeps the sample state, reset, and the language-aware privacy link worked. JavaScript-disabled rendering, screen readers and other browser engines were not checked. Other engines ignore the new line-breaking rules and wrap text as before.

### 2026-12-14 Windows edition and Web 1.1 update

The copy now follows the app's decisions of 2026-12-13 and 2026-12-14 in all three languages.

- Guest use is gone. The hero's third short plan says Japanese, English and Chinese instead of "try it without an account". The data section's three steps are sign in first, saved only when the server confirms, and export, restore or delete; its introduction says the Windows edition keeps plans on the computer.
- The progress section says Web 1.0 was finished on 12 December 2026 and lists the parts of 1.1 already built. The second stage is now "Next": the local Windows edition (one file on the computer, no sign-in, no server, no connection), first as a zip file for the developer and one family member, then the rest of 1.1 on the Web. The later stage scopes the 1.3 offline work and the 2.0 invitation rule to the Web edition. QREC's selection line and credit sentences are unchanged.
- The hero, page descriptions and the offline and data FAQ answers name the Windows edition. The old "only a learning app works" wording is gone.
- The privacy page is dated 14 December 2026. Section 02 now covers the two editions, including the Windows edition's daily backup of the latest 7 copies; sections 03 and 04 are marked in development and add restoring an export; section 05 says that opening a place in a map sends its text to Google Maps.
- Script and style links use the version string `20261214-windows`.
