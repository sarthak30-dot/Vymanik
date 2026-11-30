# UrjaScan Portal — UI Audit

Audit of all 11 routes at 1440px and 390px against `main` (1107d18). Evidence: live screenshots of the app running on its bundled mock data, plus a static scan of `src/`. The annotated screens live in the Figma file *Vymanik UI*.

## Summary

| Severity | Count |
|---|---|
| Critical | 5 |
| High | 12 |
| Medium | 17 |
| Low | 1 |
| **Total** | **35** |

## Fix these first

1. **A02 — Anomalies renders all 5,194 rows, twice.** Paginate (50/page) or virtualise; render one layout per breakpoint; keep filters/sort server-side.
2. **A01 — Anomalies table and toolbar are clipped at 1440px.** Give the scroll wrapper width:100% / min-w-0, make the first and last columns sticky, and test at 1280, 1440 and 1920.
3. **A03 — The same plant shows different numbers on different screens.** One data source per metric; label every % with its denominator ("of panels" vs "of defects"); reconcile the mock fixtures.
4. **A05 — Secondary text and the ochre action colour fail WCAG AA.** Set --muted-foreground to #6B6B6B (5.33:1). Use #A26B11 (4.52:1 with white) for ochre text and the default button fill; keep #B97A13 for non-text accents.
5. **A04 — Status pills on Control Center are nearly invisible.** Use solid pill fills or text at ≥4.5:1; add a leading status dot.

## Findings

### Critical

**A01 · Anomalies table and toolbar are clipped at 1440px** _(Layout)_  
Toolbar and table are cut at ~1017px: the sort control shows as "ort", headers read "DELTA" / "CTIONS", and ΔT values truncate ("203.("). A gap separates the clipped middle from the right-hand column.  
*Fix:* Give the scroll wrapper width:100% / min-w-0, make the first and last columns sticky, and test at 1280, 1440 and 1920.

**A02 · Anomalies renders all 5,194 rows, twice** _(Performance)_  
No pagination or virtualisation: the page is 318,305px tall. rows.map renders the desktop table (anomalies/index.tsx:469) and the mobile card list (:528) in the same DOM.  
*Fix:* Paginate (50/page) or virtualise; render one layout per breakpoint; keep filters/sort server-side.

**A03 · The same plant shows different numbers on different screens** _(Data trust)_  
Dashboard/Services: 41,730 panels, 3,490 critical. Reports: 10,790 panels scanned, 781/274/194. Last inspection is 08 Apr 2026 on Dashboard but 31 Mar 2026 on Services/Reports. Dashboard cards show 8.4% / 1.6% / 75.3% (share of panels) beside a donut of 67.2% / 13.0% / 19.8% (share of defects).  
*Fix:* One data source per metric; label every % with its denominator ("of panels" vs "of defects"); reconcile the mock fixtures.

**A04 · Status pills on Control Center are nearly invisible** _(Accessibility)_  
"On Mission" and "Under Review" render as pale text on a pale tint (visually under 2:1, estimated). They carry the only status signal in their rows.  
*Fix:* Use solid pill fills or text at ≥4.5:1; add a leading status dot.

**A05 · Secondary text and the ochre action colour fail WCAG AA** _(Accessibility)_  
--muted-foreground is #9E9E9E: 2.68:1 on white and 2.46:1 on grey-50 (needs 4.5:1). It styles descriptions, labels, table headers, axis ticks and the footer on every screen. The ochre accent resolves to #B97A13: 3.59:1 as link/text on white, and 3.50:1 for the white label on the default ochre button.  
*Fix:* Set --muted-foreground to #6B6B6B (5.33:1). Use #A26B11 (4.52:1 with white) for ochre text and the default button fill; keep #B97A13 for non-text accents.

### High

**B01 · Bar charts reuse severity colours as decoration** _(Colour)_  
Block-wise and Defect-wise charts colour bars red, orange, yellow, green, cyan, purple and blue. Red/orange/yellow mean Critical/Medium/Normal everywhere else, so a red bar reads as "critical" when it is just a block.  
*Fix:* Use one neutral colour for category bars, or stack by severity using the severity tokens.

