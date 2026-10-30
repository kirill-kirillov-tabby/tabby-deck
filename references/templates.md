# Template Catalog

**Positions checked against:** the published template source `pCdX6VCyARM0JaR0n7UGTF` (2026-10-30) —
provenance only, **not a file to open**. The same 148 templates land in any file made from The Tabby Deck template via "Add all slides"; the `colIdx`
positions below apply to the user's own file.

All 148 templates live in a single flat `SLIDE_ROW`. Navigate by `colIdx`: `row.children[colIdx]`.

For variant tables and selection rules, load the per-family file: `references/templates/[family].md`.

---

## DESIGN PATTERNS

Universal principles that apply to any deck, regardless of content.

### Every slide subtitle is `Body Big`, never `Subhead`

`Subhead` is a **bold** style. Sitting it directly under an `H1`/`H2` display headline gives two heavy weights in a row — the subtitle reads as a second, smaller headline instead of supporting copy, and the pair looks cramped no matter how much space is between them. Under a display headline the subtitle should be **`Body Big`** (regular weight): the weight drop is what creates the contrast, and the line then reads as a subtitle at a glance.

```js
subtitleInst.setProperties({ 'Set size': 'Body Big' });
```

**Gap: ~48px under an `H1`/`H2` headline** (`textBox.itemSpacing = 48`), not the 20–24px that works under a smaller heading. Display type carries a lot of visual mass and its line box sits tight to the descenders, so a 20px gap renders as almost touching. Templates ship 40 — nudge to 48 when the headline actually fills two lines.

**Applies at every headline scale — `H3` slides included.** Several templates ship their subtitle slot as `Subhead` (`text+image/photo` /19, `text+image/screen` /6, `screen-in-hand` /12, `text/columns` /11 among them). Override it. Two reasons beyond the weight clash:

- **Deck consistency.** A subtitle that is bold on some slides and regular on others reads as an inconsistency the moment anyone pages through the deck. Standing user preference: one subtitle style across the whole deck.
- **It collides with the section titles below it.** On slides whose body is a stack of `Subhead` section titles, a `Subhead` subtitle is the *same style as the items it introduces* — the eye can't tell the summary line from the first item. Dropping the subtitle to `Body Big` restores the three-level hierarchy (headline → subtitle → section titles).

A `Body Big` subtitle also wraps less, which often recovers a line of vertical space.

**Gap under an `H3` headline:** leave the template's own `itemSpacing` (32–40). Only `H1`/`H2` need the bump to 48.

**The cover is the one exception.** A cover subtitle is display-scale type composed against a full-bleed photo, not a content-slide subtitle — it stays at the template's `H3`. Dropping it to `Body Big` makes it vanish against a 163px headline.

### Title → body gap: one rule

The gap between an item's title and its body depends on **what sits next to the item**. Contrast between title and body comes from type size (`Subhead` over `Body Small`), not from extra spacing.

| Situation | Title → body gap |
|---|---|
| **Open columns / grid** (no card backgrounds, 32px gutter) | **32**, equal to the gutter. Anything else looks off against it. Rows of columns: 64 apart. See `templates/text-columns.md` → "FAQ / Q&A slides". |
| **Inside a card, one body paragraph** | The template's own value (16–24 under `Subhead`, 24–32 under `H3`). |
| **Inside a card, several paragraphs or bullets** | Larger than the paragraph gap. See "Card body rhythm" below. |
| **Single text column** (subhead + body sections next to an image) | ~24, with ~40 between sections. |

Don't invent a value outside this table. Check the result on a screenshot: the question must read as attached to its own answer, and the columns must still read as separate.

### Card body rhythm: the heading needs MORE air than the paragraphs

When a card holds a title plus **several** paragraphs, the two gaps that matter are easy to get backwards:

- **title → first paragraph must be larger than paragraph → paragraph.** Get it inverted and the heading
  looks glued to paragraph 1 while the rest float away from it. Target **~1.5x**: 48 after the title, 32
  between paragraphs.
