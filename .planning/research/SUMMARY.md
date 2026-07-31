# Project Research Summary — Manyfold Website

**Project:** Manyfold Website (`manyfold.cc`)
**Domain:** One-person B2B AI/physics consulting brochure · Rust/Leptos 0.8 SSR · 3 routes · single-host EU deploy · German Kleingewerbe legal posture
**Researched:** 2026-04-11
**Confidence:** HIGH (stack and features) / HIGH (legal/deployment pitfalls) / MEDIUM (Tailwind v4 + cargo-leptos and Leptos+Three.js specifics — limited canonical corpus)

## Executive Summary

The Manyfold website is a 3-route SSR marketing brochure (`/`, `/projects`, `/contact`) that exists to make Jasper Seehofer's Kleingewerbe legible to European research groups and R&D teams by the **2026-06-05 soft-launch** — ten seconds to understand what Manyfold does, one clear way to make contact, zero compliance surprises, and a visible stack choice (Leptos SSR on Hetzner Falkenstein) that is itself the credibility artifact. Research across the four strands converges on a single shape: a **thin Leptos 0.8 SSR app** with a shared layout, one `ActionForm` server fn that appends JSONL to a systemd-managed logfile, and **exactly one** client-side "island" for a one-shot Three.js unfolding-logo hero — everything else is pure SSR and functional with JavaScript disabled.

The recommended approach is **verify-not-explore**: the stack is owner-locked (Leptos 0.8.17, leptos_axum 0.8.8, axum 0.8.8, cargo-leptos 0.3.6, Tailwind v4.2.x via the cargo-leptos standalone CLI, Caddy 2.11.2, systemd `DynamicUser`), and the research exists to pin exact versions, document the single highest-risk integration (Tailwind v4 CSS-first config under cargo-leptos — which still ships a v3-shaped stub), and surface table-stake hygiene gaps the idea doc did not enumerate (favicon set, OG image, per-route meta, sitemap, robots.txt, custom 404, WCAG 2.2 AA baseline). None of these expand scope; they are attributes of the three existing routes.

Three classes of risk dominate: **(1) legal compliance under the post-2024 German regime** — the Impressum must cite §5 DDG (not §5 TMG, repealed 2024-05-14), must **not** publish the Steuernummer (Kleinunternehmer publish only USt-IdNr, and without one they omit the line — this unblocks the launch from Finanzamt timing), and must pair the legal name as `Jasper Seehofer / Manyfold` per §17 HGB; the Datenschutzerklärung needs four named sub-sections (Server-Logfiles / Kontaktformular / Hosting / Betroffenenrechte) each with an explicit Art. 6 DSGVO Rechtsgrundlage and retention period that matches Caddy's log rotation; fonts must be self-hosted (LG München I 2022 confirmed Google Fonts CDN is a GDPR violation); **(2) the Three.js hero as a WebGL context-leak and schedule risk** — every mount without explicit `renderer.dispose()` + `forceContextLoss()` eats one of the ~16 per-tab contexts, hot-reload makes this acute, and the animation is simultaneously the biggest differentiator and the single largest source of schedule variance (a pure CSS/SVG morph fallback is defensible); **(3) Tailwind v4 + cargo-leptos drift** — cargo-leptos auto-generates a v3-shaped `tailwind.config.js` stub that v4 silently ignores, `@source "../src/**/*.rs"` must be declared in the input CSS or classes get purged in release, and `LEPTOS_TAILWIND_VERSION` must be pinned.

## Key Findings

### Recommended Stack

Full detail: `.planning/research/STACK.md`. Owner-locked and verified HIGH against crates.io, npmjs, and the cargo-leptos `main` branch source on 2026-04-11. Single-package Leptos 0.8 Axum SSR layout with Tailwind v4 standalone CLI driven by cargo-leptos — no Node toolchain for CSS, no Docker, no database. Three.js + GSAP are vendored as pinned minified ESM under `assets/js/vendor/` (not fetched from CDNs at runtime — GDPR).

