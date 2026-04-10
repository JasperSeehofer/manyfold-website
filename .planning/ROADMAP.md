# Roadmap: Manyfold Website

## Overview

Four phases deliver a three-route SSR marketing brochure at `manyfold.cc` for the 2026-06-05 Kleingewerbe soft-launch. Phase 1 establishes the Tailwind v4 + Leptos 0.8 layout shell, brand tokens, logo SVG, legally-necessary table-stakes hygiene (favicon, OG, sitemap, robots, 404, WCAG 2.2 AA baseline, self-hosted fonts), and a JS-disabled-first static baseline of all three routes. Phase 2 wires the `submit_contact` server fn and writes the §5 DDG Impressum + four-section Datenschutzerklärung, unblocked from Finanzamt timing because Kleinunternehmer do not publish the Steuernummer. Phase 3 layers the one-shot Three.js unfolding-logo hero on top of the Phase 1 SVG fallback — it is the single largest source of schedule variance and is explicitly cuttable. Phase 4 ships the Hetzner CX22 Falkenstein deployment (systemd DynamicUser + hardening floor, Caddy from .deb, Let's Encrypt staging-directory first, binary-per-SHA layout) and the CI bundle. After Phase 1+2 the site is legally shippable; after Phase 4 it is publicly reachable.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Brand & Layout** - Tailwind v4 wiring, layout shell, logo SVG, static JS-disabled routes, hygiene baseline
- [ ] **Phase 2: Contact Form & Legal** - `submit_contact` server fn, §5 DDG Impressum, four-section Datenschutzerklärung
- [ ] **Phase 3: Hero Animation** - Three.js one-shot unfolding-logo island with WebGL context-leak defences (cuttable)
- [ ] **Phase 4: Deployment** - Hetzner CX22 systemd + Caddy + Let's Encrypt + CI + rollback rehearsal

## Phase Details

### Phase 1: Brand & Layout
**Goal**: `cargo leptos watch` builds an empty `<App/>` into a three-route, JS-disabled-functional marketing site with Tailwind v4 brand tokens, a shared Layout shell, inline fold-mark logo SVG, self-hosted fonts, and the full 2026 hygiene baseline (favicon set, OG image, per-route meta, sitemap, robots, custom 404, WCAG 2.2 AA, site-wide `prefers-reduced-motion` safety net). Locks the Tailwind v4 + cargo-leptos wiring before any downstream component can depend on it, and ships the SVG fallback that Phase 3 degrades to.
**Depends on**: Nothing (first phase)
**Requirements**: LAYOUT-01, LAYOUT-02, LAYOUT-03, LAYOUT-04, LAYOUT-05, LAYOUT-06, LAYOUT-07, LAYOUT-08, LAYOUT-09, LAYOUT-10, ROUTE-01, ROUTE-02, ROUTE-03, ROUTE-04, ROUTE-05, ROUTE-06, SEO-01, SEO-02, SEO-03, SEO-04, SEO-05, SEO-06, SEO-07, A11Y-01, A11Y-02, A11Y-03, A11Y-04, A11Y-05, A11Y-06, CI-04
**Success Criteria** (what must be TRUE):
  1. `cargo leptos watch` and `cargo leptos build --release` both produce a binary that serves `/`, `/projects`, `/contact`, and the custom 404 route with every link clickable and zero JS-only interactions (verified with JavaScript disabled in Firefox and Chromium).
  2. Release-mode CSS contains the brand token classes actually used in `src/**/*.rs` — no purging regressions — confirmed by diffing dev vs. release CSS size and spot-checking `@theme` token classes; `LEPTOS_TAILWIND_VERSION` pin is present in `.cargo/config.toml` and no `tailwind.config.js` exists in the repo.
  3. Favicon set (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png` 180×180), OG image at `public/og.png` (1200×630), `sitemap.xml`, and `robots.txt` all return 200 from the dev server, and the landing route validates clean against the Meta Open Graph debugger.
  4. WCAG 2.2 AA spot-check passes: semantic `<header>/<main>/<nav>/<footer>` landmarks with exactly one `<h1>` per route, `<html lang="en">`, 4.5:1 text contrast across the brand palette, full keyboard navigation with visible focus states on every interactive element, and a site-wide `@media (prefers-reduced-motion: reduce)` CSS block disabling all non-essential animation.
  5. No `@font-face` rule or `<link>` tag in the built HTML references `fonts.googleapis.com` or `fonts.gstatic.com`; fonts load from `public/fonts/*.woff2` with `font-display: swap`.
  6. PROJECT.md Key Decisions contains a logged entry resolving CSS-only transitions vs. GSAP (default: CSS `@starting-style` + View Transitions API + `IntersectionObserver`, drop GSAP), and CI fails the build if any Club GSAP plugin name (`SplitText`, `MorphSVG`, `DrawSVG`, `Physics2D`) appears anywhere in the repo.
  7. Mobile-responsive rendering visually verified at 375 / 768 / 1440 viewport widths.
**Plans**: TBD
**UI hint**: yes

**Risks / pitfalls addressed** (from PITFALLS.md):
- §6 Tailwind v4 + cargo-leptos drift — the auto-generated v3-shaped `tailwind.config.js` stub is silently ignored by v4; `@source "../src/**/*.rs"` must be declared in `style/main.css`; `LEPTOS_TAILWIND_VERSION` must be pinned or the CLI version drifts under release builds.
- §8 GSAP Club-plugin licensing — addressed by the CSS-only decision gate and CI-04 grep-gate in this phase (not Phase 4).
- §11 Partial `prefers-reduced-motion` coverage — site-wide CSS safety net lives here even though the animation it guards ships in Phase 3.
- §13 Forgotten favicon / OG image — the fold-mark SVG is the single upstream master; ship all three derivatives now.
- §18 SCSS + `@theme` incompatibility — `style/main.css`, never `.scss`.
- Cross-cutting font/GDPR pitfall — self-host `.woff2` under `public/fonts/`; LG München I 2022-01-20 (Az. 3 O 17493/20) makes Google Fonts CDN a GDPR violation.

### Phase 2: Contact Form & Legal
**Goal**: The `/contact` route accepts real submissions through a JS-optional `ActionForm` that appends JSONL to `$LOGS_DIRECTORY/contact.log` via `tracing_appender::rolling::daily`, with full origin-check + honeypot + body-cap spam defences; the footer `LegalBlock` links to a §5 DDG Impressum (paired legal name, no Steuernummer, no USt-IdNr line) and a four-section Datenschutzerklärung each citing Art. 6 DSGVO. After this phase the site is legally shippable — only deployment remains.
**Depends on**: Phase 1 (Layout shell, LegalBlock placeholder, `prefers-reduced-motion` CSS safety net, `aria-live` styling tokens)
**Requirements**: A11Y-07, FORM-01, FORM-02, FORM-03, FORM-04, FORM-05, FORM-06, FORM-07, FORM-08, FORM-09, LEGAL-01, LEGAL-02, LEGAL-03, LEGAL-04, LEGAL-05, LEGAL-06, LEGAL-07, LEGAL-08, LEGAL-09
**Success Criteria** (what must be TRUE):
  1. The `/contact` form works identically with JavaScript enabled (progressively enhanced via `<ActionForm>`) and disabled (native HTML POST to the same endpoint); on successful submission a polite `aria-live` region announces the result and a JSONL record lands in `$LOGS_DIRECTORY/contact.log`.
  2. Integration test `tests/contact.rs` covers all five branches: valid payload returns 202, invalid payload returns 422, cross-origin POST (Origin header ≠ `manyfold.cc` and ≠ `staging.manyfold.cc`) returns 403, oversized payload (`DefaultBodyLimit::max(8192)` exceeded) returns 413, and honeypot-triggered submission is silently dropped (server returns success, no logfile write).
  3. `grep -r "TMG"` across source, docs, and generated HTML returns zero matches; every Impressum reference cites §5 DDG. The Impressum renders the paired legal name `Jasper Seehofer / Manyfold` (§17 HGB), does not contain any Steuernummer, and does not include a USt-IdNr line (Kleinunternehmer per §19 UStG without one issued).
  4. The Datenschutzerklärung contains four named sub-sections — Server-Logfiles (Art. 6 Abs. 1 lit. f), Kontaktformular (Art. 6 Abs. 1 lit. b), Hosting (Hetzner Online GmbH named as subprocessor with AVV reference), Betroffenenrechte (LfDI Baden-Württemberg linked as supervisory authority) — and the Server-Logfiles retention period is a concrete number of days that **matches** the Caddy rotation window decided in Phase 4 (see Cross-Phase Dependencies).
  5. PROJECT.md Key Decisions contains the entry: "No CSRF token on `/api/contact` — stateless endpoint; mitigated by rate-limit + honeypot + body cap + Origin check" with the four mitigations enumerated.
  6. `cargo clippy --all-targets -- -D warnings` passes with the `.unwrap()` ban observed in every code path reachable from a WASM closure (FORM-09); no top-level SSR-only `use` statement appears outside the `submit_contact` function body.
**Plans**: TBD

**Risks / pitfalls addressed** (from PITFALLS.md):
- §1 Steuernummer in Impressum — explicitly omitted; a test asserts it does not appear in the rendered `/contact` HTML.
- §2 §5 TMG → §5 DDG naming drift — repo-wide `grep -r TMG` sweep enforced as an exit criterion.
- §3 Incomplete Datenschutzerklärung — four-section structure + explicit Art. 6 DSGVO citations + retention periods are acceptance criteria, not nice-to-haves.
- §4 Contact logfile (app side) — `tracing_appender::rolling::daily`, `DefaultBodyLimit::max(8192)`, honeypot, Origin/Referer check. Caddy rate-limit + systemd size-alarm land in Phase 4.
- §5 CSRF-absence as decision not omission — logged in PROJECT.md Key Decisions during this phase.

### Phase 3: Hero Animation
**Goal**: The landing route's hero progressively upgrades from the Phase 1 static `LogoSvg` to a one-shot Three.js unfolding-logo animation, hydrated as a single island, with bulletproof WebGL context-leak defences (explicit `renderer.dispose()` + `forceContextLoss()` + canvas removal on `on_cleanup`, module-level `AtomicBool HAS_RUN` in addition to `sessionStorage`, `prefers-reduced-motion` guard). This phase is **cuttable**: Phase 1 already ships a legally and visually complete fallback.
**Depends on**: Phase 1 (LogoSvg fallback, Layout shell, `prefers-reduced-motion` CSS safety net)
**Requirements**: HERO-01, HERO-02, HERO-03, HERO-04, HERO-05, HERO-06, HERO-07, HERO-08
**Success Criteria** (what must be TRUE):
  1. On Chromium, executing 20 back-and-forth navigations between `/` and `/projects` keeps GPU memory in `chrome://gpu` flat across all navigations (no WebGL context leak); the tab never approaches the ~16 live-context ceiling.
  2. On mobile Safari, a 5-navigation smoke test keeps the page interactive and responsive after the final navigation with no frozen scroll or blank hero.
  3. With `prefers-reduced-motion: reduce` set in the browser, JavaScript disabled, OR the once-per-tab `sessionStorage` flag already set, the landing hero renders the static `LogoSvg` fallback and no Three.js code executes — verified by checking Network tab (no `logo_anim.js` fetch with `reduce` set and JS enabled is acceptable; the guard runs inside the island).
  4. Reloading the landing page twice in the same tab plays the animation exactly once (first load only); the module-level `AtomicBool HAS_RUN` plus `sessionStorage` together prevent hot-reload double-mount during `cargo leptos watch`.
  5. `three` and `gsap` are vendored as pinned ESM under `assets/js/vendor/` and no runtime network request is made to any CDN for either library (verified against the Network tab on a clean cache).
**Plans**: TBD
**UI hint**: yes

**Cut criterion (escape hatch):** If Phase 3 slips more than one week into the 2026-06-05 launch window, ship the Phase 1 `LogoSvg` fallback as the permanent hero and defer the Three.js animation to v1.1. Phases 1+2+4 alone constitute a legally and functionally complete launch.

**Risks / pitfalls addressed** (from PITFALLS.md):
- §7 Three.js WebGL context leaks — multi-layered defence: `#[cfg(feature = "hydrate")]` island, SSR-safe empty mount wrapping `LogoSvg`, explicit `on_cleanup` → `disposeLogoAnimation()` invoking `renderer.dispose()` + `forceContextLoss()` + canvas DOM removal, module-level `AtomicBool HAS_RUN`, verified by the 20-navigation smoke test.
- §12 `sessionStorage` called before hydration — the check lives inside the client-only mount closure, not at module load.
- Anti-pattern: reactive models of GPU state from Rust — Three.js scene lives entirely in `js/logo_anim.ts`; Rust only calls `startLogoAnimation(mount_id)` and `disposeLogoAnimation()` through a single `#[wasm_bindgen(module = "/js/logo_anim.js", catch)]` extern.

### Phase 4: Deployment
**Goal**: The binary from Phase 1+2(+3) is reachable at `https://staging.manyfold.cc` (basicauth + `noindex, nofollow`) and then `https://manyfold.cc`, running under a hardened systemd `DynamicUser` unit behind Caddy 2.11.2 from the official `.deb` package with automatic Let's Encrypt TLS, deployed via a binary-per-git-SHA layout with a rehearsed rollback drill, guarded by a weekly size-alarm timer, and protected by a CI bundle (`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `git-secrets --scan`, pre-commit private-key grep). Production cert issuance is gated behind a successful Let's Encrypt staging-directory roundtrip.
**Depends on**: Phase 2 (server fn and legal content must exist to test end-to-end); Phase 3 is NOT a hard dependency — deployment can rehearse against a Phase-1-fallback hero
**Requirements**: DEPLOY-01, DEPLOY-02, DEPLOY-03, DEPLOY-04, DEPLOY-05, DEPLOY-06, DEPLOY-07, DEPLOY-08, DEPLOY-09, DEPLOY-10, DEPLOY-11, DEPLOY-12, DEPLOY-13, DEPLOY-14, CI-01, CI-02, CI-03, CI-05, CI-06, OBS-01, OBS-02
**Success Criteria** (what must be TRUE):
  1. `systemd-analyze security manyfold` returns a score **≤ 2.5** on the live Hetzner CX22 host, with `DynamicUser=yes`, `StateDirectory=manyfold`, `LogsDirectory=manyfold`, the full hardening floor (`ProtectSystem=strict`, `NoNewPrivileges=yes`, `CapabilityBoundingSet=`, `SystemCallFilter=@system-service ~@mount @privileged @debug`, `MemoryDenyWriteExecute=yes`, `LockPersonality=yes`, `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`) all applied.
  2. Two consecutive `systemctl restart manyfold` invocations both succeed, with a successful contact-form POST executed between them, rehearsing and ruling out the `DynamicUser` second-restart failure mode.
  3. The production Let's Encrypt certificate is only issued **after** a successful dry-run against `acme-staging-v02.api.letsencrypt.org`; `staging.manyfold.cc` and apex `manyfold.cc` both resolve via A **and** AAAA records (verified with `curl -4 -I` and `curl -6 -I`), and Hetzner rDNS for the server IPs resolves to `manyfold.cc`.
  4. `curl -I https://staging.manyfold.cc/` returns HTTP 401 (basicauth) **and** `X-Robots-Tag: noindex, nofollow`; `systemctl show caddy -p User` returns `caddy` (Caddy running as the packaged user from the official `.deb`); Caddy applies `rate_limit` at 5 req/min/IP on `/api/contact`.
  5. End-to-end rollback rehearsal is documented and executed at least once against staging: swap the `/opt/manyfold/current` symlink to the previous binary-per-git-SHA directory, `systemctl restart manyfold`, and confirm the `/-/version` localhost endpoint returns the rolled-back git SHA; last 3 binaries are retained.
  6. A weekly systemd timer alarms if `contact.log` exceeds 10 MB; `deploy/logrotate.d/manyfold` (`copytruncate`) is present as a safety net whose retention window numerically matches the Datenschutzerklärung Server-Logfiles clause from Phase 2.
  7. GitHub Actions CI blocks PRs and pushes on `cargo fmt --check` failure, `cargo clippy --all-targets -- -D warnings` failure, `git-secrets --scan` findings, and a pre-commit / CI grep for `BEGIN PRIVATE KEY`; `.gitignore` excludes `.env*`, `secrets/`, `*.key`, `*.pem`.
**Plans**: TBD

**Risks / pitfalls addressed** (from PITFALLS.md):
- §4 Contact logfile (infra side) — Caddy rate-limit, `logrotate` safety net, weekly size-alarm timer.
- §9 Caddy + Let's Encrypt + staging DNS/rate-limit — A **and** AAAA in one DNS update, LE staging-directory dry-run first, basicauth + `noindex` on staging, Caddy from `.deb`.
- §10 systemd unit too privileged / too restrictive — `systemd-analyze security ≤ 2.5` floor, two-consecutive-restart rehearsal.
- §14 No rollback story — binary-per-git-SHA layout with `current` symlink, rehearsed drill, last 3 retained.
- §15 `/-/version` missing — localhost-only endpoint returning git SHA.
- §16 Hetzner rDNS — set to `manyfold.cc` day 1.
- §19 Secret hygiene — `.gitignore`, pre-commit / CI grep for `BEGIN PRIVATE KEY`, `git-secrets --scan`.

## Cross-Phase Dependencies

- **Phase 2 ↔ Phase 4 (retention numbers):** The Datenschutzerklärung Server-Logfiles sub-section in Phase 2 states a concrete retention period in days. That number **must** equal the Caddy `log` rotation window (and the `deploy/logrotate.d/manyfold` safety net) chosen in Phase 4. Resolution protocol: the Caddy rotation window is decided first during Phase 2 planning as a frozen constraint (recommended: 14 days, within the 7–14 day range common for EU one-person sites), written into the Datenschutzerklärung copy, and Phase 4 treats that number as a hard input — not a Phase 4 decision. If Phase 4 discovers the number is infeasible, Phase 2 copy must be amended as part of the Phase 4 work and re-reviewed. This dependency is documented in PROJECT.md Key Decisions when the number is fixed.

- **Phase 1 → Phase 3 (fallback ships first):** `components/logo_svg.rs` must exist and render the hero in Phase 1, before any Three.js code is written. This is what makes Phase 3 cuttable.

- **Phase 1 → Phase 2 (LegalBlock shell):** Phase 1 ships a `LegalBlock` placeholder footer-linked from every route; Phase 2 fills in the Impressum and Datenschutzerklärung content.

- **CI-04 lives in Phase 1 not Phase 4:** The Club GSAP plugin grep-gate exists to enforce the Phase 1 CSS-vs-GSAP decision. Co-locating the guard with the decision it protects is cheaper than deferring enforcement to Phase 4 where a violation would already be deeply embedded. The rest of the CI bundle (CI-01, CI-02, CI-03, CI-05, CI-06) lives in Phase 4 with deployment.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Brand & Layout | 0/TBD | Not started | - |
| 2. Contact Form & Legal | 0/TBD | Not started | - |
| 3. Hero Animation | 0/TBD | Not started | - |
| 4. Deployment | 0/TBD | Not started | - |

---
*Roadmap created: 2026-04-11 from research SUMMARY.md (4-phase structure) and REQUIREMENTS.md (76 v1 requirements, 100% mapped)*
*Soft-launch target: 2026-06-05*
