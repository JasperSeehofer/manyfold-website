# Pitfalls Research

**Domain:** Leptos 0.8 SSR marketing site · Tailwind v4 · Three.js/GSAP · German legal compliance (§5 DDG / GDPR) · Hetzner + Caddy + systemd deployment · Kleinunternehmer
**Researched:** 2026-04-11
**Confidence:** HIGH on legal/deployment (authoritative German legal sources, systemd docs); MEDIUM on Tailwind v4 + cargo-leptos (evolving, 2025-2026 discussions); MEDIUM on Three.js-in-Leptos specifics (no canonical Leptos+Three.js post-mortem corpus — synthesized from Three.js best practices and SPA hydration patterns).

> Scope note: Leptos 0.8 language-level gotchas (`.unwrap()` in WASM, SSR-only `use` placement, server-fn URL hashing, `ActionForm` class prop, `:3000/:3001` watch convention) are already codified in `CLAUDE.md` and not repeated here. This document focuses exclusively on the new terrain: Tailwind v4 interop, Three.js/GSAP glue, §5 DDG / DSGVO compliance, and Hetzner/Caddy/systemd deployment.

---

## Critical Pitfalls

### Pitfall 1: Publishing Steuernummer in the Impressum

**What goes wrong:**
The idea doc and `CLAUDE.md` both plan for the Impressum to include "Gewerbe Steuernummer (placeholder until Finanzamt issues it)". This is the wrong identifier. German legal guidance (IHK, Händlerbund, e-recht24, it-recht-kanzlei) is unambiguous: the **Steuernummer should not be published in the Impressum**. It is an internal identifier between the taxpayer and the Finanzamt, and publishing it invites identity-misuse and phishing. §5 DDG (formerly §5 TMG) only mandates the **USt-IdNr.** (or the newer Wirtschafts-Identifikationsnummer) *if one has been issued*. A Kleinunternehmer under §19 UStG who has not applied for a USt-IdNr. simply **omits that line entirely** — no placeholder, no Steuernummer substitute.

**Why it happens:**
The Steuernummer arrives first (in the Finanzamt questionnaire response), feels "official", and is the most visible tax identifier. Template generators written pre-DDG sometimes still list it. Jasper's idea doc was drafted under this misconception and has propagated into `PROJECT.md` and `CLAUDE.md`.

**How to avoid:**
1. Remove every reference to "Steuernummer in Impressum" from `PROJECT.md`, `CLAUDE.md`, and the idea doc. Replace with: "USt-IdNr. line only if one is later issued; otherwise omit."
2. For Kleinunternehmer with no USt-IdNr., the Impressum has no tax identifier line. The §19 UStG note is a separate courtesy line ("Gemäß §19 UStG wird keine Umsatzsteuer berechnet.") that belongs on invoices, not the Impressum.
3. Use one of the two authoritative reference templates: `e-recht24.de/impressum/13097-impressum-fuer-kleinunternehmer` or `haendlerbund.de/de/leistungen/rechtssicherheit/agb-service/impressum/einzelunternehmer`.
4. Do not block launch on "waiting for Steuernummer" — the Steuernummer is not on the critical path for the public Impressum.

**Warning signs:**
- Impressum draft contains a line labelled "Steuernummer:" or "St-Nr.:"
- Launch is blocked "waiting on Finanzamt" for a field that is not actually required
- Any tax identifier with the format `DE\d{2}/\d{3}/\d{5}` (Steuernummer) rather than `DE\d{9}` (USt-IdNr.)

**Phase to address:**
**Phase: Contact Form & Legal** (Impressum block). Must be corrected before public DNS cutover.

---

### Pitfall 2: §5 TMG is now §5 DDG (naming drift in docs and page copy)

**What goes wrong:**
The Telemediengesetz (TMG) was repealed on **2024-05-14** and replaced by the Digitale-Dienste-Gesetz (DDG). The §5 paragraph numbering survived, but the legal citation on Impressum pages, in code comments, and in planning docs should read `§5 DDG`, not `§5 TMG`. Pages citing the repealed law are not automatically invalid, but they signal out-of-date compliance work and make the site look like it was copy-pasted from a 2022 template. Project docs currently say "§5 TMG" throughout (`PROJECT.md`, `CLAUDE.md`, idea doc).

**Why it happens:**
Training data and older boilerplate overwhelmingly reference TMG. The DDG change is recent and silent in most generators.

**How to avoid:**
1. Global search-and-replace of "§5 TMG" → "§5 DDG" in `PROJECT.md`, `CLAUDE.md`, idea doc, and any roadmap/phase files *after* this research lands.
2. The Impressum page heading may read "Impressum" or "Anbieterkennzeichnung nach §5 DDG" — no mention of TMG.
3. Keep an inline comment in the Impressum component pointing at `dejure.org/gesetze/DDG/5.html` as the authoritative citation.

**Warning signs:**
- Grep for `TMG` in the repo returns non-zero after legal phase is marked done
- Page source references a statute repealed 18+ months ago
- Copy generators used predate May 2024

**Phase to address:**
**Phase: Contact Form & Legal**. Also sweep all planning docs during the same phase.

---

### Pitfall 3: Datenschutzerklärung missing logfile / IP-address / contact-form sections

**What goes wrong:**
The project plans a contact form that "appends to a logfile" and deploys behind Caddy which emits its own access logs containing IP addresses. Under GDPR, *both* of these involve processing of personal data (IP addresses are personal data per CJEU *Breyer*; the contact form collects email + message). A Datenschutzerklärung that only mentions the contact form and forgets server logs — or vice versa — is incomplete. The typical defect: a three-paragraph privacy notice copied from a generator that omits one of three mandatory sub-sections: (a) server logs (Caddy access log), (b) contact form data (what the server fn writes to the logfile), (c) retention periods.

