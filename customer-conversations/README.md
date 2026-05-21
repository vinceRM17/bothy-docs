# Customer Conversations

The folder for customer signal — anywhere it comes from. Email replies, support thread excerpts, retrospective notes after a casual conversation, observation snippets, Reddit threads worth saving, occasional formal interviews when those happen naturally.

If a benefit claim shows up on a public page, it should trace back through here. Not because we ran an interview, but because we have *some* documented signal from a real person that supports it.

---

## What lives here

```
customer-conversations/
├── README.md         ← you are here
├── PROTOCOL.md       ← interview protocol (when you do a formal one — optional)
├── TEMPLATE.md       ← per-session note template (for interviews / observed sessions)
├── personas/         ← evolving persona docs (PRIVATE — kept in the product repo)
└── sessions/         ← individual signal capture (PRIVATE — kept in the product repo)
```

This public copy contains the **protocol and template only**. The `personas/` and `sessions/` folders live in the private product repo because they describe real people by name and contain interview content shared in confidence.

---

## Why we publish the protocol but not the personas

The interview protocol and session template are part of the **practice** — they're how Bothy goes about understanding the work, and we publish them so the practice can be inspected, copied, or critiqued by anyone (including by future versions of ourselves).

The personas and sessions are **about specific people**, not about a method. Putting them in a public repo would be a privacy violation we wouldn't accept if a vendor did it to us. So they stay private, and we accept the asymmetry: you can see how we work, but not who specifically we work with, by name.

---

## How to use this for your own practice

If you want to adopt this for your own org or product:

1. Read **PROTOCOL.md** for how a 30-minute customer conversation should go if you decide to run one.
2. Read **TEMPLATE.md** for the per-session note structure — the metadata, the "what they said vs. what I thought," and the "commits" section (the most important part).
3. Use the structure verbatim or adapt it. Both are released under the same spirit as the [HCD framework](../HCD-FRAMEWORK.md): take it, change it, improve it.

The discipline this folder enforces is: *capture customer signal as it arrives, don't manufacture signal on a calendar*. Most teams suffer from forgetting signal, not from a lack of cadence.
