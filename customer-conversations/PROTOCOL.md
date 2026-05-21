# Interview Protocol

How to run a 30-minute customer conversation **if you do one**.

This document is here for the case when a formal interview happens — not as a process requirement. Bothy does not operate on a weekly interview cadence. See [`README.md`](./README.md) for how customer signal actually flows in this practice (passive observation, email, support threads, occasional retrospective walk-throughs).

That said: when a formal conversation does happen — because a customer offered one, or you specifically asked for one — this is how to make it useful.

The protocol is calibrated to:
- Avoid leading questions (anti-pattern #4)
- Avoid buyer-user confusion (anti-pattern #6)
- Produce session notes that are usable a year from now
- Be runnable in 30 minutes including warm-up and close

---

## Before the conversation (15 min prep)

1. **Identify the participant's role.** Pre-flag whether they are primarily a buyer, a worker, or both. This shapes which questions matter.
2. **Read their org's existing context.** If they're a pilot org, read the corresponding `personas/<name>.md` doc. If they're new, do a 5-min web pass to know what their org does.
3. **Have one specific thing you want to learn** going in. Not "general feedback." Something like: "How do they currently handle the gap between submitting a grant and hearing back?" — a concrete workflow question.
4. **Open a new session file** from [TEMPLATE.md](./TEMPLATE.md). Pre-fill the metadata (date, name, role, org). The notes themselves get captured during the call.

---

## The conversation

### Phase 1 — Warm-up (5 min)

The goal: relax them, get them talking about their work in their own words.

**Opener:**
> "Thanks for the time. Before we get into anything specific — can you walk me through what your job actually involves on a Tuesday? Not what your title says — what you actually spent yesterday doing."

This question is gold. It does three things:
1. Surfaces the specifics of their actual work (not their job description)
2. Reveals what they think is normal (which often isn't)
3. Sets the conversation as observational, not evaluative

**Bad alternatives to avoid:**
- "How are you?" (gets nothing)
- "What are your biggest pain points?" (leads, abstracts, gets generic answers)
- "How do you feel about [vendor]?" (centers them on a product instead of their work)

### Phase 2 — Workflow walk-through (15 min)

Pick the one workflow you most want to understand. Ask them to walk you through it.

**The right form:**
> "Show me how you handled [specific thing] last week. Don't tell me how it should work — tell me how it actually went."

**Or, if they can share screen:**
> "Open whatever tool you used last time you did [X]. Walk me through it."

**Questions during the walk-through:**
- "What did you do next?"
- "What were you trying to figure out at that point?"
- "Where did you go to find that?"
- "Did anything take longer than you expected?"
- "Was there a moment you got annoyed?"

**Watch for:**
- **Rage moments**: where their voice changes, where they sigh, where they apologize for their workflow. These are design opportunities.
- **Workarounds**: where they've built something clever to compensate for tool limits. That intelligence belongs in the product (Design Justice Principle #10).
- **Cross-tool jumps**: every time they switch apps, note it. Tool count is workflow burden.
- **Cognitive load**: every time they say "I just have to remember" — that's something the tool should remember for them.

### Phase 3 — Forced tradeoffs (5 min)

Now you can ask preference questions — but as tradeoffs, not yes/no.

**Forced-tradeoff questions:**
- "If you could only have one of {feature A} or {feature B}, which?"
- "If you had to give up one thing about your current process to fix one other thing, what would the trade be?"
- "What's the smallest change that would meaningfully change how you feel about Mondays?"

**Banned formulations:**
- ❌ "Wouldn't it be useful if you could do X?" (leading)
- ❌ "Do you like [feature]?" (politeness trap)
- ❌ "Would you pay for [thing]?" (hypothetical purchase isn't real purchase)

### Phase 4 — The close (5 min)

Two things must happen:

**1. The respect close:**
> "What would have made this conversation more valuable for you?"

This signals you're not just extracting from them. Their answer often reveals what they wish *they* understood about their own work.

**2. The follow-up close:**
> "Can I come back to you in 6-8 weeks to show you what we did with this? No pitch, just a quick walk-through of whether we got it right."

This is how you build a research relationship instead of a one-shot interview. It also creates the accountability loop — you commit to acting on what you heard.

---

## Immediately after (10 min — do not skip)

While the conversation is fresh:

1. **Complete the session file.** Fill in every section of the template. The conversation is half the research; the written record is the other half. Don't tell yourself you'll do this later.
2. **Write the one-line commit.** What are you going to do — or not do — because of this conversation? Be specific. "Based on Lonna's 2026-05-22 conversation, we will: prioritize fixing the calendar-tab task overflow issue. We will not: add the 'preset note templates' feature she mentioned in passing — only one mention, not a pattern."
3. **Add yourself a calendar reminder** for the follow-up window (6-8 weeks out).
4. **Note any pattern matches.** If something they said echoes what a prior participant said, link the prior session file. Patterns across 3+ sessions are roadmap-eligible.

---

## What to do with the data

### Per-session
- Session file lives in `sessions/`. Permanent.
- Commit summary goes in the session file's "Commits" section.

### Per-month
- Read every session file from the prior month.
- Update the relevant persona docs.
- Note any 3+ pattern (three sessions mentioning the same thing) — escalate to roadmap discussion.

### Per-quarter
- Persona refresh cycle. Retire any persona that's drifted. Write the retirement note.
- Self-audit against the HCD framework's 8 anti-patterns. Did any session feel like research theater? Was anyone tested who wasn't actually a worker?
- Customer council: 3-5 of the most engaged participants in a 60-min Zoom. They tell you what's working, what isn't. They get $100 product credit.

---

## Conversation count goals (year 1)

| Quarter | Target sessions | Cumulative |
|---|---|---|
| Q2 2026 | 12 | 12 |
| Q3 2026 | 15 | 27 |
| Q4 2026 | 15 | 42 |
| Q1 2027 | 20 | 62 |

By month 4, the patterns should be visible. By month 9, you've built an actual moat — the sector knowledge nobody else has because nobody else does this work.

---

## When you're stuck

- **Can't get someone to commit?** Offer a $25 coffee card. Most people say yes for $25 they wouldn't say yes for free.
- **Conversation went flat?** That's data too. Note in the session file what didn't work. Try a different opener next time.
- **Heard something contradictory to other research?** Capture it without resolving it. Three contradictions across 3 sessions = a pattern worth investigating. One contradiction = noise.
- **Tempted to skip the session file?** Don't. Future-you will not remember the details. The pattern of "we keep hearing X" only emerges when sessions are written down.

---

*Last updated 2026-05-19. Owner: founder. Revisions: see git history.*
