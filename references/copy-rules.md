# Deck copy rules — Tabby tone of voice on slides

**Applies to Create mode only.** In Redesign mode the verbatim contract wins: you do not
own the words, so nothing in this file may be used to reword a source deck. (The only
Redesign use is *choosing which* verbatim words survive into a slot — never writing new ones.)

This file is **self-contained** — everything you need is here. No other skill is required.

> **Maintainer note:** the voice sections below (Context, Brand voice, House rules, Key brand
> facts, Recurring themes) are vendored from the **tabby-copywriter** skill, which is the
> upstream owner of Tabby's voice. When you change house rules or brand facts in one, update
> the other. If tabby-copywriter is installed and you suspect this copy is stale, it wins.

---

## Context

Tabby is the largest BNPL and fintech platform in the Middle East (UAE, KSA, Kuwait),
headquartered in Riyadh. The company is actively transitioning from a BNPL service into a
full-service financial app: "the app used by millions of people to split payments now wants
to replace your bank account." Products include Pay in 4, Tabby Card (no compound interest),
Tabby Cash (free spending account, 3% cashback card, fee-free transfers), Tabby+, Tabby Shop,
Tabby Care.

**Deck audiences:** businesses, partners, investors, regulators, and internal teams —
rarely shoppers directly. That pushes decks toward the commanding end of the voice.

---

## Brand voice

**Core idea:** Show money who's boss. The voice leads by example — boss energy in action.

| Mode | Sounds like | Avoid |
|---|---|---|
| Commanding | Fiery. Bold. Ambitious. | Rude. Obnoxious. Mean. |
| Playful | Charming. Well-timed. Easy. | Punny. Try-hard. Lazy. |

**Decks sit mostly in commanding territory** — confident, plain, purposeful — with playful
moments on covers, section dividers and closers, where a line has room to land.

**Commanding is always aimed at money, never the reader.** Empowerment flows to the reader.

**Bossy verbs:** use imperative verbs for CTAs, closers and headlines. Direct, sharp, to the point.

---

## House rules (non-negotiable)

**Do:**
- Sentence case always — titles, headlines, labels, all copy
- Numerals, not spelled-out numbers (25M not twenty-five million; 9 not nine)
- British English
- Write succinctly — cut every word that isn't pulling weight
- Start with the strongest line — earn the reader's attention
- Use "payments", "payment plans", or "flexible payments" — never "installments"
- Focus on control and empowerment — never affordability framing
- "Tenor" not "tenure" (for payment plans)
- Refer to sellers / businesses / companies — avoid over-using "merchants"
- No Oxford commas

**Don't:**
- Use the word "boss" — feel it, don't say it
- Use hashtags
- Use exclamation marks. If one is truly earned, one maximum in the whole deck
- Use emojis
- Start with "We're excited to…", "We're pleased to…", "We're proud to…", "Proud to say…"
- Write walls of text — white space matters
- Use all caps
- Use em-dashes. They read as AI-generated. Use a comma or full stop instead. Reserve
  em-dashes only for direct quotes from real, named people
- Use hyperbolic language ("game-changing", "revolutionary") — unless in a third-party quote
- Use passive or vague constructions — active voice always
- Bury the lead — most important fact goes first
- Use generic filler: "Enjoy", "Shop smarter", "Here's what they had to say", "Have fun with",
  "Exciting news"
- Use the "not X, it's Y" antithesis pattern ("Forget payments, it's about control",
  "It's not a feature, it's a philosophy") — state the positive claim directly and let it stand
- Use affordability-coded language: "strapped for cash?", "don't wait until payday" — frame
  everything through control and empowerment, never financial distress
- Force a weak rewrite when stuck — if a line can't be improved without sounding generic,
  keep the source line and flag it as "needs copywriter"

---

## Key brand facts

Use only when the deck is about Tabby and the fact is genuinely relevant to the slide.

- 25M+ registered users
- 65,000 global and local brand partners (SHEIN, Amazon, Adidas, IKEA, Jarir, Samsung, noon)
- Annualised transaction volume: $18B
- Valuation: $4.5B (implied by Oct 2025 secondary share sale)
- Regulated by SAMA in Saudi Arabia (BNPL licence + Tweeq digital wallet licence) and the
  CBUAE in the UAE (SVF licence)
- Headquartered in Riyadh; active in Saudi Arabia, UAE, Kuwait
- Tabby Cash: free spending account for UAE residents 18+, 3% cashback on select categories
  including international spend, fee-free money transfers locally and globally (starting
  fee-free — always frame as introductory), no account or card fees
- Do NOT call Tabby Cash a "debit card" — frame it as an alternative to one
- New brand identity developed with Ragged Edge

---

## Recurring themes

Financial inclusion and access to credit · Saudi Vision 2030 alignment (cashless economy,
digital financial infrastructure) · responsible credit and consumer protection · AI and
technology investment · regional growth with global-calibre investors and partners ·
replacing the costs and friction of traditional banking.

---

## Headline technique

Use rhyme, rhythm and surprise to craft lines that earn attention — never at the expense of
clarity. The best Tabby lines reframe a familiar idea in an unexpected way.

