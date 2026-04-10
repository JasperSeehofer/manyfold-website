# Architecture Research

**Domain:** Leptos 0.8 SSR marketing site (3 routes, no DB, logfile contact form, Three.js hero)
**Researched:** 2026-04-11
**Confidence:** HIGH for Leptos SSR structure and server-fn flow; MEDIUM for the JS-interop isolation pattern (verified against Leptos book + `wasm-bindgen` conventions, but the exact module split is opinionated).

## System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                          Browser                                     │
│                                                                      │
│  ┌─────────────────┐   ┌─────────────────┐   ┌──────────────────┐    │
│  │  Static HTML    │   │  WASM bundle    │   │  JS glue (ESM)   │    │
│  │  (SSR render)   │→  │  (hydration)    │→  │  three.js/gsap   │    │
│  │                 │   │  Rust closures  │   │  (client-only)   │    │
│  └────────┬────────┘   └────────┬────────┘   └────────┬─────────┘    │
│           │                     │                     │              │
│           │                     │  ActionForm POST    │              │
│           │                     ▼                     │              │
└───────────┼──────────────────── │ ────────────────────┼──────────────┘
            │                     │                     │ (never runs
            │  GET /, /projects,  │  POST /api/...hash  │  server-side)
            │  /contact           │                     │
            ▼                     ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      Axum + Leptos server                           │
