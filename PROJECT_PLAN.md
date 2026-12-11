# Project Pragya — Project Context & Step Plan

> Context file for anyone (human or Claude Code session) working on this repo.
> Source of truth: *Project Pragya Platform — Complete Build Specification* (Nov 19, 2026, Gunjan Garg).
> This file is the **high-level step plan**. The detailed implementation plan (stories, file layout, code tasks) comes later.

---

## 1. What we are building (one paragraph)

One **Android app** (React Native + Expo) with **farmer** and **field-agent** modes, plus a **web console** for admins and agronomists, that turns Pragya's shared, low-cost pond-testing device into a season-long **makhana pond health companion** for farmers in Purnea and Mithila (Bihar). Agents test ponds offline; a **versioned, deterministic scoring engine** produces a **Pond Health Score (PHS)** and a **Natural Pond Similarity Score (NPSS)**; **Claude** explains them in Hindi, by voice, with **at most three approved actions**. Eleven more modules keep farmers coming back between tests.

## 2. Non-negotiable principles

1. **Ponds, not devices** — one device serves ~100 farms; everything hangs off a pond record and test sessions.
2. **Scores are code, not AI** — the rulebook (bands, weights, stage rules) lives in a versioned file; the AI never computes a number.
3. **Hindi first, voice first, offline first** — every farmer screen must work by listening and tapping pictures alone.
4. **At most 3 actions per report**, chosen from an agronomist-approved action library; risky / low-confidence cases go to a human.
5. **NPK probe is indicative** until lab-calibrated — never a fertiliser dose from the probe alone.
6. **Fish in pond ⇒ chemical advice goes to an expert first.**
7. **TypeScript end to end** — app offline preview and server share one scoring package.
8. **DPDP-ready consent from day one** (duties apply from 13 May 2027).
9. **One build, switched on in waves** — every module ships in v1.0 behind a remote flag.

## 3. Users

| Role | Needs | Device |
|---|---|---|
| Farmer (Kisan) | Is my pond healthy? What do I do this week? Voice answers | Shared Android / basic phone / none |
| Field agent (Jal Mitra) | Register farmers & ponds, run offline tests, explain results | Android + Pragya device |
| Org admin | Agents, devices, coverage, pilot impact, exports | Laptop |
| Agronomist | Review flagged reports, answer escalations, approve rulebook | Laptop |
| Researcher | Pseudonymised datasets | Laptop |
| Super admin | Devices, rulebook publishing, AI config, users | Laptop |

## 4. The twelve modules (one pond record)

| Group | Module | Wave |
|---|---|---|
| Know | Test & score · Health watch · Pond Health Card | Core · 1.1 · 1.3 |
| Act | Season calendar · Crop doctor · Ask Pragya | Core · 1.2 · Core (WhatsApp 1.1) |
| Grow | Diary & profit · Market & schemes · Learn | 1.1/1.3 · 1.3 · 1.2 |
| Get help | Request a test · Talk to an expert · Smart alerts | Core · Core (call-back 1.2) · Core/1.1 |

**Wave dates:** Core 20 Dec 2026 · 1.1 by 31 Jan 2027 · 1.2 by 15 Mar 2027 · 1.3 by 31 May 2027 · 2.0 from Nov 2027 (needs season-1 data).

## 5. Recommended stack (from spec §14)

- Monorepo: pnpm workspaces + Turborepo, TypeScript everywhere
- Mobile: React Native + Expo Router, EAS Build/Update; WatermelonDB (offline); react-native-ble-plx; MapLibre; Victory Native (Skia); i18next
- Console & report pages: Next.js on Cloudflare
- Backend: Supabase (Mumbai) — Postgres + PostGIS + pgvector, RLS, Edge Functions, Queues/Cron, Storage — behind Pragya's own domain via Cloudflare proxy
- AI: Claude Sonnet 5.5 (reports, chat), Haiku 5.5 (routing, summaries), Opus 5.5 via Batch (evals); Voyage `voyage-4` + `rerank-3`; Sarvam / Bhashini for speech
- Messaging: WhatsApp Cloud API; SMS (DLT) optional
- Quality: Jest, Playwright, Maestro, Sentry, PostHog

---

## 6. Step plan (high level)

### Step 0 — Decisions & accounts (before any code)
- [ ] Confirm developer, budget mode (lean vs recommended), Google Play account route
- [ ] Name the data fiduciary + grievance officer
- [ ] Confirm device transport (BLE / Wi-Fi / USB) and get recorded sessions for a simulator
- [ ] Start Supabase, Anthropic, Sarvam, WhatsApp Business, domain (and DLT if funded)
- [ ] Book agronomist time (rulebook sign-off, golden cases, action library)

