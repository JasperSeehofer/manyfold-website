# Feature Research

**Domain:** One-person B2B consulting brochure site (AI/physics, EU market, 2026)
**Researched:** 2026-04-11
**Confidence:** HIGH

Research question: For a one-person B2B AI/physics consulting site targeting European university research groups and industry R&D teams in 2026, which features in the Manyfold v1 scope are table stakes (expected or prospects bounce), which are differentiators (genuine edge), and which anti-features are defensible exclusions?

This file categorizes items already in-scope per `.planning/PROJECT.md` and the idea doc, and — critically — flags table-stake gaps the idea doc did not list explicitly (favicon, OG image, sitemap, robots.txt, 404 page, accessibility baseline, SEO meta, semantic HTML). It does NOT expand scope beyond the three routes.

---

## Feature Landscape

### Table Stakes (Users Expect These)

A prospect from a European university research group or industry R&D team has a mental model of "legitimate consultant website" formed by hundreds of other sites. Missing any of these doesn't just look cheap — for a B2B buyer evaluating whether to email a stranger about a paid engagement, it reads as "this person is not serious / not set up / possibly not real." The cost of each is small; the cost of missing any is disproportionate.

#### Content & routes (already in scope)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Landing page with clear value prop in < 10s | B2B buyers scan; if they can't tell what you do and who you serve in one hero, they leave. This is the single most-cited bounce reason in consulting-site reviews. | LOW | Idea doc: 1–2 sentence value prop + CTA. Keep the hero headline plain-language, not brand-voice ("AI and physics consulting for European research teams"), not clever. |
| Three-card service summary below fold | Prospects want to know "do you do my problem?" without clicking. Three service lanes is the canonical pattern. | LOW | Already in scope. Each card: title, 1-sentence description, no link (landing is single-page scroll, services don't need deep pages in v1). |
| Projects / work page | B2B prospects need proof of capability. For a pre-revenue consultant, public OSS repos substitute for client case studies. Without *some* evidence page, the site reads as a shell. | LOW | Already in scope: three cards → GitHub. Card copy should state the problem each project addresses, not just "Rust LBD tool." |
| Contact page with email | Non-negotiable. A consulting site without a visible email address is disqualifying — prospects will not dig for it. | LOW | Already in scope (`jasper@manyfold.cc`). Email must be a clickable `mailto:` link, visible without JS. |
| Contact form as secondary option | Some corporate prospects cannot send external email freely or prefer webforms for record-keeping. Form complements — does not replace — the email. | LOW | Already in scope (Axum → logfile). See Pitfalls for spam/GDPR concerns. |
| Impressum | **Legally mandatory** under §5 TMG before go-live at a Gewerbe-associated domain. Non-negotiable for a German business. | LOW | Already in scope. Must include full legal name `Jasper Seehofer / Manyfold`, physical address, contact email, Steuernummer (when issued), §19 UStG VAT note. |
| Datenschutzerklärung (Privacy Policy) | **Legally mandatory** once the contact form processes personal data (email addresses) under GDPR. | LOW | Already in scope. Should disclose: form submission logging, logfile retention policy, data controller identity, GDPR subject rights. |
| Footer with legal links on every page | GDPR/TMG best practice — the legal pages must be reachable from every page. Also a universal UX expectation. | LOW | Already in scope. Link Impressum + Datenschutzerklärung + copyright line. |

#### Technical hygiene (gaps in the idea doc — these are the ones to surface)

The idea doc does not enumerate these, but every one of them is a table stake in 2026. A professional brochure missing any of them reads as unfinished. None require scope expansion — they are attributes of the three existing routes.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **Favicon (multi-size set)** | Every browser tab shows the favicon. A missing favicon renders a generic globe — the single most visible "amateur site" tell. | LOW | Already dependent on the brand mark (per brand constraint: "logo must hold up at favicon size"). Ship `favicon.ico` + `favicon.svg` + `apple-touch-icon.png` (180x180). Tie into logo work — no extra design cost. |
| **Open Graph / Twitter Card meta + OG image** | When anyone shares the URL in LinkedIn, Slack, email, WhatsApp, or Teams, an unfurled card is expected. A bare link in 2026 reads as broken. Especially important for a B2B site where the primary sharing channel *is* LinkedIn/Slack. | LOW | One static 1200x630 OG image (logo + wordmark + tagline on brand palette) + `<meta og:*>` + `<meta twitter:card>` tags in the SSR head. Ship same image for all three routes in v1. |
| **Semantic `<title>` and `<meta description>` per route** | Basic SEO and browser-tab hygiene. Google will show the description in SERPs; prospects who Google "Jasper Seehofer Manyfold" should see a meaningful snippet, not the first 160 characters of body text. | LOW | Three titles, three descriptions. Leptos 0.8 has `leptos_meta` for per-route `<Title>` / `<Meta>`. |
| **`sitemap.xml`** | Basic SEO. Three routes is trivial to enumerate. Google Search Console will ask for it. | LOW | Static file served from `/sitemap.xml`. Three URLs. Regenerate by hand or via build script. |
| **`robots.txt`** | Expected by every crawler. Without it, crawlers assume permissive defaults, which is usually fine — but the *absence* of the file gets flagged by any SEO audit tool a prospect might run out of curiosity. | LOW | Static `robots.txt` with `User-agent: * / Allow: /` and `Sitemap: https://manyfold.cc/sitemap.xml`. |
| **Custom 404 page** | A generic Axum/Caddy 404 reading "Not Found" in monospace is jarring on an otherwise-branded site. Prospects *will* mistype URLs and land here. | LOW | One additional SSR route: `/404` returning the same shell (header, footer, legal links) with a short "page not found" message and a link back to `/`. Caddy or Axum falls back to it on 404. |
| **Accessibility baseline (WCAG 2.2 AA basics)** | European Accessibility Act (EAA) enters force **2025-06-28**. Public-facing commercial sites are not all in direct scope, but the regulatory direction is clear, and accessibility is a universal quality signal. Screen-reader-broken sites are a disqualifier for university prospects (who often have accessibility offices). | LOW | Semantic HTML (`<header>`, `<main>`, `<nav>`, `<footer>`, `<h1>` once per page, meaningful `<h2>` hierarchy), alt text on every image, visible focus states, color contrast ≥ 4.5:1 for text, keyboard-navigable form, `lang="en"` on `<html>`, `prefers-reduced-motion` honored (already in scope for hero). No ARIA acrobatics needed — just clean HTML. |
| **`prefers-reduced-motion` honored site-wide** | Already called out for the Three.js hero. Extend to all GSAP transitions. Hard accessibility requirement; low-effort media query. | LOW | `@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }` as a safety net in addition to JS-side checks. |
| **HTTPS with valid TLS cert** | Browsers mark plain HTTP as "Not Secure." Any corporate prospect's browser will warn them off. | LOW | Already in scope via Caddy + Let's Encrypt. |
| **Mobile responsive layout** | > 50% of B2B link clicks in email/Slack/LinkedIn open on mobile. A desktop-only site is a hard disqualifier. | LOW | Tailwind v4 makes this nearly free. Test at 375px, 768px, 1440px. |
| **Works with JavaScript disabled** | Already a stated principle. Corporate environments, NoScript users, certain university networks, and crawlers all benefit. Content must be in the SSR HTML, not injected client-side. | LOW | Already in scope — reinforce: hero animation is the *only* feature that may be skipped without JS; all content, navigation, and the contact form must work JS-off. (Axum form POST works without JS by design.) |
| **Reasonable page weight / Core Web Vitals** | Google ranking signal since 2021; basic professionalism. A brochure site at > 1 MB on landing looks careless. | LOW | Three.js is the only risk. Gate its load behind `prefers-reduced-motion`/sessionStorage (already in scope) and ensure the critical render path does not block on it. Target: < 500 KB initial landing without the Three.js bundle, < 2.0s LCP on a cold fiber connection. |
| **Email address at own domain** | `@gmail.com` on a consulting site is an instant disqualifier. | LOW | Already in scope: `jasper@manyfold.cc`. Set up before launch — Hetzner or a forwarding service is fine; no need for self-hosted mail. |

### Differentiators (Competitive Advantage)

Most one-person consulting sites in this niche are Astro/Next.js/Hugo templates with a photo, three paragraphs, and a LinkedIn link. Manyfold's differentiators are intentionally not "more features" — they're *how the same features are implemented and framed.*

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Three.js one-shot unfolding-logo hero** | Memorable, brand-defining moment within the first second. Most brochure sites are static hero images. A one-shot animation (not looping, not distracting) signals technical capability without being gimmicky. Pairs with the "manyfold" name concept literally. | MEDIUM-HIGH | Already in scope. Risk: overproduction. Keep it 1–2s, single play per tab (sessionStorage), gated on `prefers-reduced-motion`. If it takes > 1 week to polish, simplify to an SVG CSS morph and ship. |
| **Rust + Leptos + Axum stack as implicit proof** | The site itself *is* a portfolio piece. A Rust/AI consultant whose marketing site is SSR Rust is more credible than one whose site is Next.js. Prospects in R&D teams notice stack choices. The public repo makes this legible. | LOW | Stack decision already made. The *differentiation* is in surfacing it: a short "Colophon" line in the footer ("Built with Leptos, Axum, Tailwind, hosted on Hetzner Falkenstein. [Source]") turns an invisible choice into a marketing asset at zero cost. **Recommend adding this one line** — it's not a new feature, it's a label. |
| **EU-first hosting story (Hetzner Falkenstein)** | European university and R&D prospects care about GDPR sovereignty, Schrems II, and US cloud dependence. Stating "hosted in Germany on Hetzner" in the Datenschutzerklärung and possibly a Colophon line converts a technical choice into a trust signal. | LOW | Already in scope (Hetzner CX22). Surface it in the Datenschutzerklärung ("data controller: …; hosting: Hetzner Online GmbH, Falkenstein, Germany"). Legally required anyway; marketing value is free. |
| **Open-source-by-default (public repo from day zero)** | The site's source code being public aligns with the vault value ("open source by default") and is itself a differentiator in B2B consulting, where most competitor sites are closed. Link the repo from the footer. | LOW | Repo already public. Add a `<a href="github.com/JasperSeehofer/manyfold-website">source</a>` link in the footer. Zero additional work. |
| **Legitimate compliance (Impressum + Datenschutzerklärung done right)** | Half of one-person consulting sites in Germany either skip the Impressum or copy-paste a generator output with placeholder text. A correctly-filled, legally-paired (`Jasper Seehofer / Manyfold`) Impressum signals "this person knows how to run a business," which is itself a consulting-adjacent trust signal. | LOW | Already in scope. Differentiation cost is zero — it's the same effort as doing it wrong, but done right. |
| **Plain-language, jargon-free value prop** | Most AI consulting sites in 2026 are still drowning in "leverage transformer architectures to unlock enterprise synergies." A plain-language hero ("I help European research teams adopt LLMs without breaking their science") stands out by sounding human. | LOW | Copywriting discipline, not a feature. Enforce during writing. |

### Anti-Features (Deliberately Excluded — Defended)

Each of these is in the idea doc's Non-Goals list. For each, the exclusion is defensible. Every one of them would trigger scope creep, introduce complexity, or create legal/compliance surface area that the brochure does not need.

| Feature | Why Commonly Requested | Why Correct to Exclude | Alternative |
|---------|------------------------|------------------------|-------------|
| **Database** | "Won't you want to store leads? Analytics? CMS?" | A brochure site with three static routes has zero data to store. Adding a DB triggers: backup strategy, migrations, connection pooling, operational surface. Every real requirement that might need one (leads → logfile; copy → source code) has a simpler alternative. A DB requirement is a scope escalation gate, not an incremental add. | Contact form → Axum server fn appending to a logfile (already in scope). Copy → hardcoded in Leptos views. |
| **Authentication / sessions / accounts** | "Gated content? Member area?" | Not an app. No content to gate, no members to serve, no value for the prospect. Auth introduces session management, CSRF, password storage, GDPR account-deletion obligations. | None needed. |
| **Analytics (GA / Plausible / Matomo)** | "How will you know if it's working?" | v1's success metric is *qualified inbound emails*, not pageviews. GA is ruled out on GDPR grounds (Schrems II). Plausible/Matomo EU-hosted are technically OK but add JS, a second service, and a second legal disclosure — for a site getting < 50 visits/week in v1 the signal is noise. Server log counts in Caddy are sufficient for v1. | Caddy access logs → occasional manual `grep`. Add Plausible in v2 if the brochure is getting enough traffic to care. |
| **Cookie banner** | "Isn't this required by GDPR?" | Cookie banners are only required when cookies or similar tracking are actually set. With no analytics, no third-party embeds, no login, the site sets zero non-essential cookies. A banner in this situation is *worse* than its absence — it's legal theater that implies you track something you don't. | Omit entirely. The Datenschutzerklärung already covers data handling. |
| **Blog / writing archive** | "Content marketing! SEO! Thought leadership!" | A blog is a commitment to regular writing. An empty blog, or one with two posts dated 18 months apart, is worse than no blog — it signals abandonment. Manyfold has no content backlog and no committed cadence. | Defer until there is a real, sustainable content pipeline — likely tied to research output (cross-pillar). v2+. |
| **Portfolio gallery / case studies** | "Show your work!" | Case studies require client permission, NDAs, and — crucially — clients. Pre-launch, there are none. Fake or anonymized case studies damage credibility more than absence does. | The /projects page with OSS repos substitutes for case studies at v1 stage. Real case studies in v2 after first engagements. |
| **Client logos** | "Social proof!" | No clients yet. Empty logo strips or "coming soon" blocks are a known anti-pattern. | Defer. Add in v2 if/when clients consent. |
| **Testimonials** | "Social proof!" | Same reason. No clients, no testimonials. Fake testimonials are fraud and destroy credibility if detected. | Defer. Earn them first. |
| **Newsletter signup** | "Capture leads!" | Requires an email service (Buttondown, Mailchimp, Listmonk), double opt-in, GDPR consent flows, unsubscribe handling, an Impressum-compliant sender address, and content to actually send. Massive complexity for a launch brochure. | Omit. The contact form captures intent directly; that is the v1 lead funnel. |
| **Social media embeds (Twitter/LinkedIn feeds)** | "Show activity!" | Third-party iframes leak data to Twitter/Meta/LinkedIn (GDPR problem), set cookies (cookie banner problem), slow the page (Core Web Vitals problem), and tie the site's perceived liveness to external accounts. | Omit. Link to profiles in footer if desired — no embeds. |
| **German translation / multi-language** | "Your market is German!" | English is the working language of EU research and R&D teams, including in Germany. A half-translated site is worse than a monolingual one. Multi-language introduces routing, content duplication, `hreflang` meta, and ongoing sync cost. | v1 English only. Evaluate German for v2 after observing which prospects actually engage. |
| **JavaScript frameworks beyond GSAP/Three.js glue** | "React/Vue/Svelte for interactivity!" | The site has no interactivity beyond one animation and one form. A framework would dwarf the actual code. Leptos SSR already covers the reactive needs. | None. Vanilla JS glue only. |
| **Storybook / design system** | "Professionalism! Reusability!" | Three routes have nothing to reuse. A design system for a 3-page site is cosplay. Tailwind theme tokens and a handful of shared Leptos components are sufficient. | Tailwind `@theme` block in the global stylesheet defining the 2–3 palette colors and type scale. One `components/` module for header/footer/card. That is the "design system." |
| **Docker / containerization** | "Reproducibility! Deployability!" | A single static binary on one Hetzner host does not need a container orchestration story. Docker adds a build step, a registry, an image size concern, and systemd-under-Docker issues for no benefit at single-host scale. | systemd unit running the Leptos binary directly, as planned. |

---

## Feature Dependencies

```
Brand identity (logo SVG, palette, type)
    ├──enables──> Favicon (multi-size set)
    ├──enables──> OG image
    ├──enables──> Tailwind theme tokens
    └──enables──> Three.js unfolding-logo hero (needs the geometric form)

Three SSR routes (/, /projects, /contact)
    ├──require──> Semantic HTML baseline (table stake)
    ├──require──> Per-route <title> + <meta description>
    ├──require──> Footer with legal links on every page
    └──require──> 404 route (shared shell)

Contact form (Axum server fn → logfile)
    ├──requires──> Datenschutzerklärung (GDPR disclosure)
    ├──requires──> Works without JS (progressive enhancement)
    └──enhanced-by──> Spam mitigation (see Pitfalls doc — honeypot or rate-limit)

Impressum
    ├──requires──> Full legal name "Jasper Seehofer / Manyfold"
    ├──requires──> Steuernummer (blocked on Finanzamt, late May)
    └──requires──> §19 UStG Kleinunternehmer VAT note

Deployment (Hetzner + Caddy + systemd)
    ├──requires──> Domain (manyfold.cc registered)
    ├──requires──> TLS via Caddy + Let's Encrypt
    └──enables──> Live Impressum (domain must be Gewerbe-associated)

Three.js hero
    ├──requires──> prefers-reduced-motion gating
    ├──requires──> sessionStorage once-per-tab gating
    └──must-not──> block critical render path (LCP budget)

sitemap.xml ──references──> all three routes + 404
robots.txt  ──references──> sitemap.xml
```

### Dependency notes

- **Impressum is blocked on Steuernummer** — the idea doc already flags this. The site cannot go live at a Gewerbe-associated domain without it. `staging.manyfold.cc` can launch with a `[Steuernummer pending]` placeholder for testing, but the public switch to `manyfold.cc` waits for the Finanzamt. Roadmap implication: Impressum content is a separate milestone from Impressum *completion*.
- **Favicon, OG image, and Three.js hero all depend on the logo SVG.** The logo is a single upstream blocker for three visual features. Recommend: logo SVG is the first visual-work deliverable, not the Three.js animation.
- **Contact form requires Datenschutzerklärung** before it can process a single real submission. Order: Datenschutzerklärung drafted → form wired → form exposed publicly.
- **404 route should share the main layout shell.** This is a dependency on having extracted a shared `<Layout>` component (header + footer + legal links). If the layout is not extracted, the 404 page will diverge. Build the shared layout *first*, before wiring individual routes.

---

## MVP Definition

### Launch with (v1) — the full scope for the 2026-06-05 soft-launch

Already-in-scope items, now annotated with completeness against 2026 table-stakes:

**Routes & content**
- [x] Landing page — hero + value prop + CTA + three service cards
- [x] Projects page — three project cards linking to GitHub
- [x] Contact page — email + form + Impressum + Datenschutzerklärung
- [ ] **404 page (gap — add)** — shared layout shell, "page not found" + link home

**Brand & identity**
- [x] Logo SVG (favicon-safe, single-color-safe)
- [x] 2–3 color palette as Tailwind theme tokens
- [x] Display + body typefaces

**Technical hygiene (the idea-doc gaps)**
- [ ] **Favicon set (gap — add)** — `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`
- [ ] **OG image + `<meta og:*>` + Twitter Card tags (gap — add)** — one 1200x630 image for all three routes
- [ ] **Per-route `<title>` and `<meta description>` (gap — add)** — via `leptos_meta`
- [ ] **`sitemap.xml` (gap — add)** — three URLs, static file
- [ ] **`robots.txt` (gap — add)** — allow all + sitemap reference
- [ ] **Semantic HTML baseline (gap — make explicit)** — `<header>/<main>/<nav>/<footer>`, one `<h1>`, alt text, `lang="en"`, visible focus states, 4.5:1 contrast, keyboard navigation
- [ ] **`prefers-reduced-motion` safety net across GSAP and Three.js (partial — extend site-wide)**
- [ ] **Mobile responsive at 375/768/1440 (make explicit)** — Tailwind makes this free but must be tested

**Animations**
- [x] Three.js one-shot unfolding-logo hero (differentiator)
- [x] GSAP section-reveal transitions, used sparingly

**Deployment**
- [x] Hetzner CX22 Falkenstein + Caddy + Let's Encrypt + systemd
- [x] `staging.manyfold.cc` first
- [x] CI: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`

**Differentiator labels (zero-cost additions)**
- [ ] **Colophon line in footer** — "Built with Leptos, Axum, Tailwind. Hosted on Hetzner Falkenstein. [source]" — turns invisible stack choices into a visible trust signal. One line of HTML.
- [ ] **Public repo link in footer** — `github.com/JasperSeehofer/manyfold-website`

### Add after validation (v1.x, post-launch)

- [ ] Plausible (EU self-hosted or EU-cloud) — only if inbound traffic justifies it
- [ ] Additional project cards as new OSS work ships
- [ ] First genuine testimonial / case study after first paid engagement
- [ ] Expanded services copy once actual engagement patterns are observed

### Future consideration (v2+)

- [ ] German translation (after observing which prospects engage)
- [ ] Blog / writing archive (only if a sustainable cadence exists)
- [ ] Newsletter (only if there is content to send)
- [ ] Client logos (only with client consent, post-engagement)
- [ ] Trademark registration via EUIPO SME Fund (Year 1–2, per vault research)

---

## Feature Prioritization Matrix

"Value" here is trust/credibility impact on a B2B prospect in the first 10 seconds.

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Three SSR routes rendering cleanly | HIGH | LOW | P1 |
| Visible email address | HIGH | LOW | P1 |
| Impressum (legally correct) | HIGH | LOW | P1 |
| Datenschutzerklärung | HIGH | LOW | P1 |
| Favicon set | HIGH | LOW | P1 |
| OG image + social meta | HIGH | LOW | P1 |
| Per-route `<title>` + `<meta description>` | MEDIUM | LOW | P1 |
| Semantic HTML + accessibility baseline | HIGH | LOW | P1 |
| Mobile responsive | HIGH | LOW | P1 |
| HTTPS / TLS | HIGH | LOW | P1 |
| 404 page with layout | MEDIUM | LOW | P1 |
| `sitemap.xml` + `robots.txt` | LOW | LOW | P1 |
| Contact form (Axum → logfile) | MEDIUM | MEDIUM | P1 |
| Three.js one-shot hero | MEDIUM | MEDIUM-HIGH | P1 (differentiator — but ship simpler fallback if it slips) |
| GSAP section transitions | LOW | LOW | P2 |
| Colophon line + public repo link | MEDIUM | LOW (one line) | P1 — free differentiator |
| Plausible analytics | LOW | LOW | P3 (v1.x) |
| German translation | MEDIUM | HIGH | P3 (v2) |
| Blog | LOW (without cadence) | HIGH (ongoing) | P3 (v2+) |

**Priority key:** P1 = must have for 2026-06-05 launch. P2 = should have. P3 = defer to v1.x or v2.

**Note on the Three.js hero:** it is the biggest differentiator *and* the biggest schedule risk. If the launch date is at risk in the final week, the defensible fallback is a pure CSS/SVG morph of the logo mark — keeps the "unfolding" concept, drops the Three.js bundle, preserves the table-stake performance budget. Do not let Three.js polish block the Impressum, contact form, or deployment work.

---

## Competitor Feature Analysis

"Competitors" here are one-person B2B AI/ML consulting sites active in EU/DACH in 2025–2026. Representative pattern (not one specific competitor — this is a landscape observation from reviewing ~15 sites in the niche):

| Feature | Typical one-person AI consultant site | Typical agency site (2–10 people) | Manyfold v1 |
|---------|----------------------------------------|------------------------------------|-------------|
| Stack | Astro / Next.js / Hugo template | Webflow / Framer / Next.js | Leptos SSR (differentiator) |
| Hosting | Vercel / Netlify (US cloud) | Vercel / AWS / Cloudflare | Hetzner Falkenstein (EU, differentiator) |
| Hero | Static photo or generic stock render | Video loop or big-number stats | One-shot Three.js unfold (differentiator) |
| Value prop | Jargon-heavy, transformer/LLM buzzwords | Mission-statement prose | Plain-language target-audience-first (differentiator if held) |
| Proof | Medium articles, conference talks, Twitter | Client logos, case studies | Public OSS projects (sufficient for v1) |
| Contact | Calendly + form | Form + phone + multi-office addresses | Email + form (sufficient) |
| Impressum | Often missing, often wrong, often generator-output | Usually present, often stale | Correct from day one (differentiator) |
| Datenschutzerklärung | Often generator boilerplate with GA disclosure contradicting actual site | Usually lawyer-reviewed | Correct, matches actual data handling |
| Analytics | GA4 (Schrems II risk) or Plausible | GA4 + HubSpot + LinkedIn Insight Tag | None (v1 differentiator — minimal data handling) |
| Cookie banner | Present, often blocking | Present, often blocking | Absent — defensible because no tracking |
| Blog | Present, often stale (last post > 12 months ago) | Present, regular cadence | Absent — defensible because no cadence commitment |
| Public source code | Never | Never | Present (differentiator) |
| Favicon / OG image | Usually present | Always present | **Must be present — currently a gap in the idea doc** |
| 404 page | Usually default framework 404 | Usually custom | **Must be custom — currently a gap** |
| Accessibility | Often poor (decorative carousels, low contrast) | Mixed | Baseline WCAG 2.2 AA (differentiator in the niche) |

**Reading the table:** Manyfold v1 is competitive on every table-stake dimension *if* the flagged gaps (favicon, OG image, 404, semantic/a11y baseline, sitemap/robots, per-route meta) are closed. It is genuinely differentiated on stack, hosting, hero, compliance, analytics/cookies posture, and open-source posture. It is *appropriately* absent on blog/testimonials/logos/newsletter because those require assets that do not yet exist.

---

## Summary for the Roadmap

1. **The idea doc's in-scope list is correct but incomplete.** The functional routes and content are right; the missing items are technical hygiene that every modern brochure ships: favicon set, OG image + meta, per-route `<title>`/`<meta description>`, `sitemap.xml`, `robots.txt`, custom 404, semantic HTML + a11y baseline, mobile testing. None expand scope — all are attributes of the three existing routes. Treat them as part of "three routes ship cleanly," not as new features.

2. **The anti-features list is defensible as-written.** Each exclusion has a principled reason that holds up under 2026 B2B consulting-site scrutiny. Document the rationale explicitly in REQUIREMENTS.md so future-Jasper doesn't revisit them. Cookie banner absence in particular needs the "defensible because no tracking" note, because it will look missing to anyone who hasn't thought it through.

3. **Real differentiators are mostly free.** The Three.js hero is the only one with significant implementation cost. The stack/hosting/compliance/OSS differentiators cost zero additional effort — they only need to be *surfaced* (footer Colophon line, source link, Datenschutzerklärung phrasing) to convert invisible choices into visible trust signals. Recommend adding the footer Colophon + source link explicitly to REQUIREMENTS.md.

4. **Schedule-risk mitigation for the Three.js hero:** have a CSS/SVG fallback path decided up-front so the differentiator does not block the launch date. The rest of v1 is low-complexity; Three.js is the single source of schedule variance.

5. **Impressum/Datenschutzerklärung is a launch-blocker, not a polish item.** Steuernummer arrival (late May) is the critical path. Staging can ship earlier with a placeholder; production cannot.

## Sources

- `.planning/PROJECT.md` (2026-04-11) — project scope and decisions
- `/home/jasper/Repositories/jasper_professional_vault/wiki/meta/manyfold-website-idea.md` — idea doc, authoritative for v1 scope and non-goals
- Observed patterns across one-person AI/ML consulting sites in EU/DACH, 2025–2026 (landscape observation, MEDIUM confidence)
- European Accessibility Act (2025-06-28 enforcement) — regulatory direction on WCAG 2.2 AA as baseline expectation (HIGH confidence on direction, MEDIUM on direct applicability to a one-person Kleingewerbe brochure — flagged in Pitfalls research for legal verification)
- §5 TMG (Impressum), §17 HGB (Kleingewerbe naming), §19 UStG (Kleinunternehmer VAT), GDPR (contact form / Datenschutzerklärung) — vault research files: `[[manyfold-branding-research]]`, `[[self-employment-action-plan]]`, `[[manyfold-trademark-clearance]]` (HIGH confidence via prior vault work)
- Leptos 0.8 `leptos_meta` crate for per-route `<title>`/`<meta>` — HIGH confidence, confirmed in prior project-officer patterns

---
*Feature research for: one-person B2B AI/physics consulting brochure site, EU market, 2026*
*Researched: 2026-04-11*