**B02 · "Normal" is three different colours** _(Colour)_  
Olive text/stripe on dashboard cards (#847700), green in the donut and bars, yellow (#FFE600) on the map legend. Health scores of 90%+ are also olive.  
*Fix:* Pick one hue per severity and use it in chart, map, table and card; reserve green for Resolved.

**B03 · Inspection History plots one point on empty axes** _(Charts)_  
A 1,200px-wide chart with three dots at a single date (31 March) and an empty 0-800 grid.  
*Fix:* With <2 inspections show a stat summary and a "next inspection" prompt instead of a chart.

**B04 · Guided tour opens automatically over the dashboard** _(Onboarding)_  
A modal tour with a dimmed backdrop appears on first load, covering the health gauge and, on mobile, the hero card. The first screen a client sees is a blocked one.  
*Fix:* Offer the tour as a dismissible banner or a "Take the tour" button (already exists); never auto-dim.

**B05 · Map degrades to a blank canvas; mobile controls collide** _(Map)_  
Without a Mapbox token the canvas is empty apart from an error banner. At 390px the legend is clipped at the right edge and overlapped by the elevation/pitch panel, which takes ~40% of the viewport.  
*Fix:* Provide a non-Mapbox fallback (flat grid of panels); collapse camera controls into a single button on mobile; keep the legend inside the safe area.

**B06 · Control Center header collapses on mobile** _(Responsive)_  
"Plant Fleet — 1 Sites · 41,730 Panels" is squeezed into a ~60px column by three action buttons; "Add Plant" is clipped at the screen edge. The Client Accounts description runs under its button.  
*Fix:* Stack the header: title and description first, actions in a wrapping row below at <640px.

**B07 · Infrastructure jargon in the client-facing Inspector Portal** _(Content)_  
"Storage — Cloudflare R2", "Database — Cloudflare D1", "Compute — Fly.io (8 vCPU / 32 GB)" and "logins are managed in Supabase Auth". The Supabase line also contradicts the Cloudflare D1 card.  
*Fix:* Remove vendor names and specs from product UI; show plain stage names and a progress state.

**B08 · Compare Two Inspections compares an inspection with itself** _(Flows)_  
With one inspection on record, From and To both default to 31 March 2026 and Compare is enabled.  
*Fix:* Disable Compare (with a hint) until two distinct inspections exist.

**B09 · Native selects and a US-format date input** _(Components)_  
Map filters, Reports compare, and the Inspector forms use OS-native <select> elements, unlike the styled plant picker and block filter. The date input shows mm/dd/yyyy for an Indian audience.  
*Fix:* Use the shadcn Select and a date picker that formats as DD MMM YYYY.

**B10 · 141 uses of 9-11px text** _(Typography)_  
text-[11px] ×75, text-[10px] ×61, text-[9px] ×5. Includes mobile bottom-nav labels, severity chips and axis ticks, most in the low-contrast grey.  
*Fix:* Set a 12px floor; give tokens (text-2xs = 12px) instead of arbitrary values.

**B11 · Header overflows at tablet width (820px): every page scrolls sideways** _(Responsive)_  
At 820px the header (plant picker, five nav links, EN | हि toggle, theme, bell, avatar) needs ~1,067px (992-1,067px depending on role). The page body stays 820px wide, so the layout scrolls horizontally on 12 distinct pages (38 of 46 tablet captures, light and dark). The language toggle wraps onto two lines. No overflow at 390px or 1440px.  
*Fix:* Switch to the mobile nav below ~1024px (or collapse the nav into a menu); let the plant picker shrink; keep the language toggle on one line.

**B12 · Severity text colours fail AA in dark mode** _(Accessibility)_  
--critical/--medium/--normal/--resolved have no .dark override (styles.css notes this). On the dark card (#0C121A) they measure 4.15:1, 4.15:1, 4.14:1 and 4.13:1, under the 4.5:1 minimum, in tables, badges and chart text.  
*Fix:* Add .dark overrides that use the vivid shades for text (>=5.4:1 on the dark card), or lighten the text shades in dark mode.

### Medium

**C01 · Number formats vary** _(Consistency)_  
3,490 vs 3490 (Control Center), 1249 (Services), "5194 anomalies", health "90" without a % on Control Center but "90%" elsewhere.  
*Fix:* One formatter (Intl.NumberFormat en-IN) and a unit-aware Metric component.

**C02 · Severity codes and abbreviations are unexplained** _(Content)_  
COA1/COA2/COA3 appear without a key; Defect-wise shows "2631C / 516M / 411N" while Block-wise shows "657 Crit / 82 Med".  
*Fix:* One SeverityChip with full words ("Critical") and a legend; reveal the COA code as secondary text.

**C03 · Table header styling is inconsistent** _(Consistency)_  
Block-wise sortable headers are sentence-case ("Block", "Defects", "Health Score") next to uppercase tracked headers ("SEVERITY BREAKDOWN", "ACTION").  
*Fix:* Single TableHead style; mark sortable columns with an icon and aria-sort.

**C04 · Anomalies rows repeat and over-precise data** _(Density)_  
Block appears in its own column and again in Layout Location. Map location shows 7-decimal lat/long in blue link style; Defect Type wraps to two lines.  
*Fix:* Drop the duplicate column, show 5 decimals or a map-pin action, widen Defect Type.

**C05 · Block-wise chart order is arbitrary** _(Charts)_  
Bars run B17, B6, B9, B16, B12, B122… while the table below is sorted by defect count.  
*Fix:* Sort the chart the same way as the table (or by block number) and say which.

**C06 · Placeholder and option text overflow** _(Forms)_  
Panel ID placeholder is cut mid-sentence ("…ask an admin t"). Plant option reads "Blocks 06-122 Solar Plant — —" when client is empty. Admin shows "— · Rajasthan".  
*Fix:* Move helper copy below the field; skip empty segments instead of printing em dashes.

**C07 · Pipeline widget is misaligned and hover-only** _(Components)_  
The "Ready" tile is taller than the other five stages; arrows sit below the tiles; details are "hover a stage", which does nothing on touch.  
*Fix:* Use a stepper with equal tiles and tap-to-expand details.

**C08 · Action colour does not match action meaning** _(Colour)_  
"Flag Anomaly — Add to Plant Dashboard" is a full destructive-red button, and Sign Out is the heaviest black button on Settings.  
*Fix:* Primary submit uses the brand action colour; Sign Out becomes a secondary/outline button.

**C09 · Settings: identical "Edit" links, thin content** _(Accessibility)_  
Three links named "Edit" give screen readers no context; Language duplicates the header EN | हि toggle; Account shows the plant, not the person's name or email.  
*Fix:* aria-label="Edit language" etc.; show name/email; consolidate language control.

**C10 · Header: truncated plant name, tiny language toggle** _(Navigation)_  
Plant picker reads "Blocks 06-122 Solar P… — 21.9 MW"; the EN | हि toggle is ~11px with a thin divider and a small tap target.  
*Fix:* Let the picker grow or tooltip the full name; make the toggle a 44px segmented control.

**C11 · Control Center tables wrap labels** _(Layout)_  
"Edit Role" breaks onto two lines, "Last Active" header wraps, and health shows a bare "90".  
*Fix:* whitespace-nowrap on buttons and headers; show units.

**C12 · Login: hero crowds the form on mobile; hint is a placeholder** _(Forms)_  
At 390px the dark hero occupies ~40% of the screen before the form; the tagline crowds the paragraph. "Minimum 6 characters" is a placeholder, so it disappears while typing.  
*Fix:* Collapse the hero to a logo bar on mobile; render password rules as helper text.

**C13 · Services grid leaves an orphan cell** _(Layout)_  
Five additional-service cards in a 3-column grid leave an empty slot; "0 in progress" is styled amber like a warning.  
*Fix:* Use 2- or 3-up that divides evenly, or a featured card in the empty cell; reserve amber for real warnings.

**C14 · Hindi toggle is offered on pages that do not translate** _(i18n)_  
Only 3 screens use the i18n hook and 26 inline lang === "en" ternaries remain, so most pages are probably English-only (found in code; not tested in the browser).  
*Fix:* Move strings to the dictionary or hide the toggle where unsupported.

**C15 · Report form: prefilled editable fields and unmarked blanks** _(Forms)_  
"Customer Name" is prefilled with the plant name; Type/Make/Rating, Modules in Series and Plant COD are blank with no required/optional marker.  
*Fix:* Group into required vs optional, show completeness, prefill from the plant record.

**C16 · Mobile Anomalies: severity donut not visible** _(Charts)_  
At 390px the Severity Breakdown card shows the legend but a blank area where the donut should be (visible on the mobile dashboard, so likely a sizing issue here). Verify.  
*Fix:* Give the chart an explicit aspect ratio / min-height.

**C17 · 49 hardcoded hex colours in components** _(Tokens)_  
49 hex literals in .tsx files bypass the token system and the dark palette.  
*Fix:* Replace with severity/brand tokens; add a lint rule.

### Low

**L01 · Footer repeated on every screen, low contrast** _(Polish)_  
Footer legal + contact text in #9E9E9E at 11-12px, and it shows even on short pages such as Settings.  
*Fix:* Darken to the new muted token; hide or compact on app screens.

## Limits

Run on mock data with no Supabase or Mapbox token, so the map shows its no-token state and live API behaviour was not tested. Pill contrast is estimated visually. Keyboard and screen-reader behaviour were judged from code, not tested with assistive tech. Hindi was not exercised in the browser.
