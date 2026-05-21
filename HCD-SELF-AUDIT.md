# HCD Self-Audit — Bothy

**Date:** 2026-05-19
**Auditor:** Founder + AI co-pilot (self-conducted; will be repeated externally in Q3)
**Reference framework:** [HCD-FRAMEWORK.md](./HCD-FRAMEWORK.md) and [whitepapers/03-human-centered-design-software.md](./whitepapers/03-human-centered-design-software.md)

This is a deliberately honest audit. We just published a white paper arguing that "lived HCD" is the only kind worth claiming. If our own product can't survive its own framework, that's the thing to know first.

Grading scale per item: **PASS / PARTIAL / FAIL**, with the receipt.

---

## Part 1 — The landing page vs. the 5 marketing tests

The page audited: `coach-house-grants.vercel.app` (Hero + Problem + Solution + Pricing + Closing).

### Test 1 — The Source Test
*Every claim about user benefit must trace to a real conversation with a real person.*

| Claim | Verdict | Receipt |
|---|---|---|
| "Pilots live at Southwest Center, Educational Justice, and 28 other Louisville nonprofits" | **PASS** | Verifiable — 30 deployed dashboards |
| "Average team reclaims ~4 hours/week per fundraiser" | **FAIL** | Sourced to "Lokalise 2026 tool-fatigue report, applied to a 60-hr nonprofit workweek" — extrapolation, not measurement. We have zero hours-reclaimed data from our actual pilot users. |
| "77% of nonprofit employees report burnout" | **PASS** | Givebutter 2026 — verifiable sector data, not customer-specific |
| "8 in 10 say disconnected tech systems contribute to burnout" | **PASS** | Mission Edge / Momentive 2026 — verifiable |
| "Three of our pilot users described the funder profile view as 'finally, one screen instead of seven tabs'" | **N/A** | This is the white paper's example — **we haven't actually collected this quote.** No customer has said this to us in this form. |

**Score: 3 PASS / 1 FAIL / 1 NOT-COLLECTED.**

### Test 2 — The Specificity Test
*Specific language is a sign of having actually watched someone work.*

| Section | Verdict | Notes |
|---|---|---|
| Hero headline: "Built for the human doing the work" | **PARTIAL** | Sentiment is right; the phrase is still abstract |
| Hero subhead: "One tool that replaces seven — tracking, stewardship, reporting, funder relationships, deadlines, and search" | **PASS** | Specific to the actual work, lists the actual workflow domains |
| Problem H2: "The grant manager you can't afford to lose is using seven tools to log one thank-you note" | **PASS** | Concrete, specific, narratively true |
| Solution copy: "drag-and-drop pipeline stages, stage-aware fields that match where each grant actually is" | **PASS** | Specific behavior, not vague benefit |
| Solution footer claim: "Average team reclaims ~4 hours/week" | **FAIL** | Vague benefit framing — and unverifiable to boot |

**Score: 3 PASS / 1 PARTIAL / 1 FAIL.**

### Test 3 — The Worker-First Test
*Does the page talk about the grants manager's week getting better, or the ED's dashboard looking good?*

| Element | Verdict | Notes |
|---|---|---|
| Hero copy explicitly names "the development director, the grants manager, the executive director who's also the fundraiser" | **PASS** | Names the worker, names the buyer's worker-role |
| Closing: "A grant tool that helps your team stay" | **PASS** | Retention framing — worker-first, not buyer-first |
| **The demo card in the Hero shows metric tiles ("Active grants 12 / Funded $ this yr $184K / Tasks due 4")** | **FAIL** | This is an ED dashboard. A grants manager doesn't open Coach House to look at totals — they open it because they have to write something today. The card mostly demos *the buyer's view.* |
| Pricing page implies buying decision will be made by ED (the user clicking "Schedule a setup call") | **PARTIAL** | Realistic — but the page could surface the worker-benefit more clearly above the price |

**Score: 2 PASS / 1 PARTIAL / 1 FAIL.**

### Test 4 — The Dignity Test
*Would a current user feel respected or condescended-to?*

