# Requirements: Manyfold Website

**Defined:** 2026-04-11
**Core Value:** A prospect reaching `manyfold.cc` in a browser learns within ten seconds what Manyfold does and has one clear way to contact Jasper — rendered legally, accessibly, and on a budget single-host EU deployment, before the Gewerbe is legally active.

## v1 Requirements

Requirements for the 2026-06-05 soft-launch. Each maps to roadmap phases via the Traceability table below. IDs follow `[CATEGORY]-[NUMBER]`.

### Layout & Brand (LAYOUT)

- [ ] **LAYOUT-01**: `cargo leptos watch` builds and serves an empty `<App/>` with Tailwind v4 resolving brand tokens in both dev and release modes
- [ ] **LAYOUT-02**: `style/main.css` uses Tailwind v4 CSS-first config (`@import "tailwindcss"; @source "../src/**/*.rs"; @theme { ... }`) with `LEPTOS_TAILWIND_VERSION` pinned; no `tailwind.config.js` present
- [ ] **LAYOUT-03**: Shared `Layout` wrapper renders header + `<main>` + footer on every route
- [ ] **LAYOUT-04**: Footer contains legal anchor links (Impressum, Datenschutzerklärung) on every page
- [ ] **LAYOUT-05**: Footer contains a Colophon line naming the stack, hosting region, and public source repo URL
- [ ] **LAYOUT-06**: Fold-mark logo exists as an inline SVG component powering favicon, hero SSR fallback, and OG image master
- [ ] **LAYOUT-07**: Brand palette (2–3 colors) + one display typeface + one body typeface codified as Tailwind `@theme` tokens
- [ ] **LAYOUT-08**: Fonts are self-hosted under `public/fonts/` as `.woff2` with `@font-face` + `font-display: swap` — no Google Fonts CDN request
- [ ] **LAYOUT-09**: Decision logged in PROJECT.md on CSS-only transitions vs. GSAP (default: CSS `@starting-style` + View Transitions API + `IntersectionObserver`, drop GSAP)
- [ ] **LAYOUT-10**: Site is mobile-responsive and visually verified at 375 / 768 / 1440 breakpoints

### Routes & Content (ROUTE)

- [ ] **ROUTE-01**: `/` (landing) renders hero, one-sentence value proposition, service cards, and primary contact CTA
- [ ] **ROUTE-02**: `/projects` renders cards for `research-synergy`, `physics-tree`, and `lol-team-companion`, each linking to its public GitHub repo
- [ ] **ROUTE-03**: `/contact` renders a visible `mailto:` email address, the `ActionForm` contact form, and the legal block (Impressum + Datenschutzerklärung)
- [ ] **ROUTE-04**: Custom 404 route renders inside the shared `Layout` shell
- [ ] **ROUTE-05**: All four routes (three + 404) render cleanly with JavaScript disabled — every link is clickable, every form submits, no JS-only interactions
- [ ] **ROUTE-06**: Landing-page hero copy is plain-language and LLM-buzzword free

### SEO & Metadata (SEO)

- [ ] **SEO-01**: Each route sets a unique `<title>` and `<meta name="description">` via `leptos_meta`
- [ ] **SEO-02**: Each route emits Open Graph meta tags (`og:title`, `og:description`, `og:url`, `og:image`, `og:type`) and Twitter Card tags
- [ ] **SEO-03**: A 1200×630 PNG OG image exists at `public/og.png` and is referenced by every route in v1
- [ ] **SEO-04**: Favicon set is present: `favicon.ico`, `favicon.svg`, and `apple-touch-icon.png` (180×180) — all derived from the fold-mark logo
- [ ] **SEO-05**: `sitemap.xml` exists as a static file with the three public route URLs
- [ ] **SEO-06**: `robots.txt` exists with a `Sitemap:` reference and allows indexing on production only
- [ ] **SEO-07**: OG card validates against the Meta Open Graph debugger

### Accessibility (A11Y)

