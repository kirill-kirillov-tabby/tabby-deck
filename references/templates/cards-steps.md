# cards/steps

**Pick when:** Items happen in a fixed order and the order is the point: a process, a flow, a how-to. The same grey cards as `cards/text`, with an arrow between each pair. If the items are parallel and could be reordered, use `cards/text` or `cards/icon` instead, because the arrows would claim an order that isn't there.
**Choose variant by:** step count.
**Slots (all optional except title):** number chip, eyebrow, title (`Subhead`), body (`Body Small`), footnote (`Caption`, pinned to the card bottom)

| Variant | Steps | Text width per card | colIdx |
|---------|-------|---------------------|--------|
| /1 | 2 | 771 | 65 |
| /2 | 3 | ~463 | 66 |
| /3 | 4 | 309 | 67 |
| /4 | 5 | 216 | 68 |

**Structure:** `Cards` (HORIZONTAL, gap 0, fixed 1792 wide) holds `Step, arrow, Step, arrow, … Step`. Each `Step` is `[ left part, Card, right part ]` and fills the row. The arrow is a 56px `GROUP`.

**Fill a step:** the typography instances in a step are, in document order, `[eyebrow, title, body, footnote]`, and the chip is the `Number` instance:
```js
const [eyebrow, title, body, footnote] = step.findAll(n => n.type === 'INSTANCE' && n.name === 'Components/Typography styles');
title.setProperties({ 'Type text#138:22': 'Pick a package' });
step.findOne(n => n.name === 'Number').setProperties({ 'Number#1171:0': '1' });
```
Remove the eyebrow and footnote unless the content has them, on every step so the cards stay parallel. For a bulleted body, follow "`Bulleted` holds the whole list in one text field" in `references/slides-api.md`. The property write above silently does nothing on a `Bulleted` instance.

**Add or remove steps; the row rescales by itself.** The cards shrink or grow to keep the row at 1792, so nothing needs resizing. Start from the variant closest to your count. Three rules:
- **Clone a middle step, never the first or last.** The edge pieces carry the notches: the first step has a straight left edge and the last has a straight right edge, so a cloned end step leaves a square corner mid-row. /1 has no middle step, so grow from /2 or larger.
- **Steps and arrows travel in pairs.** The row must alternate, and must start and end on a `Step`.
- **Renumber afterwards.** Clones keep their old chip number.
```js
const cards = slide.children.find(c => c.name === 'Cards');
const last = cards.children.length - 1;              // the last Step
const step = cards.children[2].clone();              // a middle Step
const arrow = cards.children[1].clone();             // an arrow
cards.insertChild(last, step);
cards.insertChild(last + 1, arrow);

// To remove: delete a middle Step and the arrow after it.
// cards.children[2].remove(); cards.children[2].remove();

cards.children.filter(c => c.name === 'Step').forEach((s, i) =>
  s.findOne(n => n.name === 'Number').setProperties({ 'Number#1171:0': String(i + 1) }));
```

**Keep it to 5 steps.** Six fit structurally, but each card's text column drops to 155px, which is too narrow to read. Split longer processes across two slides.

**Fit:** titles ship at `Subhead`. `H3` can work at 2–3 steps, but run the fit test from `cards-text.md`, including the mid-word break check. At 4–5 steps keep `Subhead` and write short titles. Body text stays `Body Small` at 4–5 steps, since a `Body Big` paragraph in a 216px column runs very long.

**Before delivery:** the template subtitle ships as `Subhead`, so change it to `Body Big` (`references/templates.md` → "Every slide subtitle is `Body Big`"), and hide `Components/Header` as on any content slide (build-deck Check A5).
