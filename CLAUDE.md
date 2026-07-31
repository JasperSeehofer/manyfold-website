# Manyfold Website

Marketing website for the **Manyfold** consulting brand — one-person B2B AI/physics consulting, operated as `Jasper Seehofer / Manyfold` under a German Kleingewerbe. One-page-plus-two, SSR-rendered in Rust/Leptos, hosted on Hetzner.

This project is the first end-to-end pilot of the [[cross-project-memory]] wiki-integrated workflow. The strategic brief lives in the wiki at `wiki/meta/manyfold-website-idea.md`; phase state lives in `.planning/ROADMAP.md` (created by `/gsd-new-project --auto`). **Do not duplicate phase lists in this file** — point at `.planning/ROADMAP.md` instead.

## Stack

- Rust nightly (required by cargo-leptos), edition 2024
- Leptos 0.8 SSR on Axum, built with `cargo leptos`
- Tailwind v4 (via cargo-leptos integration)
- CSS `@starting-style` + View Transitions API for sparse section transitions (GSAP dropped 2026-04-11 — Club licensing, guardrail G-02)
- Three.js 0.183.2, **vendored** pinned ESM under `assets/js/vendor/` (no CDN), for a one-shot unfolding-logo hero animation
- **No database, no auth, no user sessions, no analytics in v1**

## Architecture

- `src/lib.rs` — hydration entry and `shell()` wrapper
- `src/main.rs` — Axum server, leptos_routes, static fallback
- `src/app.rs` — `<App/>` root and router
- `src/routes/{landing,projects,contact}.rs` — page components
- `src/components/` — shared header, footer, logo
- `style/main.scss` — Tailwind directives + custom tokens
- `public/` — favicon, OG image, fonts
- `.planning/` — GSD roadmap, per-phase plans, state (source of truth for phase progress)

## Conventions

- **`.unwrap()` is banned in any code path that runs in a WASM closure.** Use `if let Some(..)` or `.unwrap_or_default()`. A WASM panic freezes the tab — costs the user real money in lost interactions.
- **SSR-only `use` statements go inside `#[server]` function bodies, never at file top level.** Top-level `use` of a server-only crate (axum, sqlx, ...) breaks WASM compilation.
- **Never hardcode server-fn URLs** in tests or JS glue. Leptos appends a recompile-varying hash suffix. Use the Rust client or discover the URL from the WASM binary if you must.
- **`ActionForm` has no `class` prop.** Wrap it in a `<div>` for styling.
- **Animations honor `prefers-reduced-motion` and run at most once per tab** via a `sessionStorage` flag. No infinite loops, no re-trigger on route change. See [[cross-project-memory]] → Static / Marketing Sites.
- **Image pipeline**: run `oxipng -o 4 -strip all` on PNGs and `cwebp -q 85` on JPGs before commit. Consider a pre-commit hook.

## Design System

Design tokens, color, typography, spacing, and accessibility standards are inherited from the Manyfold wiki:
- Token catalog + Tailwind `@theme` block: `../garden/wiki/concepts/design-system.md`
- Component rules: `../garden/wiki/concepts/ui-guidelines.md`
- Accessibility: `../garden/wiki/concepts/accessibility-standards.md`

This project uses **spacious** density (`py-16`/`py-24` sections, `gap-6` card grids, `text-lg` lead body).

**UI-SPEC.md scope (`/gsd-ui-phase`):** Cover project-specific decisions only — page inventory (landing, projects, contact), hero animation, fold transitions, brand identity elements. Do not re-specify tokens, colors, typography, or accessibility rules already in the wiki.

## Commands

- `cargo leptos watch` → serves on `:3000`, hot-reload on `:3001`
- `cargo leptos build --release` → production bundle
- `cargo fmt --check` / `cargo clippy --all-targets -- -D warnings`
- Health check: `curl -sf http://localhost:3000 > /dev/null && echo ok`

## Legal

- Every page footer links to `/contact`, which includes the §5 TMG Impressum block:
  `Jasper Seehofer / Manyfold`, physical address, contact email, Gewerbe Steuernummer (**placeholder until Finanzamt issues it** — currently blocking public launch), VAT exemption note per §19 UStG (Kleinunternehmerregelung).
- Datenschutzerklärung required once the contact form processes email addresses.
- **Brand name alone is not legal** — always pair with `Jasper Seehofer` on invoices and the Impressum.

## Hosting

- Hetzner CX22 in Falkenstein (EU), Caddy reverse proxy with automatic Let's Encrypt TLS, systemd unit running the Leptos binary.
- Deploy via `rsync` over SSH or a minimal GitHub Actions SSH workflow.
- Staging subdomain first (`staging.manyfold.cc`), then DNS cutover for production.

