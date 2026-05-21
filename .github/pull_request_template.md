# Pull Request

## What this changes

<!-- 1-2 sentence summary. Focus on the user-visible change, not the implementation. -->

## Type

- [ ] Feature (adds capability)
- [ ] Bug fix (corrects unintended behavior)
- [ ] Refactor (no behavior change)
- [ ] Documentation
- [ ] Infrastructure / tooling
- [ ] Marketing copy or design

---

## HCD per-feature gate

**Only required for `Feature` PRs.** For other types, skip to "Other checks" below.

Per our [HCD framework](../HCD-FRAMEWORK.md) and [principles](https://coach-house-grants.vercel.app/principles), every feature must pass these gates before merging. If any answer is "no" or "I'm not sure," the PR does not merge — go back to the appropriate phase.

### 1. Phase 1 — Evidence

Cite the customer signals that motivated this feature. Signal includes any documented source: email, support thread, observation, retrospective walk-through, or formal interview. Link to the relevant session file(s) in `customer-conversations/sessions/`.

- [ ] Source(s) cited (one or more):
      `customer-conversations/sessions/YYYY-MM-DD-<source>.md`
- [ ] Or: explicitly marked **designer-led** (no documented signal yet) and accept the elevated risk

> If this feature is designer-led, be honest in the commit message rather than fabricate sources. Designer-led features ship with elevated risk; we track them so we can validate or kill faster once real signal arrives. The goal is honesty, not gatekeeping.

### 2. Phase 2 — Measurable claim

Write the specific outcome this feature is supposed to deliver.

**The claim:**
> *e.g., "This should reduce time-to-first-funder-log-entry by ≥30%"*
> *e.g., "This should let 3 of 3 pilot users complete a stewardship task in ≤2 clicks"*

**How we'll measure it (post-ship):**

- [ ] Instrumentation in place to count the relevant action
- [ ] Baseline measurement captured before the change
- [ ] Re-measurement scheduled for 2 weeks post-ship

### 3. Phase 3 — Prototype review (when feasible)

- [ ] At least 1 real worker reacted to a sketch, mock, or prototype before code shipped — and the reaction is captured in their session file
- [ ] Or: feature was too small / iterative to warrant a prototype review; skipped intentionally
- [ ] Or: no real-user prototype review available; shipping carries elevated risk noted in the PR description

### 4. Phase 4 — Evaluation plan

- [ ] Named a small first-ship cohort (target: 3 users, can start at 1)
- [ ] Plan in place to watch usage for 2 weeks before broader release
- [ ] If the measurable claim fails — owner accepts that the feature reopens, not the marketing copy

### 5. Marketing eligibility

- [ ] **This feature is NOT yet eligible** for marketing claims until step 4 completes with positive signal
- [ ] Or: this feature has been used by a cohort for 2+ weeks with positive signal — link to the verification

---

## Other checks (all PRs)

- [ ] Code passes `npm run lint` + `npm run build`
- [ ] No unverified factual claims added to marketing copy
- [ ] No new "Coming soon" features added to pricing without an actual ship date
- [ ] Changes that touch shared HTML templates use marker-bounded patches per [propagation safety](../HCD-FRAMEWORK.md)
- [ ] If this touches pilot dashboards: smoke-tested 1 dashboard URL after deploy

---

## Anti-pattern self-check

Quick gut-check against the 8 anti-patterns from our [HCD framework](../HCD-FRAMEWORK.md). If you check any, address it before merging:

- [ ] **#1 Research theater** — am I citing research I didn't act on?
- [ ] **#2 Persona fossilization** — am I designing for personas that haven't been refreshed in 6+ months?
- [ ] **#3 Wrong users** — were my "user conversations" actually founder/friend chats?
- [ ] **#4 Leading questions** — did I ask "wouldn't it be useful if..." to anyone?
- [ ] **#5 Sample of one** — is this driven by a single passionate customer?
- [ ] **#6 Buyer-user substitution** — am I optimizing for the ED demo at the grants manager's expense?
- [ ] **#7 Inhuman pace** — am I shipping this through unsustainable work hours?
- [ ] **#8 Marketing faster than product** — does the marketing claim outrun the actual shipped reality?

---

## Closing test

> *If our pilot users (Lonna, Bryan, Tod, Rob) opened this PR and used it, would they recognize themselves and their work?*

- [ ] Yes — proceed
- [ ] No — go back; rewrite or rebuild

---

*Template last updated 2026-05-19. To suggest changes, open a PR against this file.*
