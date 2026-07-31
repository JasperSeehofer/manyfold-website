# Manyfold Website

## What This Is

A minimal, SSR-rendered marketing website for **Manyfold**, a one-person B2B AI and physics consulting brand operating as a German Kleingewerbe under the legal name `Jasper Seehofer / Manyfold`. The site is the first public artifact of the brand and the launch vehicle for the Gewerbe soft-launch targeted at **2026-06-05**. It serves European university research groups and industry R&D teams adopting LLM workflows — a prospect reaching the site should understand who Manyfold is, what services are on offer, how to get in touch, and nothing else.

## Core Value

A prospect who reaches `manyfold.cc` in a browser learns within ten seconds what Manyfold does and has one clear way to contact Jasper — rendered legally, accessibly, and on a budget single-host EU deployment, before the Gewerbe is legally active.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- v1 scope. Building toward these. Detailed breakdown lives in REQUIREMENTS.md. -->

- [ ] Three SSR routes render cleanly with JS disabled: `/`, `/projects`, `/contact`
- [ ] Visual brand identity established in code: abstract fold-mark logo, 2–3 color palette, one display + one body typeface
- [ ] Landing hero runs a one-shot unfolding-logo Three.js animation gated by `prefers-reduced-motion` and a once-per-tab `sessionStorage` flag
- [ ] Projects page renders cards for `research-synergy`, `physics-tree`, and `lol-team-companion` linking out to their GitHub repos
- [ ] Contact page has an email address, an Axum-backed contact form that appends to a logfile (no database), and a compliant Impressum + Datenschutzerklärung block footer-linked from every page
- [ ] Deployed on a Hetzner CX22 in Falkenstein behind Caddy with automatic Let's Encrypt TLS, running under systemd, fronted by `staging.manyfold.cc` first
- [ ] Public repo at `github.com/JasperSeehofer/manyfold-website` with `cargo fmt --check` + `cargo clippy --all-targets -- -D warnings` enforced on every commit
- [ ] Site serves as the first end-to-end pilot of the project-officer wiki-integrated workflow (vault at `jasper_professional_vault`, idea doc at `wiki/meta/manyfold-website-idea.md`)

### Out of Scope

<!-- Explicit boundaries. Every entry pulled from the idea doc's Non-Goals section. -->

- **Database** — The site is a marketing brochure; a requirement needing a DB is a scope escalation that requires reconsidering v1
- **Authentication / user sessions / accounts** — Not an app
- **Analytics (GA, Plausible, Matomo)** — Privacy-by-default; also removes the need for a cookie banner in v1
- **Cookie banner** — Unneeded without analytics or third-party cookies
- **Blog, portfolio gallery, client logos, testimonials** — No body of work to showcase yet
- **Newsletter signup, social embeds** — Not needed for a launch brochure
- **German translation / multi-language** — English-only for v1; German is a v2 concern
- **JavaScript frameworks beyond minimal glue for the Three.js hero** — SSR output must be functional with JS disabled (aside from the hero animation being skipped). No JS animation library either: GSAP was evaluated and dropped 2026-04-11 (Club-plugin licensing, guardrail G-02) in favour of CSS `@starting-style` + the View Transitions API
- **Storybook / design system** — Premature for a 3-route site
- **Docker / containerization** — systemd + binary is simpler for a single-host Hetzner deploy

## Context

- **First greenfield pilot of the project-officer workflow.** The wiki hooks and `/chronicler` skill (formerly `/wiki-debrief`, then `/scribe-debrief`) have only been exercised on pre-existing repos; Manyfold is the first greenfield project where the officer participates from day zero. Pattern discovery, template gaps, and GSD ↔ wiki friction surfaced during this build are expected outputs, not failure modes. Lessons propagate to [[cross-project-memory]] in the vault.
- **Trademark status:** no registered marks found at DPMA or EUIPO for "Manyfold" in classes 35 and 42 per two independent sweeps ([[manyfold-branding-research]] 2026-04-09; [[manyfold-trademark-clearance]] 2026-04-11). Known trading-name collisions exist (`manyfold.fr` Montpellier design studio; `manyfold.app` Manyfold3D UK open-source 3D file manager) but neither holds a registered mark or operates in our service space. Manual DPMA + EUIPO register searches are still recommended before Gewerbeanmeldung; filing via EUIPO SME Fund (~€215 net) is a Year 1–2 action.
- **Domain plan:** `manyfold.cc` is confirmed available (~€15/yr, register immediately); `manyfold.de` is in Sedo negotiation (€1,200–€4,000 range); fallbacks `manyfold.xyz` (redemption), `manyfold.consulting`, `manyfold.studio` per the branding research.
- **Legal pairing rule:** the brand name alone cannot appear on invoices or the §5 TMG Impressum — must always be `Jasper Seehofer / Manyfold` or `Jasper Seehofer – Manyfold` (§17 HGB / Kleingewerbe rule). Brand-only form is fine in marketing contexts, footers, SEO metadata.
- **Relevant Leptos gotchas already filed** in [[cross-project-memory]]: `.unwrap()` ban in WASM closures, SSR-only `use` inside `#[server]` bodies, no hardcoded server-fn URLs, `ActionForm` has no `class` prop, `cargo leptos watch` serves :3000 with reload on :3001.