## Wiki / project-officer connections

- Strategic brief: `wiki/meta/manyfold-website-idea.md` (in the vault)
- Brand research & constraints: `wiki/analyses/manyfold-branding-research.md`
- Cross-project patterns this project consumes: `wiki/meta/project-officer.md` → Leptos + Static / Marketing Sites subsections
- Lifecycle model: `wiki/meta/project-lifecycle.md` (Planning → Bootstrap → Active)
- First `/chronicler` run of this project is the pilot checkpoint — file template gaps, GSD ↔ wiki friction, and any new patterns encountered during bootstrap.

## Scope guardrails

**Out of scope for v1** — blog, portfolio gallery, client logos, analytics, cookie banner, newsletter signup, social embeds, German translation, Storybook, Docker. If a requirement pushes on any of these, stop and consult the idea document before implementing.

<!-- GSD:project-start source:PROJECT.md -->
## Project

**Manyfold Website**

A minimal, SSR-rendered marketing website for **Manyfold**, a one-person B2B AI and physics consulting brand operating as a German Kleingewerbe under the legal name `Jasper Seehofer / Manyfold`. The site is the first public artifact of the brand and the launch vehicle for the Gewerbe soft-launch targeted at **2026-06-05**. It serves European university research groups and industry R&D teams adopting LLM workflows — a prospect reaching the site should understand who Manyfold is, what services are on offer, how to get in touch, and nothing else.

**Core Value:** A prospect who reaches `manyfold.cc` in a browser learns within ten seconds what Manyfold does and has one clear way to contact Jasper — rendered legally, accessibly, and on a budget single-host EU deployment, before the Gewerbe is legally active.

### Constraints

- **Tech stack**: Rust nightly (required by cargo-leptos) · edition 2024 · Leptos 0.8 SSR · Axum · cargo-leptos · Tailwind v4 (via cargo-leptos integration) · CSS `@starting-style` + View Transitions API for sparse section transitions (GSAP dropped 2026-04-11 — Club-plugin licensing, guardrail G-02) · Three.js 0.183.2, vendored as pinned ESM under `assets/js/vendor/` (no npm delivery, no CDN), for the one-shot hero animation — no database, no auth, no user sessions
- **Timeline**: Public soft-launch targeted **2026-06-05** (Week 8 of [[self-employment-action-plan]]). **Not blocked on Steuernummer**: per research/PITFALLS.md, German Kleinunternehmer should *not* publish the Steuernummer on the §5 DDG Impressum — only USt-IdNr is required, and Kleinunternehmer without a USt-IdNr simply omit the line. Finanzamt timing is therefore off the critical path.
- **Hosting**: Hetzner CX22 in Falkenstein (EU) — matches the EU-first value from the vault CLAUDE.md; Caddy reverse proxy with automatic Let's Encrypt TLS; systemd unit for the Leptos binary; `rsync`-over-SSH or a minimal GitHub Actions SSH workflow for deploy
- **Legal**: **§5 DDG** Impressum required before go-live (the Telemediengesetz was repealed 2024-05-14 and replaced by the Digitale-Dienste-Gesetz; every reference to §5 TMG in the idea doc and vault is now stale). Impressum must include `Jasper Seehofer / Manyfold`, physical address, contact email, §19 UStG Kleinunternehmer VAT exemption note. **Steuernummer must NOT be published** — only USt-IdNr is required, and Kleinunternehmer without one omit the line entirely. Datenschutzerklärung required once the contact form processes email addresses (GDPR personal data), with four distinct sub-sections (Server-Logfiles / Kontaktformular / Hosting / Betroffenenrechte) each citing the correct Art. 6 DSGVO Rechtsgrundlage; retention periods in the DSE must match Caddy's log-rotation window
- **Performance**: SSR output must work with JS disabled (aside from hero animation); animations honor `prefers-reduced-motion` and run at most once per tab
- **Repository**: public GitHub at `JasperSeehofer/manyfold-website` (already pushed 2026-04-11); CI minimum is `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` on every commit
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## Recommended Stack — Pinned Versions
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Rust toolchain | `nightly-2026-03-xx` (latest nightly, edition 2024) | Compiler | cargo-leptos requires nightly for `#[component]`/view macro diagnostics and for the `wasm-release` profile tuning; edition 2024 is stable and default in new crates |
| `leptos` | **0.8.17** | Isomorphic SSR framework | Current stable on `0.8.x`; last updated 2026-03-01. 0.8 finalised the new reactive system (`Signal` unification, `Effect::new`, owner-based cleanup) — do not use 0.7 patterns |
| `leptos_axum` | **0.8.8** | Axum integration for Leptos (routes, server fns, fallback handler) | Paired version with `leptos` 0.8.x; provides `LeptosRoutes`, `generate_route_list`, `file_and_error_handler` |
| `leptos_router` | **0.8.x** (matches leptos) | Client + SSR routing | Ships with the leptos org; required for `/`, `/projects`, `/contact` |
| `leptos_meta` | **0.8.x** (matches leptos) | `<Title>`, `<Meta>`, `<Link>` SSR | Required for Impressum/Datenschutz SEO metadata and OG tags |
| `axum` | **0.8.8** | HTTP server under Leptos | leptos_axum 0.8.x targets axum 0.8.x. Do not mix axum 0.7 — the `Handler`/`Router` generics changed |
| `tokio` | **1.x** (latest, features = `["rt-multi-thread"]`) | Async runtime | Standard with axum |
| `cargo-leptos` | **0.3.6** | Build/watch/bundle tool | Current stable (2026-04-08). Handles wasm-bindgen, wasm-opt, Sass, Tailwind standalone CLI download, file hashing, live reload |
| `tailwindcss` (standalone CLI, managed by cargo-leptos) | **v4.2.1** (cargo-leptos default) / **v4.2.2** (latest npm, pin via env) | Utility CSS | cargo-leptos 0.3.6 downloads the native standalone Tailwind binary automatically; v4 config lives in CSS (`@theme`, `@source`), not JS |
| `wasm-bindgen` | **0.2.104** | WASM ⇄ JS interop | Pinned by cargo-leptos 0.3.6 (must match). Do not put a different version in `Cargo.toml`; cargo-leptos will refuse to build |
| `wasm-opt` (Binaryen) | `version_123` (cargo-leptos default) | WASM size optimisation | Auto-downloaded by cargo-leptos for release builds |
| Caddy | **2.11.2** | Reverse proxy + automatic Let's Encrypt TLS | Latest stable; single-binary, native ACME, zero-config HTTPS — perfect for a single-host deploy |
| systemd | host default (Debian 12 / Ubuntu 24.04 on Hetzner) | Process supervision | Single unit file, `Restart=always`, `DynamicUser=yes`, no container overhead |
### Frontend JS (vendored pinned ESM under `assets/js/vendor/` — not npm-delivered at build time, not CDN-loaded at runtime)
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `three` | **0.183.2** | WebGL for hero unfolding-logo animation | **Vendored** as a pinned ESM copy under `assets/js/vendor/` (not npm-bundled, not CDN — see What NOT to Use). Load only on `/`, gated by `prefers-reduced-motion` + `sessionStorage`, dynamically imported so the homepage still renders without WebGL |

