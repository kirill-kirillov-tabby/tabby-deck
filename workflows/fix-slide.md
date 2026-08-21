Workflow: Fix an Existing Slide

<required_reading>
Read these before fixing:
1. `references/color-rules.md` — approved variable palette; required before touching any fill
2. `references/slides-api.md` — API gotchas and known traps that cause silent failures
</required_reading>

<intake>
What type of issue are you fixing?

1. Off-palette fill color (lime green on a card, wrong background, etc.)
2. Empty text slot breaking layout
3. Card text density (headline too close to card grid)
4. Wrong image type inside a phone mockup
5. Missing or wrong visual asset (illustration, screen, photo)
6. Empty vertical space on a card slide (content clinging to card tops, or card row floating low)
7. Dense text slide — one big paragraph to break into structured pieces

Ask the user if not specified. Wait for response before proceeding.
</intake>

<routing>
| Response | Jump to |
|---|---|
| 1, "color", "fill", "palette" | Fix: Off-palette fill color |
| 2, "empty", "slot", "text slot" | Fix: Empty text slot mispositions layout |
| 3, "density", "overflow", "card", "close" | Fix: Card text density |
| 4, "photo", "illustration", "mockup", "phone", "wrong image" | Fix: Photo or illustration inside a phone mockup |
| 5, "visual", "missing", "asset", "illustration", "screen" | Fix: Missing or wrong visual asset |
| 6, "empty space", "gap", "card top", "unbalanced", "floating", "sparse" | Fix: Empty vertical space on a card slide |
| 7, "dense", "too much text", "break up", "chop", "wall of text", "redesign", "restructure" | Fix: Dense text slide → structured layout |
</routing>

<process>

**Step 1 — Screenshot the slide**

Get a clear view of the problem first:

```js
const slide = await figma.getNodeByIdAsync('SLIDE_NODE_ID');
await slide.screenshot({ scale: 0.5 });
```

---

**Fix: Off-palette fill color (e.g. lime green on a stat card)**

1. Scan all SOLID fills on the slide:
```js
function collectFills(node, results = []) {
  if (node.fills?.length) {
    for (const f of node.fills) {
      if (f.type === 'SOLID') results.push({ id: node.id, name: node.name, color: f.color });
    }
  }
  if (node.children) node.children.forEach(c => collectFills(c, results));
  return results;
}
return collectFills(slide);
```
2. Cross-reference against `references/color-rules.md` — any fill not in the collection is wrong
3. Replace with the nearest approved palette value

---

**Fix: Empty text slot mispositions layout**

```js
const emptySlots = slide.findAll(n =>
  n.type === 'INSTANCE' &&
  n.name === 'Components/Typography styles' &&
  n.componentProperties['Type text#138:22']?.value === ''
);
for (const slot of emptySlots) slot.visible = false;
```

On cover slides, after hiding empty slots:
1. `textBox.resize(textBox.width, headline.height)` — shrink to visible content
2. `textBox.y = 980 - headline.height` — bottom-align to footer line

---

**Fix: Card text density — headline too close to card grid**

Gap between text block bottom and card grid top must be ≥ 32px. If tighter:
1. Step stat instances: `H3 → Subhead` via `setProperties({ 'Set size': 'Subhead' })`
2. Step label instances the same number of steps: `Body Small → Caption`
3. Don't move frames manually — instances auto-resize and naturally open the gap

---

**Fix: Photo or illustration inside a phone mockup**

Phone mockups (`Phone_dark` rectangle + `Put App Screen Here` frame) are for product UI screens only. Never place a photo or illustration inside one.

Replace the broken card by cloning a correctly structured sibling:
1. `const clone = workingCard.clone()`
2. `cardsFrame.insertChild(targetIndex, clone)` — insert at the broken card's position
3. Update text: find all Typography instances on the clone, `setProperties` on each
4. `cardsFrame.children[targetIndex + 1].remove()` — delete the broken card (shifted to +1 by the insert)
5. Auto-layout realigns — no x/y adjustment needed

---

**Fix: Missing or wrong visual asset**

Use this when a slide was built without an illustration, screen, or photo, or when the wrong asset was placed.

