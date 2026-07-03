# Explorers Y2 Roadmap — Static App Handoff

An interactive delivery & coordination roadmap for the Explorers Programme Year 2
(Jul 2026 → Aug 2027). Swim-lane timeline with phase bands, decision gates,
click-to-inspect detail drawer (RACI + dependencies), an Internal ↔ Funder view
switch, and a live **Google Sheets** data source.

This bundle is a **runnable static site** — not a "rebuild it in React" spec.
It is three files you can serve as-is, edit in VS Code, commit to GitHub, and
deploy on Netlify. No build step, no server, no database.

---

## The pipeline (does it work? yes)

```
   Google Sheet (your team edits rows)
        │  File → Publish to web → CSV
        ▼
   Published CSV URL
        │  fetched by the app in the browser at page load
        ▼
   index.html + support.js   ◄── you edit code here in VS Code
        │  git push
        ▼
   GitHub repo
        │  auto-deploy
        ▼
   Netlify  ──►  live URL (viewers open it; data comes from the Sheet)
```

Two independent edit paths, exactly as you described:
- **Content** changes → edit the Google Sheet (no deploy needed; just refresh).
- **App / design** changes → edit `index.html`, push to GitHub → Netlify redeploys.

---

## Files

| File | What it is |
|------|-----------|
| `index.html` | The whole app. Markup (the `<x-dc>` template) + logic (the `class Component` inside the `<script type="text/x-dc">` block near the bottom). This is where all design and behavior live. |
| `support.js` | The runtime that renders the component. Ship it alongside `index.html`; don't edit it. |
| `roadmap-data.csv` | Starter data — import this into a new Google Sheet so it opens pre-filled with everything currently in the app. |

> The app is authored as a "Design Component". In practice, for your purposes it
> is just a static HTML page: `index.html` loads `support.js`, which reads the
> template + logic inside `index.html` and renders it. Serving both files from
> the same folder is all that's required.

---

## Connect the Google Sheet

1. New Google Sheet → **File → Import → Upload** `roadmap-data.csv` → *Replace current sheet*.
2. **File → Share → Publish to web** → choose the tab → format **Comma-separated values (.csv)** → **Publish**. Copy the URL
   (looks like `https://docs.google.com/spreadsheets/d/e/…/pub?gid=0&single=true&output=csv`).
3. Point the app at it, using **any one** of these (checked in this order):
   - **`window.ROADMAP_SHEET_URL`** — edit the one line near the top of `index.html`:
     `<script>window.ROADMAP_SHEET_URL = "https://…output=csv";</script>`
     Best for the repo: commit it and every deploy uses that sheet.
   - **`?sheet=` URL param** — append `?sheet=<encoded CSV url>` to the site URL. Good for testing a different sheet without a redeploy.
   - Leave it empty → the app runs on the built-in fallback data baked into `index.html`.

The header shows which source is live: **"● Live from Google Sheets"**, **"● Built-in data"**, or **"● Sheet error — using built-in"**. On any fetch failure the app falls back to built-in data instead of breaking.

### Sheet columns

`Lane · Owner · Accountable · Color · Item · Type · Start · End · Status · Funder · DependsOn · Note`

- **Lane** — groups rows into a swim lane (order = first appearance). Owner/Accountable/Color are read from the first row of each lane.
- **Type** — `Bar` (a spanning task) or `Gate` (a diamond milestone; uses only **Start**).
- **Start / End** — plain month names, e.g. `Jan 2027`. Range is Jul 2026 → Aug 2027.
- **Status** — `Live` · `On track` · `At risk` · `Critical path` · `Open decision` · `Follow-on` · `Phase gate`.
- **Funder** — `Yes`/`No`; controls visibility in the Funder view.
- **DependsOn** — other items' **exact names**, comma-separated (drives dependency highlighting in the drawer).
- **Color** — optional hex; blank = auto-assigned per lane.

---

## Run locally

Serve over HTTP (not `file://`) so the fonts and the Sheet fetch behave:

```bash
cd design_handoff_explorers_roadmap
npx serve .            # or: python3 -m http.server 8080
```

Then open the printed URL. (VS Code "Live Server" works too.)

---

## Deploy on Netlify

No build command needed — it's static.

- **Publish directory:** the folder containing `index.html` (repo root, or a `/public` you copy these three files into).
- **Build command:** *(none)*
- Drag-and-drop the folder onto Netlify Drop for a one-off, or connect the GitHub repo for auto-deploy on push.

Optional `netlify.toml` if these files sit at repo root:

```toml
[build]
  publish = "."
  command = ""
```

---

## Three real-world gotchas (so you're not debugging blind)

1. **CORS on the Google CSV.** Published-to-web CSV URLs are normally fetchable
   from any origin, so this usually just works from your Netlify domain. If a
   browser ever blocks it (CORS error in the console), the fix is a thin proxy:
   a **Netlify Function** (or a Google Apps Script web app returning the CSV with
   `Access-Control-Allow-Origin: *`) that the app fetches instead. Everything
   else stays the same. This is the only part of the pipeline that *can* need a
   fallback.

2. **Google's publish cache (~minutes, not instant).** Edits to the Sheet can
   take a couple of minutes to appear in the published CSV, and the app only
   fetches on **page load** — so "edit sheet → refresh page" may need a moment.
   It is not real-time; it's near-real-time. Fine for coordination; don't expect
   sub-second updates.

3. **Ship `support.js` next to `index.html`.** The app won't render without it.
   If you restructure folders, keep the relative `./support.js` path valid (or
   update the `<script src>` in `index.html`).

---

## Where the design lives, for edits

Open `index.html`. Two regions:
- **Template** — the `<x-dc>…</x-dc>` markup: layout, inline styles, the sections
  (header, banner, timeline, key gates, funder-requirements, KU support, drawer).
- **Logic** — the `class Component extends DCLogic` inside the
  `<script type="text/x-dc" data-dc-script>` block: the roadmap data (`data()`),
  the Google-Sheet loader/parser (`loadSheet`, `parseCSV`, `buildRemoteLanes`),
  and `renderVals()` which computes everything the template renders.

Fidelity: **high-fidelity** — colors, type (Archivo / IBM Plex Sans / IBM Plex
Mono via Google Fonts), spacing and interactions are final.