*GSAP was dropped 2026-04-11 (Club-plugin licensing trap, guardrail G-02). Section transitions use CSS `@starting-style` + the View Transitions API — no JS animation library.*
### Development & Deployment Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| `cargo leptos watch` | Local dev loop | Serves `:3000`, reload channel on `:3001` — open only `:3000` in browser. Document in project CLAUDE.md |
| `cargo fmt --check` | Formatting gate | CI minimum per PROJECT.md |
| `cargo clippy --all-targets -- -D warnings` | Lint gate | CI minimum per PROJECT.md |
| `rsync -avz` over SSH | Deploy | One-liner: build locally with `cargo leptos build --release`, rsync `target/release/manyfold-website` + `target/site/` to the server. Simpler than Actions for v1 |
| Caddy `Caddyfile` | TLS + reverse proxy | Three lines: `staging.manyfold.cc { reverse_proxy 127.0.0.1:3000 }` — Caddy handles ACME |
| `systemctl` unit | Service supervision | `Type=simple`, `Restart=always`, `DynamicUser=yes`, `WorkingDirectory=/srv/manyfold`, env vars `LEPTOS_SITE_ADDR=127.0.0.1:3000` and `LEPTOS_SITE_ROOT=/srv/manyfold/site` |
## Critical: Tailwind v4 + cargo-leptos Wiring Recipe
### What cargo-leptos 0.3.6 does automatically
### Correct wiring (verified shape)
# --- Tailwind v4 wiring ---
# DO NOT set tailwind-config-file. In v4, configuration lives in CSS.
# If left unset, cargo-leptos invokes the CLI without --config and v4 is happy.
# .cargo/config.toml
### How to verify the wiring works
## Installation
# Rust toolchain (nightly is a hard requirement for cargo-leptos with Leptos 0.8 nightly features)
# Build tool
# First build (downloads Tailwind v4, wasm-bindgen, wasm-opt into ~/.cache/cargo-leptos/)
# From a scratch directory with npm available — only to grab the dist files.
# Caddy 2.11.2 from the official Debian repo
## Caddy + systemd Reference Shape
# Redirect apex / www once production domain is live:
# manyfold.cc, www.manyfold.cc { redir https://staging.manyfold.cc{uri} }
# Hardening
## Alternatives Considered (for the record only — stack is locked)
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Leptos 0.8 SSR | Astro / Hugo / Zola | When you do not want to dogfood Rust; faster for pure static output. Rejected here because the site doubles as a credibility artifact for a Rust consulting brand |
| Axum 0.8 | Actix-web 4 | Actix has higher raw throughput; axum has better Leptos integration and simpler tower middleware story |
| cargo-leptos | Trunk + manual Tailwind CLI | Trunk is client-side only. cargo-leptos is the only serious option for SSR + WASM hydration + Tailwind in one command |
| Tailwind v4 (CLI via cargo-leptos) | Vanilla CSS / Sass | Tailwind's design-token-in-CSS model (v4) aligns perfectly with the "one palette, two typefaces" brand constraint; Sass is still supported by cargo-leptos if preferred |
| Three.js | Babylon.js, raw WebGL, wgpu via WASM | Three is the boring-correct choice for a 1–2 second hero; wgpu would quadruple bundle size |
| CSS `@starting-style` + View Transitions API | GSAP, Motion One, anime.js | No JS animation library in v1 — GSAP was evaluated and dropped 2026-04-11 over the Club-plugin licensing trap (guardrail G-02). Revisit only if a transition genuinely cannot be expressed in CSS |
| Caddy | nginx + certbot | nginx is more common but requires manual ACME + reloads. Caddy is strictly simpler for single-host |
| systemd unit | Docker / docker-compose | Explicitly rejected in PROJECT.md — single binary on a single host does not benefit from containerisation |
| rsync deploy | GitHub Actions SSH workflow | Actions is nicer once there are multiple contributors. For a solo v1, rsync from the dev machine is faster to set up |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|-------------|
| **Tailwind v3 via a separate `npx tailwindcss` process** | Bypasses cargo-leptos's integrated build, breaks the single-command dev loop, forces a Node toolchain dependency, and does not use the new v4 `@theme`/`@source` model | The built-in cargo-leptos Tailwind integration with a v4 input file as documented above |
| **A hand-written `tailwind.config.js`** | In Tailwind v4 the JS config is ignored (a compat shim exists via `@config`, but introduces v3 mental model). cargo-leptos's auto-generated stub is also v3-shaped | CSS-first config: `@import "tailwindcss"; @theme { ... } @source "..."` |
| **Leptos 0.7 APIs** (`create_signal`, `create_effect`, `create_resource`, `create_rw_signal`) | Renamed/restructured in 0.8 — examples older than Q4 2025 will not compile | `signal()`, `Effect::new()`, `Resource::new()`, `RwSignal::new()` — check docs.rs/leptos/0.8.17 |
| **`leptos_start` template older than v0.8** | Pins leptos 0.6/0.7, wrong Cargo.toml shape | `cargo leptos new --git leptos-rs/start-axum` (currently targets 0.8) |
| **`.unwrap()` inside any `#[wasm_bindgen]` closure or client-side Leptos code** | A panic in the WASM tab freezes the tab with no useful stacktrace. Already filed in project-officer | `Result` propagation or explicit `match` with `leptos::logging::warn!` |
| **`use` statements at the top of a file that are SSR-only inside `#[server]` bodies** | Leaks server-only symbols into the hydrate build and breaks wasm compilation. Already filed in project-officer | Place `use` inside the `#[server]` function body |
| **Hardcoding server-fn URLs** | cargo-leptos appends a content hash to server-fn paths that changes every recompile | Use the generated `SomeFn::url()` or call via the `ActionForm`/`ServerAction` abstractions |
| **`<ActionForm class="...">`** | `ActionForm` has no `class` prop in Leptos 0.8 | Wrap in `<div class="...">` or target via parent CSS |
| **Docker / docker-compose for deploy** | Explicit PROJECT.md non-goal; single-binary + systemd is simpler on a CX22 | systemd unit above |
| **nginx + certbot** | 3× the config surface of Caddy for the same outcome | Caddy 2.11.2 |
| **Google Fonts CDN (`fonts.gstatic.com`)** | GDPR: transmits visitor IP to Google. Project is privacy-by-default, no cookie banner | Self-host Space Grotesk / Inter `.woff2` under `assets/fonts/` and declare via `@font-face` |
| **CDN-hosted Three.js / GSAP** (unpkg at runtime) | Same GDPR concern + SPOF on third-party uptime | Vendor pinned copies into `assets/js/vendor/` |
| **Plausible / GA / Matomo / Hotjar in v1** | Triggers cookie banner + Datenschutzerklärung expansion; explicit non-goal | Defer to v2 after validated launch |
| **wasm-bindgen version ≠ the one cargo-leptos 0.3.6 pins (`0.2.104`)** | Mismatched versions cause link errors that are very painful to debug | Pin `wasm-bindgen = "=0.2.104"` in `Cargo.toml` |
| **Edition 2021** | The project owner specified edition 2024, which is stable since Rust 1.85 | `edition = "2024"` |
## Version Compatibility Matrix
| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `leptos` 0.8.17 | `leptos_axum` 0.8.8, `leptos_router` 0.8.x, `leptos_meta` 0.8.x | All four must track the same minor version |
| `leptos_axum` 0.8.8 | `axum` 0.8.x, `tokio` 1.x | Do not use axum 0.7 — leptos_axum 0.8 consumes axum 0.8 traits |
| `cargo-leptos` 0.3.6 | `wasm-bindgen` **=0.2.104** | cargo-leptos pins this; mismatches fail to link |
| `cargo-leptos` 0.3.6 | Tailwind standalone v4.2.1 default (override to v4.2.2 with `LEPTOS_TAILWIND_VERSION`) | v3 binaries also work but use a different CLI flag shape — do not mix |
| `cargo-leptos` 0.3.6 | Rust nightly (edition 2024) | Stable toolchain works for many projects but the `nightly` feature flag on leptos requires nightly |
| Three.js 0.183.2 (vendored ESM) | Any modern browser (ES2020+) | No transpile step required if you target `type="module"` |
| Caddy 2.11.2 | Let's Encrypt ACME v2 | Automatic, no extra config |
## Stack Confidence Assessment
| Component | Confidence | Source |
|-----------|------------|--------|
| Rust nightly / edition 2024 | HIGH | Edition 2024 stabilised in Rust 1.85 (official Rust release notes) |
| leptos 0.8.17 | HIGH | crates.io API response 2026-04-11, max_stable_version |
| leptos_axum 0.8.8 | HIGH | crates.io API response 2026-04-11 |
| axum 0.8.8 | HIGH | crates.io API response 2026-04-11 |
| cargo-leptos 0.3.6 | HIGH | crates.io API response 2026-04-11 |
| Tailwind v4.2.2 (npm) / v4.2.1 (cargo-leptos default) | HIGH | registry.npmjs.org response + cargo-leptos `src/config/version.rs` source on main branch |
| cargo-leptos Tailwind wiring (CSS-first v4) | HIGH | Direct read of `src/compile/tailwind.rs` and `src/config/version.rs` on the main branch — confirms v4 support via `is_linux_musl_env() && version.starts_with("v4")` branch, default `v4.2.1` |
| cargo-leptos generates v3-format `tailwind.config.js` stub (gotcha) | HIGH | Direct read of `create_default_tailwind_config()` in `src/compile/tailwind.rs` |
| wasm-bindgen 0.2.104 pin | HIGH | `src/config/version.rs` default on main |
| three 0.183.2 | HIGH | registry.npmjs.org response 2026-04-11 |
| Caddy 2.11.2 | HIGH | GitHub releases API 2026-04-11 |
| systemd unit shape | MEDIUM | Standard Debian 12 patterns; Hetzner CX22 specifics not independently verified today but the shape is the Debian-default for a single Rust binary |
| rsync deploy path | MEDIUM | Standard practice; owner will refine during deploy phase |
## Sources
- **crates.io API** (2026-04-11) — verified `leptos` 0.8.17, `leptos_axum` 0.8.8, `axum` 0.8.8, `cargo-leptos` 0.3.6 as current max stable versions
- **registry.npmjs.org** (2026-04-11) — verified `tailwindcss` 4.2.2, `three` 0.183.2, `gsap` 3.14.2
- **github.com/leptos-rs/cargo-leptos** `main` branch (2026-04-11):
- **github.com/leptos-rs/start-axum** `main` branch — reference `Cargo.toml` shape for single-package Leptos 0.8 Axum project
- **github.com/caddyserver/caddy/releases** — v2.11.2 current stable (2026-04-11)
- **PROJECT.md** (this repo) — owner-locked stack constraints
- **wiki/meta/manyfold-website-idea.md** (professional vault) — Leptos 0.8 gotchas already catalogued in project-officer
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, or `.github/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