│                                                                      │
│  ┌──────────────────┐   ┌─────────────────┐   ┌──────────────────┐   │
│  │  leptos_routes   │   │  #[server] fns  │   │  fileserv        │   │
│  │  (SSR renderer)  │   │  (submit_msg)   │   │  (public/, pkg/) │   │
│  └────────┬─────────┘   └────────┬────────┘   └──────────────────┘   │
│           │                      │                                   │
│           │  render <App/>       │  append contact                   │
│           │  → HTML              │  row to logfile                   │
│           ▼                      ▼                                   │
│  ┌──────────────────┐   ┌─────────────────────────────────────────┐  │
│  │  src/app.rs      │   │  /var/log/manyfold/contact.log          │  │
│  │  routes/*        │   │  (JSON-lines, logrotate-managed)        │  │
│  │  components/*    │   └─────────────────────────────────────────┘  │
│  └──────────────────┘                                                │
└──────────────────────────────────────────────────────────────────────┘
           ▲
           │ reverse proxy :3000 → :443 TLS
           │
    ┌──────┴──────┐
    │    Caddy    │  (Hetzner CX22 Falkenstein, systemd)
    └─────────────┘
```

### Component Responsibilities

| Component | Responsibility | Implementation |
|-----------|----------------|----------------|
| `App` (`src/app.rs`) | Router, `<Stylesheet>`, `<Title>`, `<Meta>` | Leptos `Router` + `Routes` + `Route` |
| `Shell` (`src/lib.rs`) | `<!DOCTYPE html>` skeleton, hydration script injection | Leptos `shell` fn consumed by `main.rs` |
| `Header` | Brand wordmark, nav (Home/Projects/Contact) | Pure SSR component, no signals |
| `Footer` | Copyright, legal name pairing, links to `/contact#impressum` | Pure SSR component, no signals |
| `LogoSvg` | Inline SVG fold-mark, usable at favicon scale | Pure SSR component, no JS |
| `Logo3D` | Three.js unfolding animation gated by RM + sessionStorage | **Island**: renders `<div id="logo3d-mount">` SSR, hydrates as client-only island |
| `logo_anim.ts` (glue) | All Three.js/GSAP calls, scene lifecycle, resize, dispose | TypeScript module in `js/`, bundled by cargo-leptos as a sidecar ESM |
| `ContactForm` | `ActionForm` targeting `submit_contact` server fn | SSR + hydrated; field state via Leptos signals; ARIA live region for result |
| `submit_contact` (`#[server]`) | Validate, rate-limit, append JSONL to logfile | `#[server]` fn with `use std::fs::OpenOptions;` **inside** the body |
| `LegalBlock` | Impressum + Datenschutzerklärung long-form copy | Pure SSR component on `/contact`, anchor-linked from footer |
| `Layout` | Header + `<main>{children}</main>` + Footer wrapper | Shared wrapper used by every route |

The only component that participates in client-only execution is `Logo3D`. Everything else is either pure SSR (no hydration cost beyond the framework baseline) or SSR + the single `ActionForm` hydration that Leptos already performs.

## Recommended Project Structure

```
manyfold-website/
├── Cargo.toml                 # leptos, leptos_axum, leptos_meta, leptos_router, axum, tracing
├── package.json               # three, gsap, typescript (devDeps only)
├── tsconfig.json              # target ES2022, module ESNext, strict
├── style/
│   └── main.scss              # @import "tailwindcss"; + @theme tokens for palette
├── public/
│   ├── favicon.svg            # single-color fold mark
│   ├── og-image.png           # oxipng'd
│   └── fonts/                 # woff2, preloaded from <Head>
├── js/
│   ├── logo_anim.ts           # ALL three.js/gsap code lives here; no Rust imports
│   └── logo_anim.d.ts         # ambient decls so Rust wasm-bindgen can reference
├── src/
│   ├── lib.rs                 # hydrate entry (#[cfg(feature="hydrate")]) + shell()
│   ├── main.rs                # #[cfg(feature="ssr")] Axum server, leptos_routes, fileserv
│   ├── app.rs                 # <App/> root: Router, Meta, Title, Layout wrapper
│   ├── routes/
│   │   ├── mod.rs
│   │   ├── landing.rs         # Hero (Logo3D island) + value prop + 3 service cards
│   │   ├── projects.rs        # 3 project cards (research-synergy, physics-tree, lol-team-companion)
│   │   └── contact.rs         # ContactForm + LegalBlock (Impressum/Datenschutz)
│   ├── components/
│   │   ├── mod.rs
│   │   ├── layout.rs          # Layout wrapper (header + main + footer)
│   │   ├── header.rs          # Header nav
│   │   ├── footer.rs          # Footer with legal anchors
│   │   ├── logo_svg.rs        # Inline SVG fold mark
│   │   ├── logo3d.rs          # Client-only island wrapping the JS glue
│   │   ├── contact_form.rs    # <div><ActionForm>...</ActionForm></div> (class on div!)
│   │   └── legal_block.rs     # Impressum + Datenschutzerklärung
│   ├── server/
│   │   ├── mod.rs             # #[cfg(feature="ssr")] only
│   │   └── contact_log.rs     # submit_contact #[server] fn + JSONL writer
│   ├── model/
│   │   └── contact.rs         # ContactMessage struct, serde, validation (shared SSR+WASM)
│   └── wasm_interop/
│       ├── mod.rs             # Re-exports; cfg-gated to hydrate feature
│       └── logo_anim.rs       # #[wasm_bindgen(module="/js/logo_anim.ts")] extern "C" block
├── .planning/                 # GSD
└── deploy/
    ├── manyfold.service       # systemd unit
    ├── Caddyfile              # reverse proxy + TLS
    └── logrotate.d/manyfold   # rotates contact.log
```

### Structure Rationale

- **`js/` at repo root, not under `src/`:** cargo-leptos copies `assets-dir` to the site root; TypeScript sources live outside the Rust tree so `cargo build` never tries to parse them. The ambient `.d.ts` is only referenced by `wasm_bindgen(module=...)` attributes.
- **`src/server/`** is gated behind `#[cfg(feature = "ssr")]` at the module level so any accidental non-`#[server]` use of `std::fs` gets caught at compile time on the `hydrate` feature build.
- **`src/model/`** is intentionally cfg-free so `ContactMessage` can be constructed in both SSR render and client-side form validation without duplication.
- **`src/wasm_interop/`** isolates every `wasm_bindgen` extern declaration. `Logo3D` in `components/` imports from here — it does not declare externs itself. This keeps the "may panic at runtime" surface in one auditable module.
- **`src/components/logo3d.rs`** is the only component file that uses `#[cfg(feature = "hydrate")]` to gate the JS glue call. On SSR, it renders an empty mount div with `data-reduced-motion-ok="…"`. On hydrate, it reads sessionStorage, checks the media query, and conditionally calls the JS entry point.
- **`deploy/`** ships the non-Rust operational files with the repo so the systemd unit, Caddyfile, and logrotate config are versioned alongside the code they depend on.

## Architectural Patterns

### Pattern 1: Client-Only Island via JS Module Import

**What:** Treat the Three.js hero as an "island" whose entire implementation lives in a TypeScript file. Rust never touches a `three::Scene`; Rust only calls a single `start_logo_animation(mount_id: &str)` function via `wasm-bindgen`.

**When to use:** Any time a heavy JS library has to cooperate with Leptos — Three.js, GSAP, MapLibre, Monaco. Do not try to mirror the library's type system in Rust.

**Trade-offs:**
- (+) Zero panic surface in Rust. The glue file can throw, but errors propagate as `JsValue` that Rust handles with `if let Ok(..)` — never `.unwrap()`.
- (+) TypeScript authors can iterate on the animation without rebuilding WASM.
- (−) Adds a small TS toolchain (tsc or esbuild) invoked pre-`cargo leptos build`.
- (−) Source maps across the Rust↔TS boundary are clumsy.

**Example:**

```rust
// src/wasm_interop/logo_anim.rs
#![cfg(feature = "hydrate")]

use wasm_bindgen::prelude::*;

#[wasm_bindgen(module = "/js/logo_anim.js")]
extern "C" {
    #[wasm_bindgen(js_name = "startLogoAnimation", catch)]
    pub fn start_logo_animation(mount_id: &str) -> Result<(), JsValue>;

    #[wasm_bindgen(js_name = "disposeLogoAnimation", catch)]
    pub fn dispose_logo_animation() -> Result<(), JsValue>;
}
```

```rust
// src/components/logo3d.rs
use leptos::prelude::*;

#[component]
pub fn Logo3D() -> impl IntoView {
    #[cfg(feature = "hydrate")]
    Effect::new(move |_| {
        use crate::wasm_interop::logo_anim;
        use web_sys::window;

        // All fallible calls gated with if let / match — never .unwrap()
        let Some(win) = window() else { return; };

        // prefers-reduced-motion check
        let reduced = win
            .match_media("(prefers-reduced-motion: reduce)")
            .ok()
            .flatten()
            .map(|m| m.matches())
            .unwrap_or(false);
        if reduced { return; }

        // once-per-tab sessionStorage flag
        if let Ok(Some(storage)) = win.session_storage() {
            if matches!(storage.get_item("logo_anim_played"), Ok(Some(_))) {
                return;
            }
            let _ = storage.set_item("logo_anim_played", "1");
        }

        // Fire the JS glue; ignore errors gracefully
        if let Err(e) = logo_anim::start_logo_animation("logo3d-mount") {
            leptos::logging::warn!("logo animation failed: {e:?}");
        }

        on_cleanup(|| {
            #[cfg(feature = "hydrate")]
            {
                let _ = crate::wasm_interop::logo_anim::dispose_logo_animation();
            }
        });
    });

    view! {
        <div
            id="logo3d-mount"
            class="relative aspect-square w-full max-w-sm"
            aria-hidden="true"
        >
            // SSR fallback: inline SVG so JS-disabled users see the static mark
            <crate::components::logo_svg::LogoSvg/>
        </div>
    }
}
```

```typescript
// js/logo_anim.ts — zero Rust dependencies, can be linted/tested in isolation
import * as THREE from "three";
import { gsap } from "gsap";

let scene: THREE.Scene | null = null;
let renderer: THREE.WebGLRenderer | null = null;
let raf = 0;

export function startLogoAnimation(mountId: string): void {
    const mount = document.getElementById(mountId);
    if (!mount) return;
    // ... build scene, play one-shot GSAP timeline, stop RAF on completion
}

export function disposeLogoAnimation(): void {
    if (raf) cancelAnimationFrame(raf);
    renderer?.dispose();
    scene = null;
    renderer = null;
}
```

### Pattern 2: Server Function Writing to Append-Only Log

**What:** The contact form is a Leptos `ActionForm` backed by a `#[server]` function that serialises a validated `ContactMessage` as JSONL and appends it under an `OpenOptions::new().append(true)` handle. All `std::fs`, `std::time`, and `tracing` imports live inside the function body so WASM compilation never sees them.

**When to use:** Any contact form / feedback form / waitlist signup where a DB is overkill and ops wants a grep-friendly artifact.

**Trade-offs:**
- (+) No schema, no migrations, no connection pool.
- (+) logrotate handles retention; operations cost is near zero.
- (−) No queries — reading back requires `jq` on the logfile.
- (−) Concurrent writes depend on OS append atomicity (<4 KiB records on Linux are safe; JSONL fits easily).
- (−) No delivery notification channel — add a one-shot email via `lettre` later if needed.

**Example:**

```rust
// src/model/contact.rs — shared SSR + WASM
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ContactMessage {
    pub name: String,
    pub email: String,
    pub body: String,
}

impl ContactMessage {
    pub fn validate(&self) -> Result<(), &'static str> {
        if self.name.trim().is_empty() { return Err("name required"); }
        if !self.email.contains('@') { return Err("email invalid"); }
        if self.body.trim().len() < 10 { return Err("message too short"); }
        if self.body.len() > 8_000 { return Err("message too long"); }
        Ok(())
    }
}
```

```rust
// src/server/contact_log.rs
use leptos::prelude::*;
use crate::model::contact::ContactMessage;

#[server(SubmitContact, "/api")]
pub async fn submit_contact(
    name: String,
    email: String,
    body: String,
) -> Result<(), ServerFnError> {
    // SSR-only imports INSIDE the function body (CLAUDE.md rule)
    use std::fs::OpenOptions;
    use std::io::Write;
    use std::time::{SystemTime, UNIX_EPOCH};
    use tracing::{info, warn};

    let msg = ContactMessage { name, email, body };
    msg.validate().map_err(|e| ServerFnError::new(e))?;

    let ts = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .map(|d| d.as_secs())
        .unwrap_or(0);

    let line = serde_json::json!({
        "ts": ts,
        "name": msg.name,
        "email": msg.email,
        "body": msg.body,
    }).to_string();

    let path = std::env::var("MANYFOLD_CONTACT_LOG")
        .unwrap_or_else(|_| "/var/log/manyfold/contact.log".to_string());

    let mut f = OpenOptions::new()
        .create(true)
        .append(true)
        .open(&path)
        .map_err(|e| {
            warn!(target: "contact", "open failed: {e}");
            ServerFnError::new("log write failed")
        })?;

    writeln!(f, "{line}").map_err(|e| {
        warn!(target: "contact", "write failed: {e}");
        ServerFnError::new("log write failed")
    })?;

    info!(target: "contact", "contact logged");
    Ok(())
}
```

```rust
// src/components/contact_form.rs — remember: ActionForm has NO class prop
use leptos::prelude::*;
use crate::server::contact_log::SubmitContact;

#[component]
pub fn ContactForm() -> impl IntoView {
    let action = ServerAction::<SubmitContact>::new();
    let pending = action.pending();
    let value = action.value();

    view! {
        <div class="contact-form-wrap mx-auto max-w-xl">
            <ActionForm action=action>
                <label>"Name" <input name="name" required/></label>
                <label>"Email" <input type="email" name="email" required/></label>
                <label>"Message" <textarea name="body" rows="6" required></textarea></label>
                <button type="submit" disabled=move || pending.get()>
                    {move || if pending.get() { "Sending..." } else { "Send" }}
                </button>
            </ActionForm>
            <div role="status" aria-live="polite">
                {move || match value.get() {
                    Some(Ok(())) => "Thanks — I'll reply from jasper@manyfold.cc.".into(),
                    Some(Err(e)) => format!("Error: {e}"),
                    None => String::new(),
                }}
            </div>
        </div>
    }
}
```

### Pattern 3: Layout-Wrapped Routes

**What:** Instead of repeating `<Header/>…<Footer/>` on every page, define a `Layout` component that takes `children` and is mounted once inside `<App/>` above the `<Routes>` block. Every route component returns only its own page content.

**When to use:** Any site where >80% of pages share chrome. Breaks down once some routes need a radically different shell (auth pages, checkout funnels) — not applicable to a 3-route marketing site.

**Trade-offs:**
- (+) One place to change nav, legal footer, and meta tags.
- (+) Keeps route files short and focused on content.
- (−) Adds one component indirection — minor.

```rust
// src/app.rs (sketch)
view! {
    <Stylesheet id="leptos" href="/pkg/manyfold.css"/>
    <Title text="Manyfold — AI & physics consulting"/>
    <Router>
        <Layout>
            <Routes fallback=|| view! { <NotFound/> }>
                <Route path=path!("/") view=Landing/>
                <Route path=path!("/projects") view=Projects/>
                <Route path=path!("/contact") view=Contact/>
            </Routes>
        </Layout>
    </Router>
}
```

## Data Flow

### Request Flow: Static Route (`/`, `/projects`)

```
Browser GET /
   │
   ▼
Caddy :443 → Axum :3000
   │
   ▼
leptos_routes handler
   │
   ▼
App → Layout → Routes → Landing
   │
   ▼  (synchronous SSR render — no async data)
HTML response (includes inline SVG logo + empty #logo3d-mount)
   │
   ▼
Browser parses HTML → paints → loads /pkg/manyfold.{js,wasm}
   │
   ▼
WASM hydrate: Leptos diff-and-attach, Logo3D effect runs
   │
   ▼
Logo3D Effect: check reduced-motion + sessionStorage → import /js/logo_anim.js → startLogoAnimation("logo3d-mount")
```

### Request Flow: Contact Form Submission

```
User fills ContactForm → clicks Send
   │
   ▼
ActionForm intercepts submit (hydrated path) OR native POST (JS-disabled fallback)
   │
   ▼
POST /api/submit_contact_<HASH>   [Leptos-generated URL — never hardcode]
   Content-Type: application/x-www-form-urlencoded
   │
   ▼
Axum route installed by leptos_axum::generate_route_list
   │
   ▼
submit_contact(name, email, body)
   │  validate → reject with ServerFnError on failure
   ▼
OpenOptions::append → writeln JSONL → /var/log/manyfold/contact.log
   │
   ▼
Ok(()) → serialized response
   │
   ▼
Client: action.value().set(Some(Ok(())))
   │
   ▼
aria-live region announces success; form stays mounted for resubmission
```

### State Management

There is effectively none:

- No global store. No context providers beyond what Leptos `Router` and `Meta` already install.
- Signals are strictly local to components that need them (contact form field state, `ServerAction` pending/value).
- No client-side routing cache; every navigation re-renders on the server (acceptable at this scale; sub-20 ms per route).
- `sessionStorage` is used once, by `Logo3D`, as a plain key/value flag — not mirrored to any Leptos signal.

### Key Data Flows

1. **SSR → hydration:** Server renders full HTML with inline SVG fallbacks; WASM bundle attaches event handlers only on `ContactForm` and `Logo3D`. Other components are "dead" after SSR — no hydration cost beyond Leptos's framework overhead.
2. **Contact submit → logfile:** `ActionForm` → `#[server]` fn → `OpenOptions::append` → JSONL. On failure the server returns `ServerFnError`; the client surfaces it via `action.value()`.
3. **JS glue boundary:** Rust `Effect` → `wasm_bindgen` extern → TypeScript module. The boundary is a **one-way fire-and-forget call**; the JS side never calls back into Rust. Errors bubble as `JsValue`, matched with `if let Err`.

## Suggested Build Order

The dependency graph dictates order. Build in these waves:

**Wave 1 — Scaffolding & tokens (no user-visible content yet)**
1. `cargo leptos new` baseline; delete the demo route.
2. `style/main.scss` with Tailwind v4 `@import "tailwindcss"` and a `@theme` block defining the 2–3 brand colors, display/body font tokens.
3. `src/lib.rs` + `src/main.rs` stubs; `cargo leptos watch` green on an empty `<App/>`.
4. `components/layout.rs`, `components/header.rs`, `components/footer.rs` as pure SSR shells (header with placeholder nav, footer with legal name pairing and anchor links). No routes wired yet.
5. `components/logo_svg.rs` — inline SVG fold mark. This is the static fallback for the hero and also powers the favicon.

**Rationale:** Tailwind tokens and the layout shell are dependencies of every subsequent component. Get them right once; all later work inherits the visual system.

**Wave 2 — Static routes (the "works with JS disabled" baseline)**
6. `routes/landing.rs` — hero section using `LogoSvg` (no Three.js yet), value prop, service cards. Wire into `App` router.
7. `routes/projects.rs` — three project cards (research-synergy, physics-tree, lol-team-companion) with copy pulled from the idea doc; GitHub outbound links.
8. `routes/contact.rs` — static version: email address, mailto link, `LegalBlock` placeholder. No form yet.
9. `components/legal_block.rs` — Impressum (with Steuernummer placeholder) + Datenschutzerklärung (pending form).
10. **Gate:** curl each route with JS disabled; verify every requirement box 1-2 of PROJECT.md ticks except hero animation and contact form.

**Rationale:** By the end of Wave 2 the site is legally shippable minus the Steuernummer and the dynamic contact form. This is the "safety net" — from here on, every subsequent wave is a pure addition and can be reverted without breaking the baseline.

**Wave 3 — Contact form (stays in SSR-land)**
11. `model/contact.rs` — `ContactMessage` + validation.
12. `server/contact_log.rs` — `submit_contact` `#[server]` fn; write to a dev path (`/tmp/manyfold-contact.log`) behind the `MANYFOLD_CONTACT_LOG` env var.
13. `components/contact_form.rs` — `ActionForm` wrapped in a styled `<div>` (no `class` on the form itself); aria-live result region.
14. Update `routes/contact.rs` to mount `ContactForm`.
15. **Gate:** submit with JS enabled and disabled; tail the logfile; verify JSONL.

**Rationale:** The form is the first thing that introduces server state. Doing it before the Three.js work means the "no WASM panics" CLAUDE.md rule is enforced on a small, auditable surface first.

**Wave 4 — Three.js hero (the only WASM↔JS boundary)**
16. `package.json` with `three` + `gsap`; `tsconfig.json`; scaffold `js/logo_anim.ts` with a no-op `startLogoAnimation` that just sets a background color, to validate the glue.
17. `wasm_interop/logo_anim.rs` with the `#[wasm_bindgen(module=...)]` extern block behind `#[cfg(feature = "hydrate")]`.
18. `components/logo3d.rs` — Effect with reduced-motion + sessionStorage gates; mount div with `LogoSvg` fallback.
19. Replace the static `LogoSvg` on `routes/landing.rs` hero with `Logo3D`.
20. **Gate:** toggle reduced-motion in devtools; reload the tab twice and confirm animation plays exactly once; disable JS and confirm SVG fallback renders.
21. Flesh out `js/logo_anim.ts` with the real unfolding low-poly mesh + GSAP timeline; call `disposeLogoAnimation` on cleanup.

**Rationale:** Three.js is the highest-risk component (WASM↔JS boundary, GPU, browser-specific behaviour). Postponing it means the rest of the site exists in a known-good state to fall back to if the animation has to be cut.

**Wave 5 — Deploy & ops**
22. `deploy/manyfold.service` systemd unit.
23. `deploy/Caddyfile` with `staging.manyfold.cc` and TLS.
24. `deploy/logrotate.d/manyfold` for `/var/log/manyfold/contact.log`.
25. GitHub Actions workflow: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, optional `rsync` deploy step.
26. Smoke-test staging with curl + browser.

**Rationale:** Deploy last, but not on launch day. Staging at Wave 5 leaves Wave 6 (Steuernummer insertion + DNS cutover) as a trivial one-line change.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-100 visitors/day | Current design is appropriate. CX22 idles. |
| 100-10k visitors/day | Still a single binary. Enable Caddy static file caching for `/pkg/*`; add `Cache-Control: public, max-age=31536000, immutable` on hashed assets. |
| 10k+ visitors/day | Likely never, but: split `submit_contact` to its own endpoint with a rate limiter (e.g. `tower-governor`), move log to a dedicated volume, consider a proper queue (NATS) if submissions spike. |

### Scaling Priorities

1. **First bottleneck:** contact-form abuse (spam floods append-only log). Mitigation: `tower-governor` middleware at 1 req/10s per IP + honeypot field + minimum body length (already in `validate`). Add before go-live, not after.
2. **Second bottleneck:** Three.js bundle size on mobile. Mitigation: tree-shake via `import { WebGLRenderer, Scene, PerspectiveCamera, ... } from "three"`; avoid `import * as THREE`.

## Anti-Patterns

### Anti-Pattern 1: Importing Three.js directly in Rust via `web-sys` / `js-sys`

**What people do:** Try to model `THREE.Scene`, `THREE.Mesh`, etc. in Rust using `wasm_bindgen` wrappers or hand-rolled `Reflect::get` calls.
**Why it's wrong:** Every fallible JS-value conversion is a `.unwrap()` or a verbose `match` tree. A single missing property panics the WASM — **freezes the tab**, the exact thing banned in CLAUDE.md. Also leaks the JS library's API churn into Rust compile errors.
**Do this instead:** One extern function `startLogoAnimation(mountId: &str)`. All Three.js types live in TypeScript. Rust knows nothing about meshes.

### Anti-Pattern 2: Top-level `use std::fs;` in `src/server/contact_log.rs`

**What people do:** Hoist imports to the top of the file "for readability".
**Why it's wrong:** Even behind `#[server]`, a top-level `use` of an SSR-only crate will break the `hydrate` feature build with "unresolved import". Painful to diagnose because the error surfaces far from the cause.
**Do this instead:** Keep `use std::fs::OpenOptions;`, `use std::io::Write;`, `use tracing::info;` **inside** the `submit_contact` function body. Trade a repeated `use` in one fn for a build that compiles on both features.

### Anti-Pattern 3: Hardcoding `/api/submit_contact` in tests or JS

**What people do:** Write a fetch-level integration test like `fetch("/api/submit_contact", …)`.
**Why it's wrong:** Leptos appends a hash to server-fn URLs (`/api/submit_contact_A1B2C3`) that changes every recompile.
**Do this instead:** Test via `ServerAction` in a hydrated component test, or discover the endpoint from the generated route list in an SSR integration test. For spam monitoring, match on the handler log line, not the URL.

### Anti-Pattern 4: `<ActionForm class="…">`

**What people do:** Put Tailwind utilities on the `ActionForm` element directly.
**Why it's wrong:** `ActionForm` exposes no `class` prop — compile error or silently-ignored attr depending on Leptos version.
**Do this instead:** Wrap in `<div class="contact-form-wrap …">` and style the wrapper and the form children, not the form itself.

### Anti-Pattern 5: Playing the hero animation on every navigation

**What people do:** Put the Three.js Effect on an already-hydrated component with no session guard, so it replays when the user returns to `/` from `/projects`.
**Why it's wrong:** Noise, battery, motion-sensitivity violation.
**Do this instead:** `sessionStorage` key set on first play; checked in the Effect before calling the JS glue. Never cleared for the tab lifetime.

### Anti-Pattern 6: Storing contact submissions only in a Leptos signal

**What people do:** Celebrate the form working in dev because `action.value()` shows a success state, forgetting to verify the logfile has rotated and is writable under systemd's restricted user.
**Why it's wrong:** `/var/log/manyfold/` needs to exist with the service user as owner **before** the systemd unit starts, or `OpenOptions::create(true).append(true)` fails with EACCES.
**Do this instead:** Ship a `deploy/setup.sh` that creates the directory with correct ownership, or use `RuntimeDirectory=manyfold` / `LogsDirectory=manyfold` in the systemd unit so the OS manages the path.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Caddy (reverse proxy) | Caddy config with `reverse_proxy localhost:3000` | Automatic Let's Encrypt for `staging.manyfold.cc` then production apex |
| systemd | Unit file in `deploy/`, `ExecStart=/usr/local/bin/manyfold`, `EnvironmentFile` for LEPTOS_SITE_ADDR and MANYFOLD_CONTACT_LOG | Use `DynamicUser=yes` + `LogsDirectory=manyfold` to avoid manual user creation |
| logrotate | `/etc/logrotate.d/manyfold`, weekly, 12 rotations, copytruncate | copytruncate avoids restarting the binary |
| GitHub Actions (optional) | SSH deploy job that rsyncs `target/release/manyfold` + `target/site/` and `sudo systemctl restart manyfold` | Use deploy key, not PAT |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Rust WASM ↔ TypeScript glue | `wasm_bindgen` extern `catch` fns | One-way calls only; all errors handled with `if let Err` |
| Leptos client ↔ Leptos server | `#[server]` fn + `ServerAction` | Never hardcode generated URLs |
| `components/` ↔ `routes/` | Direct `use` imports | Routes are thin; components hold the markup |
| `model/` ↔ `server/` | `ContactMessage` struct, validation method | `model/` has no cfg gates; reusable on both sides |
| `wasm_interop/` ↔ `components/logo3d.rs` | Rust function call | Only `logo3d.rs` is allowed to import from `wasm_interop` — enforce via review |

## Sources

- Leptos 0.8 book — SSR + hydration model, server functions, `ActionForm` (HIGH confidence; official docs)
- `leptos_axum` crate docs — `generate_route_list`, `LeptosRoutes`, `fileserv` pattern (HIGH)
- `wasm-bindgen` guide — `#[wasm_bindgen(module = "/js/…")]` import-from-JS pattern and `catch` attribute (HIGH)
- Three.js docs — `WebGLRenderer.dispose`, manual scene cleanup on unmount (HIGH)
- GSAP docs — timeline `onComplete` for one-shot animations (MEDIUM — long-standing API, unchanged in years)
- Project CLAUDE.md — `.unwrap()` ban, SSR-only imports inside `#[server]`, `ActionForm` no `class` (HIGH; codified conventions)
- `.planning/PROJECT.md` and `wiki/meta/manyfold-website-idea.md` — scope, routes, legal constraints (HIGH)
- systemd `DynamicUser` + `LogsDirectory` — `systemd.exec(5)` man page (HIGH)

---
*Architecture research for: Leptos 0.8 SSR marketing site with JS-interop hero and logfile contact form*
*Researched: 2026-04-11*
