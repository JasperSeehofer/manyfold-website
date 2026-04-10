# Stack Research — Manyfold Website

**Domain:** Rust/Leptos 0.8 SSR brochureware (3 routes, single-host EU deploy)
**Researched:** 2026-04-11
**Confidence:** HIGH (all versions verified against crates.io / npmjs / GitHub main branch on 2026-04-11; stack is owner-locked, scope is verification only)

The stack is pre-decided in `.planning/PROJECT.md`. This document pins exact versions, documents the cargo-leptos + Tailwind v4 wiring (the single highest-risk integration point), and flags what must NOT be done.

---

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

### Frontend JS (npm, bundled via cargo-leptos `js-dir` + `#[wasm_bindgen(module = "...")]` snippets or plain `<script>` tags in `assets-dir`)

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `three` | **0.183.2** | WebGL for hero unfolding-logo animation | Load only on `/`, gated by `prefers-reduced-motion` + `sessionStorage`, dynamically imported so the homepage still renders without WebGL |
| `gsap` | **3.14.2** | Section-transition micro-interactions | Tree-shakable standard (MIT core). Use `gsap.from()` with `IntersectionObserver`; no ScrollTrigger club plugin needed for v1 |

Both libraries are **not bundled through cargo-leptos**. Place them under `assets/js/` (or use a small `pkg.json` + esbuild/rollup step if you want ES module imports). The simplest v1 path is: put pinned minified copies under `assets/js/vendor/` and reference with `<script type="module">` from the landing template. This keeps the Rust build offline and avoids dragging a Node toolchain into cargo-leptos's build graph.

### Development & Deployment Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| `cargo leptos watch` | Local dev loop | Serves `:3000`, reload channel on `:3001` — open only `:3000` in browser. Document in project CLAUDE.md |
| `cargo fmt --check` | Formatting gate | CI minimum per PROJECT.md |
| `cargo clippy --all-targets -- -D warnings` | Lint gate | CI minimum per PROJECT.md |
| `rsync -avz` over SSH | Deploy | One-liner: build locally with `cargo leptos build --release`, rsync `target/release/manyfold-website` + `target/site/` to the server. Simpler than Actions for v1 |
| Caddy `Caddyfile` | TLS + reverse proxy | Three lines: `staging.manyfold.cc { reverse_proxy 127.0.0.1:3000 }` — Caddy handles ACME |
| `systemctl` unit | Service supervision | `Type=simple`, `Restart=always`, `DynamicUser=yes`, `WorkingDirectory=/srv/manyfold`, env vars `LEPTOS_SITE_ADDR=127.0.0.1:3000` and `LEPTOS_SITE_ROOT=/srv/manyfold/site` |

---

## Critical: Tailwind v4 + cargo-leptos Wiring Recipe

**This is the single highest-risk setup step** because most Leptos + Tailwind tutorials online target Tailwind v3 and the cargo-leptos auto-generated `tailwind.config.js` is a **v3-style config** that is silently ignored by the v4 binary.

### What cargo-leptos 0.3.6 does automatically

1. Reads `tailwind-input-file` from `[package.metadata.leptos]`.
2. Downloads the **Tailwind standalone v4.2.1 native binary** (default, overridable via `LEPTOS_TAILWIND_VERSION=v4.2.2`) from `github.com/tailwindlabs/tailwindcss/releases`.
3. If `tailwind-config-file` is set and the file does not exist, **writes a v3-format `tailwind.config.js` stub** (`module.exports = { content: {...} }`). Under Tailwind v4 this file is **ignored** — it does nothing. If you leave it, new contributors will think config belongs there.
4. Invokes `tailwindcss --input <input> --output <tmp> [--config <config>] [--minify]`.
5. Lightning CSS post-processes the output and writes it to `target/site/pkg/<name>.css`.

### Correct wiring (verified shape)

**`Cargo.toml`** — single-package setup:

```toml
[package]
name = "manyfold-website"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib", "rlib"]

[dependencies]
leptos        = { version = "0.8.17", features = ["nightly"] }
leptos_router = { version = "0.8.17", features = ["nightly"] }
leptos_meta   = { version = "0.8.17" }
leptos_axum   = { version = "0.8.8",  optional = true }
axum          = { version = "0.8.8",  optional = true }
tokio         = { version = "1",      features = ["rt-multi-thread"], optional = true }
console_error_panic_hook = { version = "0.1", optional = true }
wasm-bindgen  = { version = "=0.2.104", optional = true }  # must match cargo-leptos

[features]
hydrate = ["leptos/hydrate", "dep:console_error_panic_hook", "dep:wasm-bindgen"]
ssr     = ["dep:axum", "dep:tokio", "dep:leptos_axum",
           "leptos/ssr", "leptos_meta/ssr", "leptos_router/ssr"]

[profile.wasm-release]
inherits      = "release"
opt-level     = "z"
lto           = true
codegen-units = 1
panic         = "abort"

[package.metadata.leptos]
output-name          = "manyfold-website"
site-root            = "target/site"
site-pkg-dir         = "pkg"
assets-dir           = "public"
site-addr            = "127.0.0.1:3000"
reload-port          = 3001
env                  = "DEV"
bin-features         = ["ssr"]
bin-default-features = false
lib-features         = ["hydrate"]
lib-default-features = false
lib-profile-release  = "wasm-release"

# --- Tailwind v4 wiring ---
tailwind-input-file  = "style/tailwind.css"
# DO NOT set tailwind-config-file. In v4, configuration lives in CSS.
# If left unset, cargo-leptos invokes the CLI without --config and v4 is happy.
```