### Step 1 — UX & visual design  ← **current step**
- [x] Design direction + first clickable prototype (see §7)
- [ ] Icon set (pond, leaf, drop, mud, sun, rain, fish, insect, manure) and status faces
- [ ] Hindi copy + voice-prompt script for fixed phrases
- [ ] Usability test with ≥12 farmers (≥half women) and 4 agents; ship a screen only if 10/12 complete unaided

### Step 2 — Foundations
- [ ] Monorepo, CI, hooks, CLAUDE.md, this spec in the repo
- [ ] Database schema (§16 entities), RLS per role, audit log, storage mirror by location
- [ ] Auth (phone OTP), roles & orgs, remote feature flags
- [ ] Device simulator replaying recorded sessions

### Step 3 — Scoring engine (shared package)
- [ ] Rulebook v0.9 as versioned data file
- [ ] Quality flags + Data Quality Score
- [ ] PHS (trapezoid scores, sub-indices, caps, confidence, drivers, trend) and NPSS (provisional)
- [ ] ≥50 golden test cases (worked example = golden test 1), 100% branch coverage

### Step 4 — Field flow (agent mode)
- [ ] Onboard farmer with audio consent; register pond (boundary, profile, QR tag)
- [ ] Guided offline test: pre-check, visit questions, live tiles with stability, sampling points, retakes
- [ ] Offline queue + idempotent sync (UUID v7 sessions)

### Step 5 — AI report & assistant
- [ ] Problem codes → action library → retrieval → Sonnet JSON report → validators → fallback → review gate
- [ ] Hindi audio, WhatsApp/SMS/PDF delivery
- [ ] Ask Pragya (in-app text + voice), tools with server-side permission checks, escalation queue
- [ ] Golden evaluation sets (Q&A + report scenarios)

### Step 6 — Farmer surfaces & console (core)
- [ ] Farmer: My ponds, Pond page, Report, Trajectory, Calendar, Request a test, Alerts, Me (consents)
- [ ] Console: Overview, Map, Ponds, Farmers, Devices, Agents, Review queue, Exports

### Step 7 — Wave modules behind flags
- [ ] 1.1: full sync, QR tags, all 11 flags, health watch, weather/disease alerts, diary, WhatsApp two-way, Maithili voice, KB editor
- [ ] 1.2: crop doctor, expert call-back, Learn, rulebook editor, pilot dashboards
- [ ] 1.3: harvest & sales/profit, market & schemes, Pond Health Card, impact module, widget

### Step 8 — Prove & launch
- [ ] Security review (OWASP ASVS L2), RLS tests per role
- [ ] 5-pond field test in Purnea; v1.0 acceptance criteria (spec §22)
- [ ] Play closed testing → launch; hypercare; switch waves on as gates pass

### Step 9 — Season & recalibration
- [ ] Lab split samples, yield capture, mid-season audit
- [ ] Recalibrate sensors, rebuild natural bands, refit weights → rulebook 2.0

---

## 7. Design direction (Step 1 output)

**Look:** "Forest-glass" — deep pond-green surfaces with frosted glass cards, lime highlight, makhana-leaf motifs drawn in vector (no photos needed). Inspired by the reference shots (dark green glassmorphism farm dashboards), adapted for low-literacy users.

| Token | Value | Use |
|---|---|---|
| Ground | `#0C1C15` → `#14302A` | Screen background |
| Glass card | white @ 7–10%, 1px border white @ 12% | Panels |
| Text / muted | `#F1F5EE` / `#AFC2B5` | Body / labels |
| Lime accent | `#C5E86C` | Primary buttons, active nav |
| Pond teal | `#0F6B6B` / `#3FB5A5` | Water, links |
| Makhana violet | `#B9A0EC` (on dark) | Natural Pond Similarity |
| Healthy / Fair / Attention / Critical | `#4CAF50` / `#F2B705` / `#E07A1F` / `#E5484D` | Always colour + icon + word |
| Fonts | Noto Sans + Noto Sans Devanagari | All text |

**Rules carried from spec:** base text ≥16–18 sp, touch targets ≥48 dp, Listen button on every card, status never by colour alone, no free typing required for farmers.

**Prototype screens (v0.1):**
1. Welcome & language pick
2. Farmer home — weather, my ponds, this week's tasks
3. Pond page — PHS dial, NPSS bar, readings, top actions
4. Agent live test — stability rings, sampling map, capture gate
5. Ask Pragya — voice-first chat with expert escalation
6. Season calendar — crop timeline + tasks
7. Crop doctor — leaf scan result with "possible" wording and fish-pond safety rule

## 8. Key references inside the spec
- Rulebook bands: §7 · Scoring formulas & worked example: §8 · AI design: §9–11
- Accessibility: §12 · UI tokens & screens: §13 · Stack: §14 · Data model: §16
- Acceptance criteria: §22 · Risks & open decisions: §23 · API & payloads: Appendix A–C
