# cover

**Pick when:** First slide of the deck.
**Slots:** headline, subtitle (optional), date (optional)

## Variants (verified against templates row, slides 4–10)

Identify a variant by its **appearance / template slide name**, not colIdx alone — colIdx drifts if a clone is ever left sitting in the templates row.

| Variant | Template slide | Description | Headline column |
|---------|----------------|-------------|-----------------|
| /1 | 4 | Lime green bg, giant headline only, no visual — bold internal/statement decks | full width |
| /2 | 5 | Dark bg, full-bleed lifestyle photo, headline + subtitle — consumer/audience-facing, long headline OK | full width |
| /3 | 6 | Dark bg, full-bleed product photo, headline + subtitle — merchant/product, short headline | full width |
| /4 | 7 | Dark bg, giant headline **left** + **hand holding phone** right (the product screen shows through the hand) — **the go-to engaging product/feature cover** | 1032px (left) |
| /5 | 8 | Dark bg, giant headline **left** + **bare phone / app screenshot** floating right — minimal product/feature cover | 1032px (left) |
| /6 | 9 | Brand-color bg (green), headline + subtitle, Monion bottom-right — friendly B2C / illustration cover | full width |
| /7 | 10 | Brand-color bg (any other brand color), headline + subtitle, Monion bottom-right — B2C / lifestyle | full width |

## Selection logic

1. **Product or feature deck (you have an app screen to show) — this is the common case.**
   - **Default to /4 (hand-with-phone).** A real hand holding the phone is warmer and more engaging than a bare device, the product screen is front-and-centre, and the headline sits in its own left column so it can never overlap the visual. Reserve the bare phone/screen mockup (/5) for a more minimal/technical tone — and keep bare phone screens for the interior product slides.
   - Swap the phone screen by **cloning a working screen instance from another slide**, NOT by importing the screen component by key (raster screens import empty — see `slides-api.md`).

2. **No product screen, audience is clear → photo cover.**
   - Long headline (2+ lines) → **/2**; short headline (1 line) → **/3**.
   - The hero photo MUST be placed **full-bleed 1920×1080 at (0,0)**, at its native 16:9 — never scaled-up or offset. Scaling zooms *into* the subject, pushes it up into the headline zone, and destroys the negative space the headline needs. (Symptom of the bug: the headline overlaps the phone/subject. The photo itself is usually fine — the crop is wrong.)
   - If the headline still overlaps the subject even at full-bleed, the photo's subject sits too high for a headline band — switch to /4 or /5.
   - **`Illustrations/Photo/XL-size/Marketing Solutions/*` (and any other hand-holding-a-phone photo) has a dead-centre subject — never use it on /2 or /3.** The headline lands straight on the phone and the subtitle becomes unreadable. Verified failure. Use **/4** and put a product screen in `Placeholders/Image` instead; the deck still reads as "Marketing Solutions" because the screen carries it.

3. **Fallback — illustration / typographic, pick by tone.**
   - Technical, data-heavy, or internal → **/1** (headline only).
   - B2C, lifestyle, or audience-facing → **/6** or **/7** (Monion bottom-right).

4. **Background color** — applies to /1, /4, /5, /6, /7 (/2 and /3 are photos):
   - External deck → lime green; internal deck → any of the other brand colors.
   - For /6 and /7: verify the Monion reads well against the chosen color before confirming.

5. **Headline sizing.**
   - **/4 and /5 have a 1032px left headline column.** A long title (e.g. "Marketing Solutions") overflows at H1 (254px, template default) — step down to **H2 (163px)**; two lines in the column is fine and still reads big.
   - Full-width covers (/1, /2, /3) fit longer titles at larger sizes, but still confirm the title doesn't wrap down onto the subject — step H1→H2 if it does.
   - **Only use text from the source.** If the source cover has no subtitle, hide the subtitle slot (`subtitleInstance.visible = false`) rather than inventing one.

6. **After choosing:** screenshot and verify headline + subtitle don't overlap the visual. If they do, step down a variant or reduce the headline size.

## Cover chrome — leave the header and footer exactly as the template ships them

**A cover is the one slide where `Components/Header` may legitimately be visible**, so the "hide the header on every slide" rule (build-deck.md Check A5) does **not** apply here.

Each cover variant switches on exactly one chrome slot to carry the tabby wordmark and ships the other as `Hide: 'Yes'` with every remaining axis `'Not applicable'`:

| Variant | Template slide | colIdx | Logo lives in | Size / color |
|---|---|---|---|---|
| /1 | 4 | 3 | footer | Big / Black |
| /2 | 5 | 4 | **header** | Small / Green |
| /3 | 6 | 5 | footer | Small / Green |
| /4 | 7 | 6 | footer | Small / White |
| /5 | 8 | 7 | footer | Small / White |
| /6 | 9 | 8 | footer | Small / Black |
| /7 | 10 | 9 | footer | Small / Black |

A generic chrome helper that hides the header and forces `Cover slide: 'Yes'` onto the footer **breaks the header variants**: the top-left wordmark disappears and a second logo lands under the headline, crowding the bottom of the slide against the subtitle. Verified failure on /2.

Do this instead — mirror the template's own props, then override only `Date` (covers ship `Date: 'Yes'` with a placeholder "17 April 2026"):

```js
const VARIANTS = ['Language','Hide','Cover slide','Logo size','Logo color','Date','Subsection','Text color'];
for (const name of ['Components/Header', 'Components/Footer']) {
  const t = coverTemplate.children.find(c => c.name === name);
  const n = coverSlide.children.find(c => c.name === name);
  const p = {};
  for (const k of VARIANTS) if (t.componentProperties[k] !== undefined) p[k] = t.componentProperties[k].value;
  n.setProperties(p);
  n.visible = t.visible;
}
```

A cover carries no page number and no deck title — only the logo. Don't set them on whichever slot is hidden, and don't switch a hidden slot on to add them.