**`style/tailwind.css`** — Tailwind v4 entry file (replaces v3's `@tailwind base/components/utilities` triple and the entire `tailwind.config.js`):

```css
@import "tailwindcss";

/* Tell v4 where to scan for class names. Replaces v3's `content: []` glob. */
@source "../src/**/*.rs";
@source "../index.html";

/* Brand theme tokens — replaces v3's `theme.extend` in JS. */
@theme {
  --color-paper:    #f5f2ec;   /* near-white cream */
  --color-ink:      #1a1a1a;   /* body text */
  --color-fold:     #c0552a;   /* primary (placeholder, finalize in brand phase) */
  --color-fold-dim: #7a3418;

  --font-display:   "Space Grotesk", ui-sans-serif, system-ui, sans-serif;
  --font-body:      "Inter", ui-sans-serif, system-ui, sans-serif;

  --radius-card:    0.5rem;
}

/* Leptos + Rust class attribute transform:
 * v4 does not need the v3 `transform.rs` hack because @source scans the raw file.
 * The `class:foo=bar` directive in Leptos views lowers to `class="foo"` at runtime
 * and `@source "../src/**/*.rs"` picks up the literal `foo` from the .rs source. */
```

**Version pin (optional but recommended)** — in a `.cargo/config.toml` or an `.env` loaded by cargo-leptos:

```toml
# .cargo/config.toml
[env]
LEPTOS_TAILWIND_VERSION = "v4.2.2"
```

### How to verify the wiring works

1. `cargo leptos watch` — first run downloads the Tailwind v4 binary to `~/.cache/cargo-leptos/`.
2. Add `<p class="text-fold">hello</p>` to a component.
3. Confirm the browser shows the orange text (custom `--color-fold` token applied).
4. Confirm `target/site/pkg/manyfold-website.css` contains the `.text-fold` rule.
5. Confirm there is **no** `tailwind.config.js` in the repo root. If one appears, delete it and ensure `tailwind-config-file` is not set in `Cargo.toml`.

---

## Installation

```bash
# Rust toolchain (nightly is a hard requirement for cargo-leptos with Leptos 0.8 nightly features)
rustup toolchain install nightly
rustup override set nightly        # run inside the repo
rustup target add wasm32-unknown-unknown

# Build tool
cargo install --locked cargo-leptos           # 0.3.6

# First build (downloads Tailwind v4, wasm-bindgen, wasm-opt into ~/.cache/cargo-leptos/)
cargo leptos watch
```

JS vendor files (one-time, checked into `assets/js/vendor/`):

```bash
# From a scratch directory with npm available — only to grab the dist files.
mkdir -p assets/js/vendor
curl -sL https://unpkg.com/three@0.183.2/build/three.module.min.js       -o assets/js/vendor/three.module.min.js
curl -sL https://unpkg.com/gsap@3.14.2/dist/gsap.min.js                  -o assets/js/vendor/gsap.min.js
```

Server install (Hetzner CX22, Debian 12):

```bash
# Caddy 2.11.2 from the official Debian repo
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

---

## Caddy + systemd Reference Shape

**`/etc/caddy/Caddyfile`**:

```caddy
staging.manyfold.cc {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000

    # Cache the WASM/JS/CSS bundle aggressively — cargo-leptos hashes filenames
    @hashed path_regexp ^/pkg/.*\.(wasm|js|css)$
    header @hashed Cache-Control "public, max-age=31536000, immutable"
}

# Redirect apex / www once production domain is live:
# manyfold.cc, www.manyfold.cc { redir https://staging.manyfold.cc{uri} }
```

Caddy v2 handles ACME automatically — no certbot, no cron.

**`/etc/systemd/system/manyfold.service`**:

```ini
[Unit]
Description=Manyfold Leptos SSR
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
DynamicUser=yes
StateDirectory=manyfold
WorkingDirectory=/srv/manyfold
ExecStart=/srv/manyfold/manyfold-website
Environment=LEPTOS_SITE_ADDR=127.0.0.1:3000
Environment=LEPTOS_SITE_ROOT=/srv/manyfold/site
Environment=LEPTOS_ENV=PROD
Restart=always
RestartSec=2
# Hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes

[Install]
WantedBy=multi-user.target
```

Deploy is `rsync target/release/manyfold-website target/site/ user@host:/srv/manyfold/` + `sudo systemctl restart manyfold`.

---

## Alternatives Considered (for the record only — stack is locked)

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Leptos 0.8 SSR | Astro / Hugo / Zola | When you do not want to dogfood Rust; faster for pure static output. Rejected here because the site doubles as a credibility artifact for a Rust consulting brand |
| Axum 0.8 | Actix-web 4 | Actix has higher raw throughput; axum has better Leptos integration and simpler tower middleware story |
| cargo-leptos | Trunk + manual Tailwind CLI | Trunk is client-side only. cargo-leptos is the only serious option for SSR + WASM hydration + Tailwind in one command |
| Tailwind v4 (CLI via cargo-leptos) | Vanilla CSS / Sass | Tailwind's design-token-in-CSS model (v4) aligns perfectly with the "one palette, two typefaces" brand constraint; Sass is still supported by cargo-leptos if preferred |
| Three.js | Babylon.js, raw WebGL, wgpu via WASM | Three is the boring-correct choice for a 1–2 second hero; wgpu would quadruple bundle size |
| GSAP | Motion One, anime.js, CSS `@keyframes` | GSAP's timeline API is overkill for v1 but well-documented. Motion One (8 kB) is the leaner alternative — reconsider in v2 |
| Caddy | nginx + certbot | nginx is more common but requires manual ACME + reloads. Caddy is strictly simpler for single-host |
| systemd unit | Docker / docker-compose | Explicitly rejected in PROJECT.md — single binary on a single host does not benefit from containerisation |
| rsync deploy | GitHub Actions SSH workflow | Actions is nicer once there are multiple contributors. For a solo v1, rsync from the dev machine is faster to set up |

---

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

---

## Version Compatibility Matrix

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `leptos` 0.8.17 | `leptos_axum` 0.8.8, `leptos_router` 0.8.x, `leptos_meta` 0.8.x | All four must track the same minor version |
| `leptos_axum` 0.8.8 | `axum` 0.8.x, `tokio` 1.x | Do not use axum 0.7 — leptos_axum 0.8 consumes axum 0.8 traits |
| `cargo-leptos` 0.3.6 | `wasm-bindgen` **=0.2.104** | cargo-leptos pins this; mismatches fail to link |
| `cargo-leptos` 0.3.6 | Tailwind standalone v4.2.1 default (override to v4.2.2 with `LEPTOS_TAILWIND_VERSION`) | v3 binaries also work but use a different CLI flag shape — do not mix |
| `cargo-leptos` 0.3.6 | Rust nightly (edition 2024) | Stable toolchain works for many projects but the `nightly` feature flag on leptos requires nightly |
| Three.js 0.183.2 | Any modern browser (ES2020+) | No transpile step required if you target `type="module"` |
| GSAP 3.14.2 | All evergreen browsers | Free MIT core is sufficient for v1; ScrollTrigger and premium plugins not needed |
| Caddy 2.11.2 | Let's Encrypt ACME v2 | Automatic, no extra config |

---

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
| gsap 3.14.2 | HIGH | registry.npmjs.org response 2026-04-11 |
| Caddy 2.11.2 | HIGH | GitHub releases API 2026-04-11 |
| systemd unit shape | MEDIUM | Standard Debian 12 patterns; Hetzner CX22 specifics not independently verified today but the shape is the Debian-default for a single Rust binary |
| rsync deploy path | MEDIUM | Standard practice; owner will refine during deploy phase |

---

## Sources

- **crates.io API** (2026-04-11) — verified `leptos` 0.8.17, `leptos_axum` 0.8.8, `axum` 0.8.8, `cargo-leptos` 0.3.6 as current max stable versions
- **registry.npmjs.org** (2026-04-11) — verified `tailwindcss` 4.2.2, `three` 0.183.2, `gsap` 3.14.2
- **github.com/leptos-rs/cargo-leptos** `main` branch (2026-04-11):
  - `README.md` — `[package.metadata.leptos]` reference, `tailwind-input-file` / `tailwind-config-file` semantics, `LEPTOS_TAILWIND_VERSION` env var
  - `src/compile/tailwind.rs` — `tailwind_process()` CLI invocation shape and the v3-format default config stub generated when the config file is missing (the critical gotcha)
  - `src/config/version.rs` — `Tailwind => "v4.2.1"`, `WasmBindgen => "0.2.104"` default pins
  - `src/ext/exe.rs` — confirms Tailwind is downloaded from `github.com/tailwindlabs/tailwindcss/releases`, v4 branch handled explicitly (`version.starts_with("v4")`)
- **github.com/leptos-rs/start-axum** `main` branch — reference `Cargo.toml` shape for single-package Leptos 0.8 Axum project
- **github.com/caddyserver/caddy/releases** — v2.11.2 current stable (2026-04-11)
- **PROJECT.md** (this repo) — owner-locked stack constraints
- **wiki/meta/manyfold-website-idea.md** (professional vault) — Leptos 0.8 gotchas already catalogued in project-officer

---
*Stack research for: Rust/Leptos 0.8 SSR brochureware, single-host EU deploy*
*Researched: 2026-04-11*
