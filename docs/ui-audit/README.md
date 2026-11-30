# UrjaScan Portal — UI audit

Audit of all 11 routes of the portal, as Plant Owner, Inspector and Control Center, at mobile (390px), tablet (820px) and desktop (1440px), in light and dark. Run against `main` (1107d18) on the bundled mock data (no Supabase or Mapbox token).

| File | What it is |
|---|---|
| [`UI_AUDIT.md`](./UI_AUDIT.md) | The report: 35 findings (5 Critical, 12 High, 17 Medium, 1 Low), fixes, limits |
| [`findings.json`](./findings.json) | The same findings as data (id, severity, category, evidence, fix) |
| [`screens-index.json`](./screens-index.json) | Index of the 138 full-page captures: portal, page, route, device, theme, size, caveats |

## Where the images live
Not in this repo (35 MB of PNGs). They are placed in the Figma file
https://www.figma.com/design/U2WM5COjHyCzis19G3PBqS/Vymanik-UI, one page per portal and one section per screen
(Mobile | Tablet | Desktop across, Light above Dark). Screenshot filenames follow
`<role>__<page>__<device>__<theme>.png` (role: `client` = Plant Owner, `team` = Inspector, `admin` = Control Center).

## Capture notes
- The Anomalies list renders all 5,194 rows (about 318,000px tall). Its captures keep the first 50 rows only.
- At 820px the header overflows, so tablet captures can be wider than 820px (finding B11).
- Map captures show the no-token state.
- Demo logins are intentionally not stored here.