- [ ] **A11Y-01**: Every route uses semantic HTML landmarks (`<header> <main> <nav> <footer>`) and exactly one `<h1>`
- [ ] **A11Y-02**: `<html lang="en">` is set globally
- [ ] **A11Y-03**: All non-decorative images have meaningful alt text; decorative images have `alt=""`
- [ ] **A11Y-04**: Color contrast meets WCAG 2.2 AA (4.5:1 for text, 3:1 for UI) across brand palette
- [ ] **A11Y-05**: Full site is keyboard-navigable with visible focus states on every interactive element
- [ ] **A11Y-06**: A site-wide `@media (prefers-reduced-motion: reduce)` CSS safety net disables all non-essential animation
- [ ] **A11Y-07**: Contact form exposes a polite `aria-live` region for submission status

### Contact Form (FORM)

- [ ] **FORM-01**: `model/contact.rs` defines `ContactMessage` + `validate()` with cfg-free code (no SSR-only imports)
- [ ] **FORM-02**: `server/contact_log.rs` exposes a `submit_contact` `#[server]` function; all SSR-only `use` statements live inside the function body
- [ ] **FORM-03**: Server function appends one JSONL record per successful submission to `$LOGS_DIRECTORY/contact.log` via `tracing_appender::rolling::daily`
- [ ] **FORM-04**: Contact form component wraps `<ActionForm>` in a `<div>` for styling (no `class` prop) and works as a native HTML form POST with JS disabled
- [ ] **FORM-05**: Server function enforces `DefaultBodyLimit::max(8192)` and returns 413 on oversized payloads
- [ ] **FORM-06**: Server function rejects requests whose `Origin`/`Referer` header does not match `manyfold.cc` or `staging.manyfold.cc` with 403
- [ ] **FORM-07**: Form includes a hidden honeypot `<input name="website">` field; server-side non-empty submissions are silently discarded
- [ ] **FORM-08**: Integration test `tests/contact.rs` covers: valid payload (202), invalid payload (422), cross-origin POST (403), oversized POST (413), honeypot-triggered submission (silent drop)
- [ ] **FORM-09**: No `.unwrap()` appears in any code path that runs in a WASM closure (enforced by clippy)

### Legal (LEGAL)

- [ ] **LEGAL-01**: Impressum block is footer-linked from every page and cites **§5 DDG** (not §5 TMG)
- [ ] **LEGAL-02**: Impressum uses the paired legal name `Jasper Seehofer / Manyfold` per §17 HGB, with physical address and contact email
- [ ] **LEGAL-03**: Impressum does **not** publish the Steuernummer; the USt-IdNr line is omitted because no USt-IdNr has been issued (Kleinunternehmer per §19 UStG)
- [ ] **LEGAL-04**: Datenschutzerklärung has four named sub-sections: Server-Logfiles, Kontaktformular, Hosting, Betroffenenrechte — each citing its Art. 6 DSGVO Rechtsgrundlage
- [ ] **LEGAL-05**: Server-Logfiles retention period in the DSE matches Caddy's actual log-rotation window
- [ ] **LEGAL-06**: Datenschutzerklärung names Hetzner Online GmbH as the hosting subprocessor and references the AVV
- [ ] **LEGAL-07**: Datenschutzerklärung links to the Landesbeauftragte für den Datenschutz (LfDI Baden-Württemberg) as the supervisory authority
- [ ] **LEGAL-08**: Repo-wide sweep `grep -r "TMG"` returns zero matches across source, docs, and generated HTML
- [ ] **LEGAL-09**: Decision logged in PROJECT.md: "No CSRF token on `/api/contact` — stateless endpoint; mitigated by rate-limit + honeypot + body cap + Origin check"

### Hero Animation (HERO)

