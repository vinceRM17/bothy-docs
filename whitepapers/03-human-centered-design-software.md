# Human-Centered Design for Mission-Driven Software
### A Working Definition + Field Guide

**Author:** Coach House Grants research desk
**Date:** May 2026
**Audience:** product builders, founders, technologists serving nonprofits, sector advisors, design educators
**Estimated reading time:** 18 minutes

---

## Executive summary

"Human-centered design" has become one of the most-used and least-understood terms in software product marketing. Nearly every vendor claims it. Few do it. The gap between claimed HCD and lived HCD is wide enough that sophisticated users now treat the phrase with suspicion.

This brief is an attempt to recover a precise meaning of the term, grounded in:
- The formal international standard (ISO 9241-210:2019)
- The foundational practitioners (Don Norman, IDEO/Tim Brown)
- The critical literature (Sasha Costanza-Chock's *Design Justice*)
- Government practice (UK Government Digital Service)

We then translate these definitions into a working set of principles, processes, and anti-patterns for software product builders — particularly those serving mission-driven sectors like nonprofits, healthcare, and education where the user is often a worker doing emotionally demanding labor in under-resourced conditions.

The goal is to provide a single document that:
1. Distinguishes lived HCD from claimed HCD
2. Translates abstract principles into concrete product + marketing decisions
3. Identifies the anti-patterns most common in software product work
4. Provides a measurable framework for self-assessment

This brief was written to inform our own product development at Coach House Grants. We share it because the conversation about HCD in software needs better-grounded primary sources, and because we believe sector conversations improve when participants are working from the same definitions.

---

## 1. The contested term

Human-centered design originated as a corrective. In the 1980s, software and hardware were designed by engineers optimizing for what was technically interesting. HCD argued: the people who use these things should drive the design. Don Norman coined "user-centered design" in 1986 in his foundational text *The Design of Everyday Things*; the term evolved into "human-centered design" through the 1990s and 2000s as IDEO and similar firms popularized "design thinking" as a business methodology.

Three subsequent developments shaped how the term is used today:

**The corporatization of design thinking.** IDEO, Stanford's d.school, and IBM popularized HCD as a workshop product — sticky notes, ideation sessions, journey maps. This made the practice widely known but also turned much of it into theater. Workshops happen without real users present. Personas are made up. "Ideation" stands in for actual research.

**The codification by ISO.** The 2010 ISO 9241-210 standard (updated 2019) formalized HCD with six required principles for designing interactive systems. This provided a real-world definition that vendors can be measured against.

**The critical movement.** Beginning around 2015, a series of critiques — most prominently Sasha Costanza-Chock's *Design Justice* (MIT Press, 2020) — argued that "human-centered" had quietly come to mean "centered on the human with purchasing power." Marginalized users, workers, and communities most affected by the design were often absent from HCD processes that nonetheless claimed their participation.

Don Norman himself, who coined "user-centered design," has since moved away from the term. His 2023 book *Design for a Better World* argues for "humanity-centered design" — a wider frame that includes systemic effects, ecological context, and long-term consequences that conventional HCD often ignores.

The result is that "HCD" in 2026 means different things to different audiences:

- **To workshop facilitators:** a process involving empathy maps + personas + ideation
- **To ISO-aligned engineers:** a 6-principle requirement for usable interactive systems
- **To design justice practitioners:** a contested practice that often perpetuates the inequalities it claims to address
- **To marketing teams:** a brand modifier that adds trust signaling without specific commitment
- **To users:** a phrase they've stopped believing

Any serious use of the term in product work needs to define which version is meant.

---

## 2. The canonical definitions

### 2.1 ISO 9241-210:2019

The formal international standard is the most defensible reference point for any vendor claiming HCD practice. The standard defines HCD as:

> "An approach to interactive systems that aims to make systems usable and useful by focusing on the users, their needs and requirements, and by applying human factors/ergonomics, and usability knowledge and techniques. The approach enhances effectiveness and efficiency, improves human well-being, user satisfaction, accessibility and sustainability; and counteracts possible adverse effects of use on human health, safety and performance."

It establishes six required principles:

1. The design is based on an **explicit understanding** of users, tasks, and environments
2. Users are **involved throughout** design and development
3. The design is **driven and refined by user-centered evaluation**
4. The process is **iterative**
5. The design addresses the **whole user experience**
6. The design team includes **multidisciplinary skills** and perspectives

And four process activities, run iteratively:

1. Understand the context of use
2. Specify user requirements
3. Produce design solutions
4. Evaluate design against requirements

This is the most precise definition publicly available. Any vendor claiming HCD can be evaluated against these six principles and four activities. Most fail on at least 3 of the 6.

### 2.2 Don Norman's four fundamental principles

Norman's more recent formulation (published on his JND.org) reduces HCD to four essentials:

1. **Solve the right problem.** Address root causes, not just symptoms. If the symptom keeps returning, the design failed.
2. **Be people-centered.** Focus on real people in their real context, not abstracted users.
3. **Use a systems approach.** Every product exists in a larger system; optimizing one part at the cost of the whole is failure.
4. **Use rapid iterations of prototyping and testing.** Continually prototype, test, refine.

Norman's recent work emphasizes the systems principle most heavily. His critique: most "HCD" practice optimizes the individual product experience while ignoring its second-order effects (on behavior, attention, social dynamics, environmental impact, etc.). This is the move toward what he calls "humanity-centered design."

### 2.3 IDEO / Tim Brown's three lenses

Tim Brown's formulation, popularized through IDEO and *Change by Design*, frames design as the intersection of three constraints:

- **Desirable** for people (the user experience)
- **Viable** for organizations (business sustainability)
- **Feasible** with technology (engineering reality)

Successful design lives at the intersection. Designs that are desirable but not viable are hobby projects. Designs that are viable but not desirable are spam. Designs that are desirable + viable but not feasible are dreams.

The strength of the IDEO frame is its practicality — it acknowledges that HCD doesn't mean "user wishes are the only consideration." The weakness, in critical view, is that "viability" can quietly become the dominant constraint, leading to designs that serve organizational profit at user expense while claiming HCD legitimacy.

### 2.4 The Design Justice Network principles

The [10 Design Justice Network principles](https://designjustice.org/read-the-principles) emerged from a 2015 gathering at the Allied Media Conference and were codified by the network in the years following. They reframe design around community accountability rather than designer intent.

The principles most directly relevant to software product work:

- **#3:** *"We prioritize design's impact on the community over the intentions of the designer."* — Vendors cannot claim HCD based on what they *meant* to build. Only the actual impact on users counts.
- **#5:** *"We see the role of the designer as a facilitator rather than an expert."* — The designer's job is not to tell users what they need; it's to surface what users already know about their own work.
- **#6:** *"We believe that everyone is an expert based on their own lived experience."* — A user with five years of experience in their job knows things the designer doesn't.
- **#10:** *"Before seeking new design solutions, we look for what is already working at the community level."* — Users have workarounds and informal systems that contain real intelligence. The job is to amplify, not replace.

The Design Justice critique is sometimes treated as in tension with mainstream HCD. We read it as a corrective rather than an opposition: it identifies what HCD is supposed to be doing but often isn't.

### 2.5 The UK Government Digital Service (GDS) principles

GDS published 10 [design principles](https://www.gov.uk/guidance/government-design-principles) in 2012 that have become widely-referenced practical guidance. They are notable for being:

- Written for builders, not theorists
- Aggressively practical
- Available for free, unencumbered, with permission to reuse

The 10 principles:

1. Start with user needs
2. Do less
3. Design with data
4. Do the hard work to make it simple
5. Iterate. Then iterate again
6. This is for everyone
7. Understand context
8. Build digital services, not websites
9. Be consistent, not uniform
10. Make things open: it makes things better

#1 and #2 are the most consequential. Most product teams fail at #1 (they start with assumptions, not user needs) and #2 (they add features rather than removing them). A team that internalized just these two principles would already be ahead of most "HCD-aligned" vendors.

---

## 3. A synthesis for software product builders

Synthesizing across the above, we propose five working principles for software product work that aspires to lived HCD:

### Principle 1: Start with observed reality, not assumed reality

Every product decision should be traceable to a real observation of a real person performing the actual work the product will serve. "Users probably want X" is not evidence. "Wouldn't it be cool if Y" is not evidence. "Three customers I watched in May described Z" is evidence.

In practice this means:
- Watch users work before writing the spec
- Capture verbatim language ("the part I dread is…") not paraphrased themes
- Maintain a written log of observations that decisions can be traced back to
- Reject feature proposals that can't name the observation that motivated them

### Principle 2: Reduce, then add. Always reduce first.

GDS principle #2: *Do less.* Every feature added is a maintenance burden, a learning burden for the user, and an attack vector for tool fatigue. Before adding a feature, ask: what existing thing does this let the user delete?

In practice:
- Audit features quarterly for removal candidates
- Prefer integrations over re-implementations
- Treat "we could add a feature" as a question, not an answer

### Principle 3: The person doing the work is the design center

Distinct from "user-centered" or "customer-centered," which can mean "the buyer." In B2B software the buyer (often a director or executive) is frequently not the user (often a staff member doing the daily work). Designing for the buyer creates a demo-friendly product that the user dreads.

In practice:
- Identify the primary user role for each product area
- Score feature requests against that user's workflow, not the buyer's preferences
- When buyer and user preferences conflict, document the conflict and choose explicitly

### Principle 4: Iterate by shipping to real users, not by speculating

A feature is "shipped" when at least three real users have used it in their real context for at least two weeks and we've observed them using it. Until then it's a prototype.

In practice:
- Phased rollouts, not big releases
- Measure intended outcomes after shipping, not just at planning
- Failed outcomes trigger a rebuild, not a re-marketing

### Principle 5: Be impact-accountable, not intent-accountable

From Design Justice principle #3. We don't get credit for what we *meant* to do. Users live with what we *actually* did.

In practice:
- Ship measurable claims with every release ("this should save X minutes")
- Verify the claim held after shipping
- When the claim fails, restore the prior state if possible; rebuild if necessary; never silently leave the bad version in place

---

## 4. The process — what HCD looks like in practice

The ISO process (4 activities run iteratively) translated into operational steps for a software product team:

### Phase 1 — Understand

Before any spec is written, talk to 3-5 real users in the target population. Not customers (who buy the product) — *workers* (who use it). Not in a workshop setting — in their actual context.

The questions are observational, not predictive:
- "Show me how you did this last week."
- "Walk me through what you did the last time X happened."
- "What's the part of your week you dread?"
- "What workaround have you built that you're not proud of but that works?"

Note the rage moments — where the user's face changes, where they sigh, where they apologize. Those are the design opportunities. Note the already-works moments — where they have a clever workaround. That intelligence belongs in the product.

Avoid leading questions ("Wouldn't it be useful if you could do X?"). They reliably produce confirmation, not insight.

### Phase 2 — Specify

Document what you're going to build before building it. A short doc per feature, around one page, with:

- **The observed problem** in the words of the worker
- **Who is most affected** by the problem
- **What "better" looks like** — measurable if possible
- **What you're explicitly NOT solving** in this feature
- **A dignity test:** would a worker be embarrassed to demo this feature?

### Phase 3 — Prototype

Sketch before coding. Walk one real worker through the sketch. If they squint, redesign. If they nod and immediately ask "when can I have this?" — proceed to build.

### Phase 4 — Evaluate

Ship to 3 users first, not 30. Watch usage for 2 weeks. Did the measurable claim hold? If not, why? Only after the 3-user gate does the feature reach the broader customer base, and only after that can it appear in marketing.

---

## 5. The eight anti-patterns to watch for in your own team

These are the failure modes of well-intentioned HCD practice. Each is a trap that will catch a team that isn't actively guarding against it.

### Anti-pattern 1: Research Theater
Conducting interviews + observation, then making decisions that don't reflect what was heard. Research becomes a ritual that validates pre-existing intentions.

**Defense:** Each interview ends with one written commitment about what the conversation will and won't change.

### Anti-pattern 2: Persona Fossilization
Personas created at project start get treated as ground truth two years later — even though hundreds of customer conversations have happened since.

**Defense:** Refresh personas every 6 months from the most recent 20 interviews. Explicitly retire old personas with a note on what changed.

### Anti-pattern 3: Testing With the Wrong Users
Internal feedback from colleagues, friends, and other founders treated as "user research." None of them are members of the target population.

**Defense:** Internal feedback is design review, not user research. Only feedback from target users counts. Track the distinction explicitly.

### Anti-pattern 4: Leading Questions
"Wouldn't it be useful if you could do X?" reliably produces "yes." Polite users tell you what you want to hear.

**Defense:** All discovery questions are observational or forced-tradeoff. Never "would you like…"

### Anti-pattern 5: Sample Size of One
A single passionate customer requests X. Building X may not generalize.

**Defense:** Require 3 independent customers to surface the same pain before building. Single-customer requests get a sympathetic "we'll think about that."

### Anti-pattern 6: Buyer-User Substitution
The buyer (the person who signs the contract) is not the user (the person who uses the software). Designing for the buyer is customer-centered. Designing for the user is human-centered.

**Defense:** Every feature has a designated primary user role. Buyers can lobby for features; features are scored against the user's workflow.

### Anti-pattern 7: Inhuman Pace
Building burnout-relieving products at a pace that mirrors burnout is a contradiction users will eventually feel.

**Defense:** Sustainable pace as a product principle. Features don't ship by working through weekends. The product doesn't get to be HCD if the process building it isn't.

### Anti-pattern 8: Marketing Faster Than Product
Writing claims about features that aren't shipped, or claims about benefits that haven't been measured.

**Defense:** Marketing copy passes authenticity tests before publication. Claims that can't be passed wait in drafts until the product catches up.

---

## 6. HCD-aligned marketing — five authenticity tests

Marketing is where HCD positioning most commonly fails. The product copy says "human-centered" but the copy itself was written without any HCD process. Users — especially sophisticated nonprofit users — spot the gap.

Every marketing claim should pass five tests:

### Test 1 — The Source Test
Every claim about user benefit traces to a real conversation with a real person. If you can't name them (or the anonymized cohort), don't make the claim.

> ❌ "Customers love how intuitive it is"
> ✅ "Three of our pilot users described the funder profile view as 'finally, one screen instead of seven tabs.'"

### Test 2 — The Specificity Test
Vague benefit language is a tell that the writer wasn't grounded in real observation. Specific language indicates having actually watched someone work.

> ❌ "Streamline your grant management workflow"
> ✅ "Stop opening four browser tabs to remember when you last called the funder."

### Test 3 — The Worker-First Test
Read the page imagining you're the worker doing the work. Does it talk about *your* week getting better, or does it talk about the buyer's dashboard looking good?

> ❌ "Give your executive director a unified view of fundraising performance"
> ✅ "Take back the 45 minutes you spent reconciling the grants spreadsheet last Sunday."

### Test 4 — The Dignity Test
If a current user read this marketing page, would they feel respected or condescended-to? If their existing workflow is described as "broken" or "outdated," they hear it as "you were doing it wrong."

> ❌ "Stop the chaos of disorganized grant tracking"
> ✅ "If you've held this work together with spreadsheets and notes, you've done something impressive. We built this for what comes next."

### Test 5 — The Verifiable-Claim Test
Any claim with a number ("saves 4 hours/week") needs to be a tested claim with a sample population.

> ❌ "Save 50% of your fundraising time"
> ✅ "In our pilot, 3 of 3 grants managers reported reclaiming roughly 4 hours/week by eliminating duplicate data entry."

---

## 7. A self-assessment framework

If you build or evaluate software claiming to be human-centered, the following questions provide a defensible self-assessment.

**Process questions:**
1. Can you name 5 real users whose conversations motivated your last release?
2. Did you observe (not interview) users performing the actual work this release affects?
3. Did the spec for this release include a measurable claim about user benefit?
4. Was that claim verified after the release? If not, when will it be?
5. Are your personas refreshed within the past 6 months from recent interviews?

**Marketing questions:**
6. Can every benefit claim on your homepage trace to a named user or named cohort?
7. Does your homepage describe your user's actual workflow, or describe your software's features?
8. Would a current user feel respected by your marketing copy, or talked-down-to?

**Anti-pattern questions:**
9. When did your team last hold a feature back because the 3-user evaluation gate hadn't passed?
10. When did your team last remove a feature because no one was using it?

A team scoring well on most of these is doing lived HCD. A team scoring poorly is doing claimed HCD. The marketing implications of each are different, and sophisticated users will eventually distinguish the two.

---

## 8. Conclusion

Human-centered design is not a brand modifier. It is a specific practice with formal definitions, established processes, and well-documented anti-patterns. The gap between vendors who claim HCD and vendors who do HCD is wide, and the gap is widening as users grow more sophisticated.

For software builders serving mission-driven sectors — nonprofits, healthcare, education, social services — the stakes are higher than usual. The users are often workers doing emotionally demanding labor in under-resourced conditions. A product that makes their work harder, even by a small amount, has compounding human cost. A product that makes their work easier, even by a small amount, has compounding human benefit.

The discipline required to do HCD honestly is real. The marketing benefit of claiming HCD without doing it is short-term. The marketing benefit of doing HCD and demonstrating it concretely is durable.

This brief is offered as one team's working framework. We expect it to evolve as our own practice does. We invite the same evolution from anyone who finds it useful.

---

## Sources

### Foundational definitions
- [ISO 9241-210:2019 — Human-centred design for interactive systems](https://www.iso.org/standard/77520.html)
- Don Norman — *The Design of Everyday Things* (revised 2013)
- [The Four Fundamental Principles of Human-Centered Design — Don Norman, JND.org](https://jnd.org/the-four-fundamental-principles-ofhuman-centered-design-and-application/)
- [Humanity-Centered versus Human-Centered Design — Don Norman](https://jnd.org/humanity-centered-versus-human-centered-design/)
- Don Norman — *Design for a Better World* (2023)
- Tim Brown — *Change by Design* (2009, IDEO)
- [What's the difference between HCD and design thinking? — IDEO](https://designthinking.ideo.com/faq/whats-the-difference-between-human-centered-design-and-design-thinking)
- [What is Human-Centered Design? — IDEO U](https://www.ideou.com/blogs/inspiration/what-is-human-centered-design)
- [What is Human-Centered Design? — Interaction Design Foundation](https://ixdf.org/literature/topics/human-centered-design)

### Critical literature
- Sasha Costanza-Chock — *Design Justice: Community-Led Practices to Build the Worlds We Need* (MIT Press, 2020, open access at [designjustice.mitpress.mit.edu](https://designjustice.mitpress.mit.edu/))
- [Design Justice Network — Read the Principles](https://designjustice.org/read-the-principles)
- [A synopsis of Costanza-Chock's Design Justice — Amy J. Ko](https://medium.com/bits-and-behavior/a-synopsis-of-costanza-chocks-design-justice-e00a476008fa)
- [The Myth of Human-Centered Design — Is It Just Marketing?](https://medium.com/@anukampachoudhary/the-myth-of-human-centered-design-is-it-just-marketing-90829ac7b3d8)

### Practical application
- [GOV.UK Government Design Principles](https://www.gov.uk/guidance/government-design-principles)
- [Human Centered Design — NIST](https://www.nist.gov/itl/iad/visualization-and-usability-group/human-factors-human-centered-design)
- [HCD Principles and Processes — Vanderbilt VCLIC](https://www.vumc.org/vclic/human-centered-design-principles-and-processes)
- [HCD Process, Steps & Diagram — Outwitly](https://outwitly.com/resources/hcd-process-human-centered-design/)

### Solo / small-team practice
- [A UX Research Crash Course for Founders — First Round Review](https://review.firstround.com/a-ux-research-crash-course-for-founders-customer-discovery-tips-from-zoom-zapier-and-dropbox/)
- [User Research on a Budget — TechMoca](https://techmoca.com/user-research-on-a-budget-7-methods-that-actually-work/)

### Anti-patterns + Authenticity
- [UX Anti-Patterns: A Deep Dive — Number Analytics](https://www.numberanalytics.com/blog/deep-dive-into-ux-anti-patterns)
- [What "authentic" actually means in marketing — eMarketer](https://www.emarketer.com/content/what--authentic--actually-means-marketing)