| Element | Verdict | Notes |
|---|---|---|
| Hero framing ("Built for the human doing the work") | **PASS** | Respectful |
| Problem section ("More tools weren't the answer") | **PASS** | Doesn't blame the worker; blames the situation |
| **Solution section strikethrough list ("Grant tracker spreadsheet ~~Sticky notes~~ ~~Drive folder~~")** | **FAIL** | This crosses the line. To the grants manager who's been holding it together with sticky notes for 4 years, the strikethrough reads as "all this you've been doing is wrong." The HCD-FRAMEWORK explicitly cites this exact pattern as the dignity failure. |
| Closing tone ("A grant tool that helps your team stay") | **PASS** | Implies value of the worker, not blame |

**Score: 3 PASS / 1 FAIL.** *This is the highest-impact single fix on the site.*

### Test 5 — The Verifiable-Claim Test
*Any claim with a number is a tested claim with a sample population.*

| Claim | Verdict | Notes |
|---|---|---|
| "~4 hours/week per fundraiser by eliminating context-switching" | **FAIL** | Not tested on customers. Extrapolated from a Lokalise generic-SaaS study. |
| "$50K average replacement cost per burned-out employee" | **PASS** | Sourced sector data, not a customer claim |
| "First 50 paid customers get a custom Candid-verified opportunity build at signup" | **PASS** | Verifiable promise |
| Pricing: "14-day money-back guarantee" | **PASS** | Verifiable promise |
| Demo card showing "$184K funded this yr" | **PARTIAL** | Mock data, but presented as if real — this is the *demo card border case*. Add "Sample data" microcopy. |

**Score: 3 PASS / 1 PARTIAL / 1 FAIL.**

### Overall landing-page score

**18 PASS / 4 PARTIAL / 5 FAIL across 27 graded items.**

Two material failures stand out:

1. **The "~4 hours/week" claim** — fails Test 1 AND Test 5. Either remove it, or replace with a verifiable claim sourced to actual customer conversations once we run them. Until then, the claim should be in the draft folder.

2. **The strikethrough-tools vignette** — fails Test 4 (dignity). This is the section that most clearly violates our own positioning. Either rewrite as "you've built this stack out of necessity — we built one workspace so you don't have to" or remove.

---

## Part 2 — The SWC pilot vs. the 10 questions

The full 10-question self-assessment from `whitepapers/03-human-centered-design-software.md` applied to the Southwest Center pilot dashboard (the canonical product used by the SWC pilot user).

**1. Can you name 3+ real workers whose conversations motivated each feature?**

- **LONNA-FIX-V1**: **PASS** — direct feedback from the SWC pilot user
- **STEWARDSHIP-V1/V2**: **PARTIAL** — test-user idea, multiple sources implied but not documented
- **REPORTING-V1**: **PARTIAL** — test-user idea, source not documented
- **FUNDER-PROFILE-V1**: **FAIL** — inferred from need, no documented conversation
- **RECURRING-V1**: **FAIL** — inferred from common patterns, no documented conversation
- **SEARCH-V1, LAPSE-V1, METRICS-V1**: **FAIL** — designer-driven, not worker-driven

**Verdict: FAIL.** Most features pass an internal logic test but not a 3-worker traceability test.

**2. Have you watched at least 3 users use each shipped feature for 2 weeks before marketing it?**

**FAIL.** The SWC pilot user has used the full stack. The EJ pilot user has the same feature set on EJ but we have not actively observed his usage. Other 28 dashboards don't have V2 features at all. Marketing currently references features that have not cleared a 3-user-2-week gate.

**3. Does your marketing pass the 5 authenticity tests?**

**PARTIAL.** Part 1 above scored 18 PASS / 4 PARTIAL / 5 FAIL. Net: needs revision in 2 specific places before the marketing can claim it has cleared.

**4. Is the team operating at a sustainable pace?**

