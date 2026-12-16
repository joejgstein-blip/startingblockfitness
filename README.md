# Starting Block Fitness

Production website for [startingblockfitness.com](https://startingblockfitness.com).

Static site — no build step, no framework. Deployed on Vercel from this repo.

## Files

- `index.html` — homepage: services, how testing works, who it's for, about, FAQ, contact
- `styles.css` — all styling, responsive
- `script.js` — mobile nav toggle only
- Logo — the SBF monogram with barbell (Dec 2026; replaced the old circular badge, `sbf_logo.webp`, which stays in the repo unused). Joe supplied it white-on-black; the red is corrected to `#d21929`. Variants are embedded as data-URI WebP so no binary files need pushing: black-letter monogram in the header and footer (white background), monogram on black as the favicon. The homepage hero lockup was removed 2026-12-15; instead the monogram sits as a faint fixed watermark (5.5% opacity) behind the homepage's white sections. Do not replace it with a redrawn or AI-generated mark.
- `admin.html` + `admin.css` + `admin.js` — admin-only force-plate report viewer (see below)
- `book.html` — booking form. Sends directly to `startingblockfitness@gmail.com` via FormSubmit (https://formsubmit.co) — a free form backend, no account: the form POSTs to FormSubmit, which emails the submission and redirects back to `book.html?sent=1`, where a success panel shows. Fields: name + email required, the rest optional. Kept deliberately short (per Kevin/Block's feedback 2026-11-28): who it's for (Myself / My Child / My Team / My School / Community-Retirement Home / Other), service (Personal Training / Force Plate testing / Consultation — 3 options only), and "When would you like to start?" (free-text field with examples in the placeholder — the Today/Tomorrow/Next Monday dropdown was tried and dropped 2026-11-28). `_replyto` is set from the visitor's email so replies go to them. Spam: honeypot field + `_captcha=false` (no challenge page). One-time setup: the first submission triggers an activation email to `startingblockfitness@gmail.com` — someone with access to that inbox must click the activation link once, or submissions will not deliver. If FormSubmit ever stops working, the fallback is the mailto link on the page.
- `testimonials.html` — all 7 testimonials from the "Testimonial Sheet" Google Doc (2 Parents, 5 Athletes), quoted verbatim with names as given. The homepage has a shorter section with 3 excerpts (Hampton, Charlotte N., Jamiy B.) linking to the full page. The trainer's name is Kevin (per the doc).
- `how-it-works.html` — the How it works page (added 2026-11-30; the section was removed from the homepage and the nav now points here). Same three steps as the old section, plus a "Measure your power." section on Vald ForceDecks (what they measure, 20+ movements, validated against lab plates, 850+ elite teams), with a VALD photo (athlete mid-jump above the plates, ForceDecks app on a tablet; VALD's own marketing image from valdperformance.com/products/forcedecks, embedded as data-URI WebP, captioned "Image: VALD") and a "What a report looks like" section with two anonymized demo visuals pulled from the admin viewer with sample data (Demo A–E): the Relative Power report table and the trend-over-time chart, embedded as data-URI WebP so no binary files need pushing. The Force-plate testing accordion on the homepage links here ("Learn more about how it works").
- `STYLEGUIDE.md` — voice and copy rules for the site (plain and direct, no em dashes, no "not this, that", no corny fragment pairs). Voice source is the SBF pitch doc, tab 2.

## Brand / palette

Colours come from the logo — nothing else:

- Black `#000000` — headings, hero and CTA backgrounds, team-average chart lines
- White `#FFFFFF` — page background, text on black
- Red `#d21929` — brand accent: logo, links, eyebrows, rules, testimonial quote borders, admin buttons, focus states. Hover shade `#ad1421`. Never a large red field.
- Teal `#107a68` — Book a Meeting buttons only (Joe, 2026-12-15; a wider teal accent was tried and reverted the same day). Hover shade `#0e6858`.
- Warm neutrals — body text `#1c1c1c`, secondary text `#5c5c5c`, hairlines `#e5e5e5`, alt-section background `#f6f5f3`
- Radius `8px`; flat cards with thin borders, no heavy shadows, no gradients
- Type: headings and logo wordmark in Barlow Condensed (Google Fonts, weights 600/700, fallback Arial Narrow), body in system sans. Headings are larger than usual to suit the condensed face.

Design notes (to keep the site from reading as AI-generated): the palette
and logo come from the real brand, not defaults; copy sticks to specifics
already on the site (Est. 2022, NFL / college / elite high schools,
48-hour reports) with no superlatives like “unlock your potential”;
sections are not all the same weight — the hero and final CTA are black,
services are plain cards, and the trust row is a plain divided list, not
pill badges; chart team colours stay distinguishable (red, blue, amber,
grey, green, brown, slate, orange) and are data colours, not brand colours.

## Deploy

Vercel project linked to this GitHub repo. Pushes to `main` auto-deploy to production.

Custom domain: `startingblockfitness.com` (added in Vercel → Project → Settings → Domains, with DNS pointed to Vercel).

## Admin report viewer (`/admin.html`)

Client-side only: an admin uploads a Vald ForceDecks CSV, then sees a
formatted table in the browser with filters for testing-date window,
exercise, and athletes (multi-select). Export to PDF is via the print
stylesheet + `window.print()` — choose “Save as PDF” in the print dialog.
No spreadsheet is generated and no file leaves the browser.

- **Athlete roster (optional but recommended):** upload the Vald athlete
  roster CSV in the “Athlete roster” section. It adds Org (Category 1)
  and Team (Group 1) filters — team options narrow to the selected org —
  and roster athletes with no tests in the selected window show as DNT
  (toggle “Show athletes with no tests (DNT)”, on by default once a
  roster is loaded). **Refresh roster** re-opens the file picker to
  upload a newer export; it replaces the roster in the browser session
  and repopulates all filters. The roster is in-memory only: it is never
  sent to a server, never saved on the site, and must be re-uploaded each
  time the page is opened.
- **Privacy:** only given-name, family-name, Category 1 and Group 1 are
  read from the roster. Date of birth, email, vald-id, weight/height and
  all other roster columns are never read or stored, and the roster CSV
  must never be committed to the repo. The sample data uses de-identified
  Demo A–E athletes only.
- **Team averages:** the header Team Avg always reflects the currently
  filtered set (dates + exercise + org/team + selected athletes) and says
  so in its label. “Show team average row” (on by default) adds a Team
  Avg row at the bottom of the table — mean per date column plus the
  overall personal-average mean. “Show one average row per team” adds a
  separate average row per roster team in the filtered org (one row when
  a single team is selected). Averages count only athletes with a value
  on that date; DNT is never counted as zero. Average rows are included
  in the PDF/print output.
- **Analytics view:** a Table | Analytics toggle above the report. Both
  views use the same uploaded test CSV + roster + current filters.
  Analytics has four inline-SVG charts (no chart library, no CDN):
  (1) trend over time — team average per test date, with up to 5
  selected athletes overlaid; (2) athlete vs team — each athlete’s
  personal average against the team average, with the difference shown;
  (3) distribution / ranking — athletes ranked by personal average with
  the team average marked as a dashed reference line; (4) suggested
  scatterplots — one point per athlete (personal average for each
  metric over the selected dates), coloured by team with a legend and
  dashed team-average reference lines on both axes. A “Suggested plot”
  dropdown offers Jump Height vs Relative Power, Explosiveness (RSI)
  vs Jump Height, Asymmetry vs Relative Power, Countermovement Depth
  vs Jump Height, and Relative Power vs Bodyweight; custom X and Y
  pickers allow any two available metrics (the four report exercises
  plus Countermovement Depth, Bodyweight, Eccentric Peak Velocity and
  Imp-Mom Jump Height). Athletes missing either metric are excluded —
  never plotted as zero. Every chart is labelled with the exercise,
  dates and what “team” means (filtered org/team). Export to PDF prints
  whichever view is active.

- **Passcode:** set in `ADMIN_PASSCODE` in `admin.js` (value not recorded
  here). If it is ever reset to the placeholder `SET-YOUR-PASSCODE-HERE`,
  the gate shows a setup warning and will not unlock.
- **Security:** this is a client-side gate on a static site — obscured,
  not secured. Anyone who can read `admin.js` can read the passcode.
  Real per-admin auth needs a server (Vercel serverless + Google OAuth
  allowlist, per the investigation plan).
- **Exercises:** Relative Power, Explosiveness, Jump Height (in) and
  Asymmetry are available. Squat to Jump Transition and Peak Force are
  shown as unavailable — the ForceDecks export has no matching columns,
  so no values are invented.
- **Sample data:** the “Load sample September data” button uses 5
  de-identified demo athletes (values from the September export, names
  removed). The full athlete CSV is never bundled with the site.
- **Known open questions:** asymmetry sign convention (“L” read as
  negative), Jump Height Flight Time vs Imp-Mom, duplicate-trial
  averaging (currently averaged). Roster/DNT handling is now implemented
  via the roster upload; Category 2 / Group 2 are almost entirely blank
  in the 9/30 export and are not used, and the test export itself has no
  group column, so the roster is the only source of org/team.

## Content still to confirm

- Trainer name / bio photo
- Location / service area
- Contact email — `startingblockfitness@gmail.com` (confirmed 2026-11-28)
- Pricing / session lengths for testing and training
- Booking link, if a scheduler is added later
