Workflow: Build a New Deck — Create mode

**Mode: Create.** You own the words — rewrite, rephrase, tighten, merge, and write new heading/connective copy to make the deck sharp and on-message (preserve the source's meaning and facts). The decomposition patterns below are still your best tool for finding structure, but the verbatim constraint does NOT apply here — that's the Redesign contract (`workflows/redesign-deck.md`). If the user actually wants their existing deck reskinned without rewording, you're in the wrong workflow — switch to redesign-deck.md.

<required_reading>
Read these before building:
1. `references/color-rules.md` — approved variable palette; no fill may be set without checking this
2. `references/slides-api.md` — API gotchas and known traps that cause silent failures
3. `references/templates.md` — design patterns; read before choosing any template family
4. `references/catalog/illustrations.md` — all illustration assets with component keys; needed for Phase 1
5. `references/catalog/screens.md` — all product screen assets with component keys; needed for Phase 1
6. `references/copy-rules.md` — Tabby brand voice, house rules and slot-level copy craft; **Create-mode only, and mandatory**. Needed for Phase 0.5.
</required_reading>

<process>

**Steps:** 1 Read the source · 2 Plan (Phase 0 decompose · **Phase 0.5 write the copy in Tabby voice** · Phase 1 visual assets · Phase 2 template selection) · **3a Preflight: delete the duplicated title slide (149 → 148)** · 3 Read the Slides structure · 4 Build (Checks A / A2 / A3 / B / C / D) · 5 Separate the deck into its own section · 6 Keep templates until done, then remove.

**Step 1 — Read the source**

Accept a PDF or doc. Read it fully before touching Figma.

Ask the user for:
- **Deck title** — infer from the first slide or first heading. Ask only if absent.
- **Figma Slides file URL** — the user's **own** file, created from the Tabby template: new Figma Slides file → template picker → **The Tabby Deck** → **"Add all slides"**. A fresh file per deck; never build in a shared or previously used one. (The template is available to everyone in the Tabby Figma org — there is no file to request access to.)

Chrome rules:
- Footer: always — deck title (left) + page number (right)
- Header: only if explicitly requested — except on a cover, where the template may already use it for the logo (leave the cover's chrome exactly as the template ships it)
- Cover slide: footer with logo, no page number

---

**Step 2 — Plan the deck**

**Phase 0 — Content decomposition**

Do this before assigning visuals or templates. The source is raw material — your job is to find the visual structure latent in it.

What to look for:

| Pattern | What to do |
|---|---|
| A sentence making a self-contained point | Treat as a separate card item |
| "Store Listing promotes products across…" | Split: title `Store Listing` / body `promotes products across…` — both substrings from source |
| A contrast sentence: "X, but Y" / "X without Y" / "X, however Y" | Split at the pivot: bold lead (the setup, `X`) as the card title + the gap (`but Y`) as the body. Reads as a mini narrative — used on the "problem" slide. Body may start lowercase ("but don't know how.") — that's fine after a bold lead. |
| A definition/description sentence ("MS is a bundled suite of discovery tools that…") | Extract a concise **implied title** (the subject noun phrase, e.g. `A bundled suite of discovery tools`) + verbatim descriptive remainder as body (`that helps merchants…`). See the title-extraction nuance below. |
| A short step or point (one sentence, no detail after it) | Keep it whole as one bold `H3` card title — don't split it into a bold fragment + a regular continuation |
| A number inside a sentence — a duration, amount, percentage, count ("Refunds may take 5 to 7 days.") | It's a stat: label `Refunds may take` + value `5 to 7 days` in the lime hero card (`references/templates.md` → "Lime green = the hero") |
| FAQ / question-and-answer pairs | 6 per slide in open columns, 3 × 2 (`references/templates/text-columns.md` → "FAQ / Q&A slides"), not 3 per slide |
| A how-to / "do this, then this" sequence | Numbered cards (`Number` chip at the top of each card) |
| 3 features / benefits / risks in sequence | One card / column per item |
| 5–6 distinct points in one section | Split across 2 slides (e.g. 3 cards + 3 cards) |
| "First… Second… Finally…" | Convert ordinals to numbered eyebrow circles (1 / 2 / 3), keep the point text as-is |
| "However," / "Furthermore," / "In addition," | Keep the word in the text exactly as written |

Word rules (Create mode):
- **You may rewrite — and you must, in Tabby's voice.** Rephrase, tighten, merge sentences, and write new headings/labels/connectives so each slide is crisp. Stay true to the source's meaning and facts — don't invent claims or numbers. The voice is not optional: Phase 0.5 and `references/copy-rules.md` govern how the words sound.
- The decomposition patterns above are how you find structure; in Create mode they're tools, not constraints. (The strict verbatim version — "every shown word is a substring; title extraction may drop only framing" — is the **Redesign** contract in `workflows/redesign-deck.md`.)
- Ordinal words ("First", "Second", "Finally") may become the template's numbered eyebrow element instead of inline text.
- When the user says "do the same" to the next slide, they mean apply the same *decomposition*, not the same *template* — pick a different family for deck balance (see `references/templates.md` → "Vary template families across the deck").

Output of this phase: a slide-by-slide slot breakdown — which idea goes in headline, subtitle, each card title, each card body — before any visual or template is chosen. This breakdown feeds Phase 0.5, and drives Phase 1 and Phase 2.

---

**Phase 0.5 — Write the copy in Tabby's voice**

Phase 0 found the structure. Now write the actual words, before you touch visuals or templates.

**Read `references/copy-rules.md` now** — brand voice, house rules, key brand facts, headline
technique, and the per-slot length targets. Then write the final string for every slot you
identified in Phase 0 — headline, subtitle, eyebrow, each card title, each card body, each stat
number and label, dividers, cover, closer.

Turn the Phase 0 breakdown into a copy table:

| Slide | Slot | Final copy | Note |
|---|---|---|---|
| 1 Cover | headline | Get in front of 25M shoppers | |
| 1 Cover | subtitle | Marketing Solutions for Tabby partners | |
| 3 Problem | headline | Shoppers are ready. Discovery isn't. | |
| 3 Problem | card 1 title / body | High intent / 25M shoppers open Tabby to decide what to buy | |

Rules:
- **These strings are final.** Step 4 fills them into Figma as written. Do not compose or
  "tighten" copy at fill time — copy written while wrangling a text slot always comes out
  source-shaped.
- Write to the length targets in `copy-rules.md`. Copy sized to those targets rarely trips
  Check B (overflow) later.
- Run the **copy QA checklist** at the end of `copy-rules.md` over the whole table before
  moving to Phase 1. Fix everything it catches here — it's free now and expensive in Figma.
- Read the headline column top to bottom on its own. It should tell the deck's story with
  nothing else. If it reads as a table of contents, the headlines are labels — rewrite them
  as claims.
- Don't invent facts. You own the wording, not the claims. If a slide wants a number the
  source doesn't have, flag it to the user rather than supplying one.

If Check B later forces a change, **downsize the type or restructure the layout first** — the
copy has already passed QA. Only rewrite a line if downsizing genuinely can't save it, and
re-run the copy checklist on the new line.

---

**Phase 1 — Visual assets first**

Do this before touching the template index. You read the catalog files in required_reading above — now apply them.

For every slide in the source, fill in this table:

| Slide | Content summary | Visual asset | Asset type | Text-only reason (if blank) |
|---|---|---|---|---|
| Cover | Product name | e.g. Photo/XL-size/Marketing Solutions | XL photo | — |
| Problem | Merchant pain | e.g. Monion/M-size/Business performance | Illustration | — |
| 3 features | Product UI | e.g. 3 screens (one per card) | Screens | — |
| Pure stats | Key numbers | — | — | Raw metrics — image adds no value |

Rules for the table:
- Leave "Visual asset" blank only when "Text-only reason" is filled. A slide with both columns blank is not allowed.
- Prefer catalog assets that are thematically specific to the content (e.g. a Marketing Solutions XL photo for a Marketing Solutions cover, not a generic illustration).
- Check screens first for any slide showing a product feature — product UI screenshots always outperform text descriptions.

---

**Phase 2 — Template selection**

Match each asset type to a template family, then note which template files to load in Step 4.

Asset type → template family:

| Asset | Template family |
|---|---|
| XL photo | `cover` /2 or /3 |
| Lifestyle photo | `text+image/photo` |
| Illustration (Monion / brand) | `text+image/illustration` |
| 1 full product screen | `text+image/screen` (phone mockup — required for full screens) |
| 1 interface fragment (component, chip row, notification) | `text+image/illustration` or `stats+visual` — flat tile, **no phone** |
| 2–4 items, each with a screen or illustration | `text+cards` — graft the mockup onto every card if the items are full screens |
| Stats with one visual accent | `stats+visual` |
| No visual (justified) | `text/simple`, `text/columns`, `cards/text`, etc. |

Other rules:
- Match the variant to the content volume — don't force content into a template too small or too large
- Source deck layout is raw content, not a blueprint — restructure freely
- Highlight the one key number with the template's **lime hero card** (`text/numbers` /3–/7, /10), and "our side" in a comparison with lime too — `references/templates.md` → "Lime green = the hero". Never highlight when the items are just grouped peers.
- An ordered process: `cards/steps` first (`templates/cards-steps.md`)
- Text-only card rows: bold `H3` cards first, then `cards/icon` / numbered step cards only if the text doesn't fit — `references/templates.md` → "Text-only card rows: bold headlines first"

Full family index:

| Family | colIdx | File | Pick when |
|---|---|---|---|
| cover | 3–9 | templates/cover.md | First slide |
| table-of-content | 11 | templates/table-of-content.md | Source has explicit TOC |
| section-divider | 13–14 | templates/section-divider.md | Clear section break |
| end-slide | 146–147 | templates/end-slide.md | Last slide |
| text/simple | 16–21 | templates/text-simple.md | Headline + body, no visuals |
| text/columns | 23–34 | templates/text-columns.md | 2–4 parallel items, no images |
| text/process | 35–38 | templates/text-process.md | Numbered steps, pure text |
| text/numbers | 40–49 | templates/text-numbers.md | Stats or metrics |
| stats+visual | 50–53 | templates/stats-visual.md | Stats + visual asset |
| cards/text | 55–59 | templates/cards-text.md | 2–6 items (eyebrow+title+body) |
| cards/icon | 60–64 | templates/cards-icon.md | 2–6 items with icons |
| cards/steps | 65–68 | templates/cards-steps.md | 2–5 ordered steps, arrows between cards |
| text+image/screen | 70–77 | templates/text-image-screen.md | Text + floating phone mockup |
| text+image/screen-in-hand | 78–83 | templates/text-image-screen-in-hand.md | Text + phone-in-hand photo |
| text+image/illustration | 84–85 | templates/text-image-illustration.md | Text + illustration |
| text+image/photo | 86–88 | templates/text-image-photo.md | Text + lifestyle photo |
| text+cards | 90–99 | templates/text-cards.md | 2–4 items each with image |
| product-explainer | 101–110 | templates/product-explainer.md | Step-by-step product walkthrough |
| quote | 112–115 | templates/quote.md | Customer testimonial |
| table | 117–122 | templates/table.md | Comparison grid or pricing |
| logos | 124–125 | templates/logos.md | Partner logo grid |
| timeline | 143–144 | templates/timeline.md | Roadmap or multi-phase plan |

---

**Step 3 — Read the Slides structure**

**Step 3a — Preflight: drop the duplicated title slide (do this before anything else).**

When the user creates a new Slides file from the Tabby template and hits **"Add all slides"**, Figma inserts the title/cover slide **twice** — the row comes in at **149 slides**, with slides 1 and 2 both being the "Tabby Deck Template" cover. That pushes every other template one position right (`+1` colIdx), so the family table above (cover 3–9, TOC 11, …) silently points at the wrong slide.

**Delete one of the two duplicate covers first, so the row is exactly 148, then read the structure.** Never "just add +1" to the colIdx values — fix the file.

```js
const page = figma.root.children[0];
await figma.setCurrentPageAsync(page);
const grid = page.children.find(c => c.type === 'SLIDE_GRID');
const row = grid.children[0];

let removed = null;
if (row.children.length === 149) {
  const a = row.children[0], b = row.children[1];
  const sig = s => s.children.map(c => c.name).join('|') + '::' +
    s.findAll(n => n.type === 'TEXT').map(t => t.characters).join('|');
  if (sig(a) === sig(b)) {           // both are the "Tabby Deck Template" cover
    removed = b.id;
    b.remove();                      // keep the first, drop the duplicate
  }
}
return { count: row.children.length, removed }; // count MUST be 148 before you continue
```

If the count is 149 but the first two slides do **not** match, stop and inspect — don't guess which to delete. If it's already 148, do nothing. **A count of 144 or 145 means the file was made from the older template:** it has no `cards/steps`, and every colIdx from 65 up is 4 too high for it. Stop and ask the user for a new file made from the current template. Any other count means the template changed again, so stop and tell the user too.

Sanity check after the delete: `row.children[3]` is the lime-green headline-only cover (`cover /1`) and `row.children[11]` is the "Table of content" template. If they aren't, the colIdx map is off and every later step will clone the wrong slide.

```js
const page = figma.root.children[0];
await figma.setCurrentPageAsync(page);
const grid = page.children.find(c => c.type === 'SLIDE_GRID');
const row = grid.children[0]; // templates: all 148 in one SLIDE_ROW — leave this intact

// Create the deck's OWN row, appended below the templates row:
const deckRow = figma.createSlideRow();
deckRow.name = DECK_TITLE; // section label, e.g. "Marketing Solutions"
```

**Build the deck in `deckRow`, never in the templates row.** `slide.clone()` inserts the copy adjacent to its original in the templates row (momentarily shifting later colIdx), but you immediately move it out with `deckRow.appendChild(clone)` — which restores the templates row to its original 148-slide order. So template node IDs **and** `row.children[colIdx]` stay stable for the entire build, and the templates survive for the next deck. Capturing the node IDs of the templates you need up front is still a good safety habit. If you must re-find a template mid-build, identify it by **structure** (child frames, typo sizes, image type). Tell deck slides from templates by footer title (deck slides carry the deck title; templates read "Presentation Title").

---

**Step 4 — Build the deck**

Load the family files you identified. For each slide:
1. `const template = flat(colIdx)` (or `await figma.getNodeByIdAsync(templateId)`) — both stay valid because clones are moved out each step
2. `const clone = template.clone(); deckRow.appendChild(clone)` — moves the clone out of the templates row (restoring its order) into the deck row below. Track `clone.id` for ordering/QA
3. Fill all text slots on the clone — **use the Phase 0.5 copy table verbatim**; don't write or edit copy here
4. Run checks below — fix before continuing
5. Inject the visual asset: look up the asset's **key** in `references/catalog/component-keys.md` (keys are pre-resolved — no lookup round-trip), then `importComponentByKeyAsync(key)` → `createInstance()` → `slide.insertChild(1, inst)` → set x/y after insertion. To replace a template placeholder in-place, `placeholderInstance.swapComponent(importedComponent)` keeps its frame/size. For a direction/market variant of an already-placed asset, no key is needed — reach the sibling via `await inst.getMainComponentAsync()` → `.parent.children`. A screen the user links from **another Figma file** has no key — export it as PNG and upload it (`slides-api.md` → "Screens from another Figma file")
6. Chrome. **Content slides:** fill the footer (deck title left, page number right) and hide `Components/Header` — clones ship it visible (Check A5). Mind the Footer's variant constraints in `slides-api.md`: with `Cover slide: 'No'`, the `Logo size` / `Logo color` / `Date` axes must all be `'Not applicable'`, and an invalid combo throws and rolls back the entire script. **Cover slides:** do NOT hide the header and do NOT force the footer into cover mode — the cover template already switched exactly one of the two on to carry the logo (cover /2 uses the **header**, every other variant uses the footer). Mirror the template's own header + footer props, then override only `Date`. See `slides-api.md` → "On a COVER, never touch the header or the footer"

Build in batches of 5–8 slides per `use_figma` call.

**Typography fill pattern (critical — sort order instability)**

Every `setProperties()` call resizes the instance and triggers auto-layout reflow, which changes the `absoluteBoundingBox.y` of every other typo on the slide. A sorted array captured before fills is stale after the first fill.

Always use this pattern:

```js
// 1. Pre-capture positions ONCE on the fresh clone, before any fills
const bounds = clone.absoluteBoundingBox;
const pc = clone.findAll(n =>
  n.type === 'INSTANCE' && n.name === 'Components/Typography styles'
).filter(n => {
  let p = n.parent;
  while (p && p !== clone) {
    if (p.name === 'Components/Footer' || p.name === 'Components/Header') return false;
    p = p.parent;
  }
  return true;
}).map(n => ({
  n,
  rx: Math.round((n.absoluteBoundingBox?.x ?? 0) - bounds.x),
  ry: Math.round((n.absoluteBoundingBox?.y ?? 0) - bounds.y),
}));

// 2. Map nodes to roles by position (stable — positions captured before any fills)
const headline = pc.find(t => t.ry < 200);
const subtitle  = pc.find(t => t.ry >= 200 && t.ry < 430);
// For multi-column templates: inspect the template first to get exact ry values,
// then split at the MIDPOINT between title row and body row
// e.g. titles at ry=556, bodies at ry=610 → split at 583
const colTitles = pc.filter(t => t.ry >= 430 && t.ry < 583).sort((a,b) => a.rx - b.rx);
const colBodies = pc.filter(t => t.ry >= 583 && t.ry < 900).sort((a,b) => a.rx - b.rx);

// 3. Fill everything in one pass — positions don't matter after mapping
ty(headline.n, 'Headline text', 'H3');
colTitles.forEach((t, i) => ty(t.n, titles[i]));
colBodies.forEach((t, i) => ty(t.n, bodies[i]));
```

Rules:
- Never call `typos()` (sort-based) and then fill across multiple `setProperties()` calls
- Always inspect the template first to get actual ry values, then split at the midpoint between rows
- If a subtitle slot needs to be filled after the headline is already set, find it by node reference (from pre-capture), not by re-sorting

**Check A — Hide all empty text slots (run on every slide)**

After filling text, scan every Typography instance in the slide:

```js
const emptySlots = slide.findAll(n =>
  n.type === 'INSTANCE' &&
  n.name === 'Components/Typography styles' &&
  n.componentProperties['Type text#138:22']?.value === ''
);
for (const slot of emptySlots) slot.visible = false;
```

On cover slides, also bottom-align the text box after hiding empty slots:
1. `textBox.resize(textBox.width, visibleHeight)` — shrink to visible content height
2. `textBox.y = 980 - visibleHeight` — bottom-align to the footer line

Never leave an empty text slot visible — it silently breaks spacing.

**Check A2 — Detect half-empty cards (run on cards/text and cards/icon)**

`cards/text` cards are TALL (~652px). With `Subhead` titles and short text, each card is left half-empty with a dead band at the bottom — flag it, don't paper over it:

```js
const row = slide.children.find(c => c.layoutMode === 'HORIZONTAL' && (c.name === 'Cards' || c.name === 'Text card'));
if (row) {
  const flags = row.children.map(card => {
    const content = card.children.filter(c => c.visible).reduce((sum, c) => sum + c.height, 0);
    return { card: card.name, fill: (content / card.height).toFixed(2) };
  }).filter(f => Number(f.fill) < 0.65);   // <65% filled = dead space
  return { needsRework: flags.length > 0, flags };
}
```

This applies to **every fixed-height card family**, not just `cards/text` — `text+image/photo` /17 (304px cards) and `text/columns` /11–/12 (598px cards) fail it just as often. For those two the fix is not a different template but **hug → measure → pin** (`references/templates.md`), since the family is already right.

If a `cards/text` card is under ~65% filled, **do not center the content — no Tabby template centers card text.** Step the titles up to `H3` and keep short items as one whole sentence (`references/templates.md` → "Text-only card rows: bold headlines first"). With bold titles the cards fill (a verified 4-step row measured 0.72–0.90). If one item is a number ("5 to 7 days"), make it the lime hero stat instead. Only when the text overflows at `H3` do you move to `cards/icon` or `cards/steps`.

**Check A3 — Swap placeholder icons (run on cards/icon and text/process)**

Cloned icon cards carry meaningless default icons (usually `Shopping / BagStroke`, `Documents / Document`, `Miscellaneous / Signature`, repeated across cards). Leaving them is a QA failure. Swap each for an icon matching its card's meaning and distinct within the slide, using the keys + concept map in `references/catalog/icons.md`:

```js
const icon = card.findAll(n => n.type === 'INSTANCE' && /^Icons \/ 24 x 24/.test(n.name))[0];
icon.swapComponent(await figma.importComponentByKeyAsync('ICON_KEY')); // preserves size/position/color
```

**Check A4 — Stacked text sections must become cards (run on every text+image slide)**

A `text+image/screen` /3–/6 or `text+image/illustration` /15–/16 slide whose left column is headline + subtitle + 2 plain text sections is a wall of text — the deck is **visual first**, and a picture on the right does not excuse a text slab on the left.

```js
// flag: a lower "Text box" holding 3+ visible typography instances
const lower = slide.children.filter(c => c.name === 'Text box' && c.visible && c.y > 400);
const needsCards = lower.some(b => b.findAll(n =>
  n.type === 'INSTANCE' && n.name === 'Components/Typography styles' && n.visible).length >= 3);
```

If flagged, graft the `Text cards` frame from template 83 onto the slide — full recipe, typography sizes and the hug/bottom-align steps are in `references/templates.md` → **"Prefer cards over stacked text sections"**. Keep the slide's own screen/illustration.

**Check A5 — Hide the template header (run on every CONTENT slide — never on a cover)**

Clones arrive with a **visible** `Components/Header` reading "Section Title / Subsection title". Hide it at creation time alongside the footer fill:

```js
const h = slide.children.find(c => c.name === 'Components/Header'); if (h) h.visible = false;
```

**Exempt every cover slide.** Cover templates are the one place the header is legitimately on: some variants put the tabby wordmark in the **header** (cover /2, colIdx 4 — Small/Green top-left) and the rest put it in the **footer**, with the unused slot shipped `Hide: 'Yes'`. Hiding the header on a /2 cover deletes the top-left wordmark, and a chrome helper that then forces `Cover slide: 'Yes'` onto the footer re-adds the logo at the bottom — crowding the headline and subtitle. Mirror the cover template's own header + footer configuration instead of setting either from scratch; the recipe (`mirrorChrome`) and the per-variant table are in `references/slides-api.md` → "On a COVER, never touch the header or the footer".

**Check A6 — Empty band under the headline (run on every text-only content slide)**

A text-only slide whose content sits at the bottom with a big empty band below the headline looks unfinished (e.g. 4 open step columns at y=679 under a headline block ending at y=222):

```js
const top = slide.children.find(c => c.name === 'Text box' && c.y < 200);
const body = slide.children.filter(c => c.visible && c !== top && !/^Components\/(Header|Footer)/.test(c.name));
const gap = Math.min(...body.map(c => c.y)) - (top.y + top.height);
// gap > 300 → flag
```

If flagged, rebuild the content as bold `H3` cards that fill from under the headline to the footer (`references/templates.md` → "Text-only card rows: bold headlines first"). A slide with a photo, screen or illustration is exempt; the visual carries the space.

**Check B — Detect and fix overflow (run on every slide)**

Four real failure modes:

```js
// 1. Fixed-size text nodes wider/taller than parent
const textOverflows = clone.findAll(n => n.type === 'TEXT').filter(n => {
  if (n.textAutoResize !== 'NONE') return false;
  const p = n.parent;
  return (n.y + n.height) > p.height || (n.x + n.width) > p.width;
});

// 2. Auto-resize text that grew taller than its parent frame
const growthOverflows = clone.findAll(n => n.type === 'TEXT').filter(n => {
  if (n.textAutoResize === 'NONE') return false;
  const p = n.parent;
  return p && (n.y + n.height) > p.height;
});

// 3. Child frames overflowing their parent
const frameOverflows = clone.findAll(n => n.type === 'FRAME' || n.type === 'INSTANCE').filter(n => {
  const p = n.parent;
  return p && ((n.y + n.height) > p.height || (n.x + n.width) > p.width);
});

// 4. Siblings overlapping each other at the slide level
const kids = [...clone.children];
const siblingOverlaps = [];
for (let i = 0; i < kids.length; i++) {
  for (let j = i + 1; j < kids.length; j++) {
    const a = kids[i], b = kids[j];
    if (a.x < b.x + b.width && a.x + a.width > b.x &&
        a.y < b.y + b.height && a.y + a.height > b.y) {
      siblingOverlaps.push([a.name, b.name]);
    }
  }
}
```

Fix: downsize, never shorten content.

Scale: `H2 → H3 → Subhead → Body Big → Body Small → Caption`

1. Find the text node with the largest `fontSize`
2. Get its parent INSTANCE: read `instance.componentProperties['Set size'].value`
3. Step down one level: `instance.setProperties({ 'Set size': nextSize })`
4. Apply the same step to all parallel blocks (same original size = same role)
5. Cascade the same number of steps to all smaller blocks to preserve contrast ratio
6. **Before stepping down font size, consider extending the frame width — but only if:**
   - The overflow is **horizontal** (text is too wide, not too tall)
   - There is genuine empty space on the slide to grow into (no sibling frames nearby)
   - Extending the frame does not break the composition (layout balance, alignment, visual rhythm)
   - The frame uses **fixed** width sizing — never extend a HUG frame; let it grow naturally
   - **If any of these conditions fail, skip this step and downsize the font instead**
7. Re-run the check; repeat until clean

**Node IDs invalidate after `setProperties()`.** Re-find text nodes by traversal: `instance.findAll(n => n.type === 'TEXT')`. Never use cached IDs after a variant change.

**No `\n` in text nodes.** Write content as plain continuous strings; let frame width handle wrapping.

**Large-headline cover trap:** 250px+ fonts with 5+ word headlines auto-resize past the footer. Fix: reduce `fontSize` directly on the headline node (e.g. 254 → 185px).

**Check C — Card text density (slides with text block above stat cards)**

Gap between the bottom of the text block and the top of the card grid must be ≥ 32px. If tighter:

1. Step stat number instances: `H3 → Subhead`
2. Step label instances by the same count: `Body Small → Caption`
3. Do not manually move the cards frame — instances auto-resize and open the gap

**Check D — Visual QA at 0.5× scale**

Programmatic checks alone miss visual issues. After each batch:

```js
for (const slide of deckSlides) {
  await slide.screenshot({ scale: 0.5 });
}
```

Fix any clipped text, bleeding content, or misaligned elements before the next batch.

---

**Step 5 — Separate the deck into its own section (after the first design pass)**

Once your first pass of slides exists, make the separation explicit and verify it. Every slide you created must live in its own named section (SLIDE_ROW), clearly apart from the 148 templates — **none stranded in the templates row** (a real failure mode: slides cloned in place get left mixed into the templates row).

```js
const grid = figma.currentPage.children.find(c => c.type === 'SLIDE_GRID');
// Ensure a named deck section exists; move any created slides into it.
let deckRow = grid.children.find(r => r.name === DECK_TITLE);
if (!deckRow) { deckRow = figma.createSlideRow(); deckRow.name = DECK_TITLE; }
for (const id of createdSlideIds) deckRow.appendChild(await figma.getNodeByIdAsync(id)); // also sets order (cover first, then sequential)
// Sanity: the templates row should be back to exactly 148
const templatesRow = grid.children[0];
return { deckCount: deckRow.children.length, templateCount: templatesRow.children.length }; // templateCount must be 148
```

**Hide the templates from the presentation.** Reviewers opening the file see 148 template slides
alongside the real deck and can't tell which is which. Mark every template slide as skipped — this is
exactly what "Hide slide" does in the Figma Slides UI:

```js
for (const slide of templatesRow.children) slide.isSkippedSlide = true;
for (const slide of deckRow.children)      slide.isSkippedSlide = false;   // never skip the deck itself
templatesRow.name = 'Templates — hidden from presentation';                 // label the intent too
```

`isSkippedSlide` lives on **`SlideNode`, not `SlideRowNode`** — the row is an opaque node with no skip
property, so you must set it per slide.

**A fresh template-picker file ships with no slides skipped** (0 of 149, checked 2026-10-30; older files had
nearly all skipped), so this loop is required, not a cleanup. Still explicitly un-skip your clones: if a
template was skipped when you cloned it, the deck inherits the flag, presents zero slides and looks fine on the
canvas, so nothing catches it until someone hits Present.

**Side effect to plan around:** skipping renames every template slide to `'-'` (they leave the presentation
numbering), so the `slide.name === String(colIdx + 1)` sanity check stops working on the templates row. Either
run the skip pass **last**, or identify templates by structure / pre-captured node IDs afterwards. Cloning,
reading and editing a hidden template all keep working normally — verified.

Verify by listing what actually plays — it should be exactly your deck, in order:
```js
const playable = [];
for (const row of grid.children) for (const s of row.children) if (!s.isSkippedSlide) playable.push(s.id);
```

**Gate:** every deck slide must pass Check D (visual QA screenshot) with its visual asset confirmed.

**Step 6 — Keep the templates until the user says the deck is done, then remove them**

Do NOT delete the templates while iterating — you need them for cloning and stable colIdx, and the user will keep asking for changes. The file stays as two rows (templates on top, deck section below) through every revision.

**The trigger is an explicit, unambiguous "done" about the whole deck** — "the deck is done", "we're finished", "ship it", "delete the templates". Nothing else counts:

- ❌ "looks good", "nice", "perfect", "thanks" — routine approval of the *last change*, not the deck
- ❌ approval of one slide ("slide 4 is great now")
- ❌ a long silence, or your own judgment that the deck looks finished
- ❌ the user asking to export, present, or share it — they may still come back for edits

**If you are not certain, ask: "Ready for me to delete the templates and leave just the deck?" and wait.** Deleting early is expensive — the templates are how you clone, and the colIdx table only holds while the row is intact. Never bundle this into another change; run it on its own, as the last action.

```js
// Run ONLY on the user's explicit "the deck is done" — never mid-build, never bundled.
const grid = figma.currentPage.children.find(c => c.type === 'SLIDE_GRID');
const rows = grid.children;

// Identify the deck by name — never by slide count.
const deckRow = rows.find(r => r.name === DECK_TITLE);
if (!deckRow) throw new Error('Deck row "' + DECK_TITLE + '" not found — delete nothing, re-check the row names first.');
if (deckRow.children.length === 0) throw new Error('Deck row is empty — delete nothing.');

const doomed = rows.filter(r => r.id !== deckRow.id);
const before = { deck: deckRow.children.length, removing: doomed.map(r => ({ name: r.name, slides: r.children.length })) };

doomed.forEach(r => r.remove());

const after = grid.children.map(r => ({ name: r.name, slides: r.children.length }));
return { before, after }; // after should be exactly one row: the deck, with its count unchanged
```

**Verify the returned `after`** — one row, the deck, with the same slide count as `before.deck`. If the count dropped, deck slides were stranded in the templates row (essential principle 6 / anti-pattern 2) and have just been deleted: tell the user immediately rather than letting them find it.

Deleting is safe because the templates are not the user's to lose — every deck starts from a **new** Slides file created from The Tabby Deck template ("Add all slides"), so the master set is always one template-picker click away. Nothing here touches the org template itself.

</process>

<success_criteria>
Deck is complete and ready to deliver when:
- [ ] All copy was written in Phase 0.5 against `references/copy-rules.md` and passes its copy QA checklist (sentence case, numerals, no em-dashes, no "We're excited", no "not X, it's Y", no affordability framing, headlines as claims not labels)
- [ ] Headlines read top to bottom as the deck's story, not a table of contents
- [ ] Every fact, number and name on a slide traces back to the source — nothing invented
- [ ] Every slide has a visual asset (illustration, photo, or screen) — or a documented reason why text-only is appropriate
- [ ] Every slide has been screenshotted at 0.5× and inspected
- [ ] No text is clipped, bleeding, or overlapping siblings
- [ ] No empty text slots are visible (all hidden or deleted)
- [ ] All fills use only "The Tabby Deck" variable palette colors
- [ ] Footer filled on every slide (title left, page number right)
- [ ] Page numbers are sequential and correct
- [ ] No unused card slots, image frames, or text blocks remain
- [ ] No text+image slide left with stacked plain text sections — converted to card panels (Check A4)
- [ ] Every full product screen sits in a phone mockup, and no interface fragment has one; a row of screens is consistent (all mocked up, never a mix) and no screen is cover-filled/cropped (`templates.md` → "Full product screens get a phone mockup")
- [ ] In any multi-paragraph card, the gap under the title is larger than the gap between paragraphs, and the paragraph gap exceeds the line height — `references/templates.md` → "Card body rhythm"
- [ ] The **tallest** card in every row measures `topInset === botInset === 48` from rendered bounds (re-hug before re-pinning after any spacing change; a shorter card's big bottom inset is expected)
- [ ] Cards in a row are equal height and their **rendered** bottoms sit on the 980 footer line (verify via `absoluteBoundingBox`, not `.y + .height` — see slides-api.md)
- [ ] Every `Set type: 'Bulleted'` instance is a real list with your own text, wrapping inside its card; no placeholder or stray bullets (`slides-api.md` → "`Bulleted` holds the whole list in one text field")
- [ ] Ordered processes use `cards/steps`; its row alternates Step/arrow, ends on a Step, and chips are renumbered
- [ ] `Components/Header` hidden on every content slide (Check A5); the cover's header/footer left exactly as its template ships them (one slot carries the logo, the other stays `Hide: 'Yes'`); no placeholder date on either
- [ ] Text-only card rows use bold `H3` titles first; `cards/icon` / numbered step cards only when the text doesn't fit at `H3` (Check A2). No vertically-centered card text
- [ ] Step sequences carry a `Number` chip in each card; no short sentence split into a bold fragment + a regular continuation
- [ ] No text-only slide with a >300px empty band under the headline (Check A6)
- [ ] Every number hidden in a sentence (duration, amount, %, count) was considered for a lime hero stat card
- [ ] No placeholder icons left (Check A3) — every icon card uses a content-appropriate icon from `references/catalog/icons.md`, distinct within the slide
- [ ] Templates row was 148 before the build began — the duplicated title slide from "Add all slides" was deleted in Step 3a
- [ ] Deck built in its own named section (SLIDE_ROW); no created slide stranded in the templates row (templateCount === 148)
- [ ] Every template slide is `isSkippedSlide = true` and every deck slide is `false` — presenting plays exactly the deck, in order (Step 5)
- [ ] Templates kept intact while iterating; delete the templates row only on the user's explicit "the deck is done" (Step 6)
- [ ] One headline size across all content slides (`H3`); larger sizes only on cover / agenda / dividers / closer — `references/templates.md` → "One headline size"
- [ ] No highlight (lime column, dark card) on content that merely groups peers rather than comparing them — `references/templates.md` → "Lime green = the hero" → Corollary
- [ ] No uppercase text anywhere (unless user requested)
</success_criteria>