- [ ] **HERO-01**: `js/logo_anim.ts` (authored in TypeScript) bundles to `js/logo_anim.js` ESM containing all Three.js + animation code; zero Rust dependencies
- [ ] **HERO-02**: `three` and `gsap` are vendored as pinned ESM under `assets/js/vendor/` — never fetched from a CDN at runtime
- [ ] **HERO-03**: `wasm_interop/logo_anim.rs` exposes `startLogoAnimation(mount_id)` and `disposeLogoAnimation()` via a single `#[wasm_bindgen(module = "/js/logo_anim.js", catch)]` extern block gated by `#[cfg(feature = "hydrate")]`
- [ ] **HERO-04**: `components/logo3d.rs` renders the SSR-safe SVG fallback by default and only starts the animation client-side after checking `prefers-reduced-motion`, a once-per-tab `sessionStorage` flag, AND a module-level `AtomicBool HAS_RUN`
- [ ] **HERO-05**: Component `on_cleanup` calls `disposeLogoAnimation()` which invokes `renderer.dispose()` + `renderer.forceContextLoss()` and removes the canvas from the DOM
- [ ] **HERO-06**: Landing hero gracefully degrades to the static `LogoSvg` when JavaScript is disabled, `prefers-reduced-motion` is set, or the animation has already run in this tab
- [ ] **HERO-07**: 20-navigation smoke test on Chromium keeps GPU memory flat in `chrome://gpu` (no WebGL context leak)
- [ ] **HERO-08**: 5-navigation smoke test on mobile Safari keeps the page responsive

### Deployment (DEPLOY)

- [ ] **DEPLOY-01**: `deploy/manyfold.service` systemd unit uses `DynamicUser=yes`, `StateDirectory=manyfold`, `LogsDirectory=manyfold`
- [ ] **DEPLOY-02**: systemd unit applies the hardening floor: `ProtectSystem=strict`, `NoNewPrivileges=yes`, `CapabilityBoundingSet=`, `SystemCallFilter=@system-service ~@mount @privileged @debug`, `MemoryDenyWriteExecute=yes`, `LockPersonality=yes`, `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`
- [ ] **DEPLOY-03**: `systemd-analyze security manyfold` returns a score ≤ 2.5 on the target Hetzner CX22 host
- [ ] **DEPLOY-04**: Two consecutive `systemctl restart manyfold` invocations succeed with a contact-form POST between them (rehearses the DynamicUser second-restart failure mode)
- [ ] **DEPLOY-05**: Caddy runs from the official `.deb` package as the packaged `caddy:caddy` user
- [ ] **DEPLOY-06**: `deploy/Caddyfile` configures `staging.manyfold.cc` with `basicauth`, `header X-Robots-Tag "noindex, nofollow"`, `rate_limit` at 5 req/min/IP on `/api/contact`, `encode gzip zstd`, and long-lived cache headers on `/public/*`
- [ ] **DEPLOY-07**: Initial ACME run targets `acme-staging-v02.api.letsencrypt.org`; production certificate is only requested after the staging-directory roundtrip succeeds
- [ ] **DEPLOY-08**: DNS has A **and** AAAA records for both `staging.manyfold.cc` and apex `manyfold.cc`, verified with `curl -4` and `curl -6`
- [ ] **DEPLOY-09**: Hetzner rDNS for the server IPs resolves to `manyfold.cc`
- [ ] **DEPLOY-10**: Binary-per-git-SHA deploy layout: `/opt/manyfold/manyfold-website-<sha>` with a `current` symlink; last 3 binaries retained for rollback
- [ ] **DEPLOY-11**: `/-/version` HTTP endpoint returns the built git SHA
- [ ] **DEPLOY-12**: `deploy/logrotate.d/manyfold` exists as a `copytruncate` safety net; retention window matches the DSE Server-Logfiles clause
- [ ] **DEPLOY-13**: Weekly systemd timer monitors contact.log size and alarms on `> 10 MB`
- [ ] **DEPLOY-14**: End-to-end rollback rehearsal (swap `current` symlink + `systemctl restart manyfold`) is documented and executed at least once against staging

### CI & Repo Hygiene (CI)

