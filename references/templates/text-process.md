# text/process

**Pick when:** A numbered sequence of steps, pure text, 3–6 steps — **and the step text is too long for numbered cards.** For a how-to with short steps, numbered `cards/text` cards with `H3` titles come first (`references/templates.md` → "Text-only card rows: bold headlines first"). Open step columns with short text sit at the bottom of the slide under a big empty band. Flag that with build-deck Check A6.
**Choose variant by:** step count.
**Slots:** headline, subtitle, per step: step title + body

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | 3 steps — most body text per step, display headline | 35 |
| /2 | 4 steps — dense body, 2×2 layout | 36 |
| /3 | 5 steps — moderate body, row layout | 37 |
| /4 | 6 steps — compact body, 2×3 layout | 38 |

**Also works for non-sequential parallel items** (e.g. 3 audience traits, 3 problem facets) — the numbered markers read as structure, not strict order. A good open-column alternative to cards when you want to break up a run of card slides.

**`/1` ships a GIANT H1 display headline that eats ~half the slide, and the columns are absolutely positioned (they do NOT reflow when the headline changes).** With any real headline + body volume this overflows: the headline collides with the columns and the last column clips past the footer. Fixes:
- Step the headline down: `headInst.setProperties({ 'Set size': 'H2' })` (or H3).
- Reposition the columns box after resizing: `colsBox.y = headBox.y + Math.round(headBox.height) + 56`. The two root frames are `Text box` — the headline one has an INSTANCE first child, the columns one has a FRAME first child.
- Column titles + bodies are nested ~2 levels deep. Collect all `Components/Typography styles` instances in the columns box with `findAll` — document order is `[c1 title, c1 body, c2 title, c2 body, …]` — and fill pairwise.
- Keep column **titles short** (extract a concise implied title from each sentence) and put the descriptive remainder in the body — long titles at the title size wrap to 4+ lines and blow the layout.
