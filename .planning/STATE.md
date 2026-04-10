# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-04-11)

**Core value:** A prospect who reaches `manyfold.cc` learns within ten seconds what Manyfold does and has one clear way to contact Jasper — legally, accessibly, and on a budget single-host EU deployment, before the Gewerbe is legally active.
**Current focus:** Phase 1 — Brand & Layout

## Current Position

Phase: 1 of 4 (Brand & Layout)
Plan: 0 of TBD in current phase
Status: Ready to plan
Last activity: 2026-04-11 — Roadmap created from research SUMMARY.md; 76 v1 requirements mapped across 4 phases

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: 0
- Average duration: —
- Total execution time: —

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| 1. Brand & Layout | 0/TBD | — | — |
| 2. Contact Form & Legal | 0/TBD | — | — |
| 3. Hero Animation | 0/TBD | — | — |
| 4. Deployment | 0/TBD | — | — |

**Recent Trend:**
- Last 5 plans: —
- Trend: — (no data yet)

*Updated after each plan completion*

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- Init (2026-04-11): Steuernummer omitted from Impressum; §5 DDG not §5 TMG; self-host fonts (no Google Fonts CDN).
- Init (2026-04-11): Rust/Leptos 0.8 SSR over JAMstack; Hetzner CX22 Falkenstein single-host; no DB/auth/analytics in v1; contact form appends JSONL to logfile; public repo from day zero.

### Pending Todos

None yet.

### Blockers/Concerns

- **Cross-phase dependency (Phase 2 ↔ Phase 4):** Datenschutzerklärung Server-Logfiles retention period must numerically equal the Caddy log rotation window. Protocol: fix the number during Phase 2 planning (recommended 14 days) and treat it as a hard constraint in Phase 4.
- **Phase 3 is cuttable:** If slip > 1 week into launch window, ship Phase 1 SVG fallback and defer Three.js hero to v1.1.
- **Soft-launch target:** 2026-06-05.

## Session Continuity

Last session: 2026-04-11
Stopped at: ROADMAP.md + STATE.md written by gsd-roadmap agent; awaiting user review gate before first `/gsd-plan-phase 1`.
Resume file: None