- [ ] **CI-01**: GitHub Actions workflow enforces `cargo fmt --check` on every push and PR
- [ ] **CI-02**: GitHub Actions workflow enforces `cargo clippy --all-targets -- -D warnings` on every push and PR
- [ ] **CI-03**: CI runs `git-secrets --scan` (or equivalent) and blocks on findings
- [ ] **CI-04**: CI grep-gate fails the build if any Club GSAP plugin name (`SplitText`, `MorphSVG`, `DrawSVG`, `Physics2D`, etc.) appears in the repo
- [ ] **CI-05**: `.gitignore` covers `.env*`, `secrets/`, `*.key`, `*.pem`
- [ ] **CI-06**: Pre-commit hook or CI step greps for `BEGIN PRIVATE KEY` and blocks commits containing it

### Observability (OBS)

- [ ] **OBS-01**: Contact logfile retention and rotation are configured consistently across `tracing_appender`, Caddy access logs, `logrotate`, and the DSE copy
- [ ] **OBS-02**: `/-/version` endpoint is reachable from localhost (not exposed publicly)

## v2 Requirements

Deferred to post-launch releases. Tracked but not in the v1 roadmap.

### Internationalization

- **I18N-01**: German translation of all routes + legal pages
- **I18N-02**: Route-level language switching

### Analytics

- **ANAL-01**: Privacy-respecting analytics (server-side log parsing, no cookies) — only if a business need emerges

### Content Expansion

- **CONT-01**: Blog or writing section — only when a sustainable cadence exists
- **CONT-02**: Client logo / testimonial strip — only after first paid engagement
- **CONT-03**: Newsletter signup — only after blog exists

### Trademark

- **TRADE-01**: File EUIPO trademark via SME Fund (~€215 net) in Year 1–2 to establish priority in classes 35 and 42

## Out of Scope

Explicitly excluded from v1. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Database | Site is a marketing brochure; DB is a scope-escalation gate, not an incremental addition |
| Authentication / user sessions / accounts | Not an app |
| Analytics (GA, Plausible, Matomo) | Privacy-by-default; removes the need for a cookie banner in v1 |
| Cookie banner | Unneeded without third-party cookies or analytics — a banner here would be legal theater |
| Blog, portfolio gallery, client logos, testimonials | No sustainable cadence, no paid clients, no consent — empty versions are worse than absence |
| Newsletter signup, social embeds | GDPR + consent + unsubscribe flows out of scope; third-party iframes incur perf and compliance cost |
| German translation / multi-language | Half-translated is worse than English-only; English is the EU R&D lingua franca |
| JavaScript frameworks beyond minimal glue for Three.js | SSR output must be functional with JS disabled |
| Storybook / design system | Premature for a 3-route site; Tailwind `@theme` + `components/` is the design system |
| Docker / containerization | systemd + binary is simpler for a single-host Hetzner deploy |
| GSAP Club plugins (SplitText, MorphSVG, DrawSVG, Physics2D) | Require paid Club GSAP license; CI grep-gate blocks them |
| Google Fonts CDN | GDPR violation per LG München I 2022-01-20 (Az. 3 O 17493/20) |
| Steuernummer on Impressum | Kleinunternehmer publish only USt-IdNr; Steuernummer publication creates identity-theft risk and is not required |
| CSRF token on `/api/contact` | Stateless endpoint; mitigated by rate-limit + honeypot + body cap + Origin check |
| Runtime CDN-hosted Three.js / GSAP | GDPR; vendored as pinned ESM under `assets/js/vendor/` instead |

## Traceability

