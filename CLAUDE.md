# Manyfold Website

Marketing website for the **Manyfold** consulting brand — one-person B2B AI/physics consulting, operated as `Jasper Seehofer / Manyfold` under a German Kleingewerbe. One-page-plus-two, SSR-rendered in Rust/Leptos, hosted on Hetzner.

This project is the first end-to-end pilot of the [[project-officer]] wiki-integrated workflow. The strategic brief lives in the wiki at `wiki/meta/manyfold-website-idea.md`; phase state lives in `.planning/ROADMAP.md` (created by `/gsd-new-project --auto`). **Do not duplicate phase lists in this file** — point at `.planning/ROADMAP.md` instead.

## Stack

- Rust nightly (required by cargo-leptos), edition 2024
- Leptos 0.8 SSR on Axum, built with `cargo leptos`
- Tailwind v4 (via cargo-leptos integration)
- GSAP (npm) for sparse section transitions
- Three.js (npm) for a one-shot unfolding-logo hero animation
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
- **Animations honor `prefers-reduced-motion` and run at most once per tab** via a `sessionStorage` flag. No infinite loops, no re-trigger on route change. See [[project-officer]] → Static / Marketing Sites.
- **Image pipeline**: run `oxipng -o 4 -strip all` on PNGs and `cwebp -q 85` on JPGs before commit. Consider a pre-commit hook.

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
- First `/wiki-debrief` of this project is the pilot checkpoint — file template gaps, GSD ↔ wiki friction, and any new patterns encountered during bootstrap.

## Scope guardrails

**Out of scope for v1** — blog, portfolio gallery, client logos, analytics, cookie banner, newsletter signup, social embeds, German translation, Storybook, Docker. If a requirement pushes on any of these, stop and consult the idea document before implementing.
