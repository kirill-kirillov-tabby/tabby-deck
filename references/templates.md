# Template Catalog

**Slides file:** `SiiQDLIBkdGKf0yXPpbOoV`

All 144 templates live in a single flat `SLIDE_ROW`. Navigate by `colIdx`: `row.children[colIdx]`.

For variant tables and selection rules, load the per-family file: `references/templates/[family].md`.

---

## DESIGN PATTERNS

Universal principles that apply to any deck, regardless of content.

### Add hierarchy to flat source material

Source decks often present content as flat sequences — one item after another with no grouping. When you see many similar items in a row, restructure into hierarchy: section divider → grouped overview → individual detail slides.

The overview groups items by a meaningful dimension (pricing model, funnel stage, type). The detail slides that follow can then go deeper on each. This adds slides but makes the deck far easier to follow.

### Section dividers go before, not between

Always place section dividers at the start of a section — they announce what's coming, not what just ended. The title should be the reveal, not a label. Use the subtitle slot for a one-liner that frames the section's angle, not just a category name.

### Lime green = the hero

In any stats slide, the lime green card is the single most important metric — the one number you want the audience to leave with. Pick it deliberately based on what the slide is trying to prove, not just which number is largest.

In any comparison slide (us vs. competitor, before vs. after), lime green goes to the favorable side.

### Vary template families across the deck

A deck where every content slide is the same family (all cards, all columns) reads as monotonous — even if each slide is individually fine. **Balance is a first-class goal:** as you plan (and especially when redesigning slides one at a time), track which families you've already used and deliberately reach for a different one for the next text-heavy slide. Three sentences can become `cards/icon` on one slide and `text/process` (numbered open columns) on another — same decomposition logic, different visual treatment. Vary headline scale too (a normal H2 on one slide, a giant display headline on another) — it's a cheap, effective way to differentiate. When the user asks you to "do the same" to another slide, they mean apply the same *decomposition*, not the same *template*.

### Prefer cards over stacked text sections (visual-first)

**A text+image slide whose left column is headline + subtitle + 2 stacked text sections reads as a wall of text**, even with an image on the right. The standing preference is **visual first**: convert those bottom sections into card panels. The card family lives in `text+image/photo` (/17 at colIdx 82, /18 at colIdx 83) — but the pattern is a **graft**: clone just the `Text cards` frame and drop it onto the slide you already have, keeping that slide's own screen or illustration on the right.

Applies to `text+image/screen` /3–/6 and `text+image/illustration` /15–/16 — their bottom "sections" are plain text boxes by default.

```js
const proto = row.children[83].children.find(c => c.name === 'Text cards');  // /18 — bolder cards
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
- **Step the titles to `Subhead` and the bodies to `Body Big`.** /18 ships `H3` titles, which wrap to two lines in the 880px column, inflate each card to ~290px, and collide with the subtitle. It also pairs a huge title with `Body Small` bodies that read as fine print. Subhead + Body Big is the balanced pair (cards land ~230–280px).
- **Always hug (`primaryAxisSizingMode = 'AUTO'`) after filling.** The cards ship FIXED height; real copy collapses the bottom padding. Verify `topInset === botInset === 48`.
- **Check the gap to the headline block.** After bottom-aligning, `cards.y - (topBox.y + topBox.height)` should be ≥ ~48. If it's tight, shorten the **subtitle** to one fewer line rather than shrinking the cards — a 3-line subtitle is what squeezes the stack.
- Cards on two adjacent slides will differ in height if their bodies differ in line count. That's fine — don't force parity by cutting meaning.

### Full product screens get a phone mockup; interface fragments don't

**Decide what the visual actually is before picking the template.** Two different things get called "a screen":

| What you're showing | Treatment | Templates |
|---|---|---|
| A **full product screen** — a whole app view from `catalog/screens.md` (checkout, card wallet, payment link, account) | **Always put it in a phone mockup.** A full screen floating flat and cropped reads as a broken screenshot. | `text+cards` 86–95 (`Put App Screen Here` + `Phone_dark`), `text+image/screen` 66–73, `text+image/screen-in-hand` 74–79, `product-explainer` 97–106, `cover` /4–/5 |
| A **piece of interface** — one component, card, chip row, notification, table or partial UI frame | **No phone.** Let the fragment sit flat in the image tile, sized to the tile. A bezel around a single component looks like a mistake. | `text+cards` flat tiles, `text+image/illustration` 80–81, `stats+visual` 50–53 |

`text+cards` (colIdx 86–95) ships **both** treatments in one template — that's the tell. In each of these templates one card carries the full mockup (`Put App Screen Here` + `Phone_dark`) while the others hold flat UI fragment frames (e.g. `Cash Account-EN`, `Pay Over Time-EN`). Pick per card:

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
| text+image/screen | 66–73 | templates/text-image-screen.md |
| text+image/screen-in-hand | 74–79 | templates/text-image-screen-in-hand.md |
| text+image/illustration | 80–81 | templates/text-image-illustration.md |
| text+image/photo | 82–84 | templates/text-image-photo.md |
| text+cards | 86–95 | templates/text-cards.md |
| product-explainer | 97–106 | templates/product-explainer.md |
| quote | 108–111 | templates/quote.md |
| table | 113–118 | templates/table.md |
| logos | 120–121 | templates/logos.md |
| timeline | 139–140 | templates/timeline.md |
| end-slide | 142–143 | templates/end-slide.md |