## Constraints

- **Tech stack**: Rust nightly (required by cargo-leptos) · edition 2024 · Leptos 0.8 SSR · Axum · cargo-leptos · Tailwind v4 (via cargo-leptos integration) · CSS `@starting-style` + View Transitions API for sparse section transitions (GSAP dropped 2026-04-11 — Club-plugin licensing, guardrail G-02) · Three.js 0.183.2, vendored as pinned ESM under `assets/js/vendor/` (no npm delivery, no CDN), for the one-shot hero animation — no database, no auth, no user sessions
- **Timeline**: Public soft-launch targeted **2026-06-05** (Week 8 of [[self-employment-action-plan]]). **Not blocked on Steuernummer**: per research/PITFALLS.md, German Kleinunternehmer should *not* publish the Steuernummer on the §5 DDG Impressum — only USt-IdNr is required, and Kleinunternehmer without a USt-IdNr simply omit the line. Finanzamt timing is therefore off the critical path.
- **Hosting**: Hetzner CX22 in Falkenstein (EU) — matches the EU-first value from the vault CLAUDE.md; Caddy reverse proxy with automatic Let's Encrypt TLS; systemd unit for the Leptos binary; `rsync`-over-SSH or a minimal GitHub Actions SSH workflow for deploy
- **Legal**: **§5 DDG** Impressum required before go-live (the Telemediengesetz was repealed 2024-05-14 and replaced by the Digitale-Dienste-Gesetz; every reference to §5 TMG in the idea doc and vault is now stale). Impressum must include `Jasper Seehofer / Manyfold`, physical address, contact email, §19 UStG Kleinunternehmer VAT exemption note. **Steuernummer must NOT be published** — only USt-IdNr is required, and Kleinunternehmer without one omit the line entirely. Datenschutzerklärung required once the contact form processes email addresses (GDPR personal data), with four distinct sub-sections (Server-Logfiles / Kontaktformular / Hosting / Betroffenenrechte) each citing the correct Art. 6 DSGVO Rechtsgrundlage; retention periods in the DSE must match Caddy's log-rotation window
- **Performance**: SSR output must work with JS disabled (aside from hero animation); animations honor `prefers-reduced-motion` and run at most once per tab
- **Repository**: public GitHub at `JasperSeehofer/manyfold-website` (already pushed 2026-04-11); CI minimum is `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` on every commit

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| **Steuernummer omitted from Impressum** (corrected 2026-04-11 post-research) | Per German legal guidance (e-recht24, IHK, Händlerbund, it-recht-kanzlei), Kleinunternehmer publish only USt-IdNr; Steuernummer publication is not required and creates identity-theft risk. Unblocks launch from Finanzamt timing. | ✓ Good — unblocks timeline |
| **GSAP dropped; CSS `@starting-style` + View Transitions API instead** (decided 2026-04-11) | Club GSAP plugins (SplitText, MorphSVG, DrawSVG, Physics2D) require a paid licence and are an easy accidental dependency; guardrail G-02. Section transitions in v1 are expressible in CSS, so no JS animation library ships. CI-04 grep-gate enforces it. | ✓ Good — codified (satisfies LAYOUT-09) |
| **§5 DDG instead of §5 TMG** in Impressum citations | TMG repealed 2024-05-14; DDG is successor statute. | ✓ Good — codified in PROJECT.md |
| **Self-host fonts locally** (no Google Fonts CDN) | LG München I 2022-01-20 confirmed Google Fonts CDN is a GDPR violation; aligns with no-analytics / no-cookie-banner posture. | ✓ Good — codified |
| Rust/Leptos 0.8 SSR instead of a JAMstack (Astro/Hugo) | Dogfoods the stack Jasper uses for product work; reinforces brand positioning as a Rust/AI consultant; reuses patterns from [[research-synergy]] | — Pending |
| Hetzner CX22 Falkenstein single-host over cloud PaaS | EU-first value, cost control, full control over TLS and systemd; simpler than containerization for a 3-route site | — Pending |
| No database, no auth, no analytics in v1 | Site is a brochure; any of these trigger a scope reconsideration gate | — Pending |
| Legal name pairing `Jasper Seehofer / Manyfold` | §17 HGB / Kleingewerbe rule mandates full legal name on Impressum and invoices | ✓ Good — codified before launch |
| Trademark filing deferred to Year 1–2 (EUIPO SME Fund) | No conflicts found in current sweep; cost-benefit does not justify a pre-launch filing | — Pending |
| Contact form writes to logfile, not DB | Preserves no-database constraint; simpler; logs rotate via logrotate | — Pending |
| Public repo from day zero | Brand positioning as open-source-by-default (vault value); build-in-public is a marketing asset | ✓ Good — repo created 2026-04-11 |
| GSD project-officer wiki-integrated workflow as pilot | First greenfield test of [[wiki-integrated-session-workflow]]; surfaces template gaps and patterns before next project | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-11 after initialization (auto mode from idea doc)*
