# cosmocrew-web

Public site for the **CosmoCrew** apps brand (SliceFocus, LexiPower, With
Handlebars), served from **cosmocrew.dev**, plus the org-gated metrics
dashboard. Astro static site on GitHub Pages. See README.md for the stack and
domain configuration, and `adr/` for the site-level decisions behind them.

CosmoCrew is a brand of Luvita Teknoloji Ltd. Şti. — the company, and the sole
copyright holder for everything here.

## Hard rules

- **The Luvita attribution line is mandatory.** The footer
  (`apps/web/src/components/Footer.astro`) must read
  `© {year} CosmoCrew — a brand of Luvita Teknoloji Ltd. Şti.`, with
  `Luvita Teknoloji Ltd. Şti.` as the **link text** and `https://luvita.tr/` as
  the target. Never remove it, never reduce it to a bare `luvita.tr` link
  sitting next to the sentence, and never route the attribution through another
  site — a reviewer who goes no further than the page they land on must still
  learn who owns the software. This is the defect that cost a vendor
  application; see `AnunnakiCosmoCrew/luvita-docs` ADR 0001, which carries the
  exact strings. Do not re-derive the wording.
- **Short form of the company name only.** `Luvita Teknoloji Ltd. Şti.`, never
  the full registered trade name — it contains "Enerji", and spreading it
  across software surfaces undoes the software-only positioning that
  `luvita-web/adr/0003` protects. The full name belongs in legal-identity
  blocks on luvita.tr.
- **The Luvita icon sits beside the company name in that line**, as the
  brand rules ask (`luvita-docs/brand/README.md`; founder, 2026-11-17). It is
  drawn by CSS on the link (`.luvita::before` in `Footer.astro`, from
  `apps/web/src/assets/brand/luvita-icon-small.svg`), so the sentence in the
  HTML stays exactly as above. One colour, the link's text colour; never the
  lamp accent, never redrawn, never under 16 px.
- **`© CosmoCrew` leads; it is never replaced by `© Luvita`.** CosmoCrew is a
  deliberate consumer brand with its own indie, ambitious voice. The
  attribution clause is appended to it, and the site is not rebranded. Do not
  list Luvita's non-CosmoCrew products (Umay, Luvi Engine, Pelerin) here —
  that is luvita.tr's job, and Pelerin is in stealth.
- **Never hand-write internal links as `/path`.** Build them with `withBase()`
  from `apps/web/src/lib/url.ts` so the site keeps working if the base path
  changes again (README.md, "Linking rule"). External links are written as-is
  with `rel="noopener noreferrer" target="_blank"`.
- **No private data or authentication in the public site** (`adr/0002`). The
  metrics dashboard is separately gated (`adr/0003`, `adr/0005`).

## Production does not depend on a local machine

The founder's rule for every Luvita repository (2026-12-12): production is as independent of any
local environment as it can be. It is the Twelve-Factor App approach (all twelve factors, listed
at the end of this section) plus infrastructure as code.

Apply each point where it fits this repository. A static site, a library or an app that runs on
the user's own device has no live server, but its build and release still come from CI. Where a
point clashes with an older rule in this file, this section states the goal and the older rule
states today's setup: work towards the goal and don't break today's setup.

- Nothing that runs live needs the founder's Mac, an agent's workspace, or a file that only one
  machine holds.
- Build, test and deploy from the repository through CI (GitHub Actions). A deploy by hand from a
  laptop is the emergency path only, and each use is written down in the release's issue.
- Build once (a container image, or the stack's own artifact) and run that same build in every
  environment. Environments differ only in settings, never in code paths.
- Settings and secrets come from the environment and the hosting platform's secret store (Azure
  Key Vault on Azure, Secret Manager on Google Cloud, the platform's own secrets elsewhere), never
  from a file on one machine. Nothing secret is committed or logged.
- Cloud resources are created and changed from code kept in the repository (Bicep, Terraform or a
  script that is safe to run twice), not by hand in the portal. A step that still has to be done by
  hand is written down in the repository.
- Local development stays easy and is a copy of production for development, never a part of it.
- Where this repository still needs the founder's Mac today (a scheduled job, a token, a deploy by
  hand), that is a known gap, not the model: keep it working, add nothing new that needs it, and
  move it to CI when work touches it.
- A pull request that adds a step only one machine can do (a deploy or release by hand, a setting
  or secret in a local file, a path on one machine, a scheduled job on the Mac) says why in its
  body. The review treats a missing reason as a finding.