**Core technologies (pinned):**
- **Rust nightly / edition 2024** — required by `leptos` nightly feature flag and `cargo-leptos` wasm-release profile
- **`leptos` 0.8.17 / `leptos_axum` 0.8.8 / `leptos_router` 0.8.x / `leptos_meta` 0.8.x** — all four must track the same minor; 0.7 APIs (`create_signal`, `create_effect`) do not exist in 0.8
- **`axum` 0.8.8** — leptos_axum 0.8 consumes axum 0.8 traits; do not mix axum 0.7
- **`cargo-leptos` 0.3.6** — pins `wasm-bindgen = =0.2.104` (must match in `Cargo.toml` or link errors), downloads Tailwind standalone v4.2.1 default (override to `v4.2.2` via `LEPTOS_TAILWIND_VERSION`)
- **Tailwind v4.2.x** (standalone CLI via cargo-leptos) — config lives in CSS (`@import "tailwindcss"; @theme { ... } @source "../src/**/*.rs";`), **not** in `tailwind.config.js`
- **`three` 0.183.2 + `gsap` 3.14.2** (free MIT core only) — vendored as ESM under `assets/js/vendor/`; loaded only on `/`, gated by `prefers-reduced-motion` + `sessionStorage`
- **Caddy 2.11.2** — reverse proxy with automatic Let's Encrypt ACME; run from the official `.deb` package under the packaged `caddy:caddy` user
- **systemd** — single unit with `DynamicUser=yes`, `StateDirectory=manyfold`, `LogsDirectory=manyfold`, hardening floor
- **Self-hosted fonts** (Space Grotesk + Inter `.woff2` under `public/fonts/`) — **never** Google Fonts CDN

**What NOT to use:** Tailwind v3 via `npx`; hand-written `tailwind.config.js` under v4; Leptos 0.7 APIs; `.unwrap()` in any WASM closure; top-level `use std::fs` in `src/server/`; hardcoded server-fn URLs; `<ActionForm class="...">` (no class prop); Docker; nginx+certbot; Google Fonts CDN; runtime CDN-hosted three/gsap; Plausible/GA/Matomo in v1; `wasm-bindgen` version ≠ `0.2.104`; edition 2021.

### Expected Features

Full detail: `.planning/research/FEATURES.md`. The idea doc's in-scope list is correct but **incomplete** — FEATURES.md surfaced seven 2026-table-stakes hygiene gaps, all of which are *attributes* of the three existing routes and do not expand scope.

**Must have (table stakes — already in scope):**
- Three SSR routes rendering cleanly with JS disabled (`/`, `/projects`, `/contact`)
- Visible `mailto:` email + `ActionForm` contact form (secondary channel)
- §5 DDG Impressum with `Jasper Seehofer / Manyfold` paired name (no Steuernummer, no USt-IdNr line unless one is later issued, §19 UStG note on invoices — not on Impressum)
- Datenschutzerklärung with four sub-sections (Server-Logfiles / Kontaktformular / Hosting / Betroffenenrechte), each with Art. 6 DSGVO Rechtsgrundlage and retention periods matching Caddy log rotation
- Footer with legal links + Colophon line (stack + hosting + source repo) on every page
- HTTPS via Caddy + Let's Encrypt, mobile responsive at 375/768/1440

