# Figma Slides API — Gotchas and Patterns

## API Gotchas

Critical rules — violating these causes silent, hard-to-debug failures:

1. **`appendChild` before `x`/`y` — always.** Newly created nodes auto-parent at `(240, 240)`. Setting `x`/`y` before `appendChild` stores against that hidden origin → node lands at `(intended − 240, intended − 240)`. Fix the order; never compensate by adding 240.

2. **`SLIDE_GRID` and `SLIDE_ROW` are opaque.** Don't access `.fills`, `.effects`, or layout properties on them. Only `SLIDE` nodes extend `BaseFrameMixin`. Exception: `SLIDE_ROW.name` is settable — use it for section labels.

3. **No `figma.createPage()` in Slides.** Use the `SLIDE_GRID` / `SLIDE_ROW` / `SLIDE` hierarchy instead.

4. **`get_metadata` doesn't work on Slides files.** Use read-only `use_figma` scripts for inspection. Always `return` — `console.log()` is never returned.

5. **Validate every batch** before moving on. Check bounding boxes and out-of-bounds nodes. Screenshot after the first batch (validates the visual system) and after the final batch.

## Multi-Template Combination

Some slides need elements from two templates — e.g. stat cards left + table right:

1. Modify the current slide in-place (don't delete it)
2. Remove existing content: `slide.children.find(c => c.name === 'Text cards').remove()`
3. Clone sub-elements, not the whole slide:
   - Stat cards: `template.children.find(c => c.name === 'Text cards').children[0]`
   - Table: `template.children.find(c => c.name === 'Table')`
4. `slide.appendChild(clone)` **before** setting `x`/`y` — see rule 1 above
5. `clone.resize(targetW, targetH)` then resize children manually (these frames use absolute positioning, not auto-layout)
6. Fill text with `findAll(n => n.type === 'TEXT')` — order is predictable (header first, then left-to-right)

## Known Traps

**Font ligature:** `"SAR"` in Tabby Sans Text triggers the Saudi Riyal symbol substitution. Use `"Income Bands"` or any other label instead.

**`figma.getSlideGrid()` throws after you `remove()` a slide** (`The node with id "…" does not exist`), even in a later `use_figma` call. List slides by walking the tree instead: `figma.currentPage.children.find(c => c.type === 'SLIDE_GRID').children` → each row's `.children`. `slide.name` can also show a stale number right after a move; trust tree order, not names.

**Template offset — `clone()` shifts colIdx while the clone sits in the templates row:** `slide.clone()` inserts the copy adjacent to its original. **Fix:** build the deck in a *separate* row — `const deckRow = figma.createSlideRow()` (appends below the templates) — and move each clone out immediately with `deckRow.appendChild(clone)`. Moving it out restores the templates row to its original 148-slide order, so `row.children[colIdx]` and template node IDs stay valid for the entire build. Keep the templates intact through the whole build (never remove them mid-build); delete the templates row only when the user confirms the deck is done (SKILL.md principle 6 / build-deck.md Step 6). If a clone is left sitting in the templates row, every later colIdx goes stale. If you must re-find a template mid-build, match by structure, and tell deck slides from templates by footer title (deck title vs. "Presentation Title").

**`Components/Footer` is a CONSTRAINED variant set — invalid combos throw and roll back the whole script.** The axes are `Language`, `Hide`, `Cover slide`, `Logo size`, `Logo color`, `Date`, plus TEXT props `Presentation title#162:0` / `Page number#162:1` / `Set the date#162:4`. The trap: **when `Cover slide` is `No`, then `Logo size`, `Logo color` and `Date` must all be `Not applicable`** — setting `{ 'Cover slide': 'No', 'Date': 'No' }` throws `Unable to find a variant with those property values`. Only cover slides (`Cover slide: 'Yes'`) accept real values on those three axes. Safest helper: set the TEXT props always, and only touch variant axes when you actually need to change one:
```js
const f = slide.children.find(c => c.name === 'Components/Footer');
const p = { 'Presentation title#162:0': DECK };
if (!isCover) p['Page number#162:1'] = String(pageNo);
if (String(f.componentProperties['Hide'].value) === 'Yes') {   // TOC / section-divider ship Hide=Yes
  p['Hide'] = 'No';
  p['Cover slide'] = isCover ? 'Yes' : 'No';
  Object.assign(p, isCover
    ? { 'Logo size': 'Small', 'Logo color': 'White', 'Date': 'No' }
    : { 'Logo size': 'Not applicable', 'Logo color': 'Not applicable', 'Date': 'Not applicable' });
}
f.setProperties(p);
```
Cover templates ship **`Date: 'Yes'`** and render a placeholder date ("17 April 2026"). Unless the source supplies a real date, set `Date: 'No'` — shipping an invented date is a facts violation. On a cover this is legal because `Cover slide` is already `Yes`.

**Templates ship a VISIBLE header ("Section Title / Subsection title") — hide it on every cloned CONTENT slide.** Principle 2 says never *add* a header, but the clone arrives with one switched on, so it silently appears on every deck slide. Hide it as part of the per-slide chrome step, not a final pass:
```js
if (!isCover) { const h = slide.children.find(c => c.name === 'Components/Header'); if (h) h.visible = false; }
```

**On a COVER, never touch the header or the footer — the cover template already decides which one carries the logo, and they are mutually exclusive.** Each cover variant ships exactly one chrome slot switched on (`Hide: 'No'`, `Cover slide: 'Yes'`, a real `Logo size`/`Logo color`) and the other switched off (`Hide: 'Yes'`, every other axis `'Not applicable'`). Verified on the templates row:

| Cover variant | colIdx | Logo lives in | Logo size / color |
|---|---|---|---|
| /1 | 3 | **footer** | Big / Black |
| /2 | 4 | **header** | Small / Green |
| /3 | 5 | footer | Small / Green |
| /4 | 6 | footer | Small / White |
| /5 | 7 | footer | Small / White |
| /6 | 8 | footer | Small / Black |
| /7 | 9 | footer | Small / Black |

So a blanket "hide the header, force the footer into cover mode" chrome helper **breaks /2**: it strips the top-left wordmark and stacks a second logo under the headline, crowding the bottom of the slide. Don't hardcode the table either — the template is the source of truth. Mirror its own chrome verbatim, then override only `Date`:

```js
const VARIANTS = ['Language','Hide','Cover slide','Logo size','Logo color','Date','Subsection','Text color'];
function mirrorChrome(slide, template, name) {          // name: 'Components/Header' | 'Components/Footer'
  const t = template.children.find(c => c.name === name);
  const n = slide.children.find(c => c.name === name);
  const p = {};
  for (const k of VARIANTS) if (t.componentProperties[k] !== undefined) p[k] = t.componentProperties[k].value;
  n.setProperties(p);
  n.visible = t.visible;
}
mirrorChrome(coverSlide, coverTemplate, 'Components/Header');
mirrorChrome(coverSlide, coverTemplate, 'Components/Footer');
// only now: kill the placeholder date on whichever slot is live
```
Set the deck title / page number on covers only if the live slot actually renders them — on a cover the footer shows the logo, not the title, and there is no page number.

**Hiding slides = `slide.isSkippedSlide`, and it is per-SLIDE.** `SlideRowNode` is opaque and has no
skip property, so "hide this whole section" means looping its children. Templates in a fresh duplicate
arrive already skipped — which means **a clone can carry the flag into your deck**, producing a deck that
presents nothing while looking perfectly fine on the canvas. Always set it explicitly both ways:
```js
for (const s of templatesRow.children) s.isSkippedSlide = true;
for (const s of deckRow.children)      s.isSkippedSlide = false;
```

**`slide.name` equals `colIdx + 1` in a clean 148-template file** — the cheapest way to confirm you cloned the template you meant to (`row.children[6].name === '7'`). **This check dies the moment you hide the templates:** a skipped slide drops out of the presentation numbering and `slide.name` becomes `'-'` for every one of them, so the whole templates row reports the same name. After Step 5's skip pass, identify templates by **structure** (child frames, typography sizes, image type) or by a node ID captured up front — never by name. Deck slides keep real numbers (`'1'`…`'15'`), which is a handy way to tell deck from template. Beware: **`references/templates/cover.md`'s "Template slide" column lists NAMES, not colIdx** (cover /4 = slide name 7 = `row.children[6]`), while every other per-family file lists real colIdx. Verify by structure before filling: cover /4 is the one with a `Phone in hand` rectangle + `Placeholders/Image`.

**Auto-layout `.height` goes STALE right after you change sizing modes or text — never position from it in the same script.** After switching `primaryAxisSizingMode`/`counterAxisSizingMode` or re-typing a body, the frame keeps reporting its old height while the children have already reflowed taller. Symptom: `frame.y = 980 - frame.height` returns a bottom of exactly 980, the audit passes, and **the screenshot still shows the content overlapping the footer**. Measure the deepest real children from `absoluteBoundingBox` instead, then pin:
```js
const realH = Math.max(...outer.children.map(cw =>
  Math.max(...cw.children.map(card => Math.round(card.absoluteBoundingBox.height)))));
outer.counterAxisSizingMode = 'FIXED';       // stop it hugging a stale value
outer.resize(outer.width, realH);
outer.y = 980 - realH;
```
Verify the fix against **rendered** bounds (`Math.round(node.absoluteBoundingBox.y - slide.absoluteBoundingBox.y + h)`), not `.y + .height`. `.height` said 278 when the cards were really 323.

**`layoutAlign = 'STRETCH'` is silently overridden by `primaryAxisSizingMode = 'AUTO'`.** To equalise card heights across a row, hugging must be turned off first — otherwise the shortest card stays short and the row looks ragged:
```js
card.primaryAxisSizingMode = 'FIXED';   // AUTO wins over STRETCH; clear it first
card.resize(card.width, H);
```
So: **hug to discover the natural height, then pin every sibling to the tallest.**

**Bullets are a `Set type` variant, not styling — changing `Set size` leaves them.** Body slots on `text/columns` /11 and /12 (and other list templates) ship as `Set type: 'Bulleted'` and keep rendering "•" no matter what size you set. Clear it explicitly (`Basic` is valid with Black, per the variant constraints below):
```js
inst.setProperties({ 'Set type': 'Basic' });
```
Sweep for leftovers before delivering: `slide.findAll(n => n.componentProperties?.['Set type']?.value === 'Bulleted')`. Every hit must be a real list carrying your own text.

**Component keys, not node IDs:** catalog assets live in separate library files; node IDs are file-local and unresolvable from the deck file. Place them via `importComponentByKeyAsync(key)` using the pre-resolved keys in `references/catalog/component-keys.md`.

**Phone mockups — product screens only:** `Phone_dark` rectangle + `Put App Screen Here` frame are only valid for real product UI screenshots. For in-context photos (e.g. someone tapping a card), use a flat image card template instead. See `workflows/fix-slide.md` for how to replace a broken card.

The converse is equally binding: **a full product screen must always get the mockup, and an interface fragment must never get one.** A whole app view dropped flat into a landscape tile gets cover-filled and cropped, which reads as a broken screenshot; a bezel drawn around a single component or chip row reads as a mistake. `text+cards` (86–95) ships both treatments in one template — one mockup card plus flat fragment cards — so graft the mockup onto every card when the row is all full screens. Rule + geometry + recipe: `references/templates.md` → "Full product screens get a phone mockup; interface fragments don't" and `templates/text-cards.md`.

**Raster screens/photos import EMPTY — clone a working instance instead:** `importComponentByKeyAsync(key)` + `swapComponent()` / `createInstance()` for a **screen or photo** component frequently places a blank frame (a solid fill, no image). The nested raster doesn't travel cross-file; it only renders if that exact image is **already used somewhere in this file** (cached). Reliable fix: find a slide that already displays the screen/photo, `clone()` that instance, re-parent it (`frame.appendChild(clone)`), then `clone.resize(w, h)` and `clone.x = clone.y = 0`. Vector Monion illustrations render fine via key — rasters (Screens, Photos) are the problem. A photo already used earlier in the deck *can* be re-imported by key because it's cached.

**Screens from another Figma file (a link the user gives you) — bring them in as an image.** `use_figma` runs inside one file, so you can't copy frames/layers from another file into the deck, and a frame that isn't a published library component has no key to import. Don't conclude it's impossible — export and upload it:
1. `download_assets` on the frame (the link's `node-id`, `-` → `:`), `defaultFormat: 'png'`, `defaultScale: 3`; `curl` the `export.url` into the scratchpad.
2. `upload_assets` on the **deck** file (`count: 1`), then POST the PNG to the returned `submitUrl` as multipart (`-F "file=@screen.png;type=image/png"`). The response gives `placedOnNodeId`.
3. The upload lands as a **400×300 frame on the page, cover-cropped** — resize it to the screen's own aspect (the source frame's width × height, e.g. 414×896), then move it into the slide's screen slot (`Put App Screen Here`, inside the phone mockup — a full screen always gets the mockup) and set x/y = 0.

The result is a flat picture: pixel-identical, but its text isn't editable in the deck. Verified: export + upload of a 414×896 screen from a design file arrives sharp (1242×2688). Placing it into a phone mockup on a live slide is not yet verified — screenshot after placing. This is also a fallback when a catalog raster screen imports empty and no rendered copy exists to clone.

**Never delete the only source of a rendered raster asset before its replacement is placed:** removing a slide (or clone) that holds a unique photo/screen also drops its localized component, and after that the asset can't be re-placed unless it happens to still be cached. When swapping out a cover/slide that carries a one-of-a-kind photo, secure the replacement first (clone the working asset), *then* delete the old slide.

**Set text via the `Type text#138:22` component property, not the inner TEXT node:** template text lives in `Components/Typography styles` instances. Set it with `inst.setProperties({ 'Type text#138:22': 'new text' })` — reliable and font-safe. Find the instances with `card.findAll(n => n.type==='INSTANCE' && n.name==='Components/Typography styles')`; document order is title first, then body.

**Preload Tabby fonts explicitly before ANY text edit** (especially footer text set via `.characters`, which uses `Tabby Sans Text / Medium`). Harvesting fonts only from a clone's text nodes can miss styles. Loop `['Tabby Sans Text','Tabby Sans Display'] × ['Regular','Medium','Semi Bold','Bold','Light']` through `loadFontAsync` (wrapped in try/catch) at the top of the script. See [[tabby-deck-font-loading]].

**A `use_figma` script that throws rolls back EVERYTHING it did** — the clone, fills, and swaps all vanish, and the file is left untouched. So a partial build never half-lands (re-run from scratch safely), but you get zero partial progress: fix the error and rerun the whole script. Verify text actually applied by returning `findAllWithCriteria({types:['TEXT']}).map(t=>t.characters)`.

**`Bulleted` holds the whole list in one text field.** Each line break is one bullet, so a list is a single typography instance, not one instance per point. Available at `H2`, `H3`, `Subhead`, `Body Big`, `Body Small` and `Caption`, Black only (`H1` throws). Three things differ from every other text slot:
- **`Type text#138:22` does nothing on a `Bulleted` instance, and it fails silently.** The variant's text node isn't bound to that property, and that's deliberate: binding it breaks the bullet formatting in Figma, so don't try to add it. Write to the inner TEXT node with `\n` between points, with fonts preloaded.
- **Set the type before the text.** Switching `Set type` swaps the text. A body switched from `Basic` to `Bulleted` comes up reading "Section text", and switching back to `Basic` restores whatever the property last held. Write the text after the last type change, then read it back.
- **Check that long bullets wrap.** The component now wraps at every size, but files made before that fix can ship text that hugs its width (seen: 1104px wide in a 309px card, running off the slide). Setting wrap after writing covers both.
```js
inst.setProperties({ 'Set type': 'Bulleted', 'Set size': 'Body Small' });
const t = inst.findOne(n => n.type === 'TEXT');
t.characters = ['First point', 'Second point', 'Third point'].join('\n');
t.textAutoResize = 'HEIGHT';
t.layoutSizingHorizontal = 'FILL';
```
The gap between bullets is built into the style (6px at `Caption`, 8px at `Body Small`, 16px at `Body Big` and `Subhead`). Don't add line breaks or empty paragraphs to change it. To remove a list, set `Set type: 'Basic'` and then the `Type text` property, which works again on `Basic`.

Templates with a bulleted body (`text/columns` /9–/12, `text and image` /15–/16, `cards/icon`) now ship with one such instance per list. **Normalize cards on a slide to the same body style:** in `cards/icon` only some cards ship bulleted, so `findAll` returns `[title, body]` for all of them, but the bulleted one ignores a property write and keeps its placeholder text. Check the screenshot.

**Redesign a slide in place by replacing it:** clone the chosen template, then `row.insertChild(row.children.indexOf(oldSlide), clone)` to drop the clone into the old slide's slot, then `oldSlide.remove()`. Re-fill the footer title + page number on the clone (templates ship with "Presentation Title" / page "1").

**Typography variant constraints (`Components/Typography styles`):** the component has three axes — `Set type` (Basic / Numbered / Bulleted), `Set size` (H1, H2, H3, Subhead, Body Big, Body Small, Caption), `Set color` (Green, Coral, Gold, Olive, Sky, Pearl, White, Black). Not every combination exists — `setProperties` throws "Unable to find a variant with those property values" for invalid combos. Rules learned:
- **`Basic` and `Bulleted` are Black-only.** Every non-Black color lives on the **`Numbered`** type — which renders a number prefix. So you can't get plain colored body text purely through the variant system.
- **`H1` is Black-only** (no colors at all). The largest colorable size is **`H2`** (via `Numbered`).
- To color a piece of text without a number prefix, keep it `Basic` and **override the inner TEXT node's fill with a bound color variable** instead of using `Set color`. Watch contrast: the lime `Green` on a white slide is low-contrast — prefer size/weight for emphasis, or a darker accent.
- For emphasis, prefer **inline bold** on the key phrase (`tnode.setRangeFontName(i, i+n, {family, style:'Bold'})` after locating the range in the inner TEXT node) over blowing a phrase up into a giant separate line — a huge floating kicker (e.g. `for free.` at H2) looks gimmicky and top-heavy. Keep the statement one readable block and bold the payoff within it.

**Building a multi-section text block (subhead + body pairs) on a text or text+image slide:** when a template's text side has only a single body paragraph but the content wants 2–3 labelled sections, clone the body typography instance and group each pair in its own auto-layout frame. Spacing: follow `references/templates.md` → "Title → body gap" for the gap between a subhead and its body. Sections need a clearly larger gap than that (~40 in a single column; an even gap makes the sections blur together). **Under a display `H1`/`H2` headline use ~48px and make the subtitle `Body Big`, never `Subhead`** — see `references/templates.md` → "Every slide subtitle is `Body Big`".
```js
const proto = textBox.children.find(c => c.type === 'INSTANCE');   // a typography instance to clone
function typo(size, text){ const t = proto.clone(); t.setProperties({ 'Set size': size, 'Type text#138:22': text }); t.layoutAlign = 'STRETCH'; return t; }
for (const sec of sections) {
  const f = figma.createFrame(); textBox.appendChild(f);            // append BEFORE setting props
  f.name = 'Section'; f.layoutMode = 'VERTICAL'; f.itemSpacing = 24; f.fills = [];   // see "Title → body gap"
  f.primaryAxisSizingMode = 'AUTO'; f.counterAxisSizingMode = 'FIXED'; f.layoutAlign = 'STRETCH';
  f.appendChild(typo('Subhead', sec.sub));
  f.appendChild(typo('Body Big', sec.body));
}
// textBox itemSpacing stays ~40 (between headline and sections, and between sections)
```
Remove the original single body instance after building the sections. Widen the text column first if you narrowed a screen frame to make room (see `templates/text-image-screen.md`).

**Cover headline column is 1032px on /4 and /5:** a long title overflows the left column at H1 (254px). Step the headline instance down to H2 (`setProperties({'Set size':'H2'})`). See `references/templates/cover.md`.