How the public site deploys is in README.md, "Deployment". The metrics API Worker is still deployed
by hand (`npm run deploy:api`), with its secrets set by `wrangler secret put`: that is a known gap
under the point above.

### The twelve factors here

All twelve Twelve-Factor rules, one line each for this repository. Where a line above already
says it, the list points there. This monorepo holds three deployables: the public site
(`apps/web`, GitHub Pages), the metrics dashboard (`apps/metrics`, Cloudflare Pages) and the
metrics API (`services/metrics-api`, a Cloudflare Worker).

1. **Codebase:** this repository is the one codebase of the three; each is deployed separately
   (factor 5), and shared code lives in `packages/`. Code from another repository is moved here or
   published as a package, never copied by hand.
2. **Dependencies:** every dependency is declared in the workspace `package.json` files and pinned
   by the root `package-lock.json` (`npm ci`). `.nvmrc` pins Node for `ci.yml` and a local run;
   `deploy.yml` sets Node 24 directly, so keep the two in step. Nothing is assumed from the Mac.
3. **Config:** the public site needs no secrets; the Worker reads its settings from `wrangler.toml`
   `[vars]` and its credentials from Worker secrets, never from a file on one machine (above).
4. **Backing services:** the target is that the Worker's KV store (`METRICS_KV`) and Cloudflare
   Access are attached through bindings and settings. Today the KV namespace id and `POLICY_AUD` in
   `wrangler.toml` are committed placeholders (README, phase 2), so a swap is an edit to that file,
   and the App Store Connect and Firebase sources (phase 3) are not in code yet.
5. **Build, release, run:** `deploy.yml` builds `apps/web/dist` once on `main` and publishes that
   exact artifact (above). The Worker is still deployed by hand with `npm run deploy:api`: a known
   gap (above). No workflow builds or deploys the dashboard (`npm run build:metrics`) to Cloudflare
   Pages yet (README, phase 2): also a known gap.
6. **Processes:** the Worker keeps nothing between requests; the metrics aggregate lives in KV. The
   public site is static files with no state.
7. **Port binding:** not a server here: GitHub Pages, Cloudflare Pages and the Workers runtime
   serve the code; `npm run dev` and `npm run preview` bind a port only for a local look.
8. **Concurrency:** more load is carried by GitHub Pages and Cloudflare's edge, not a bigger
   process.
9. **Disposability:** a Worker invocation starts fast and holds nothing that a restart could lose;
   any site deploy can be replaced by the next build of `main`.
10. **Dev/prod parity:** CI and the deploy both run `npm ci` and `npm run build:web`; CI and a
    local run read Node from `.nvmrc`, while the deploy sets Node 24 directly (factor 2). The
    dashboard reads sample data today (`adr/0005`).
11. **Logs:** the Worker writes events to the console for Cloudflare to collect, with no secret or
    Access token in a line; the static sites write no logs.