**Why it happens:**
The contact-form-to-logfile flow is unusual (normally it's contact-form-to-database or contact-form-to-email) and does not match any generator template cleanly. Developers see "it's just a logfile, not a DB" and under-document it. Separately, Caddy's access log is invisible to the app developer and easy to forget.

**How to avoid:**
Datenschutzerklärung must have **four** sub-sections, each with a named Rechtsgrundlage:
1. **Server-Logfiles** (Caddy access log): IP, user-agent, timestamp, URL, HTTP status. Rechtsgrundlage: **Art. 6 Abs. 1 lit. f DSGVO** (berechtigtes Interesse — operational security, attack mitigation). Retention: typically 7–14 days, documented explicitly. Action: set Caddy `log` block with rolling retention ≤ 14 days, and state the number in the Datenschutzerklärung — the two must match.
2. **Kontaktformular**: fields collected (email, message, optional name), storage location (append-only logfile on the server), purpose (responding to the inquiry). Rechtsgrundlage: **Art. 6 Abs. 1 lit. b DSGVO** (vorvertragliche Maßnahmen) when the inquiry is about consulting services; lit. f as fallback. Retention: "until the inquiry is processed plus statutory retention periods (up to 6 years per §147 AO for business correspondence)".
3. **Hosting**: Hetzner Online GmbH, Falkenstein, DE — name the subprocessor. Include the AVV (Auftragsverarbeitungsvertrag) reference. Hetzner provides a standard AVV at `hetzner.com/legal/order-processing-agreement` — link it or state it has been executed.
4. **Betroffenenrechte**: Auskunft, Berichtigung, Löschung, Widerspruch, Beschwerde bei Aufsichtsbehörde (LfDI Baden-Württemberg).

Also required globally: Verantwortlicher (`Jasper Seehofer / Manyfold`, address, email) — same pairing rule as the Impressum.

**Warning signs:**
- Datenschutzerklärung is shorter than one full page
- No mention of IP addresses, Caddy, or access logs
- No retention period stated in days
- No named subprocessor (Hetzner)
- Contact form section does not say where the data ends up ("Logdatei auf dem Server")
- `Art. 6 Abs.` does not appear at least twice

**Phase to address:**
**Phase: Contact Form & Legal**. The Datenschutzerklärung must be shippable standalone (without requiring the contact form to already work) so that the legal block can be merged ahead of the form implementation.

---

### Pitfall 4: Contact-form logfile has no rotation, no size cap, no spam defence

**What goes wrong:**
"Append to a logfile" sounds trivial until one of these happens:
1. A bot finds the `POST /contact` endpoint and sends 50k requests/day. With no rate-limit, the logfile grows by hundreds of MB per day and eventually fills the CX22's ~40 GB disk, crashing the service (and simultaneously destroying every other file on the server).
2. `logrotate` is configured with the default `create` mode, which **renames the active logfile** out from under the running Axum process. The Rust `File` handle still points at the (now-renamed) old inode, so new writes go to a file nobody is monitoring, and the new "fresh" file stays empty forever.
3. `copytruncate` is used instead, but the app does an `O_APPEND` write mid-truncate, causing interleaved/corrupted entries or silent loss.
4. No spam honeypot / rate-limit means the logfile contains genuine inquiries interleaved with thousands of SEO spam entries, making the "check my contact form" weekly chore actively painful.

**Why it happens:**
Marketing-brochure contact forms are rarely load-tested. "It's just a logfile" skips the operational questions that a DB-backed form would force.

**How to avoid:**
1. **Rate-limit at Caddy level**, not at app level. Caddy's `rate_limit` handler (from the caddy-ratelimit plugin) or a simple `@contact_post { method POST ; path /api/contact }` matcher with throttling. Cap at ~5 req/minute/IP and ~100/day/IP.
2. **Honeypot field** in the HTML form: a hidden `<input name="website">` that real users leave blank; reject server-side if non-empty. No cookies required → no banner required.
3. **Absolute body size limit** on the Axum route (e.g. 8 KiB). A legitimate consulting inquiry is well under 4 KiB.
4. **Logrotate with `create 0640 manyfold adm` + SIGUSR1 reopen**, or — easier and sandbox-friendly — **write via `tracing-appender`'s `rolling::daily`** which handles its own rotation internally and avoids the file-descriptor/logrotate interaction entirely. This is the recommended path: `tracing_appender::rolling::daily("/var/log/manyfold", "contact.log")` with an explicit retention sweep via a nightly systemd timer or `logrotate` in `copytruncate` mode as a safety net.
5. **Size alarm**: a weekly systemd timer that fails (emails root / writes to a canary file) if `/var/log/manyfold/contact.log` exceeds 10 MB — a legitimate form should never accumulate that much.
6. **`fsync` on append** so a crash doesn't silently lose an inquiry.

**Warning signs:**
- `logrotate.conf` entry uses `create` mode without a `postrotate` SIGHUP/SIGUSR1 to the service
- The Axum route has no `ContentLengthLimit` or equivalent
- No Caddy rate-limit block for `/api/contact`
- `du -sh /var/log/manyfold` grows visibly week-over-week on an unlaunched site
- Nightly disk-free check is not set up

**Phase to address:**
**Phase: Contact Form & Legal** (honeypot + body limit + logfile structure) and **Phase: Deployment** (Caddy rate-limit, logrotate, size alarm). Split across the two phases — do not conflate.

---

### Pitfall 5: Contact form relies on session-based or DB-backed anti-forgery, neither of which exist

**What goes wrong:**
With no database and no session middleware, the obvious CSRF defences (double-submit cookie, session-bound token) aren't available. A developer who instinctively reaches for `axum-csrf` or `leptos_use`'s CSRF helpers will pull in session state the project promised not to have. The alternative — "it's just a marketing form, don't bother" — is defensible for the specific flow (form appends to a logfile, no state change an attacker benefits from), but it still needs to be a **recorded decision**, not an omission.

**Why it happens:**
Server-functions in Leptos feel like "normal POST endpoints" and trigger CSRF reflex. The no-DB constraint silently takes CSRF off the menu without anyone deciding so.

**How to avoid:**
1. Record the decision in `PROJECT.md`'s Key Decisions: "No CSRF token on `/api/contact` — the endpoint has no state-changing effect on Jasper's account; abuse is handled by rate-limit + honeypot + body-size cap. Same-origin is enforced by a strict `SameSite=Lax` + `Origin` header check in the server fn."
2. Implement an **`Origin` / `Referer` header check** in the server fn: reject the POST if the `Origin` header does not match `https://manyfold.cc` or `https://staging.manyfold.cc`. This is stateless, cheap, and blocks the overwhelming majority of cross-origin abuse.
3. Server-function path should be stable-or-discovered (already in known pitfalls) — a hardcoded URL that breaks on recompile makes the Origin check pointless because nothing reaches the endpoint anyway.

**Warning signs:**
- `Cargo.toml` gains an `axum-csrf` or session-store dependency
- Contact form tests can POST successfully with `Origin: https://evil.example`
- No decision record explaining the absence of a CSRF token

**Phase to address:**
**Phase: Contact Form & Legal**.

---

### Pitfall 6: Tailwind v4 CSS-first config + cargo-leptos version drift

**What goes wrong:**
Tailwind v4 moved all configuration from `tailwind.config.js` into a CSS `@theme { ... }` block and removed the PostCSS plugin. cargo-leptos knows how to download a Tailwind **standalone CLI** binary and run it against an input file declared by `tailwind-input-file` in `[package.metadata.leptos]`, but it needs the version pinned via **`LEPTOS_TAILWIND_VERSION=v4.1.5`** (or whatever the current v4 release is) — otherwise it may pull an older default that behaves differently. Symptoms:
1. `@theme` block silently ignored → Tailwind classes work but custom design tokens (brand colours, typography) are absent.
2. `content` globbing in v3's config file has no v4 equivalent unless declared with `@source` directives inside the input CSS — forgetting `@source` causes Tailwind to not scan `.rs` files and your classes get purged to nothing in production builds.
3. The `class:` scanner regex from Leptos v3-era cargo-leptos + Tailwind v3 won't detect Leptos's attribute-based class syntax the same way in v4 — class names inside `class:active=move || ...` may be detected, but class names inside Rust string literals built with `format!` are not. (Same caveat existed in v3 but is easier to hit in v4 because there's no `content.transform` escape hatch.)
4. `cargo leptos build --release` succeeds locally but produces a stylesheet missing half the classes because the dev scan included hot-reload artifacts the release scan doesn't see.

**Why it happens:**
Tailwind v4 is new, cargo-leptos's Tailwind integration was originally built for v3, and the combination has a small footprint of ~2025–2026 blog posts and GitHub discussions (tailwindlabs/tailwindcss#15798) with no single canonical tutorial. Most existing Leptos + Tailwind templates on GitHub are still on v3 or don't use the standalone CLI.

**How to avoid:**
1. **Pin the Tailwind version explicitly** via `LEPTOS_TAILWIND_VERSION` in the dev environment and in CI. Record the pinned version in `CLAUDE.md` under Stack.
2. **Put `@source` directives at the top of `style/main.scss`** (or `.css`):
   ```css
   @import "tailwindcss";
   @source "../src/**/*.rs";
   @source "../index.html";
   @theme {
     --color-brand-primary: oklch(...);
     --font-display: "Space Grotesk", sans-serif;
   }
   ```
3. **No dynamic class names.** Use full literal class strings — never `format!("bg-{}-500", color)`. If variants are needed, use Rust match expressions with full literal strings. Add a grep-based CI check: `grep -rnE 'class="[^"]*\{' src/` should return no matches on literal interpolated class names.
4. **Build once in release mode locally before every deploy** and diff the output stylesheet size against the previous release. A sudden drop indicates purge is over-aggressive.
5. **Do not use SCSS features**, just Tailwind v4 CSS. cargo-leptos handles SCSS→CSS compilation but mixing SCSS variables with Tailwind's `@theme` CSS custom properties is a debugging hole. Rename `style/main.scss` → `style/main.css`.
6. **Do not install Tailwind via npm.** The `npm install tailwindcss` path works but defeats the point of the standalone CLI and introduces a second source of truth.

**Warning signs:**
- `cargo leptos build --release` produces a CSS file < 20 KiB when you expect ~40 KiB
- A button that was styled in dev shows up unstyled in prod
- Custom brand colour classes (`bg-brand-primary`) render as `bg-transparent`
- `tailwind.config.js` exists (it shouldn't in v4)
- `LEPTOS_TAILWIND_VERSION` is not set anywhere

**Phase to address:**
**Phase: Brand & Layout** (first place Tailwind is exercised seriously — design tokens defined). Set up the pinned version and `@source` directives before any component work begins.

---

### Pitfall 7: Three.js hero animation creates a WebGL context that is never released

**What goes wrong:**
The plan calls for a one-shot unfolding-logo Three.js animation, gated by `prefers-reduced-motion` and `sessionStorage`. The natural implementation is to create a `WebGLRenderer` inside a Leptos `create_effect` or `on_mount` closure attached to a `<canvas>`. Three classes of failure:

1. **Leak on route change**: Leptos client-side navigation re-mounts the landing page if the user navigates `/ → /projects → /`. Each mount creates a new `WebGLRenderer`, and without explicit `renderer.dispose()` + `renderer.forceContextLoss()` + removal of the `<canvas>` from the DOM, the old GL context stays alive. Chromium limits a tab to ~16 live WebGL contexts; after that, **the oldest is killed** and you see "WARNING: Too many active WebGL contexts. Oldest context will be lost" in devtools. On mobile the limit is much lower (often 8).
2. **Hydration double-play**: If the `<canvas>` appears in the SSR HTML and the hydration pass re-mounts the Three.js setup, the animation runs twice or initializes into a canvas that already has GL state from a previous run. SSR should emit an empty placeholder `<canvas>` (or skip it entirely and inject it client-only), and the Three.js bootstrap should be guarded to run exactly once per mount.
3. **Hot-reload multiplication**: `cargo leptos watch` triggers a WASM reload on edit. Without teardown, every save adds another live context. After ~20 minutes of coding you hit the context cap, the tab starts dropping contexts silently, and you waste an hour debugging "why doesn't my fix work" — it works, but the old context is still displaying.

**Why it happens:**
Three.js has no automatic resource management. The WebGL spec specifically does not guarantee GC-driven context release. Leptos's SSR+CSR lifecycle has multiple mount points and no opinionated "dispose this when the component unmounts" hook outside `on_cleanup`.

**How to avoid:**
1. **Wrap the Three.js bootstrap in a dedicated component** (`<HeroAnimation/>`) that mounts only client-side. Use `#[cfg(feature = "hydrate")]` or a Leptos `Suspense` + `Show` pattern to avoid SSR touching it. The SSR output should render a static SVG fallback of the fully-unfolded logo — also the `prefers-reduced-motion` fallback.
2. **`on_cleanup`**: register a cleanup that calls `renderer.dispose()`, `renderer.forceContextLoss()` *on the raw JS object*, removes the canvas from the DOM, and nulls out the references. Test by navigating away and back 20 times in dev — context count in `chrome://gpu` should stay constant.
3. **Guard with `sessionStorage` as planned, but also with a module-level `static HAS_RUN: AtomicBool`** in the WASM closure. The sessionStorage check is for UX (no repeat animation in the same tab); the atomic is for correctness against hot-reload and double-mount.
4. **Never put Three.js or GSAP imports at module scope.** Lazy-load via dynamic import from within the mount closure so they only enter the bundle when the animation is actually going to run. This also dodges the WASM-top-level-`use` analogue for JS glue.
5. **`.unwrap()` is already banned**, but the WebGL context creation can genuinely return null on devices with no GPU. Handle it: `if let Some(ctx) = canvas.get_context("webgl2")? { ... } else { /* show SVG fallback */ }`.
6. **Animation must complete within 2 seconds and then call `renderer.dispose()`**. A one-shot animation should not keep a GL context alive for the life of the page.

**Warning signs:**
- DevTools console shows "Too many active WebGL contexts"
- `chrome://gpu` shows a growing GPU memory usage on the landing page as you navigate around
- Hero animation visibly plays twice in a row on first load
- Hot-reload makes animations "ghost" (old state visible behind new)
- Mobile Safari crashes the tab after a few navigations

**Phase to address:**
**Phase: Brand & Layout** (SSR fallback SVG decided) and **Phase: Hero Animation** (Three.js component with proper cleanup). The SVG fallback must ship before the Three.js code — order matters, because it's the fallback that lets you defer/cut the Three.js entirely if it's not ready by launch.

---

### Pitfall 8: GSAP licensing — "Club GSAP" and the Business license footgun

**What goes wrong:**
GSAP is free for most uses, but (as of the most recent licence as of 2024+) plugins such as SplitText, MorphSVG, and DrawSVG remain behind "Club GSAP". A consulting brand site is a commercial use, and while the core GSAP tween engine is free-for-commercial since the Webflow acquisition, specific bonus plugins still require a paid licence. Importing one accidentally via `gsap-trial` or a copied CodePen snippet means the production build carries a non-licensed plugin and the "1 per legal entity" Business license concern activates.

**Why it happens:**
Most GSAP tutorials use SplitText or MorphSVG for impressive demos, and the import is one line. "It's on npm" is read as "it's free".

**How to avoid:**
1. Restrict GSAP usage to **core + ScrollTrigger only** (both free-for-commercial as of 2024). No SplitText, no MorphSVG, no DrawSVG, no Physics2D/Inertia.
2. Add a grep-based CI check: `grep -r "gsap/SplitText\|gsap/MorphSVG\|gsap-trial" src/` must return no matches.
3. Record the decision in `CLAUDE.md` under Conventions: "GSAP core + ScrollTrigger only; other plugins require a purchased Club GSAP license."
4. Since usage is already described as "sparse section transitions and micro-interactions", CSS animations are probably sufficient — **strongly consider dropping GSAP entirely** and doing reveals with Tailwind + CSS `@starting-style` / `View Transitions API`. One less npm dependency, one less licensing surface.

**Warning signs:**
- `package.json` (if any) lists `gsap-trial` instead of `gsap`
- Import paths reference `gsap/SplitText` or similar plugin subpaths
- GSAP is used for anything other than simple tween on `translate`/`opacity`

**Phase to address:**
**Phase: Brand & Layout** (decide CSS-only vs. GSAP), **Phase: Hero Animation / Transitions** if GSAP survives.

---

### Pitfall 9: Caddy + Let's Encrypt + staging subdomain — DNS and rate-limit mistakes

**What goes wrong:**
The plan is to front `staging.manyfold.cc` first, then cut over to `manyfold.cc`. Common deployment-day failures:
1. **DNS A/AAAA record for `staging.` is set but `manyfold.cc` (apex) is not yet pointed at the Hetzner IP.** Caddy tries to issue a cert for both (because the site config requests both) and fails repeatedly against LE, consuming rate-limit credit (LE's "failed authorizations" cap is 5 per account per hostname per hour).
2. **IPv6 (AAAA) mismatch**: Hetzner gives a CX22 a real IPv6 address by default; forgetting to publish the AAAA record means LE's validation (which prefers IPv6) intermittently fails, and Caddy falls back to IPv4, but only after a delay.
3. **Caddy started as `root` instead of `caddy` user**: Caddy's APT/systemd packaging runs it under `caddy:caddy` with `CAP_NET_BIND_SERVICE`. A hand-rolled systemd unit that runs Caddy as root "because port 80" works, but defeats sandboxing and means the Caddy admin socket is root-owned, and any `caddy reload` from a user shell fails with permission errors (see caddyserver/caddy#5694).
4. **`staging.manyfold.cc` is public but not `noindex`**: Google indexes the staging site, serves it in search results, and now legal & SEO are both wrong.
5. **`caddy reload` silently fails**: Caddy's admin API binds to `localhost:2019` by default. If the service is sandboxed with `ProtectSystem=strict` + `PrivateNetwork=yes`, the reload command from a shell can't reach the API and fails without a clear error.

**Why it happens:**
LE rate-limits are silent until you hit them. IPv6 is invisible until it matters. Caddy's "it just works" reputation hides the permission model.

**How to avoid:**
1. **Set DNS records for both `staging.manyfold.cc` and `manyfold.cc` in the same zone update**, even if the apex is not yet pointing at content. Apex can `CNAME`-flatten to the same record or use a separate A/AAAA pair.
2. **Use Caddy's `on_demand_tls` only if you cannot predict the hostname** — for this project it's known in advance, so prefer the explicit `manyfold.cc, staging.manyfold.cc { ... }` block with `tls jasper@manyfold.cc`.
3. **Staging is password-protected** (HTTP basic auth via Caddy's `basicauth` directive) **and** serves `X-Robots-Tag: noindex, nofollow` globally. Both together.
4. **Run Caddy from the official .deb package** (`apt install caddy` from `caddyserver.com/docs/install`), not a custom systemd unit. The package sets up `caddy:caddy` with correct capabilities.
5. **Test LE issuance against the staging directory first**: `acme_ca https://acme-staging-v02.api.letsencrypt.org/directory` in the Caddyfile, deploy, verify cert chain, then remove the line for prod issuance. This dodges the production LE rate limit during iteration.
6. **Set up IPv6 in the Caddyfile** explicitly; verify with `curl -6 https://manyfold.cc` from an external IPv6-capable host before go-live.

**Warning signs:**
- `journalctl -u caddy` shows repeated "failed to obtain certificate" errors
- `curl -v https://manyfold.cc` shows a self-signed or wrong cert after deploy
- Google's site search `site:staging.manyfold.cc` returns results
- `caddy reload` returns permission errors to the deploy user

**Phase to address:**
**Phase: Deployment** (Caddy + DNS + LE staging roundtrip) and **Phase: Deployment** (noindex / basic-auth for staging). Do the staging ACME directory test in a rehearsal deploy before go-live day.

---

### Pitfall 10: systemd unit runs the Leptos binary with too many privileges (or too few)

**What goes wrong:**
A first-pass `manyfold.service` systemd unit typically runs the binary as `root`, with no sandboxing, and writes the contact logfile to a relative path. Two failure modes:
1. **Too privileged**: a flaw anywhere in the Axum code (even a path-traversal in a static-file fallback) gives an attacker root on the whole CX22, including Caddy's key material and the SSH host keys.
2. **Too restrictive**: a by-the-book hardened unit with `DynamicUser=yes` + `ProtectSystem=strict` + `ProtectHome=yes` + `NoNewPrivileges=yes` + `ReadWritePaths=/var/log/manyfold` *looks* right but fails because `DynamicUser=yes` makes the UID/GID transient, and on the next restart the existing files in `/var/log/manyfold` are owned by a UID that no longer exists, so the service can't open them for append. Silent data loss: every POST to `/api/contact` returns 500.
3. **`ReadWritePaths` is not set** at all, and the service crashes the moment the first inquiry arrives because the logfile directory is read-only under `ProtectSystem=strict`.

**Why it happens:**
Copy-pasting systemd hardening directives from blog posts without understanding the interaction with `DynamicUser` and file ownership. The failure only manifests on the *second* restart, not the first, which is easy to miss during rehearsal.

**How to avoid:**
1. **Use `StateDirectory=manyfold` and `LogsDirectory=manyfold`** instead of hand-managing `/var/log/manyfold`. These are systemd primitives that create and own the directories *as the service user* on every start, and they interoperate correctly with `DynamicUser`.
2. **Write the logfile via `StateDirectory`/`LogsDirectory` paths** from within the Rust code — read `$STATE_DIRECTORY` and `$LOGS_DIRECTORY` env vars, do not hardcode `/var/log/manyfold`.
3. **Recommended hardening floor** (each line decided consciously):
   ```ini
   [Service]
   Type=simple
   DynamicUser=yes
   StateDirectory=manyfold
   LogsDirectory=manyfold
   ExecStart=/opt/manyfold/manyfold-website
   ProtectSystem=strict
   ProtectHome=yes
   PrivateTmp=yes
   NoNewPrivileges=yes
   RestrictNamespaces=yes
   LockPersonality=yes
   MemoryDenyWriteExecute=yes
   RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
   SystemCallFilter=@system-service
   SystemCallFilter=~@mount @privileged @debug
   CapabilityBoundingSet=
   AmbientCapabilities=
   Restart=on-failure
   RestartSec=2s
   ```
4. **Verify with `systemd-analyze security manyfold.service`** — should score ≤ 2.5 ("OK"). Record the score in `CLAUDE.md` under Hosting.
5. **Rehearse a full restart cycle** (stop, start, POST to contact form, read logfile as the service user, stop, start again, POST again). Any of the stages failing means the ownership/sandboxing is wrong.

**Warning signs:**
- `systemd-analyze security manyfold.service` reports "UNSAFE" or score ≥ 5.0
- `ps aux | grep manyfold` shows the binary running as root
- Second restart fails with "Permission denied" on `/var/log/manyfold/contact.log`
- Logfile is owned by a UID that does not exist in `/etc/passwd`

**Phase to address:**
**Phase: Deployment**. Include `systemd-analyze security` in the deploy verification checklist.

---

## Moderate Pitfalls

### Pitfall 11: `prefers-reduced-motion` honored for Three.js but not for GSAP / CSS transitions

`prefers-reduced-motion` gating is planned for the hero animation, but it's easy to forget applying the same gate to the GSAP section reveals, CSS `transition`s, and auto-scroll behaviour. A user with `prefers-reduced-motion: reduce` should see **zero** non-essential motion across the entire site, not just a skipped hero.

**Prevention**: one global CSS block at the top of `style/main.css`:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
Plus any GSAP timeline is wrapped in `if (!matchMedia("(prefers-reduced-motion: reduce)").matches) { ... }`. Phase: Brand & Layout.

---

### Pitfall 12: `sessionStorage` flag check happens before Leptos hydration is complete

The "play hero once per tab" mechanism uses `sessionStorage`. If the check runs at module init (before hydration), `window` or `sessionStorage` may be undefined in certain SSR contexts, or the check runs before the `<canvas>` is in the DOM, causing the animation to silently not run on first visit.

**Prevention**: place the sessionStorage check inside the client-only mount closure, not at module scope. Guard with `if cfg!(target_arch = "wasm32")` if the code is also compiled for SSR. Phase: Hero Animation.

---

### Pitfall 13: Favicon and OG image forgotten until after first DNS cutover

Launch day arrives, the site is live, someone posts the URL in a Slack channel, and the link preview shows a broken-image placeholder (no OG image) and the browser tab shows the default globe icon. This happens because favicons and OG images don't block rendering and aren't part of functional tests.

**Prevention**: add favicon (`.ico`, `.svg`, `apple-touch-icon.png`) and OG image (1200×630, `image/png`, absolute URL in meta) to the "Brand & Layout" phase exit criteria. Verify with `curl -sI https://manyfold.cc/favicon.ico` returning 200 and `https://www.opengraph.xyz/url/...` showing the card. Phase: Brand & Layout.

---

### Pitfall 14: Public GitHub repo leaks server address, secrets, or drafts of Impressum

The repo is public from day zero. Easy leaks:
- `deploy.sh` with the Hetzner IP hardcoded (minor — IPs are public anyway, but invites SSH probes)
- `.env` accidentally committed with mailer credentials (none planned, but temptation will arise)
- Impressum draft containing Jasper's physical address in a commit a week before it's legally required — physical address is fine to publish (it's mandatory in the Impressum), but *committing it* spreads it through git history on mirrors and scrapes.
- `Caddyfile` with the ACME email `jasper@manyfold.cc` (acceptable; it's the contact anyway) vs. a personal address (not acceptable).

**Prevention**: `.gitignore` covers `.env*`, `secrets/`, and `*.key`. Pre-commit hook greps for `BEGIN PRIVATE KEY`, `BEGIN OPENSSH`, `api_key`, `password =`. Deploy config lives in `/etc/manyfold/` on the server, not in the repo. Phase: Deployment.

---

### Pitfall 15: No log of what was actually deployed, no rollback

`rsync`-over-SSH deploy is the simplest thing that works, but the moment something breaks in production, "which commit is live?" is unanswerable. No rollback = a bad deploy is an incident, not a 30-second revert.

**Prevention**:
1. Binary is named `manyfold-website-<git-sha>` on deploy, with a symlink `/opt/manyfold/current → manyfold-website-<sha>`. systemd unit uses the symlink. Rollback is `ln -sf manyfold-website-<old-sha> current && systemctl restart manyfold`.
2. Keep the last 3 binaries on the server.
3. `/api/version` endpoint (or `/-/version`) returns the git SHA. Verify post-deploy with `curl`.
Phase: Deployment.

---

## Minor Pitfalls

### Pitfall 16: Over-indexing staging before production cutover

Even with `noindex`, if a curious visitor shares `staging.manyfold.cc` on Twitter/LinkedIn, the URL starts appearing in link previews and backlink databases. Mitigated by basic-auth on staging (pitfall 9).

### Pitfall 17: `cargo leptos watch` holding the port after a crash

On an unclean exit, port 3000 sometimes stays bound and `cargo leptos watch` refuses to start. `lsof -i :3000` + `kill`. Document in `CLAUDE.md` under Commands.

### Pitfall 18: Tailwind v4 `@theme` block conflicts with SCSS variables

Don't mix them. Pick one. Already in pitfall 6.

### Pitfall 19: Hetzner reverse DNS not set to the hostname

Hetzner defaults rDNS to `static.X.Y.Z.W.clients.your-server.de`. For outbound mail from the server (e.g., systemd failure alerts), this makes the mail look like spam. Set rDNS to `manyfold.cc` in the Hetzner robot panel on day 1.

### Pitfall 20: `oxipng` / `cwebp` pre-commit hook not actually installed, just documented

`CLAUDE.md` says "consider a pre-commit hook". A documented convention with no enforcement becomes a drift source. Either install it or delete the line.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Run systemd service as root "just to get it working" | 10 minutes saved on day 1 | Any RCE becomes a full host takeover; unit is hard to re-harden later without a rewrite | **Never.** Use `DynamicUser=yes` + `StateDirectory` from the first unit file. |
| Skip CSRF because "no state" | Saves wiring a token mechanism | When a second endpoint is added (e.g., newsletter signup) the "no state" assumption silently stops holding | Acceptable for v1 **if** recorded as a decision and paired with Origin-header check + rate-limit + honeypot. |
| Commit a placeholder Impressum with Lorem-ipsum address | Unblocks layout work | Git history permanently contains a non-compliant Impressum; staging with basicauth is the proper mitigation | Only if staging is basic-auth protected and the placeholder is replaced before the first public deploy. |
| `copytruncate` in logrotate | Works without a SIGHUP reopen | Small window of dropped log lines on rotation; corrupted entries possible | Acceptable as fallback; prefer `tracing_appender::rolling::daily` which avoids the problem. |
| Single-file CSS (no SCSS, no @layer) | Keeps tooling trivial | At ~10 components the ordering gets painful, but this site has 3 routes and ~8 components — probably never hits the pain threshold | **Acceptable for this project's scale.** |
| Hardcoded Hetzner IP in `deploy.sh` | Saves 1 line | Doesn't leak much (IPs are public), but hurts if the server is migrated | Acceptable; revisit on any infra change. |
| No automated tests on the contact form | Saves setup cost | Regression on the one revenue-critical endpoint | **Not acceptable.** At minimum a `tests/contact.rs` integration test that POSTs a valid and an invalid payload and asserts the logfile content. |
| `gsap-trial` in dev "just to prototype" | Lets you try SplitText on a branch | Easy to accidentally merge to main and land a licensing issue | Only on a branch that is never merged; prefer not at all. |

---

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Tailwind v4 + cargo-leptos | Relying on default Tailwind version | Pin via `LEPTOS_TAILWIND_VERSION=v4.x.y` in `.envrc` / CI |
| Tailwind v4 content scanning | Expecting automatic Rust file detection | Explicit `@source "../src/**/*.rs"` in input CSS |
| Three.js in Leptos | Creating renderer at component scope, no cleanup | Create in `on_mount` callback, dispose in `on_cleanup`, force context loss |
| GSAP | Importing plugins from `gsap/*` without checking license | Core + ScrollTrigger only; grep-gate in CI |
| Caddy + Let's Encrypt | Testing against production ACME directly | Use staging ACME directory until cert chain verified, then switch |
| Caddy + systemd | Running Caddy as root "for port 80" | Use the packaged `caddy.service` which sets `CAP_NET_BIND_SERVICE` on the binary |
| Hetzner DNS | Forgetting AAAA records | Set both A and AAAA; verify `curl -6` externally |
| logrotate + append-only log | Using `create` mode with a long-running Rust process | Use `tracing_appender::rolling::daily` *or* `copytruncate` *or* SIGUSR1 reopen hook |
| systemd `DynamicUser` | Combining with a manually-owned log directory | Use `LogsDirectory=manyfold` — systemd handles ownership per restart |
| GitHub Actions SSH deploy | Storing the deploy key as a plain Action secret with broad repo access | Use a dedicated deploy key with `command="rsync …"` restriction in `~/.ssh/authorized_keys` |

---

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Three.js hero keeps GL context alive after animation | GPU mem grows per navigation; "too many contexts" warning | `renderer.dispose()` + `forceContextLoss()` when animation ends | Immediately on mobile Safari; ~20 mounts on desktop Chrome |
| GSAP ScrollTrigger without `.kill()` on route change | Memory leak, ghost scroll handlers firing on the wrong route | Clean up in `on_cleanup` | After first client-side navigation |
| Tailwind v4 production build includes dev-only classes | Stylesheet 2–3× expected size | Build in release mode locally and diff size pre-deploy | Immediately on first prod deploy |
| Leptos SSR without gzip/brotli | 200 KB HTML response instead of 40 KB | Caddy `encode gzip zstd` directive | Slow first contentful paint on mobile |
| Contact logfile grows unbounded | Disk fills → service crashes | Rate-limit + size alarm + rolling appender | When a bot finds the endpoint (days, not years) |
| Fonts loaded from Google Fonts CDN | Third-party request, GDPR violation (Munich ruling), cookie concerns | Self-host fonts under `public/fonts/` with `font-display: swap` | Immediately — legal issue, not performance |

---

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Google Fonts from CDN | **Confirmed GDPR violation** (LG München I, 2022-01-20, Az. 3 O 17493/20) — every visit transmits IP to Google without consent | Self-host fonts; serve `.woff2` from `/public/fonts/` |
| Contact form without body-size cap | Memory exhaustion DoS, disk fill | `axum::extract::DefaultBodyLimit::max(8192)` on the route |
| Contact form without rate-limit | Spam, disk fill, labour cost to triage | Caddy `rate_limit` handler; honeypot; 5 req/min/IP |
| Server running as root | Any RCE = full host | `DynamicUser=yes` + `CapabilityBoundingSet=` |
| SSH password auth enabled on Hetzner | Brute-force attempts succeed eventually | `PasswordAuthentication no`, key-only auth, `fail2ban` or Caddy rate-limit on SSH via firewall |
| Caddy logs IP addresses indefinitely | GDPR violation (unnecessary retention) | Roll access logs every 7–14 days; document retention in Datenschutzerklärung |
| Impressum missing mandatory fields | Abmahnung (formal warning, ~€800–€2000 costs) | Use reference template; verify against e-recht24 checklist |
| Brand-only name on Impressum | Abmahnung under §17 HGB / §5 DDG | Always `Jasper Seehofer / Manyfold` |
| Public GitHub repo with secrets in history | Credential exposure | `git-secrets` pre-commit; rotate anything that lands |
| Server-function endpoint accepts cross-origin POST | CSRF against contact form (low damage, but still) | `Origin` header check in the server fn |

---

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Hero animation re-plays on every visit | Annoying, looks broken | `sessionStorage` gate (planned) + `AtomicBool` module guard |
| Animation blocks content below the fold | User can't scroll past for 2 seconds | Animation runs at most 2s; content is rendered and scrollable *during* the animation |
| No `prefers-reduced-motion` fallback | Vestibular disorder users get migraine triggers | Global `@media (prefers-reduced-motion: reduce)` + static SVG fallback for the hero |
| Contact form has no success/failure feedback | User doesn't know if their message was received | `ActionForm` with `pending` + `version` state → "Sent, Jasper will respond within 48h" |
| Contact form has no JS fallback | User with JS disabled gets a broken form | `ActionForm` posts as a real HTML form fallback; server fn returns a rendered confirmation page |
| Footer links to Impressum and Datenschutzerklärung are below the fold on mobile | Users can't find legal pages (also a compliance issue — they must be "leicht erkennbar und unmittelbar erreichbar") | Footer is sticky or at least present on all three routes at a fixed location; both links in plain text, not icons |
| English-only but Impressum is in German | Visitors confused; on the other hand, Impressum should be in the language the business operates in (German for a German Gewerbe) | Keep Impressum in German (legal requirement), rest of site in English, add a German-language heading "Impressum" which is universally understood |
| Favicon missing → ugly tab icon | Looks amateurish | Ship favicon + apple-touch-icon in the same phase as the logo |

---

## "Looks Done But Isn't" Checklist

- [ ] **Impressum:** Often missing USt-IdNr. **omission decision** (i.e., explicitly not listed because not issued) — verify no "Steuernummer" or "USt-ID: tbd" lines remain.
- [ ] **Impressum:** Often missing "Jasper Seehofer / Manyfold" **paired** name — verify brand alone never appears as the legal entity.
- [ ] **Impressum:** Often cites "§5 TMG" after the 2024 DDG rename — verify grep for `TMG` returns nothing.
- [ ] **Datenschutzerklärung:** Often missing server-logfile section — verify Caddy access log + retention period + Rechtsgrundlage are all stated.
- [ ] **Datenschutzerklärung:** Often missing Hetzner-as-subprocessor disclosure and AVV reference — verify both present.
- [ ] **Contact form:** Often missing body-size cap — verify with `curl -X POST ... --data-binary @10mb.bin` returns 413.
- [ ] **Contact form:** Often missing honeypot field — verify hidden `<input name="website">` in the HTML and server-side rejection logic.
- [ ] **Contact form:** Often missing Origin-header check — verify that a POST with `Origin: https://evil.example` is rejected.
- [ ] **Contact form:** Often missing JS-disabled fallback — verify form submission works in a JS-disabled browser.
- [ ] **Three.js hero:** Often missing `on_cleanup` disposal — verify GPU context count is stable across 20 client-side navigations (chrome://gpu).
- [ ] **Three.js hero:** Often missing `prefers-reduced-motion` path — verify the static SVG fallback is shown when the media query matches.
- [ ] **Three.js hero:** Often missing SSR-safe render (no `window` access during SSR) — verify `cargo leptos build` succeeds and no runtime error on first paint.
- [ ] **Tailwind v4:** Often missing `@source` directives → classes purged in release — verify release build size is comparable to dev build.
- [ ] **Tailwind v4:** Often missing `LEPTOS_TAILWIND_VERSION` pin — verify the env var is set in CI and `.envrc`.
- [ ] **GSAP:** Often missing license audit — verify only `gsap` (no `gsap-trial`, no `gsap/SplitText`) in imports.
- [ ] **Fonts:** Often loaded from Google Fonts CDN — verify fonts are self-hosted under `public/fonts/`.
- [ ] **Favicon / OG image:** Often missing — verify `/favicon.ico`, `/favicon.svg`, `/apple-touch-icon.png`, `/og.png` all return 200.
- [ ] **Caddy:** Often issues cert against prod ACME before chain is verified — verify staging ACME was used for the first roundtrip.
- [ ] **Caddy:** Often runs as root in hand-rolled units — verify `systemctl show caddy -p User` returns `caddy`.
- [ ] **systemd:** Often fails the second restart due to `DynamicUser` + manual log directory — verify `systemctl restart manyfold` succeeds twice in a row and the logfile is writable after each.
- [ ] **systemd:** Often has no `systemd-analyze security` baseline — verify score ≤ 2.5 and record in `CLAUDE.md`.
- [ ] **Staging:** Often has no basic-auth and no noindex — verify `curl -I https://staging.manyfold.cc` returns `401` *and* `X-Robots-Tag: noindex, nofollow`.
- [ ] **Deploy:** Often has no version endpoint — verify `curl https://manyfold.cc/-/version` returns the git SHA.
- [ ] **Deploy:** Often has no rollback path — verify the symlink swap + restart produces a working old binary.
- [ ] **Repo:** Often has no pre-commit secret scan — verify `git-secrets --scan` exits 0.

---

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Steuernummer published in Impressum | LOW | Edit page, redeploy; Wayback Machine may have cached — submit a removal request if concerned. Consider requesting a new Steuernummer from the Finanzamt only if actively misused. |
| `§5 TMG` instead of `§5 DDG` in live Impressum | LOW | grep + sed + redeploy |
| Datenschutzerklärung missing logfile section | LOW | Draft the section from the pitfall 3 template, redeploy. No direct legal consequence unless an Abmahnung arrives in the interim. |
| Contact logfile filled the disk | MEDIUM | SSH in, truncate logfile, install rate-limit + rolling appender, redeploy. Audit inquiries since last-known-good for lost messages. |
| WebGL contexts leaking | LOW | Add `on_cleanup` + dispose, redeploy. No user-visible damage if caught in dev. |
| Tailwind v4 classes purged in prod | LOW | Add missing `@source` directives, rebuild, redeploy. Visible within minutes of deploy. |
| Google Fonts CDN in production | MEDIUM | Self-host fonts, swap `<link>` tags, redeploy. Potential Abmahnung exposure — record the fix date and the time-window of exposure for the record. |
| LE rate-limit hit during deploy rehearsal | HIGH | Wait ~1 week for rate limit reset, or use ACME staging directory for iteration in the meantime. No production-side workaround. |
| systemd unit fails second restart | LOW | Switch to `LogsDirectory=manyfold`, remove hand-created `/var/log/manyfold`, re-enable unit. |
| Public repo leaked secret | HIGH | Rotate the secret immediately; `git filter-repo` to scrub history; force-push; notify any third parties. |
| Google indexed staging | MEDIUM | Add basic-auth, set `X-Robots-Tag`, submit removal via Search Console, wait for re-crawl. |
| Caddy running as root | LOW | Switch to packaged unit, `systemctl restart caddy`. Verify nothing depends on the root capability. |

---

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1 — Steuernummer in Impressum | Contact Form & Legal | Grep-check Impressum page for "Steuernummer"; peer-read against `e-recht24.de/impressum/13097` |
| 2 — §5 TMG → §5 DDG | Contact Form & Legal (+ planning-doc sweep) | `grep -r TMG` returns nothing |
| 3 — Incomplete Datenschutzerklärung | Contact Form & Legal | Checklist: four sub-sections present; each has Art. 6 citation; retention periods stated |
| 4 — Logfile rotation & spam | Contact Form & Legal + Deployment | Manual load test: 200 POSTs in 10 seconds; verify rate-limit kicks in; verify rotation works across restart |
| 5 — CSRF / Origin check | Contact Form & Legal | Integration test: POST with evil Origin returns 403 |
| 6 — Tailwind v4 + cargo-leptos | Brand & Layout | Release build size diff; `@source` present; `LEPTOS_TAILWIND_VERSION` pinned |
| 7 — Three.js context leaks | Brand & Layout (fallback) + Hero Animation (impl) | 20-navigation test in Chrome; chrome://gpu memory stable |
| 8 — GSAP licensing | Brand & Layout | Grep-check for `gsap-trial` / `SplitText` / `MorphSVG` |
| 9 — Caddy / LE / staging | Deployment | Staging ACME directory used first; basic-auth on staging; IPv6 verified |
| 10 — systemd hardening | Deployment | `systemd-analyze security` score ≤ 2.5; second-restart test |
| 11 — prefers-reduced-motion global | Brand & Layout | Visual test with OS reduced-motion enabled |
| 12 — sessionStorage SSR guard | Hero Animation | SSR compile succeeds; first-paint no console error |
| 13 — Favicon / OG image | Brand & Layout | All four icon paths return 200; OG validator shows correct card |
| 14 — Repo secret hygiene | Deployment | Pre-commit hook installed; `git-secrets --scan` in CI |
| 15 — Deploy rollback | Deployment | Rollback rehearsal succeeds |
| 16 — Staging indexed | Deployment | `site:staging.manyfold.cc` returns nothing after 7 days |
| 17 — Port 3000 stuck | — (dev ergonomics) | Documented in `CLAUDE.md` |
| 18 — SCSS + @theme mix | Brand & Layout | File is `.css`, not `.scss` |
| 19 — Hetzner rDNS | Deployment | `dig -x $IP` returns `manyfold.cc` |
| 20 — Image optimization hook | Brand & Layout | Hook committed or line removed from `CLAUDE.md` |

---

## Sources

### §5 DDG / Impressum / Kleinunternehmer

- [§ 5 TMG → DDG — dejure.org](https://dejure.org/gesetze/TMG/5.html) (HIGH — authoritative statute text, notes the TMG→DDG transition 2024-05-14)
- [e-recht24: Impressum für Kleinunternehmer](https://www.e-recht24.de/impressum/13097-impressum-fuer-kleinunternehmer.html) (HIGH — one of the two most-cited German legal-text generators; Kleinunternehmer-specific)
- [Händlerbund: Impressum für Klein- & Einzelunternehmer](https://www.haendlerbund.de/de/leistungen/rechtssicherheit/agb-service/impressum/einzelunternehmer) (HIGH — trade association, widely-cited compliance guidance)
- [it-recht-kanzlei: Impressum-Pflichtangaben](https://www.it-recht-kanzlei.de/Thema/impressum-tmg.html) (HIGH — law firm, current with DDG)
- [AdSimple: Impressumpflicht in Deutschland 2026](https://www.adsimple.de/impressumpflicht-in-deutschland-umfassender-leitfaden-fuer-alle-unternehmensformen/) (MEDIUM — guide, confirms DDG rename and that Steuernummer should not be published)
- [dabonline: Aus TMG wird DDG](https://www.dabonline.de/recht/website-impressum-korrekt-tmg-ddg/) (HIGH — German Architects' trade publication, specifically on the TMG→DDG transition)
- [für-gründer: Impressum erstellen 2026](https://www.fuer-gruender.de/wissen/unternehmen-gruenden/website-erstellen/impressum-erstellen/) (MEDIUM — founders' resource; current 2026 context)
- [IHK Saarland: Pflichtangaben im Impressum (PDF)](https://www.saarland.ihk.de/ihk-saarland/Integrale?MODULE=Frontend.Media&ACTION=ViewMediaObject&Media.PK=1313&Media.Object.ObjectType=full) (HIGH — official IHK guidance)
- [Frame-for-Business: USt-IdNr im Impressum](https://frame-for-business.de/blog/umsatzsteuer-identifikationsnummer-im-impressum/) (MEDIUM — specifically addresses the Kleinunternehmer-without-USt-IdNr case)
- [it-recht-kanzlei: Dürfen Kleinunternehmer eine USt-IdNr beantragen?](https://www.it-recht-kanzlei.de/duerfen-kleinunternehmer-umsatzsteueridentifikationsnummer-beantragen.html) (HIGH — confirms the optionality)

### Datenschutzerklärung / DSGVO / Server Logs

- [BfDI: Datenschutzrechtliche Aspekte bei LogFile-Daten](https://www.bfdi.bund.de/DE/Buerger/Inhalte/Telemedien/LogFile_Analyse.html) (HIGH — federal data protection authority, authoritative on logfile handling)
- [Art. 6 DSGVO — dsgvo-gesetz.de](https://dsgvo-gesetz.de/art-6-dsgvo/) (HIGH — statute text)
- [kolbcom: Speicherung von Server-Logfiles nach DSGVO](https://kolbcom.de/zulaessigkeit-speicherung-logfiles-dsgvo/) (MEDIUM — retention guidance, 7–14 day window)
- [datenschutz.org: IP-Adresse 2026](https://www.datenschutz.org/ip-adresse-datenschutz/) (MEDIUM — IP as personal data, Breyer ruling aftermath)
- [Bundesregierung Datenschutzerklärung](https://www.bundesregierung.de/breg-de/service/datenschutzhinweis/datenschutzerklaerung-1532494) (HIGH — reference template from the federal government)
- [BSI Datenschutzerklärung](https://www.bsi.bund.de/DE/Service/Datenschutz/datenschutz_node.html) (HIGH — reference template from the federal office for information security)

### Tailwind v4 + cargo-leptos

- [Leptos SSR with Tailwind v4 — tailwindlabs discussion #15798](https://github.com/tailwindlabs/tailwindcss/discussions/15798) (HIGH — canonical open discussion on the exact integration)
- [Beginner tutorial: Tailwind v4 standalone CLI without Node.js — discussion #15855](https://github.com/tailwindlabs/tailwindcss/discussions/15855) (HIGH — standalone CLI setup)
- [cargo-leptos Tailwind config source](https://docs.rs/cargo-leptos/latest/src/cargo_leptos/config/tailwind.rs.html) (HIGH — actual cargo-leptos handling of Tailwind)
- [Marc / Medium: Leptos + Tailwind + daisyUI without Node.js](https://medium.com/@edgedoval/leptos-can-use-tailwind-css-and-daisyui-without-node-js-8b174e222c60) (MEDIUM — practical walkthrough)
- [Tailwind v4 2026 Migration — DEV.to](https://dev.to/pockit_tools/tailwind-css-v4-migration-guide-everything-that-changed-and-how-to-upgrade-2026-5d4) (MEDIUM — v3→v4 migration gotchas)
- [Tailwind CLI docs](https://tailwindcss.com/docs/installation/tailwind-cli) (HIGH — official)
- [Leptos Book — Styling interlude](https://book.leptos.dev/interlude_styling.html) (HIGH — official Leptos book)

### Three.js / WebGL / Animation Lifecycle

- [Three.js forum: How to fix "WebGLRenderer: Context Lost"](https://discourse.threejs.org/t/how-to-fix-three-webglrenderer-context-lost/66395) (HIGH — primary community discussion)
- [Three.js forum: Too many active WebGL contexts](https://discourse.threejs.org/t/i-have-a-problem-in-warning-too-many-active-webgl-contexts-oldest-context-will-be-lost/41300) (HIGH — covers the context-cap limit)
- [Three.js GitHub #18979: forceContextLoss after isWebGLAvailable](https://github.com/mrdoob/three.js/issues/18979) (HIGH — authoritative on dispose + forceContextLoss pattern)
- [Three.js GitHub #5507: Context loss](https://github.com/mrdoob/three.js/issues/5507) (HIGH — long-running thread on the root cause)
- [Three.js 100 Performance Tips 2026](https://www.utsubo.com/blog/threejs-best-practices-100-tips) (MEDIUM — current best practices)

### Caddy + systemd + Hetzner

- [Leptos Book — Deploying SSR Apps](https://book.leptos.dev/deployment/ssr.html) (HIGH — official deployment guide)
- [TurboCloud: Deploy Rust app on Hetzner VPS](https://turbocloud.dev/book/deploy-rust-app-cloud-server/) (MEDIUM — practical guide)
- [lambrospetrou gist: Zero-downtime deploy with Caddy + systemd on Hetzner](https://gist.github.com/lambrospetrou/aaaa13344f0026d810700f1bd2601cfd) (MEDIUM — widely-cited reference deployment)
- [Caddy #5694: admin API socket permissions + config reload](https://github.com/caddyserver/caddy/issues/5694) (HIGH — specific failure mode)
- [Caddy #6833: Caddy panics when binding systemd socket](https://github.com/caddyserver/caddy/issues/6833) (HIGH — known issue)
- [Hetzner Community: Caddy as Reverse Proxy](https://community.hetzner.com/tutorials/caddy-as-simple-reverse-proxy-and-file-server/) (HIGH — vendor documentation)

### systemd Hardening

- [ArchWiki: systemd/Sandboxing](https://wiki.archlinux.org/title/Systemd/Sandboxing) (HIGH — comprehensive reference)
- [Rocky Linux: systemd Units Hardening](https://docs.rockylinux.org/10/guides/security/systemd_hardening/) (HIGH — current official guide)
- [SUSE: Securing systemd Services](https://documentation.suse.com/smart/security/html/systemd-securing/index.html) (HIGH — vendor guide, authoritative on `DynamicUser` semantics)
- [ageis security-hardening gist](https://gist.github.com/ageis/f5595e59b1cddb1513d1b425a323db04) (MEDIUM — widely-referenced checklist of hardening directives)
- [Open Sourcerers: Optimizing a systemd service for security](https://www.opensourcerers.org/2022/04/25/optimizing-a-systemd-service-for-security/) (MEDIUM — walks through `systemd-analyze security` output)

### Logrotate / File Descriptor Handling

- [Dash0: Mastering Log Rotation in Linux](https://www.dash0.com/guides/log-rotation-linux-logrotate) (HIGH — covers create vs copytruncate tradeoffs)
- [logrotate(8) — Arch manual](https://man.archlinux.org/man/logrotate.8.en) (HIGH — authoritative manpage)
- [logrotate #486: copytruncate not emptying the file](https://github.com/logrotate/logrotate/issues/486) (HIGH — edge case)
- [systemd #38684: Rotate StandardOutput file on log rotation](https://github.com/systemd/systemd/issues/38684) (MEDIUM — systemd-side perspective on reopening)

### Vault cross-references (project-specific)

- `jasper_professional_vault/wiki/meta/manyfold-website-idea.md` — idea doc with legal constraints section (noting the Steuernummer-placeholder misconception that pitfall 1 corrects)
- `jasper_professional_vault/wiki/meta/project-officer.md` — Leptos + Static/Marketing Sites known-pitfalls section (already handles the 5 language-level gotchas)
- `jasper_professional_vault/wiki/analyses/manyfold-branding-research.md` — brand constraints, name pairing rule (§17 HGB)

---
*Pitfalls research for: Leptos 0.8 SSR marketing site with German legal compliance, Tailwind v4, Three.js/GSAP, Hetzner+Caddy+systemd deployment*
*Researched: 2026-04-11*
*Note: One correction embedded in this document (Pitfall 1 — Steuernummer should not be published) contradicts the current `PROJECT.md` and `CLAUDE.md` text; those files should be updated when the Contact Form & Legal phase lands.*