Populated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| LAYOUT-01 | Phase 1 | Pending |
| LAYOUT-02 | Phase 1 | Pending |
| LAYOUT-03 | Phase 1 | Pending |
| LAYOUT-04 | Phase 1 | Pending |
| LAYOUT-05 | Phase 1 | Pending |
| LAYOUT-06 | Phase 1 | Pending |
| LAYOUT-07 | Phase 1 | Pending |
| LAYOUT-08 | Phase 1 | Pending |
| LAYOUT-09 | Phase 1 | Pending |
| LAYOUT-10 | Phase 1 | Pending |
| ROUTE-01 | Phase 1 | Pending |
| ROUTE-02 | Phase 1 | Pending |
| ROUTE-03 | Phase 1 | Pending |
| ROUTE-04 | Phase 1 | Pending |
| ROUTE-05 | Phase 1 | Pending |
| ROUTE-06 | Phase 1 | Pending |
| SEO-01 | Phase 1 | Pending |
| SEO-02 | Phase 1 | Pending |
| SEO-03 | Phase 1 | Pending |
| SEO-04 | Phase 1 | Pending |
| SEO-05 | Phase 1 | Pending |
| SEO-06 | Phase 1 | Pending |
| SEO-07 | Phase 1 | Pending |
| A11Y-01 | Phase 1 | Pending |
| A11Y-02 | Phase 1 | Pending |
| A11Y-03 | Phase 1 | Pending |
| A11Y-04 | Phase 1 | Pending |
| A11Y-05 | Phase 1 | Pending |
| A11Y-06 | Phase 1 | Pending |
| A11Y-07 | Phase 2 | Pending |
| FORM-01 | Phase 2 | Pending |
| FORM-02 | Phase 2 | Pending |
| FORM-03 | Phase 2 | Pending |
| FORM-04 | Phase 2 | Pending |
| FORM-05 | Phase 2 | Pending |
| FORM-06 | Phase 2 | Pending |
| FORM-07 | Phase 2 | Pending |
| FORM-08 | Phase 2 | Pending |
| FORM-09 | Phase 2 | Pending |
| LEGAL-01 | Phase 2 | Pending |
| LEGAL-02 | Phase 2 | Pending |
| LEGAL-03 | Phase 2 | Pending |
| LEGAL-04 | Phase 2 | Pending |
| LEGAL-05 | Phase 2 | Pending |
| LEGAL-06 | Phase 2 | Pending |
| LEGAL-07 | Phase 2 | Pending |
| LEGAL-08 | Phase 2 | Pending |
| LEGAL-09 | Phase 2 | Pending |
| HERO-01 | Phase 3 | Pending |
| HERO-02 | Phase 3 | Pending |
| HERO-03 | Phase 3 | Pending |
| HERO-04 | Phase 3 | Pending |
| HERO-05 | Phase 3 | Pending |
| HERO-06 | Phase 3 | Pending |
| HERO-07 | Phase 3 | Pending |
| HERO-08 | Phase 3 | Pending |
| DEPLOY-01 | Phase 4 | Pending |
| DEPLOY-02 | Phase 4 | Pending |
| DEPLOY-03 | Phase 4 | Pending |
| DEPLOY-04 | Phase 4 | Pending |
| DEPLOY-05 | Phase 4 | Pending |
| DEPLOY-06 | Phase 4 | Pending |
| DEPLOY-07 | Phase 4 | Pending |
| DEPLOY-08 | Phase 4 | Pending |
| DEPLOY-09 | Phase 4 | Pending |
| DEPLOY-10 | Phase 4 | Pending |
| DEPLOY-11 | Phase 4 | Pending |
| DEPLOY-12 | Phase 4 | Pending |
| DEPLOY-13 | Phase 4 | Pending |
| DEPLOY-14 | Phase 4 | Pending |
| CI-01 | Phase 4 | Pending |
| CI-02 | Phase 4 | Pending |
| CI-03 | Phase 4 | Pending |
| CI-04 | Phase 1 | Pending |
| CI-05 | Phase 4 | Pending |
| CI-06 | Phase 4 | Pending |
| OBS-01 | Phase 4 | Pending |
| OBS-02 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 76 total
- Mapped to phases: 76
- Unmapped: 0

---
*Requirements defined: 2026-04-11*
*Last updated: 2026-04-11 after initial definition from research SUMMARY.md*