**FAIL.** The session that produced this product spanned 2026-05-19 into 2026-05-20 with arc transitions between pilot bug-fixes, market research, SaaS scaffold, brand build, and white papers. This is the exact anti-pattern (#7) we warned against in our own framework. The founder built a burnout-reduction product through a sleep-compromised work pattern.

**5. Are you measuring outcome claims after shipping?**

**FAIL.** No instrumentation. No time-saved measurement. No follow-up interview cadence. The SWC pilot user's qualitative feedback exists; nothing else is being measured.

**6. Do you have a per-feature gate process actually in use?**

**FAIL.** The framework prescribes a 5-phase gate (evidence → measurable claim → prototype review → 2-week evaluation → marketing-eligible). Today the gate is informal. Markers like LONNA-FIX-V1 + AUDIT-FIX-V1 exist for code propagation safety, not for HCD process compliance.

**7. Are you refreshing personas every 6 months from the latest 20 interviews?**

**PARTIAL.** No personas existed before today. Four are being created in this session — one each at the Southwest Center, Educational Justice, Dream Center Academy, and CrossRoads Missions pilot orgs. Refresh cadence is now scheduled but not yet practiced. (Persona documents are kept in the private product repo to respect the people described in them — see [`customer-conversations/README.md`](./customer-conversations/README.md) for why.)

**8. Are you separating buyer feedback from worker feedback?**

**PARTIAL.** The SWC pilot user is *both* buyer and worker, which collapses the distinction. Same is true at most small nonprofits — the ED is often the grants manager. The product needs explicit thinking about how this distinction shows up at orgs where the two roles separate (mid-tier nonprofits with both an ED and a dedicated grants manager).

**9. Do you involve the affected community in design decisions?**

**PARTIAL.** The SWC pilot user's feedback was incorporated (LONNA-FIX-V1). No structural community involvement (advisory council, customer council, public roadmap voting) exists yet. Scheduled for Q3 per the operating cadence.

**10. Are you accountable for impact, not just intent?**

**FAIL today, fixable.** No measurement = no accountability for impact. The white paper is published; the measurement infrastructure to make the claims falsifiable is not built.

### 10-question summary

- **PASS: 0**
- **PARTIAL: 5** (#3, #7, #8, #9, parts of #1)
- **FAIL: 5** (#2, #4, #5, #6, #10)

This is the honest answer. We have an HCD-themed product without yet having an HCD-grade operating practice. The framework exists. The marketing claim is made. The infrastructure to *live* the claim is not built. It's now the highest-priority infrastructure to build.

---

## Part 3 — Anti-pattern self-grade

Each of the 8 anti-patterns from `HCD-FRAMEWORK.md` section 6.

### #1 — Research Theater
*Doing research that doesn't influence decisions.*

**Status: AT RISK.** We don't have research theater yet — because we don't have research yet. The risk is the opposite: making decisions without a research input we can pretend was "informing" them. The fix is the same: every customer conversation must end with one written commit on what we will/won't do.

### #2 — Persona Fossilization
*Personas set early, never refreshed.*

**Status: PREEMPTED.** No personas existed; we're creating them now with an explicit refresh cadence (quarterly).

### #3 — Testing With the Wrong Users
*Treating founder/friend/peer feedback as user feedback.*

**Status: VIOLATING.** Most product decisions in the latest session were founder-driven, then validated against an internal logic test ("does this make sense?") rather than a customer observation test. Fix: distinguish "design review" (internal) from "user research" (external) in the repo + commit messages.

### #4 — Leading Questions
*"Wouldn't it be useful if you could do X?"*

**Status: UNKNOWN.** No documentation of how the SWC pilot user's feedback was elicited. May or may not be present. The interview protocol being built in Phase 3 of this session fixes this for future conversations.

### #5 — Sample Size of One
*A single passionate customer says X; we build X.*

**Status: VIOLATING.** Most V2 features (STEWARDSHIP-V1, FUNDER-LOG-V1, REPORTING-V1) were built off the SWC pilot user's feedback plus inference — not three independent customers surfacing the same pain. The features may be correct, but the *process* failed the rule.

### #6 — Buyer-User Substitution
*Designing for the ED rather than the grants manager.*

**Status: PARTIAL VIOLATION.** The Hero demo card is metric-tile-heavy (an ED view, not a grants-manager view). The grants manager's view should lead.

### #7 — Inhuman Pace
*Building burnout-relief at a pace that itself causes burnout.*

**Status: VIOLATING.** Already noted — multi-arc session that ran into the night. The product can't credibly claim to reduce burnout while being built on a pattern that produces it. Fix: cap product work at a sustainable cadence (no more multi-arc 24-hour pushes); document weekly sprint constraints explicitly.

### #8 — Marketing Faster Than Product
*Claiming benefits or features not yet shipped or measured.*

**Status: VIOLATING IN 3 SPECIFIC PLACES:**

1. **"AI-drafted reports"** in Premium tier — advertised on the pricing page, not built
2. **"~4 hours/week reclaimed"** — claimed in Solution copy, not measured
3. **The Premium tier "AI-drafted reports" + "Monthly opportunity refresh"** — both promised, neither built; gated behind setup call which mitigates somewhat but still a marketing-ahead-of-product violation

Fix: each of these gets either (a) demoted to "coming Q3" with a date OR (b) removed until shipped.

### Anti-pattern summary

- **PREEMPTED: 1** (#2 personas)
- **AT RISK: 2** (#1 research theater, #4 leading questions)
- **UNKNOWN: 0**
- **VIOLATING: 5** (#3, #5, #6, #7, #8)
- **PARTIAL: 0**

5 of 8 anti-patterns are currently being violated by our own product. We just published a white paper warning against them. This is the most important section of this audit — it tells us where to actually point next.

---

## Part 4 — The single closing test

> *"If our pilot users at Southwest Center, Educational Justice, Dream Center Academy, and CrossRoads Missions read everything on our website and every feature in our product, would they recognize themselves and their work — or would they recognize a vendor's idea of what their work is like?"*

**Honest answer: the SWC grants manager would recognize her work in some places (the stage-transition flow, the funder profile, the stewardship today widget) but not in the marketing copy.** The marketing reads like a smart outsider's *idea* of what her work feels like — accurate in shape, generic in specifics. The strikethrough vignette especially would land badly. The EJ, DCA, and CrossRoads pilot users have not seen the marketing yet — we are guessing how they'd respond.

This is the bar to clear: making the website's voice indistinguishable from how the SWC pilot user would describe her own week.

---

## Action items (highest leverage first)

### Fix this week

1. **Remove or qualify "~4 hours/week reclaimed"** — replace with sourced sector data OR add "(estimated)" with the underlying study cited
2. **Rewrite the strikethrough-tools vignette** — drop the strikethrough framing; rewrite as "you've built this stack out of necessity" with respect
3. **Add "Coming Q3" labels to AI-drafted reports + Monthly opportunity refresh** — anything we're selling but haven't shipped
4. **Add a "Sample data" microcopy line to the Hero demo card** — kill ambiguity about whether the numbers are real
5. **Add the 4 persona files + customer-conversations folder** (Phase 3 of this work)
6. **Build a Conversation Log table** somewhere accessible — track who said what so future marketing claims can cite

### Fix this month

7. **Schedule 4 grants-manager observation sessions** (the SWC pilot user, the EJ pilot user, the DCA pilot user, the CrossRoads pilot user first; then 4 cold prospects)
8. **Establish the per-feature gate as a commit-message convention** — every feature commit references the 3+ workers whose conversations motivated it (`Feature: stewardship-v3 / Sources: the SWC pilot user (2026-05-15), the EJ pilot user (2026-05-22), TBD`)
9. **Build minimum-viable feature instrumentation** — at minimum, count clicks and active days per feature so we know what's used
10. **Personas refresh schedule on the calendar** — quarterly, not "when we get to it"

### Fix this quarter

11. **First Customer Council** — the SWC pilot user + the EJ pilot user + the DCA pilot user + the CrossRoads pilot user + 1 cold customer in a 60-min Zoom. Bring tea. Listen, don't pitch.
12. **Publish a /process page** — meta-transparency about how we build, including this audit (or a successor to it). Most vendors won't do this. That's the differentiator.
13. **Add a public "what we got wrong" log** — corrections + retired claims with dates. This is the credibility move that no incumbent will match.

---

## Why this audit exists

If we don't grade ourselves against our own framework, we forfeit the right to say we're doing HCD. We can claim it. But the white paper itself argues that claiming isn't doing.

This document fails on its own audit if it sits in a folder. The action items above need owners and dates. The first item with an owner and a date is #1 — landing copy revision — assigned to the founder, due 2026-05-26.

**Next audit:** 2026-08-19 (quarterly cadence). External auditor: one customer + one peer-org founder, paid 2 hours of $100 credit + a thank-you note.

— *End audit, Bothy research desk*
