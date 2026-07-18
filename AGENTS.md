# AGENTS.md

## Project overview

A single-page "recon console" style dashboard, visually cloned from a reference
site's dark hacker-console aesthetic. It is a design demo: all search/results
data is synthetic and generated client-side; there is no database.
Authentication goes through Netlify Identity (real login/signup/logout, no
email-confirmation gate). A single serverless function runs a Web Application
Firewall (WAF) over search queries.

## Tech stack

- TanStack Start (React 19, TanStack Router v1)
- Vite 7
- Tailwind CSS 4 (used only for a couple of layout utilities; the console theme
  itself lives in a dedicated stylesheet)
- lucide-react for icons
- Netlify Identity for authentication
- Netlify Functions for the single `/api/execute-query` WAF endpoint

## Key files

- `src/routes/__root.tsx` — HTML shell, Google Fonts (Inter + JetBrains Mono),
  page title
- `src/routes/index.tsx` — the entire console: sidebar nav (3 views), hero,
  search form with type filters, mock results list, auth modal, pricing modal,
  toast, mouse-tracked spotlight effect
- `src/styles.css` — the console design system: CSS custom properties for
  colors, background orbs/grid/noise layers, sidebar, forms, result cards,
  modals, pricing cards
- `netlify/functions/api.mts` — `/api/execute-query` serverless endpoint:
  authenticates the request via Netlify Identity, then applies the WAF rule set
  over the submitted query (no database, no credit accounting)

## Conventions / non-obvious decisions

- All "search" results (`buildDemoResults` in `index.tsx`) are deterministic,
  synthetic placeholders — not real breach/leak data and not fetched from any
  service. Keep it that way; do not wire this up to a real data-broker or
  credential-lookup API.
- The visual design intentionally mirrors CSS custom properties named after the
  reference site (`--accent`, `--bg-elev`, etc.) to keep the color system easy
  to tweak globally.
- Scrollbars are hidden globally (`::-webkit-scrollbar { display: none }`) to
  match the reference site's chrome-less look — content still scrolls, it's a
  cosmetic choice.
- There is no database and no persistent state. The only server-side logic is
  `netlify/functions/api.mts`, which authenticates via Netlify Identity and runs
  the WAF rules; it stores nothing. Email verification was intentionally removed
  — login/signup grant access immediately, so do not re-introduce a confirmation
  gate without a deliberate reason.