- **the paragraph gap must EXCEED the text's line height.** `Body Big` lines sit ~27px apart, so a 24px gap
  makes three separate points render as one flowing block — the measured spacing looks fine in the numbers
  and still reads wrong on screen. Always confirm against a screenshot, not the gap values.

The structural trap on `text/columns` /11–/12 and `cards/text`: the card is
`Text card > Text box > [ titleGroup, bodyGroup ]`, and **the title and the first paragraph live in the
same `titleGroup`**. So the gap after the title is `titleGroup.itemSpacing` — *not* the outer
`box.itemSpacing`, which only controls the seam between paragraph 1 and paragraph 2:

```js
const box = card.children[0].children[0];   // [ titleGroup, bodyGroup ]
box.children[0].itemSpacing = 48;           // title  -> paragraph 1
box.itemSpacing             = 32;           // para 1 -> para 2   (the group seam)
box.children[1].itemSpacing = 32;           // para 2 -> para 3
```
Then re-run hug → measure → pin, since every gap change alters the card height.

**A tight list is the exception.** Contact details, phone numbers, short label lines — keep those at ~20
so they read as one list, but still open the gap under the title to ~32 so the heading isn't part of the
list.

**Bullets relax the line-height rule.** Turning the paragraphs into a bulleted list
(`inst.setProperties({ 'Set type': 'Bulleted' })` — `Bulleted + Body Big + Black` is a valid combination;
`Bulleted` and `Basic` are Black-only) gives every item its own marker, so the gap no longer has to beat
the line height to separate them. All items go into one text field, one per line, and the style sets the
gap between them, so keep the title gap at ~40 ahead of it. `Type text` doesn't work on this variant; the
write recipe is in `references/slides-api.md` → "`Bulleted` holds the whole list in one text field".

**After ANY gap or content change, re-hug BEFORE you re-pin.** Cards ship FIXED. If you change spacing and
go straight to `resize(w, realH)`, `realH` is measured off the *previous* pin — the card keeps its old
height while the taller content overflows, and the bottom padding silently collapses (seen: `topInset 48`
/ `botInset 24` on a card that reported a perfectly healthy 534px height). The sequence is always:

```js
for (const c of cards) c.primaryAxisSizingMode = 'AUTO';   // hug -> discover the true height
// …then, in a SEPARATE use_figma call so the layout has actually reflowed:
const realH = Math.max(...cards.map(c => Math.round(c.absoluteBoundingBox.height)));
for (const c of cards) { c.primaryAxisSizingMode = 'FIXED'; c.resize(c.width, realH); }
```
**Verify on the tallest card**, from rendered bounds, that `topInset === botInset === 48`. The shorter
cards in the row will show a large bottom inset — that is correct for a pinned row, not a defect; only
the tallest card's insets prove the padding is right.

### Add hierarchy to flat source material

Source decks often present content as flat sequences — one item after another with no grouping. When you see many similar items in a row, restructure into hierarchy: section divider → grouped overview → individual detail slides.

The overview groups items by a meaningful dimension (pricing model, funnel stage, type). The detail slides that follow can then go deeper on each. This adds slides but makes the deck far easier to follow.

### Section dividers go before, not between

Always place section dividers at the start of a section — they announce what's coming, not what just ended. The title should be the reveal, not a label. Use the subtitle slot for a one-liner that frames the section's angle, not just a category name.

### Text-only card rows: bold headlines first

When a slide's items go into cards with no image, pick the treatment by how much text each item carries — top of the ladder first:

1. **Bold-headline cards — `cards/text` with `H3` titles.** The default. Use it whenever the items fit at `H3` (fit test: every card's content ends ≥ 32px above the card bottom). No icons. If a body overflows, first step the bodies to `Body Small` (see "Card body size" below).
   **Exception, an ordered process:** when the items happen in a fixed order, start with `cards/steps`, the same cards with arrows between them.
2. **Still too much text** → `cards/icon` (icon + title + body), or numbered step cards (`Number` chip + `Subhead` title + body) when the items are steps.
3. Beyond that, split the items across two slides.

### Card body size: `Body Big` by default, `Body Small` to fit

Card bodies start at `Body Big`. **When the text doesn't fit in the card, step the bodies down to `Body Small`** before you change the layout, the family, or the words. This applies to every card family (text cards, stat cards, cards next to a photo or screen).
- Keep the titles at their size. The bold title leads, and the smaller body reads as supporting detail.
- Step every parallel body on the slide together, so one card doesn't look different from the rest.
- Use `Body Small` to make text fit, not as a default. If `Body Big` fits, keep `Body Big`.

Verified example: three grey cards (`Subhead` title + `Body Small` body) stacked next to a lime hero stat. With `Body Big` bodies, the text would have filled the column and competed with the stat.

**Read the content for sequence.** If the items are steps the reader follows in order (a how-to, a flow, "first… then…"), put the `Number` chip (1, 2, 3 in a circle) at the top of each card — on whichever rung of the ladder you're on. If they're parallel (benefits, features, facts), drop the chip.

**Don't split a short sentence across two styles.** "In the Business App, press the 'orders' tab." is one `H3` title — not a bold `In the Business App,` over a regular `press the 'orders' tab.`, which reads as a broken sentence. Split into title + body only when the item has real detail after its point (`Find the correct order` / `using the customer's phone number, order number or email address.`). Within one row, mixing single-title cards and title + body cards is fine.

**Don't leave the space under the headline empty.** A row of open text columns pinned to the footer with a ~450px empty band above it is the failure this ladder replaces — cards fill the space from headline to footer (build-deck Check A6).

### Lime green = the hero

In any stats slide, the lime green card is the single most important metric — the one number you want the audience to leave with. Pick it deliberately based on what the slide is trying to prove, not just which number is largest. Lime is the **correct** fill for the hero stat card — `text/numbers` /3–/7 and /10 ship it that way.

**Find the stat hiding in a sentence.** A number doesn't have to look like a metric to be one. Durations, amounts, percentages and counts inside a sentence ("Refunds may take 5 to 7 days.") are stats. When a slide of text cards has one such item, don't give it a title-only grey card — it's usually half-empty and the most memorable fact on the slide. Make it the lime hero: the lead-in as the label (`Refunds may take`, `Subhead`), the number as the value (`5 to 7 days`, `H2`), and the other items as grey cards beside it — `text/numbers` /4 (colIdx 43) or /6 (colIdx 45). The grey cards take title + body text instead of label + value; widen the grey column (e.g. 1184 grey / 576 lime) when their text is long.

**Follow the sentence's reading order.** When the label and the number read as one sentence, place them in that order — never rewrite the label to make it fit the template's order; keep the words as written.
- **Number-first sentence** ("1 in 5" + "of campaign offers today land on mixed baskets"): the value goes first — left in the full-width hero (/3, /5), top in the tall hero (/4, /6) — and the label after it. Reverse the children of the card's text box, then un-pin the value: it ships `FILL` + right-aligned, which keeps it at the far edge — set the value instance `layoutGrow = 0`, `layoutSizingHorizontal = 'HUG'`, `primaryAxisAlignItems = counterAxisAlignItems = 'MIN'`, and its text `textAlignHorizontal = 'LEFT'`. Then let the label fill the rest of the card (`layoutSizingHorizontal = 'FILL'` on the label instance) instead of keeping its fixed width, so it wraps into fewer lines and doesn't leave an empty band at the right edge (verified on a /5-style hero: "1 in 5" left, label filling the remaining ~1115px in 2 lines instead of 3). Tell-tale sign: the label starts lowercase or with a connecting word ("of…", "more…", "fewer…", "times faster…").
  - **Smaller stat cards** (grey or lime — `text/numbers` /1, /2, /8, /9, the supporting cards of /3–/7 and /10, and `stats+visual` /20–/23) stack the label at the top and the value at the bottom. Same rule, vertical axis: for a number-first sentence, swap them so the value is on top and the label sits under it. Keep the words as written. Here the swap is just the order — the text box is `VERTICAL` top/left-aligned and both slots are `FILL`/`HUG` left-aligned, so `box.insertChild(0, valueInstance)` is the whole fix; no alignment or sizing changes. Decide per card, not per slide: verified example — "95%" / "New to your store" and "9 in 10" / "Of Tabby's top 10% shoppers" are swapped (number-first), while "Maximum spend limit" / "SAR 20K" and the lime "Uplift at partner stores" / "+25%" keep the template order (standalone labels).
- **Label-first sentence** ("Refunds may take" + "5 to 7 days"): keep the template's order — label, then value.
- **Standalone label** ("Average order value" / "109,000"): either order reads fine; keep the template's.

In any comparison slide (us vs. competitor, before vs. after), lime green goes to the favorable side.

**Corollary — grouped is not the same as compared.** A highlight only means something if one side is
genuinely meant to win. Content that merely *groups* items by audience, channel, market or category
("For businesses / For customers", "Online / In-store") has no favorable side, so any template whose
design asserts one is the wrong pick:

- **`table` /1 and /2 highlight one column** (lime vs. grey). Use them for a real comparison — Tabby vs.
  banks, our plan vs. theirs. Reach for them for a grouped list and you claim businesses matter more than
  customers, which the source never said.
- Same trap with a dark "our side" card, or lime on one card in an otherwise neutral row.

For grouped-but-equal content use **one card per item, all identical**, and carry the grouping with a
label above each group rather than with colour:

```js
// cards/icon row — labels sit above each pair, spanning it
const xs = [cards[0].absoluteBoundingBox.x, cards[2].absoluteBoundingBox.x];
const spanW = (cards[1].absoluteBoundingBox.x + cards[1].absoluteBoundingBox.width) - xs[0];
```
`cards/icon` is usually the right family (icon + title + body fills its natural card height).
**Drop the `Number` chip when the items aren't a sequence** — benefits and feature lists are not steps:
```js
const num = card.children.find(c => c.type === 'INSTANCE' && c.name === 'Number');
if (num) num.remove();
```

### Vary template families across the deck

A deck where every content slide is the same family (all cards, all columns) reads as monotonous — even if each slide is individually fine. **Balance is a first-class goal:** as you plan (and especially when redesigning slides one at a time), track which families you've already used and deliberately reach for a different one for the next text-heavy slide. Three sentences can become `cards/icon` on one slide and `text/process` (numbered open columns) on another — same decomposition logic, different visual treatment. Vary the *layout*, not the headline scale — see "One headline size across all content slides" below. When the user asks you to "do the same" to another slide, they mean apply the same *decomposition*, not the same *template*.

### One headline size across all content slides

**Headline scale is chrome, not a differentiator.** Pick one size for every content slide in the deck —
`H3` is the templates' default and the right choice — and hold it. Reserve the larger sizes for the slides
that are structurally different:

| Slide role | Headline |
|---|---|
| Cover | `H2` (or the cover template's own size) |
| Agenda / table of content | `H2` |
| Section divider, closer | `H1` |
| **Every content slide** | **`H3`** |

A single content slide at `H2` looks like a mistake rather than emphasis — it reads as the deck losing its
grid, and it's the kind of thing a reviewer spots immediately when paging through. Templates don't enforce
this for you: they ship a mix (`text/columns` /11 ships `H2`, most others `H3`), so **check the headline
size on every clone and normalise it**, the same way you normalise the subtitle to `Body Big`.

Two knock-on rules:
- When you step a headline `H2 → H3`, put the subtitle gap back to the template default (~40). The 48px
  gap belongs to display headlines only.
- At `H3` the slide headline and the card titles below it are the same size. That's fine and consistent
  across the system — position and the card background carry the hierarchy, not scale. Don't "fix" it by
  bumping the headline back up.

### Prefer cards over stacked text sections (visual-first)

**A text+image slide whose left column is headline + subtitle + 2 stacked text sections reads as a wall of text**, even with an image on the right. The standing preference is **visual first**: convert those bottom sections into card panels. The card family lives in `text+image/photo` (/17 at colIdx 86, /18 at colIdx 87) — but the pattern is a **graft**: clone just the `Text cards` frame and drop it onto the slide you already have, keeping that slide's own screen or illustration on the right.

Applies to `text+image/screen` /3–/6 and `text+image/illustration` /15–/16 — their bottom "sections" are plain text boxes by default.

```js
const proto = row.children[87].children.find(c => c.name === 'Text cards');  // /18 — bolder cards
const cards = proto.clone();
slide.appendChild(cards);                 // append BEFORE x/y
cards.x = 64;
slide.children.find(c => c.name === 'Text box' && c.y > 400).remove();   // drop the old sections box

// fill title + body per card, THEN hug so the 48px insets come back
cards.children.forEach((c, i) => {
  const ts = c.findAll(n => n.type === 'INSTANCE' && n.name === 'Components/Typography styles');
  ts[0].setProperties({ 'Type text#138:22': titles[i], 'Set size': 'Subhead' });
  ts[1].setProperties({ 'Type text#138:22': bodies[i], 'Set size': 'Body Big' });
});
for (const c of cards.children) c.primaryAxisSizingMode = 'AUTO';
cards.primaryAxisSizingMode = 'AUTO';
cards.y = 980 - Math.round(cards.height);  // bottom-align to the footer line
```

**For a horizontal row of cards, hug to discover the height, then pin every card to the tallest** — otherwise the row is ragged and the parent's stale `.height` drops it over the footer:
```js
const realH = Math.max(...cards.children.map(c => Math.round(c.absoluteBoundingBox.height)));
cards.counterAxisSizingMode = 'FIXED'; cards.resize(cards.width, realH);
for (const c of cards.children) { c.primaryAxisSizingMode = 'FIXED'; c.resize(c.width, realH); }
cards.y = 980 - realH;
```
(A vertical stack like `text+image/photo`'s doesn't need the pin — hug + bottom-align is enough.) See `slides-api.md` for why `.height` lies and why `layoutAlign: 'STRETCH'` alone doesn't work.

Rules learned the hard way:
- **Step the titles to `Subhead` and the bodies to `Body Big`.** /18 ships `H3` titles, which wrap to two lines in the 880px column, inflate each card to ~290px, and collide with the subtitle. Subhead + Body Big is the balanced pair (cards land ~230–280px). If the bodies are too long for the cards, `Body Small` is fine ("Card body size" above).
- **Always hug (`primaryAxisSizingMode = 'AUTO'`) after filling.** The cards ship FIXED height; real copy collapses the bottom padding. Verify `topInset === botInset === 48`.
- **Check the gap to the headline block.** After bottom-aligning, `cards.y - (topBox.y + topBox.height)` should be ≥ ~48. If it's tight, shorten the **subtitle** to one fewer line rather than shrinking the cards — a 3-line subtitle is what squeezes the stack.
- Cards on two adjacent slides will differ in height if their bodies differ in line count. That's fine — don't force parity by cutting meaning.

### Full product screens get a phone mockup; interface fragments don't

**Decide what the visual actually is before picking the template.** Two different things get called "a screen":

| What you're showing | Treatment | Templates |
|---|---|---|
| A **full product screen** — a whole app view from `catalog/screens.md` (checkout, card wallet, payment link, account) | **Always put it in a phone mockup.** A full screen floating flat and cropped reads as a broken screenshot. | `text+cards` 86–95 (`Put App Screen Here` + `Phone_dark`), `text+image/screen` 66–73, `text+image/screen-in-hand` 74–79, `product-explainer` 97–106, `cover` /4–/5 |
| A **piece of interface** — one component, card, chip row, notification, table or partial UI frame | **No phone.** Let the fragment sit flat in the image tile, sized to the tile. A bezel around a single component looks like a mistake. | `text+cards` flat tiles, `text+image/illustration` 80–81, `stats+visual` 50–53 |

`text+cards` (colIdx 90–99) ships **both** treatments in one template — that's the tell. In each of these templates one card carries the full mockup (`Put App Screen Here` + `Phone_dark`) while the others hold flat UI fragment frames (e.g. `Cash Account-EN`, `Pay Over Time-EN`). Pick per card:

- Row of full product screens (e.g. online / in-store / payment links) → **give every card the mockup**, cloned from the template's own mockup card. Don't leave a row where one screen has a phone and the others are bare — the row must be consistent.
- Row of UI fragments → leave the flat tiles alone and drop the mockup card's phone.

**Never cover-fill a full product screen into a landscape tile.** It crops the top and bottom, loses the app's chrome, and is the exact failure the mockup exists to prevent. Scale to the holder width at the screen's natural aspect (the mockup holder is already sized for it) and let the frame clip the phone's bottom.

The recipe for grafting the mockup onto every card in a row is in `templates/text-cards.md`.

### Use the template's native slots — don't strip and hand-build

When redesigning a slide, split the text into the slots the template already provides (headline, subtitle, and its card/section slots) and leave the template's layout intact. **Do NOT remove a template's card frame and hand-roll a custom composition** (custom section frames, inline-bold statements, manual vertical-centering). That reads as off-template and the user will (rightly) push back with "stick to the template."

Even a short one-liner splits cleanly into a template's slots. Example (a positioning sentence on `text+image/photo` /2, which has 2 gray title+body cards next to a photo):
- Headline: `How are we positioning this product or feature?`
- Card 1 — title `Accelerate growth` / body `Marketing Solutions gives businesses, whether online or in-store, the tools to accelerate growth`
- Card 2 — title `For free` / body `By getting their brand and products in front of millions of high-intent shoppers, for free`

The card titles are concise verbatim payoffs (extracted implied titles); the bodies carry the two clauses. It's fine for a short title to echo a word in its body — that's how a title-plus-body card summarizes. If a template slot is genuinely unused, hide it; don't delete the whole structure. Keep any photo the template carries (photos cover-fill; leave them bleeding) — a photo on the closer bookends the cover.

A truly bare statement treatment (one big centered sentence, no cards) is only right when the chosen template is itself a bare statement/quote layout — not when you've stripped a slotted template to fake one.

### Don't recreate the source layout

The source deck's layout is not a blueprint — it's raw content. A single dense table in the source might become 3 slides. A bulleted list might become an icon card layout. A flat sequence of items might become grouped overview + detail. Always ask: what's the clearest way to present this content, not: how do I fit this content into the source's structure.

---

## Family index

| Family | colIdx range | File |
|---|---|---|
| cover | 3–9 | templates/cover.md |
| table-of-content | 11 | templates/table-of-content.md |
| section-divider | 13–14 | templates/section-divider.md |
| text/simple | 16–21 | templates/text-simple.md |
| text/columns | 23–34 | templates/text-columns.md |
| text/process | 35–38 | templates/text-process.md |
| text/numbers | 40–49 | templates/text-numbers.md |
| stats+visual | 50–53 | templates/stats-visual.md |
| cards/text | 55–59 | templates/cards-text.md |
| cards/icon | 60–64 | templates/cards-icon.md |
| cards/steps | 65–68 | templates/cards-steps.md |
| text+image/screen | 70–77 | templates/text-image-screen.md |
| text+image/screen-in-hand | 78–83 | templates/text-image-screen-in-hand.md |
| text+image/illustration | 84–85 | templates/text-image-illustration.md |
| text+image/photo | 86–88 | templates/text-image-photo.md |
| text+cards | 90–99 | templates/text-cards.md |
| product-explainer | 101–110 | templates/product-explainer.md |
| quote | 112–115 | templates/quote.md |
| table | 117–122 | templates/table.md |
| logos | 124–125 | templates/logos.md |
| timeline | 143–144 | templates/timeline.md |
| end-slide | 146–147 | templates/end-slide.md |