12. **Admin processes:** one-off and repeated tasks (the daily rebuild, the weekly link check,
    the Worker's scheduled pull into KV from phase 3) run from this repository's code through CI or
    the platform, never by hand from a laptop against production.

## Design brief

The live public site follows [`DESIGN.md`](DESIGN.md) ("round 2", `adr/0009`,
which supersedes `adr/0007`). Read it before any visible change; the hard rules
above win over it.

For any visible UI change, use the `frontend-design` skill
(`.claude/skills/frontend-design/`) within these constraints.

- **Character:** a good library, somewhere in space: quiet, warm, unhurried.
  The library is a feeling, never a picture; space is the setting, not the
  subject. Nothing moves by itself, nothing asks for attention twice.
- **Colour:** one warm "lamp" accent (`--c-lamp`, also `--c-accent`) on a
  deep blue-grey (dark) or cool light grey (light). Light by default, dark
  through `prefers-color-scheme`; both are designed as equals and both stay AA.
  The values live in the web-only theme file `apps/web/src/styles/theme.css`,
  with measured contrast in its header. The lamp appears on link underlines,
  hover and focus only. No gradients, no glow, no starfield, no second accent.
  Literal hex belongs only in `theme.css` and `<meta name="theme-color">`.
- **Shared tokens:** `packages/design/tokens.css` is shared with `apps/metrics`;
  keep it theme-neutral and untouched by public-site work. `theme.css`
  overrides its colour names for `apps/web` only. Scale tokens (`--fs-*`,
  `--sp-*`, `--radius*`, `--maxw*`) still come from it.
- **Fonts:** self-hosted only (`adr/0009`). Hanken Grotesk (text) and IBM Plex
  Mono (state lines only, never running text), WOFF2 in
  `apps/web/src/assets/fonts/` with their OFL licences; `@font-face` rules and
  the family tokens (`--font-text`, `--font-code`) in
  `apps/web/src/styles/fonts.css`. The typeface is still open: change it there.
  No font CDN, no request to another host.
- **Home page:** header, the line and sentence, three app panels (icon, state
  line, sentence, a real screen cropped square, one text link), fair terms
  (hidden, with its header link, until a row is confirmed),
  contact, footer. At 1280 x 720 all three panels are visible. Copy that is a
  promise lives in `apps/web/src/lib/home-copy.ts` and ships only once the
  founder confirms it.
- **State line:** `<state> · <platforms> · improved <month year>`, built by
  `apps/web/src/lib/state-line.ts` from each product's `releasedOn`; a date
  older than 120 days is hidden. "Today" comes from `siteToday()` only
  (`SITE_TODAY=YYYY-MM-DD` fixes it); tests run in the web workspace's `check`.
- **App pictures:** real screens only, stored in this repository, with alt
  text that says what the screen shows; no device frames, no stock or
  generated pictures. The app's own icon is its mark.
- **CosmoCrew mark:** the raven in flight, "Glide" (founder, 2026-11-17). Its
  drawings, colours and rules live in `luvita-docs/brand/README.md`; read that
  first. The bird flies to the right: never mirror, rotate, outline, redraw or
  animate it, and give it no second colour.
  - In the header it sits beside the name (`Nav.astro`), filled with `--c-ink`
    and the eye with `--c-lamp`. It is never shown without the name on a page.
  - `apps/web/public/favicon.svg` and `apps/metrics/public/favicon.svg` are
    the brand's small drawing, copied unchanged.
  - `favicon-96.png`, `apple-touch-icon.png`, `icon-192.png` and
    `icon-512.png` are the brand's lamp tile, made with
    `rsvg-convert -w N -h N cosmocrew-mark-tile.svg`; `site.webmanifest`
    lists the last two.
  - `public/og.png` is the mark and the name on the light ground, rendered
    from `apps/web/src/assets/brand/og-card.html` (the command is in that
    file). A sentence added to it is copy and needs a founder look.
- **No script:** no theme switch; the only `<script>` is JSON-LD data.
- Styling is hand-written CSS; no UI framework.
- **Hard rules still apply:** the footer attribution, `withBase()` links, no
  private data. A UI change must not touch them.

## Brand and copy

Before writing or changing any copy, read
`project-templates/brand/BRAND.md` live from
<https://github.com/AnunnakiCosmoCrew/project-templates/blob/main/brand/BRAND.md>.
This file and `brand-rules.json` win on anything they cover; the
`brand-check` run is the enforced floor.

## Cloud preview notes

The `preview-check` skill (`.claude/skills/preview-check/`) runs after a visible
UI change. Start the server yourself in the background; `npm run dev` may be
refused in auto mode, so build and serve the output instead:

1. `npm run build:web`, then `npm run preview --workspace @cosmocrew/web -- --host 127.0.0.1`
   (Astro defaults to port 4321; read the actual port from the server log).
2. The site is served from `/` (no base path). Routes: `/`, `/products/`, `/about/`,
   `/support/`, `/privacy/`, and `/404.html` for the not-found page.
3. Stop the server when finished. The metrics dashboard (`apps/metrics`) is not
   part of the public preview.

The repo pins Node 24; if the session has Node 22, `npm run build:web` still
works for a preview check but report it.

## Accessibility

Follows [luvita-docs ADR 0011](https://github.com/AnunnakiCosmoCrew/luvita-docs/blob/main/adr/0011-front-end-platform-and-accessibility-baseline.md)
§5.1, the row for anything rendered in a browser: **WCAG 2.2 Level AA**, semantic
landmarks, a skip link, visible focus, `prefers-reduced-motion`,
`prefers-color-scheme`, `lang` on `<html>`.

- **Automated check:** the `Accessibility check` step in `.github/workflows/ci.yml`
  (shared `project-templates/actions/a11y-check`, axe-core on `apps/web/dist`) fails
  on any serious or critical violation. Exceptions go in `.a11y-allow.json` at the
  repo root, each with a reason; the file is reviewed in every PR that grows it.
- **Manual pass:** keyboard-only walk of the main tasks per release. Last recorded
  pass: none yet.