1. Read `references/catalog/illustrations.md` and `references/catalog/screens.md` to find the right asset.
2. Get the component key from the catalog entry.
3. Import and create an instance:
```js
const comp = await figma.importComponentByKeyAsync('COMPONENT_KEY');
const inst = comp.createInstance();
```
4. Insert into the slide BEFORE setting position — API rule: position must be set after insertion:
```js
slide.insertChild(1, inst); // z-index 1: above background, below footer and text
inst.resize(TARGET_WIDTH, TARGET_HEIGHT);
inst.x = TARGET_X;
inst.y = TARGET_Y;
```
5. For `text+image/illustration` templates: the illustration sits in a dedicated image frame — insert into that frame instead of the slide root, and let its auto-layout handle sizing.
6. Screenshot to verify the asset renders correctly.

Note: Only vector components (Monion illustrations) render cross-file. Photo/raster components import without error but display as empty — switch to a Monion illustration if the photo variant is invisible.

If the wrong template family was used (e.g. `text/simple` instead of `text+image/illustration`), visual injection alone may not fix the composition. In that case, restore the template row (re-duplicate the source file), clone the correct template, and rebuild the slide.

---

**Fix: Empty vertical space on a card slide (cards/text, cards/icon)**

Symptom: cards are half-empty (a large dead band at the bottom of each card) or the whole card row floats awkwardly. **Root cause is almost always template selection, not layout.** `cards/text` uses TALL (~652px) cards built for content-rich items (eyebrow + title + multi-line body + footnote). Thin content (title + short body, or title only) can't fill them, so you get dead space.

**Do NOT "fix" this by vertically centering the card content.** No Tabby card template centers text — forcing `primaryAxisAlignItems = 'CENTER'` produces an off-brand look. Do not stretch cards to a tall fixed height to compensate either.

**The correct fix — switch to `cards/icon` with icon + number + title + body:**
1. Restore the template row if needed and clone `cards/icon` /N (N = card count) by stable node ID — see build-deck.md.
2. Keep all three slots (icon, title, body). The card hugs to its natural ~465px height and content nearly fills it top-to-bottom (number at top, icon+title+body below).
3. Let the row hug content (`counterAxisSizingMode = 'AUTO'`) and bottom-align to the footer. The breathing space then sits **above** the cards (under the headline) — the template's intended rhythm.
4. Re-fill the text from the source (every word a substring of the source — never invent body copy to fill space).

An icon is what gives a thin card enough presence to fill a card without dead space. If the source genuinely has title-only items, `cards/icon` with the body slot removed is still correct — its cards are simply shorter, and the row bottom-aligns; that is fine. The empty space belongs above the row, never inside the cards.

---

**Fix: Dense text slide → structured layout**

Turn one big paragraph into scannable pieces. This is the most-requested redesign.

1. **Read the exact text** from the slide (`findAllWithCriteria({types:['TEXT']})` → `.characters`) — every shown word must stay a verbatim substring.
2. **Decompose** using `workflows/build-deck.md` → Phase 0 (contrast-split at "but/without/however"; extract a concise implied title + verbatim body; one sentence per card/column; ordinals → numbered eyebrows). A thesis/lead sentence usually becomes the subtitle.
3. **Pick a DIFFERENT template family than the neighbouring slides** — deck balance is the goal (`references/templates.md` → "Vary template families"). Same decomposition, fresh visual treatment: e.g. `cards/icon` on one slide, `text/process` (numbered open columns) on the next.
4. **Keep a visual if the user asks** (e.g. "keep the app screen"). On `text+image/*`, narrow the Image frame for text room and recenter the phone (`references/templates/text-image-screen.md`); the colored background is the Image frame's fill, not the slide's.
5. **Build**: clone the chosen template, fill via the `Type text#138:22` property, swap placeholder icons (`references/catalog/icons.md`), set the footer, then replace in place — `row.insertChild(row.children.indexOf(old), clone); old.remove()`. Preload Tabby fonts first. See `references/slides-api.md` for all of these traps (rollback-on-throw, nested bulleted bodies, multi-section text blocks).
6. **Screenshot and fix overflow** — if a giant-headline template overflows, step the headline down (H1→H2) and reposition the content box below it.

---

**Step 2 — Verify the fix**

Screenshot the slide at 0.5× and confirm the issue is resolved before moving on.

</process>

<success_criteria>
Fix is complete when:
- [ ] Screenshot confirms the issue is gone
- [ ] No new issues introduced by the fix
- [ ] All fills on the affected slides are from the approved palette
- [ ] No empty text slots remain visible
- [ ] Visual asset renders correctly (not blank or clipped)
</success_criteria>
