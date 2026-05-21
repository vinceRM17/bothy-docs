# Human-Centered Design: A Working Framework for Bothy

A reference document for product + brand decisions. Lives in the repo so every release, every marketing draft, every customer interview is graded against the same definitions and tests.

**Last updated:** 2026-05-20

---

## Why this document exists

We chose to position Bothy as "human-centered design focused on nonprofit sustainability + employee well-being." That positioning is currently unclaimed in our market category, which makes it valuable — but only if we actually do it. The term *human-centered* is over-used in tech marketing, frequently disconnected from any actual design practice, and increasingly cynical to a sophisticated audience.

This document forces us to distinguish:
- What HCD actually means, per its founders and standards bodies
- What HCD looks like when *done* (not claimed)
- What "lived HCD" looks like in software product work specifically
- What anti-patterns to watch for in ourselves
- How to make marketing claims that pass authenticity tests

If we ship a product or write a sentence of marketing copy that fails the tests in this document, we've broken our own positioning.

---

## 1. The honest landscape

HCD started in the 1980s as a corrective to engineering-first design. The premise: software (and physical products) should be shaped by understanding the humans who use them — not by what engineers find interesting to build.

Three things have happened to the term since:

1. **It became a corporate management trend.** IDEO, Stanford's d.school, and IBM popularized "design thinking" as a business methodology. This made HCD widely known and also turned it into a workshop product — sticky notes, personas, and ideation sessions that often happen *without* real users present.