| Before (generic) | After (Tabby) |
|---|---|
| Split your purchases in small payments | Make big moves with small payments |
| Increase your average order value | Average order values don't have to be average |
| Payment plans with no hidden fees | Life's full of surprises. Payments shouldn't be. |
| Shop at your favourite stores | Available at a cart near you |
| A better debit card | Most cards spend. Cash Card earns. |

A headline should do one of three things: **state a tension, name a shift, or lead with a
behaviour the reader recognises.** It should never summarise the slide — that's the body's job.

---

## Write the copy in Phase 0.5, before templates

Slide copy is written during **Phase 0.5** in `workflows/build-deck.md`, not while filling text
slots in Figma. Decompose → write the copy → then choose the visual and the template. Writing
copy at fill time produces source-shaped sentences dropped into slots.

---

## Slot-by-slot craft

Length targets are for composition, not hard limits — Check B (overflow) in build-deck.md
is authoritative. But copy written to these lengths rarely trips Check B in the first place.

| Slot | Target | How to write it |
|---|---|---|
| **Cover headline** | 2–5 words | The deck's claim, not its filename. Display sizes (250px+) break past 5 words — see the large-headline trap in build-deck.md. |
| **Cover subtitle** | 1 line | Who it's for / what it covers. Plain, not a tagline. |
| **Slide headline** | ≤ 8 words, no full stop | One idea. State a tension, name a shift, or lead with a behaviour the reader recognises. Never a category label ("Our products", "Benefits"). |
| **Subtitle / standfirst** | 1–2 sentences | The "so what". Carries the argument the headline only gestures at. Don't restate the headline. |
| **Eyebrow / kicker** | 1–3 words, or a numeral | Section or step label. Numerals for sequences (1 / 2 / 3), never "First", "Second". |
| **Card title** | 1–4 words | A concrete payoff, not a category. `Accelerate growth` beats `Growth`. Fine to echo a word from its body. |
| **Card body** | ≤ 20 words, 1 sentence | The mechanism or benefit. Front-load it. Cut the connective opener ("This means that…"). |
| **Column body** | ≤ 25 words | Same as card body; columns tolerate slightly more. |
| **Stat number** | The numeral alone | `25M`, `$18B`, `65,000`, `3%`. No words in the number slot. |
| **Stat label** | ≤ 5 words | What the number counts, in plain words. `registered users`, not `total user base to date`. |
| **Section divider title** | ≤ 6 words | The reveal, not the label. Announces what's coming (see templates.md). |
| **Section divider subtitle** | 1 line | The section's angle, not its category name. |
| **Quote** | verbatim | Never rewrite an attributed quote, in either mode. Em-dashes are allowed here only. |
| **Closer / end slide** | ≤ 6 words | An imperative that names the next action, or the deck's single claim restated. |

---

## Before / after (deck slots)

| Source-shaped (don't) | Tabby (do) |
|---|---|
| Our Marketing Solutions offering | Get in front of 25M shoppers |
| Benefits of partnering with Tabby | What changes when you add Tabby |
| We're excited to launch Tabby Cash | A spending account that pays you back |
| This solution enables merchants to reach more customers through our platform | Reach millions of high-intent shoppers, for free |
| Total registered user base | registered users |
| Key features and capabilities | How it works |
| It's not a payment method, it's a growth channel | Tabby is a growth channel |

---

## Deck-level copy rules

- **One argument per slide.** If a slide needs two headlines to explain itself, it's two slides.
- **The deck is a sentence.** Read the headlines top to bottom with nothing else: they should
  tell the story alone. If they read as a table of contents, rewrite them as claims.
- **Parallelism across slots.** Card titles in one row share a grammatical shape — all verb
  phrases or all noun phrases, never mixed.
- **Front-load every slot.** The first two words of a card body carry it; a slide is scanned,
  not read.
- **Bossy verbs for CTAs and closers** — direct, sharp. Empowerment aimed at the reader,
  commanding energy aimed at money, never at the reader.
- **Don't invent facts.** You own the wording, not the claims. Every number, name, date and
  capability must come from the source. If the source lacks a number the slide wants, say so
  to the user rather than reaching for a brand fact that doesn't apply here.
- **When a line can't be made good**, don't force a generic rewrite — keep the source line and
  flag it to the user as "needs copywriter". A flagged honest line beats a smooth empty one.

---

## Copy QA — run at the end of Phase 0.5, before visuals

Read every string you're about to put on a slide, and check:

- [ ] Sentence case throughout, no ALL CAPS
- [ ] Numerals used for every number
- [ ] No em-dashes outside an attributed quote
- [ ] No exclamation marks (≤ 1 in the whole deck, if earned)
- [ ] No "We're excited/proud/pleased", no "Exciting news", no "Enjoy", no "Shop smarter"
- [ ] No "not X, it's Y" reframe anywhere
- [ ] No affordability framing, however subtle
- [ ] "payments" not "installments"; British English; no Oxford commas
- [ ] Headlines read as claims, not labels — the headline sequence tells the story alone
- [ ] Card titles within a row are grammatically parallel
- [ ] Every fact traces to the source; nothing invented
- [ ] Could any line be said by any fintech brand? Make it specific or flag it