**Must have (the seven hygiene gaps — add to v1 scope explicitly):**
1. **Favicon multi-size set** (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png` 180×180) — derived from the fold-mark logo
2. **Open Graph + Twitter Card meta + 1200×630 OG image** (same image for all three routes in v1)
3. **Per-route `<title>` and `<meta description>`** via `leptos_meta`
4. **`sitemap.xml`** — three URLs, static file
5. **`robots.txt`** with `Sitemap:` reference
6. **Custom 404 route** sharing the layout shell
7. **WCAG 2.2 AA baseline** — semantic `<header>/<main>/<nav>/<footer>`, one `<h1>` per page, alt text, `lang="en"`, 4.5:1 contrast, keyboard nav, visible focus states, site-wide `prefers-reduced-motion` safety net

**Should have (differentiators — most are free relabels):**
- **Three.js one-shot unfolding-logo hero** — biggest differentiator AND biggest schedule risk; CSS/SVG morph fallback decided up-front so polish never blocks launch
- **Footer Colophon line** ("Built with Leptos, Axum, Tailwind. Hosted on Hetzner Falkenstein. [source]") — turns invisible stack choices into a visible trust signal at zero cost
- **Public source link in footer** — `github.com/JasperSeehofer/manyfold-website`
- **Plain-language jargon-free hero copy** — differentiates against the LLM-buzzword saturation of the 2026 AI consulting niche
- **Correct Impressum + Datenschutzerklärung** — half the niche gets this wrong; doing it right is itself a consulting-adjacent trust signal

**Defer (v2+, defensible exclusions with preserved rationale):**
- **Database** — brochure has no state; escalation gate, not incremental add
- **Auth / sessions / accounts** — not an app
- **Analytics (GA/Plausible/Matomo)** — v1 success metric is qualified inbound emails, not pageviews; rules out cookie banner
- **Cookie banner** — absent precisely because no tracking; a banner here would be legal theater
- **Blog / portfolio gallery / client logos / testimonials** — no sustainable cadence, no clients, no consent; empty versions are worse than absence
- **Newsletter signup** — GDPR consent flows + unsubscribe + content commitment; v1 uses the contact form as lead funnel
- **Social media embeds** — third-party iframe GDPR/cookie/perf cost, no benefit
- **German translation** — half-translated is worse than monolingual; English is EU R&D lingua franca
- **JS frameworks beyond GSAP/Three.js glue** — no interactivity to justify it
- **Storybook / design system** — 3 routes have nothing to reuse; Tailwind `@theme` + a `components/` module is the design system
- **Docker** — single binary on single host gains nothing

### Architecture Approach

Full detail: `.planning/research/ARCHITECTURE.md`. Thin Leptos 0.8 SSR with a shared `Layout` wrapper, one `#[server]` function, and exactly one client-side island. The only component that touches the WASM↔JS boundary is `Logo3D`; every other component is pure SSR and has no hydration cost beyond the Leptos framework baseline.

**Major components:**
1. **`App` + `Shell` + `Layout`** — Router + `<Title>`/`<Meta>` + shared header/main/footer wrapper mounted once above `<Routes>`
2. **`routes/{landing,projects,contact}.rs`** — hero + value prop + service cards / project cards / form + LegalBlock
3. **`components/{header,footer,logo_svg,contact_form,legal_block,logo3d}.rs`** — pure-SSR shared chrome; `LogoSvg` powers the favicon and the static hero fallback; `Logo3D` is the only hydrated island
4. **`server/contact_log.rs`** — `submit_contact` `#[server]` fn: validate → append JSONL to `$LOGS_DIRECTORY/contact.log` via `tracing_appender::rolling::daily`. All SSR-only `use` statements inside the function body
5. **`wasm_interop/logo_anim.rs`** — single `#[wasm_bindgen(module = "/js/logo_anim.js", catch)]` extern block behind `#[cfg(feature = "hydrate")]` exposing `startLogoAnimation(mount_id)` and `disposeLogoAnimation()`
6. **`js/logo_anim.ts`** — all Three.js/GSAP lives here; zero Rust dependencies; authored in TypeScript, bundled as a sidecar ESM; errors propagate as `JsValue` matched with `if let Err`
7. **`deploy/{manyfold.service, Caddyfile, logrotate.d/manyfold}`** — versioned alongside the code

**Key architectural patterns:** Client-only island via JS-module import (Rust never models `THREE.Scene`); server fn → append-only logfile (`tracing_appender::rolling::daily` preferred over raw `OpenOptions` + logrotate); Layout-wrapped routes; cfg-gated `src/server/` module; cfg-free `src/model/`.

**Suggested build order (5 waves from ARCHITECTURE.md → folded into 4 phases below):** Wave 1 scaffolding + tokens, Wave 2 static routes (JS-disabled baseline), Wave 3 contact form, Wave 4 Three.js hero, Wave 5 deploy & ops.

### Critical Pitfalls

Top 10 critical pitfalls from `.planning/research/PITFALLS.md`, mapped to the 4 proposed phases:

1. **Steuernummer in the Impressum** *(Contact Form & Legal)* — German legal guidance (IHK, Händlerbund, e-recht24, it-recht-kanzlei) is unambiguous: Kleinunternehmer publish only USt-IdNr, and if they have none they **omit the line**. This correction **removes the Finanzamt from the launch critical path**.
2. **§5 TMG → §5 DDG naming drift** *(Contact Form & Legal)* — TMG was repealed 2024-05-14. Every planning doc, code comment, and Impressum heading must cite §5 DDG. Verification: `grep -r TMG` returns nothing.
3. **Incomplete Datenschutzerklärung** *(Contact Form & Legal)* — must have four sub-sections each with an Art. 6 DSGVO Rechtsgrundlage: Server-Logfiles (Art. 6 Abs. 1 lit. f, 7–14 day retention matching Caddy log rotation), Kontaktformular (Art. 6 Abs. 1 lit. b), Hosting (Hetzner as named subprocessor + AVV reference), Betroffenenrechte (LfDI Baden-Württemberg). Retention periods **must match** Caddy's rotation window.
4. **Contact logfile: no rotation, no size cap, no spam defence** *(Contact Form & Legal + Deployment)* — prefer `tracing_appender::rolling::daily`; Caddy `rate_limit` at ~5 req/min/IP; honeypot `<input name="website">`; `DefaultBodyLimit::max(8192)`; weekly size-alarm systemd timer.
5. **No CSRF state → decision not omission** *(Contact Form & Legal)* — record in PROJECT.md Key Decisions that `/api/contact` is stateless; mitigation is an `Origin`/`Referer` header check rejecting anything not from `manyfold.cc` / `staging.manyfold.cc`, combined with rate-limit + honeypot + body cap.
6. **Tailwind v4 + cargo-leptos drift** *(Brand & Layout)* — cargo-leptos auto-generates a v3-shaped `tailwind.config.js` stub that Tailwind v4 silently ignores; `@source "../src/**/*.rs"` must appear at the top of `style/main.css` or classes are purged in release; pin `LEPTOS_TAILWIND_VERSION`; use `.css` not `.scss`; never `format!` class names.
7. **Three.js WebGL context leaks** *(Brand & Layout fallback + Hero Animation impl)* — Chromium caps tabs at ~16 live WebGL contexts (mobile often 8); every remount without explicit `renderer.dispose()` + `renderer.forceContextLoss()` + canvas removal eats one. Mandatory: `#[cfg(feature="hydrate")]` island with SSR-safe empty mount, `on_cleanup` → `disposeLogoAnimation()`, module-level `AtomicBool HAS_RUN` in addition to `sessionStorage` (handles hot-reload double-mount), SVG fallback ships **before** the Three.js code.
8. **GSAP licensing — Club GSAP plugins** *(Brand & Layout)* — SplitText / MorphSVG / DrawSVG / Physics2D all require paid Club GSAP license. Restrict to core + ScrollTrigger only; CI grep-gate. **Strongly consider dropping GSAP entirely** in favor of pure CSS `@starting-style` + View Transitions API + `IntersectionObserver`. **Decision for the Brand & Layout phase.**
9. **Caddy + Let's Encrypt + staging DNS/rate-limit mistakes** *(Deployment)* — LE rate-limits "failed authorizations" at 5/hour/hostname (silent until hit); set A **and** AAAA for both `staging` and apex in the same DNS update; test against `acme-staging-v02.api.letsencrypt.org` first; staging gets **basic-auth + `X-Robots-Tag: noindex, nofollow`**; run Caddy from the official .deb package.
10. **systemd unit too privileged or too restrictive** *(Deployment)* — use `DynamicUser=yes` + `StateDirectory=manyfold` + `LogsDirectory=manyfold`; hardening floor (`ProtectSystem=strict`, `NoNewPrivileges`, `CapabilityBoundingSet=`, `SystemCallFilter`); `systemd-analyze security` ≤ 2.5; rehearse **two consecutive restarts** with a POST between them (DynamicUser failure only manifests on second restart).

**Plus critical font/GDPR pitfall (cross-cutting):** Self-host fonts under `public/fonts/` — LG München I 2022-01-20 (Az. 3 O 17493/20) confirmed Google Fonts CDN is a GDPR violation.

**Moderate pitfalls worth flagging** (PITFALLS.md §§11–20): site-wide `prefers-reduced-motion` CSS safety net; `sessionStorage` check inside client-only mount closure; favicon + OG image exit criteria; public repo secret hygiene; binary-per-git-SHA symlink rollback; `/-/version` endpoint; Hetzner rDNS set to `manyfold.cc` day 1.

## Cross-Document Corrections (resolved)

The pitfalls research surfaced corrections that landed in PROJECT.md's Key Decisions but were **not yet propagated** to STACK.md / FEATURES.md / ARCHITECTURE.md when those were written. They are authoritative for requirements and roadmap:

| # | Correction | Status |
|---|-----------|--------|
| 1 | **Steuernummer is NOT published in the Impressum** — FEATURES.md §Table Stakes still says "Steuernummer (when issued)" — stale, override. Removes Finanzamt from launch critical path. | Corrected in PROJECT.md; overrides FEATURES.md and ARCHITECTURE.md's dependency diagram |
| 2 | **§5 DDG, not §5 TMG** — TMG repealed 2024-05-14. FEATURES.md still says "§5 TMG" in the Impressum row — stale, override. | Corrected in PROJECT.md; `grep -r TMG` check belongs in Contact Form & Legal phase exit criteria |
| 3 | **Self-host fonts, no Google Fonts CDN** — confirmed GDPR violation. | Codified in PROJECT.md Key Decisions and STACK.md "What NOT to Use" |
| 4 | **Consider dropping GSAP entirely** — Club GSAP plugin licensing; CSS `@starting-style` + View Transitions API viable alternative. | Flagged for Brand & Layout decision |
| 5 | **Three.js WebGL context must be explicitly disposed on component unmount** — `renderer.dispose()` + `forceContextLoss()` + canvas DOM removal + module-level `AtomicBool`. | Codified in ARCHITECTURE.md Pattern 1 and PITFALLS.md §7 |

## Implications for Roadmap

Four-phase structure, folding the 5-wave ARCHITECTURE.md build order.

### Phase 1: Brand & Layout

**Rationale:** Tailwind tokens, the layout shell, the logo SVG, and the Tailwind v4 + cargo-leptos wiring are upstream dependencies of every other component. The logo SVG is a single upstream blocker for three visual features (favicon, OG image, Three.js hero) per FEATURES.md dependency graph.

**Delivers:**
- `cargo leptos watch` green on an empty `<App/>` with Tailwind v4 resolving brand tokens in dev and release
- `style/main.css` with `@import "tailwindcss"; @source "../src/**/*.rs"; @theme { ... }`; `LEPTOS_TAILWIND_VERSION` pinned in `.cargo/config.toml` and CI
- Shared `Layout/Header/Footer` shells with footer Colophon line + GitHub source link + legal anchor placeholders
- `components/logo_svg.rs` inline fold-mark SVG (powers favicon + hero SSR fallback + OG image master)
- Favicon set and OG image (1200×630)
- Self-hosted fonts under `public/fonts/` with `@font-face` + `font-display: swap`
- Static routes `/`, `/projects`, `/contact` with copy, service cards, project cards, mailto link, and **`LegalBlock` placeholder**
- Custom 404 route sharing the Layout shell
- Per-route `leptos_meta` `<Title>` + `<Meta description>`, `<meta og:*>`, Twitter Card tags
- `sitemap.xml` + `robots.txt`
- **Decision logged:** CSS-only transitions vs. GSAP (pitfall 8) — defaulting to CSS-only
- Global `prefers-reduced-motion` CSS safety net
- Semantic HTML + WCAG 2.2 AA baseline
- Mobile responsive verified at 375/768/1440

**Addresses (from FEATURES.md):** all seven hygiene gaps, static content, differentiator labels, accessibility baseline
**Avoids (from PITFALLS.md):** §6 Tailwind v4 drift, §8 GSAP licensing, §11 partial reduced-motion, §13 forgotten favicon/OG, §18 SCSS+@theme mix, establishes SVG fallback for §7
**Gate:** every route renders with JS disabled; release-mode CSS size matches dev; all icon paths return 200; OG validator shows correct card; WCAG spot-check passes

### Phase 2: Contact Form & Legal

**Rationale:** First introduction of server state and first live enforcement of SSR-only-`use`-inside-`#[server]`-body discipline on a small, auditable surface. The legal block is no longer blocked on Finanzamt timing (post-Steuernummer correction) and becomes a launch-blocker content task that can start on day 1 of the phase in parallel with form wiring.

**Delivers:**
- `model/contact.rs` — `ContactMessage` + `validate()`, cfg-free
- `server/contact_log.rs` — `submit_contact` `#[server]` fn with all SSR-only `use` inside body; `tracing_appender::rolling::daily` at `$LOGS_DIRECTORY/contact.log`; `Origin`/`Referer` header check; `DefaultBodyLimit::max(8192)`
- `components/contact_form.rs` — `<div class="..."><ActionForm action=...>...</ActionForm></div>`; aria-live result region; works JS-disabled as native HTML form POST
- Honeypot `<input name="website">` with server-side rejection
- **Compliant Impressum** — `Jasper Seehofer / Manyfold` (§17 HGB), physical address, email, **no Steuernummer, no USt-IdNr line**, §5 DDG citation, no TMG references
- **Compliant Datenschutzerklärung** — four sub-sections (Server-Logfiles Art. 6 f + retention matching Caddy rotation, Kontaktformular Art. 6 b, Hosting Hetzner AVV, Betroffenenrechte + LfDI Baden-Württemberg)
- **Decision logged in PROJECT.md:** "No CSRF token on `/api/contact` — stateless endpoint; mitigated by rate-limit + honeypot + body cap + Origin check"
- Integration test `tests/contact.rs`: valid + invalid payloads + cross-origin rejection
- Repo-wide sweep: `grep -r TMG` returns nothing

**Addresses (FEATURES.md):** contact form, Impressum, Datenschutzerklärung, footer legal links, works-without-JS
**Avoids (PITFALLS.md):** §§1, 2, 3, 4 (app side), 5
**Gate:** form works JS-on/off; logfile contains valid JSONL; cross-origin POST returns 403; 10 MB payload returns 413; legal reference templates (e-recht24 + Händlerbund) cross-checked

### Phase 3: Hero Animation

**Rationale:** Highest-risk component (WASM↔JS boundary, GPU, mobile Safari, hot-reload context leaks). Postponing means the rest of the site is a known-good fallback. Largest source of schedule variance; **cuttable** via the SVG fallback from Phase 1.

**Delivers:**
- `package.json` + `tsconfig.json` + bundling step producing `js/logo_anim.js` from `.ts`
- `js/logo_anim.ts` — no-op first (glue sanity check) → real unfolding low-poly mesh + one-shot timeline
- `wasm_interop/logo_anim.rs` — single `#[wasm_bindgen(module = "/js/logo_anim.js", catch)]` behind `#[cfg(feature = "hydrate")]`
- `components/logo3d.rs` — `Effect` guarded by `prefers-reduced-motion` + `sessionStorage` + module-level `AtomicBool HAS_RUN`; `on_cleanup` → `dispose_logo_animation()`; SSR renders empty `#logo3d-mount` wrapping `LogoSvg` fallback
- `routes/landing.rs` updated to use `Logo3D` in hero

**Addresses (FEATURES.md):** Three.js one-shot unfolding-logo hero (differentiator)
**Avoids (PITFALLS.md):** §7 WebGL context leaks (multi-layered), §12 sessionStorage-before-hydration, anti-patterns 1 and 5
**Gate:** 20 navigations with stable GPU memory in `chrome://gpu`; reduced-motion skips; reload tab twice → animation plays exactly once; JS disabled → SVG fallback; mobile Safari 5-navigation smoke test
**Cut criterion:** if Phase 3 slips more than a week into the launch window, ship Phase 1's SVG fallback as-is and defer Three.js to v1.1

### Phase 4: Deployment

**Rationale:** Deploy last but not on launch day. §9 and §10 have silent-until-you-hit-them failure modes. Staging comes up first with basic-auth + noindex; production cutover is a trivial DNS swap on launch day.

**Delivers:**
- `deploy/manyfold.service` — systemd unit with `DynamicUser=yes`, `StateDirectory=manyfold`, `LogsDirectory=manyfold`, hardening floor (`ProtectSystem=strict`, `NoNewPrivileges`, `CapabilityBoundingSet=`, `SystemCallFilter=@system-service ~@mount @privileged @debug`, `MemoryDenyWriteExecute=yes`, `LockPersonality=yes`, `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`); `systemd-analyze security` score ≤ 2.5 recorded in CLAUDE.md
- `deploy/Caddyfile` — `staging.manyfold.cc` with `basicauth` + `header X-Robots-Tag "noindex, nofollow"` + `rate_limit` on `/api/contact` (5/min/IP) + `encode gzip zstd` + cache headers; initial ACME run against `acme-staging-v02.api.letsencrypt.org` then production
- `deploy/logrotate.d/manyfold` as safety net (`copytruncate`)
- Caddy from the **official `.deb` package**
- DNS: A + AAAA for `staging.manyfold.cc` AND apex `manyfold.cc` in same zone update; `curl -6` verified
- Hetzner rDNS set to `manyfold.cc`
- Binary-per-git-SHA deploy layout: `/opt/manyfold/manyfold-website-<sha>` + symlink `current`; keep last 3 binaries
- `/-/version` endpoint returning git SHA
- Weekly size-alarm systemd timer on contact.log (> 10 MB → fail)
- GitHub Actions CI: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `git-secrets --scan`, optional rsync deploy
- **Two-consecutive-restart rehearsal** with POST between them
- `.gitignore` covers `.env*`/`secrets/`/`*.key`; pre-commit grep for `BEGIN PRIVATE KEY`

**Addresses:** Hetzner CX22 Falkenstein deployment, HTTPS, CI gates, public repo posture
**Avoids (PITFALLS.md):** §§4 (Caddy-side), 9, 10, 14, 15, 16, 19
**Gate:** staging reachable with basic-auth; `curl -I` returns `401` **and** `X-Robots-Tag: noindex, nofollow`; production cert issued against real LE directory only after staging-directory roundtrip; rollback rehearsal works; `systemctl restart manyfold` succeeds twice in a row with a POST between; `systemd-analyze security` ≤ 2.5; `systemctl show caddy -p User` returns `caddy`

### Phase Ordering Rationale

- **Brand & Layout first** — Tailwind tokens + layout shell + logo SVG are dependencies of every other component. Getting Tailwind v4 wiring wrong forces a painful re-audit.
- **Contact Form & Legal second (not last)** — idea doc treated legal as last-blocking on Steuernummer; the correction unblocks it entirely. Launch-critical content should not live in the final phase.
- **Hero Animation third** — highest-risk, must be cuttable. Phases 1+2 give a legally shippable, functionally complete site; Phase 3 is pure differentiator.
- **Deployment fourth** but staging lives early in Phase 4 — the staging environment is where the legal block and contact form are reviewed under real TLS and systemd hardening before production cutover.

### Research Flags

**Needs research during planning (`/gsd-research-phase` candidates):**
- **Phase 2 (Contact Form & Legal)** — Datenschutzerklärung page copy (not just structure) deserves a focused sub-research pass against e-recht24 / it-recht-kanzlei / BfDI
- **Phase 3 (Hero Animation)** — Leptos+Three.js in production is sparse canonical corpus (MEDIUM confidence); focused pass on `wasm-bindgen(module=...)` + TypeScript bundling + `on_cleanup` timing would de-risk the phase. May become unnecessary if CSS-only decision made in Phase 1

**Standard patterns (skip research-phase):**
- **Phase 1 (Brand & Layout)** — Tailwind v4 + cargo-leptos recipe fully pinned in STACK.md and PITFALLS.md §6
- **Phase 4 (Deployment)** — Hetzner + Caddy + systemd well-trodden; STACK.md and PITFALLS.md §§9–10 provide complete recipes

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | **HIGH** | All versions verified against crates.io / npmjs / cargo-leptos main branch source on 2026-04-11; owner-locked |
| Features | **HIGH** | Authoritative from PROJECT.md + idea doc; seven hygiene gaps are universal 2026 table stakes; anti-features defensible |
| Architecture | **HIGH** on Leptos SSR structure and server-fn flow; **MEDIUM** on exact JS-interop module split (opinionated but correct direction) |
| Pitfalls — legal/deployment | **HIGH** | IHK, Händlerbund, e-recht24, it-recht-kanzlei, BfDI, dejure.org, Bundesregierung, Caddy/systemd official docs |
| Pitfalls — Tailwind v4 + cargo-leptos | **MEDIUM** | Evolving; tailwindlabs#15798, #15855; cargo-leptos source read directly |
| Pitfalls — Three.js in Leptos | **MEDIUM** | No canonical post-mortem corpus; synthesized from Three.js WebGL best practices + SPA hydration patterns |

**Overall confidence:** **HIGH** on "should we build it and roughly how" and on "which legal and deployment mistakes to avoid". **MEDIUM** on "will the Three.js hero be delivered on schedule" — hence the Phase 1 SVG fallback.

### Gaps to Address

- **Exact Datenschutzerklärung page copy** — write in Phase 2 cross-referencing e-recht24's Kleinunternehmer template against the PITFALLS.md §3 skeleton; retention numbers must match the Caddy rotation window decided in Phase 4 (**cross-phase dependency: Phase 2 ↔ Phase 4**)
- **Whether GSAP is kept or dropped** — explicit Phase 1 decision gate; recommendation leans toward dropping in favor of CSS `@starting-style` + View Transitions API + `IntersectionObserver`
- **Actual Three.js animation design** — shape and timing are Phase 1 design deliverable, Phase 3 implementation deliverable
- **`staging.manyfold.cc` vs. production cert issuance order** — confirm exact Caddyfile line-swap during Phase 4 rehearsal
- **End-to-end dry run** — not in any phase; recommend half-day rehearsal at end of Phase 4 walking staging → production cutover → DNS swap → cert verification → first public POST → logfile inspection → rollback drill
- **`/gsd-research-phase` for Phase 2 and Phase 3** — decide at roadmap time whether to pre-schedule or run on demand

## Sources

### Primary (HIGH confidence)
- crates.io API (2026-04-11) — `leptos` 0.8.17, `leptos_axum` 0.8.8, `axum` 0.8.8, `cargo-leptos` 0.3.6
- registry.npmjs.org (2026-04-11) — `tailwindcss` 4.2.2, `three` 0.183.2, `gsap` 3.14.2
- github.com/leptos-rs/cargo-leptos `main` — `src/compile/tailwind.rs`, `src/config/version.rs`, `src/ext/exe.rs`, `README.md` (authoritative on v3-shaped stub gotcha)
- github.com/leptos-rs/start-axum `main`
- github.com/caddyserver/caddy/releases — 2.11.2
- Leptos 0.8 book (book.leptos.dev)
- leptos_axum crate docs
- wasm-bindgen guide
- Three.js docs (WebGLRenderer.dispose, scene cleanup)
- systemd.exec(5), DynamicUser, StateDirectory, LogsDirectory
- dejure.org — §5 TMG → DDG transition
- e-recht24.de — Kleinunternehmer Impressum template
- Händlerbund, it-recht-kanzlei, IHK Saarland
- BfDI — logfile handling under DSGVO
- Bundesregierung + BSI Datenschutzerklärung templates
- dsgvo-gesetz.de — Art. 6 DSGVO
- LG München I, 2022-01-20, Az. 3 O 17493/20 — Google Fonts CDN ruling
- /home/jasper/Repositories/manyfold-website/.planning/PROJECT.md (2026-04-11, post-corrections)
- /home/jasper/Repositories/jasper_professional_vault/wiki/meta/manyfold-website-idea.md
- Vault: [[manyfold-branding-research]], [[self-employment-action-plan]], [[manyfold-trademark-clearance]], [[cross-project-memory]], [[wiki-integrated-session-workflow]]

### Secondary (MEDIUM confidence)
- tailwindlabs/tailwindcss discussions #15798 + #15855 — Leptos SSR + Tailwind v4 standalone CLI
- Tailwind v4 2026 Migration guides
- Three.js discourse: WebGLRenderer context lost
- kolbcom, datenschutz.org, AdSimple, dabonline, für-gründer — secondary German legal guidance
- EU/DACH one-person AI/ML consulting site landscape observation (~15 sites, 2025–2026)
- European Accessibility Act (EAA) 2025-06-28 — WCAG 2.2 AA baseline direction

### Tertiary (LOW confidence, noted for validation)
- Exact German prose of Datenschutzerklärung — skeleton HIGH; final copy must be written Phase 2
- `systemd-analyze security` target score on Hetzner CX22 Debian 12 — confirm in Phase 4 rehearsal
- Three.js bundle size after tree-shaking — verify in Phase 3 release build

---
*Research completed: 2026-04-11*
*Ready for roadmap: yes*
*Cross-document corrections codified in PROJECT.md Key Decisions 2026-04-11; this SUMMARY is authoritative where STACK.md / FEATURES.md / ARCHITECTURE.md predate those corrections*