2. **The ISO codified it** ([ISO 9241-210:2019](https://www.iso.org/standard/77520.html)) into a formal standard with six required principles. This is the closest thing to an official definition.

3. **A critical movement formed** (design justice, decolonizing design) pointing out that "human-centered" had often quietly meant "centered on the human with purchasing power" — not the worker, not marginalized users, not communities most affected by the design.

**Don Norman himself**, who coined "user-centered design" in 1986, has since moved away from the term. His 2023 book *Design for a Better World* argues for "humanity-centered design" because so much HCD work narrowly optimizes individual product experiences while ignoring systemic effects.

So: when we say "human-centered," we are wading into a contested term. We have to be precise about what we mean.

---

## 2. The canonical definitions

### ISO 9241-210:2019 (the formal standard)

> "Human-centered design is an approach to interactive systems that aims to make systems usable and useful by focusing on the users, their needs and requirements, and by applying human factors/ergonomics, and usability knowledge and techniques. The approach enhances effectiveness and efficiency, improves human well-being, user satisfaction, accessibility and sustainability; and counteracts possible adverse effects of use on human health, safety and performance."

**The 6 ISO principles:**
1. The design is based on an explicit understanding of users, tasks, and environments
2. Users are involved throughout design and development
3. The design is driven and refined by user-centered evaluation
4. The process is iterative
5. The design addresses the whole user experience
6. The design team includes multidisciplinary skills and perspectives

### Don Norman's 4 fundamental principles

1. **Solve the right problem** — understand root causes, not just symptoms
2. **Be people-centered** — focus on real people in their real context
3. **Use a systems approach** — everything is interconnected; don't optimize one part at the cost of the whole
4. **Use rapid iterations of prototyping and testing**

### IDEO / Tim Brown's "three lenses"

Good design sits at the intersection of:
- **Desirable** for people
- **Viable** for organizations
- **Feasible** with technology

If a feature is desirable but not viable, it's a hobby project. If it's viable but not desirable, it's spam. The intersection is what HCD optimizes for.

### Design Justice Network principles (the critique)

The [10 Design Justice Network Principles](https://designjustice.org/read-the-principles) reframe HCD around community accountability rather than designer intent. The ones that most affect software product work:

- **#3:** "We prioritize design's impact on the community over the intentions of the designer." → We can't claim HCD based on what we *meant* to do. Only impact counts.
- **#5:** "We see the role of the designer as a facilitator rather than an expert." → We don't tell nonprofits how their grant workflow should work; we help them discover what already works and amplify it.
- **#6:** "Everyone is an expert based on their own lived experience." → A grants manager with 5 years on the job knows things we don't. Our job is to listen, not to teach.
- **#10:** "Before seeking new design solutions, we look for what is already working at the community level." → the SWC pilot user's pre-existing spreadsheet system contains intelligence. Replace it carefully, not contemptuously.

### The synthesis we use for Bothy

Combining the above into a single working definition:

> **Human-centered design at Bothy means: every design decision starts from observed reality with the people who will use the product; design intent is judged by impact on those people, not by our claims; and the people most affected by what we build have visible influence on what we build.**

---

## 3. Five principles that matter for us specifically

Distilled from the above, calibrated to a solo/small team building software for nonprofit workers:

### Principle 1: Start with observed reality, not assumed reality

The GDS first design principle says it plainly: *"Start with user needs. If you don't know what the user needs are, you won't build the right thing. Do research, analyse data, talk to users. Don't make assumptions."*

In practice: every feature should be traceable to a real observation of a real person doing the work — not "users probably want X" or "wouldn't it be cool if."

### Principle 2: Reduce, then add. Always reduce first.

GDS principle: *"Do less."* If a feature can be removed and a user can still accomplish their goal, remove it. Every feature added is a maintenance burden, a learning burden for the user, and a vector for tool fatigue.

In practice: when considering a feature, first ask *what existing thing this lets the user delete*. If nothing — push back hard on whether to build it.

### Principle 3: The person doing the work is the design center

Distinct from "user-centered" or "customer-centered" — those can mean "the buyer," who is often the executive director, not the person typing into the dashboard at 11pm on a Sunday.

In practice: when we have to choose between a feature that's pretty for an ED demo versus a feature that saves a grants manager 20 minutes a week, we choose the 20 minutes.

### Principle 4: Iterate by shipping to real users, not by speculating

Norman's "rapid iterations of prototyping and testing." GDS: *"Iterate. Then iterate again."*

In practice: a feature is "shipped" when at least three real customers have used it for at least two weeks and we've watched them use it. Until then it's a prototype. Marketing claims are based on shipped features only, not prototypes.

### Principle 5: Be impact-accountable, not intent-accountable

From Design Justice Principle 3. We don't get to say "but we *meant* well" if the product makes someone's job worse.

In practice: every release goes out with a measurable claim ("this should save the grants manager X minutes per week" or "this should reduce time-to-first-task by Y"). We measure and report internally whether the claim held. Failed claims trigger a rebuild, not a re-marketing.

---

## 4. The HCD process, applied to software

The ISO 9241-210 process is a 4-phase loop, run iteratively:

```
┌──────────────────────────────────────────────────────────────┐
│  1. Understand     2. Specify        3. Design       4. Evaluate
│  the users +       requirements      solutions       against
│  context           from observed     (prototypes)    requirements
│  ↑                 reality           ↓               ↓
│  └─────────────────────────────────────────────────────────┘
│                                              (loop)
```

Applied to Bothy specifically:

### Phase 1 — Understand (per feature, before any code)

- Talk to 3-5 actual grants managers / development directors. NOT customers — *workers*. Buyers buy the product; workers use it.
- Watch them work. Don't ask "what do you want?" — ask "show me how you do this today."
- Note the **rage moments**: where their face changes, where they sigh, where they apologize for their existing workflow ("it's a mess, I'm sorry"). Those are the design opportunities.
- Note the **already-works moments**: where they have a clever workaround. That intelligence belongs in the product (Design Justice Principle 10).

### Phase 2 — Specify (write down before building)

A short doc per feature, ~1 page, with:

- **The observed problem** in the words of the worker (not paraphrased)
- **Who is most affected** (the grants manager, the ED, the volunteer board member)
- **What "better" looks like** — measurable if possible (saves X minutes, reduces Y context switches)
- **What we're explicitly NOT solving** in this feature
- **The dignity test**: would a worker be embarrassed to demo this feature to a peer at another org? If yes, redesign before shipping.

### Phase 3 — Design (prototype before coding when possible)

- Sketch in Figma / on paper / as a hand-drawn flow before committing to code
- Walk one real worker through the sketch. Watch their reaction.
- If they squint, redesign. If they nod and immediately ask "when can I have this?" you're on track.

### Phase 4 — Evaluate (measure against the claim)

- Ship to 3 users first, not 30. Watch usage for 2 weeks.
- Did the measurable claim from Phase 2 hold? If not, why? Reopen the design.
- Only after the 3-user gate does the feature ship to the broader customer base + appear in marketing.

---

## 5. HCD applied to marketing (this is harder than building)

Marketing is where HCD positioning most often fails. The vendor writes a homepage that says "human-centered" — but the homepage itself is built without any HCD process. That's the gap that sophisticated buyers spot.

### The 5 tests every marketing claim must pass

**Test 1 — The Source Test.** Every claim about user benefit must trace to a real conversation with a real person. If you can't name the person (or the anonymized cohort) the claim came from, don't make the claim.

> ❌ "Customers love how intuitive it is"
> ✅ "Three of our pilot users described the funder profile view as 'finally, one screen instead of seven tabs.'"

**Test 2 — The Specificity Test.** Vague benefit language is a tell that the writer wasn't grounded in real observation. Specific language is a sign of having actually watched someone work.

> ❌ "Streamline your grant management workflow"
> ✅ "Stop opening four browser tabs to remember when you last called the funder."

**Test 3 — The Worker-First Test.** Read the page imagining you're the grants manager doing the work. Does it talk about *your* week getting better, or does it talk about the ED's dashboard looking good?

> ❌ "Give your executive director a unified view of fundraising performance"
> ✅ "Take back the 45 minutes you spent reconciling the grants spreadsheet last Sunday."

**Test 4 — The Dignity Test.** If a current user read this marketing page, would they feel respected or condescended-to? If their previous workflow is described as "broken" or "outdated," they hear it as "you were doing it wrong." That's bad HCD marketing.

> ❌ "Stop the chaos of disorganized grant tracking"
> ✅ "If you've held this work together with spreadsheets and notes, you've done something impressive. We built this for what comes next."

**Test 5 — The Verifiable-Claim Test.** Any claim with a number ("saves 4 hours/week") needs to be a tested claim with a sample population. Don't ship a number you can't defend.

> ❌ "Save 50% of your fundraising time"
> ✅ "In our pilot, 3 of 3 grants managers reported reclaiming roughly 4 hours/week by eliminating duplicate data entry between spreadsheet + email + calendar."

### The authenticity check before publishing any external copy

Before posting any blog, landing page section, ad, or LinkedIn post, run it through:

1. Can I name the real person this claim came from?
2. Is the language specific to grant work (not generic SaaS-speak)?
3. Does this respect the existing workflow the reader has built?
4. Would a grants manager pin this to their wall, or roll their eyes?

If any answer is "no" — rewrite.

---

## 6. The HCD anti-patterns we have to actively resist

These are the ways well-intentioned teams fail at HCD. Each one is a trap we'll hit if we don't stay alert.

### Anti-pattern 1: Research Theater
Conducting interviews + observation, then making decisions that don't reflect what was heard. Research becomes a ritual that validates pre-existing intentions.

**Defense:** Each customer interview ends with one written commitment: *"based on this conversation, we are/aren't going to do X."* Decisions get recorded immediately, not abstracted into "themes."

### Anti-pattern 2: Persona Fossilization
Personas created at the beginning of the project that get treated as ground truth two years later — even though we've talked to 200 more customers since.

**Defense:** Refresh customer personas every 6 months from the most recent 20 interviews. Old personas get explicitly retired with a note about what changed.

### Anti-pattern 3: Testing With the Wrong Users
Showing a feature to a colleague, a friend, or another founder and calling that "user feedback." None of them are grants managers at small nonprofits.

**Defense:** Internal feedback is design review, not user research. Only feedback from people in our actual target ICP counts as user research. Track the distinction.

### Anti-pattern 4: Leading Questions
"Wouldn't it be useful if you could do X?" reliably gets "yes" — because people are polite. This isn't research; it's confirmation-seeking.

**Defense:** All discovery questions are observational ("show me how you did this last week") or forced-tradeoff ("if you could only have one of X or Y..."). Never "would you like..."

### Anti-pattern 5: Sample Size of One
A single passionate customer says X, and we build X. But X may not generalize.

**Defense:** Require 3 independent customers to surface the same pain before building. Single-customer requests get a sympathetic "we'll think about that" — not a roadmap slot.

### Anti-pattern 6: The Buyer-User Substitution
The buyer (executive director) is not the user (grants manager). Designing for the buyer is "customer-centered." Designing for the user is "human-centered."

**Defense:** Every feature has a designated *primary user role*. The buyer can lobby for features, but features get scored against the primary user's workflow, not the buyer's preferences.

### Anti-pattern 7: Inhuman Pace
Burnt-out designers can't build burnout-relieving products. Building this product at a pace that mirrors the burnout we're trying to solve is a contradiction the customer will eventually feel.

**Defense:** Sustainable pace as a product principle. We don't ship features by working through weekends. The product doesn't get to be HCD if the process building it isn't.

### Anti-pattern 8: Marketing Faster Than Product
Writing claims about features that aren't shipped yet, or claims about benefits we haven't measured. This is the fastest way to lose authenticity.

**Defense:** Marketing copy goes through the 5 tests above before publishing. Anything that can't pass — sits in the draft folder until the product catches up.

---

## 7. The Bothy HCD operating system

A working framework — what we actually DO so the positioning stays grounded.

**Updated 2026-05-20:** Vince decided not to run formal scheduled customer interviews as a process gate. This section was revised to remove "weekly required" interview cadence while keeping the discipline of tracing product decisions back to real customer signal. *Customer signal* is broader than interviews — it includes passive observation, email feedback, support replies, social-media mentions, Reddit threads, retrospective walk-throughs that happen naturally, and yes, occasional formal interviews when those genuinely emerge.

### Ongoing — whenever it happens

- **Capture signal as it arrives.** Email from a user, a comment in a support reply, an observation while shoulder-surfing — drop it into `customer-conversations/sessions/YYYY-MM-DD-<source>.md`. The folder exists so signal isn't lost.
- **One observed work session per month** as a soft target (Loom recording, shoulder-surf, screen-share — pure observation). Not required if it doesn't happen naturally.
- **Formal interviews are optional but valued.** If you do one, use the [PROTOCOL.md](./customer-conversations/PROTOCOL.md). End with a written commit on what you'll do or won't do based on it.

### Monthly

- **Review the prior month's signal.** What patterns? What's the third repeated request that should now go on the roadmap? What's the rage-moment we keep hearing about?
- **Audit one piece of marketing copy** against the 5 tests. Rewrite or retire it if it fails.
- **Audit one shipped feature**: did it deliver the measurable benefit claimed when we built it? If not, why?

### Quarterly

- **Persona refresh** — review last quarter's customer signal (any source) + retire any persona that's drifted.
- **Customer council** (when ready, optional) — 3-5 of our most engaged customers in a video call, 60 min. They tell us what's working, what isn't, what we're missing. They get $100 credit + decision-influence in exchange for time.
- **Anti-pattern check** — go through this doc's anti-patterns list and self-grade. Where are we slipping?

### Per-feature gates

Every feature passes through:

1. **Phase 1 evidence**: cite the customer signals that motivated this feature (interviews, emails, support tickets, observations — any documented source). If you have none, mark the feature explicitly as designer-led and accept the elevated risk.
2. **Phase 2 measurable claim**: what specific outcome does this feature target?
3. **Phase 3 prototype review**: at least 1 real user has reacted to a sketch when feasible. Skip if the feature is too small to warrant.
4. **Phase 4 evaluation**: ship to a small cohort first (3 users is the target, 1 is a starting point); watch usage before broader release.
5. **Marketing gate**: only after #4 can the feature be referenced in marketing as a delivered benefit.

---

## 8. Concrete next actions for the founder

To turn this from a document into a practice:

### This week
- [x] Create `customer-conversations/` folder in the repo *(done)*
- [x] Audit the existing landing copy against the 5 marketing tests in section 5. Note any failures. Decide rewrites. *(done — see HCD-SELF-AUDIT.md)*

### This month
- [x] Document personas explicitly *(done — at v0, pending validation through passive signal)*
- [x] Replace any unverified marketing claim with a verified one (or remove it) *(done — see /process correction log)*
- [x] Set up the "Per-feature gate" check as a literal checklist in every product PR description *(done — .github/pull_request_template.md)*

### This quarter
- [ ] Self-grade against the anti-pattern list in section 6. Be honest. Share the assessment internally.
- [ ] Customer council when there's a critical mass of paying customers (optional; defer until natural)
- [x] Publish a "How we're building this" page on the site *(done — /process)*

---

## 9. The reading list (canonical sources)

Cite these in marketing where appropriate. Read them ourselves so we know what we're claiming heritage from.

- **ISO 9241-210:2019** — *Ergonomics of human-system interaction. Part 210: Human-centred design for interactive systems.* The formal standard.
- **Don Norman, *The Design of Everyday Things* (revised 2013).** The foundational text. Read chapters 1, 6, 7.
- **Don Norman, *Design for a Better World* (2023).** Norman's own critique of his earlier work and the case for humanity-centered design.
- **Sasha Costanza-Chock, *Design Justice* (2020).** The critique we have to take seriously. Read the introduction + chapter 1 at minimum. Available open-access at [designjustice.mitpress.mit.edu](https://designjustice.mitpress.mit.edu/).
- **Tim Brown, *Change by Design* (2009).** The IDEO popularization. Useful for vocabulary; weaker on critical perspectives.
- **[GOV.UK Design Principles](https://www.gov.uk/guidance/government-design-principles).** Practical, written-for-builders, free.
- **[Design Justice Network Principles](https://designjustice.org/read-the-principles).** Read all 10. Print them. Pin them.

---

## 10. A closing test

If at any point we want to gut-check whether we're doing HCD or just claiming it, here's the single question:

> **If our pilot users (the SWC pilot user at SWC, the EJ pilot user at Educational Justice, the DCA pilot user at DCA, the CrossRoads pilot user at CrossRoads) read everything on our website and every feature in our product, would they recognize themselves and their work — or would they recognize a vendor's idea of what their work is like?**

If the first — we're doing it.
If the second — rewrite.

---

## Sources

Foundational:
- [ISO 9241-210:2019 — Human-centred design for interactive systems](https://www.iso.org/standard/77520.html)
- [The Four Fundamental Principles of Human-Centered Design — Don Norman](https://jnd.org/the-four-fundamental-principles-ofhuman-centered-design-and-application/)
- [Humanity-Centered versus Human-Centered Design — Don Norman](https://jnd.org/humanity-centered-versus-human-centered-design/)
- [What's the difference between HCD and design thinking? — IDEO](https://designthinking.ideo.com/faq/whats-the-difference-between-human-centered-design-and-design-thinking)
- [What Is Human-Centered Design? — IDEO U](https://www.ideou.com/blogs/inspiration/what-is-human-centered-design)
- [What is Human-Centered Design? — Interaction Design Foundation](https://ixdf.org/literature/topics/human-centered-design)

Process + Application:
- [GOV.UK Government Design Principles](https://www.gov.uk/guidance/government-design-principles)
- [Human Centered Design — NIST](https://www.nist.gov/itl/iad/visualization-and-usability-group/human-factors-human-centered-design)
- [HCD Process, Steps & Diagram — Outwitly](https://outwitly.com/resources/hcd-process-human-centered-design/)
- [Human-Centered Design Principles and Processes — Vanderbilt VCLIC](https://www.vumc.org/vclic/human-centered-design-principles-and-processes)

Critique + Ethics:
- [Design Justice Network — Read the Principles](https://designjustice.org/read-the-principles)
- [Design Justice — MIT Press (open access)](https://designjustice.mitpress.mit.edu/)
- [A synopsis of Costanza-Chock's Design Justice — Amy J. Ko](https://medium.com/bits-and-behavior/a-synopsis-of-costanza-chocks-design-justice-e00a476008fa)
- [The Myth of Human-Centered Design — Is It Just Marketing?](https://medium.com/@anukampachoudhary/the-myth-of-human-centered-design-is-it-just-marketing-90829ac7b3d8)

Anti-patterns + Authenticity:
- [UX Anti-Patterns: A Deep Dive — Number Analytics](https://www.numberanalytics.com/blog/deep-dive-into-ux-anti-patterns)
- [What "authentic" actually means in marketing — eMarketer](https://www.emarketer.com/content/what--authentic--actually-means-marketing)
- [The Rise of "Authentic" Marketing — Winsome Marketing](https://winsomemarketing.com/winsome-marketing/the-rise-of-authentic-marketing-what-does-authenticity-really-mean)

Solo/Small Team Practice:
- [A UX Research Crash Course for Founders — First Round Review](https://review.firstround.com/a-ux-research-crash-course-for-founders-customer-discovery-tips-from-zoom-zapier-and-dropbox/)
- [User Research on a Budget — TechMoca](https://techmoca.com/user-research-on-a-budget-7-methods-that-actually-work/)

Nonprofit-specific:
- [Can Technology Alleviate Employee Burnout in Nonprofit Organizations? — Claromentis](https://www.claromentis.com/blog/can-technology-alleviate-employee-burnout-in-nonprofit-organizations)
- [How (and Why) Nonprofits Are Supporting Mental Health — Council of Nonprofits](https://councilofnonprofits.org/articles/how-and-why-nonprofits-are-supporting-mental-health-their-employees)
