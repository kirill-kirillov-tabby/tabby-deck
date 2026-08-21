# text/columns

**Pick when:** 2–4 parallel items or topics that benefit from side-by-side layout. No images.
**Choose variant by:** item count, body density, whether icons or card containers are needed.
**Slots:** slide headline, slide subtitle (optional), per item: subhead + body, optionally icon

**Default to card variants.** Switch to open layout only if body text is too heavy to fit within cards. **/12 (3 column cards, colIdx 34) is the go-to when a text-only slide of 3 short items needs to become visual** without echoing a `cards/icon` slide elsewhere in the deck.

**Card variants need normalising — they ship for far more content than most slides have.** Each column card is `Text cards > Text card > Text box > [ titleGroup, bodyGroup ]`, where titleGroup is `Subhead` + a 16px `Body Small` label and bodyGroup is **3** `Body Small` paragraphs, all `Set type: 'Bulleted'`. For a title + one sentence:
```js
const [titleGroup, bodyGroup] = card.children[0].children;
const tg = titleGroup.findAll(n => n.name === 'Components/Typography styles');
tg[0].setProperties({ 'Type text#138:22': title });
for (let k = 1; k < tg.length; k++) { tg[k].setProperties({ 'Type text#138:22': '' }); tg[k].visible = false; }
const bg = bodyGroup.findAll(n => n.name === 'Components/Typography styles');
bg[0].setProperties({ 'Type text#138:22': body, 'Set size': 'Body Big', 'Set type': 'Basic' });  // Basic clears the bullet
for (let k = bg.length - 1; k >= 1; k--) bg[k].remove();
```
Then **hug → measure → pin to the tallest**, or the row ends up ragged and overlapping the footer. Cards start FIXED at 598; hugging alone leaves each column a different height, and the parent's `.height` reads stale. Full recipe and the two traps behind it (`layoutAlign` vs `primaryAxisSizingMode`, stale `.height`) are in `references/slides-api.md`.

**Item count can exceed the template default** — duplicate cards or text blocks as needed (auto-layout). Fill left-to-right, top-to-bottom.

**Open layout (no card backgrounds):**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | 4 items in 2×2 grid, subhead + short body | 23 |
| /2 | 2 wide columns, label + long body paragraph | 24 |
| /3 | 2×2 grid, subhead + multi-paragraph body | 25 |
| /4 | 2×2 grid with icon above each item | 26 |
| /9 | 2 columns, bullet-list body — giant display headline | 31 |
| /10 | 3 columns, bullet-list body — giant display headline | 32 |

**Gray rounded card containers (default):**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /5 | 2×2 grid in cards, compact body | 27 |
| /6 | 2×2 grid in cards, more body text | 28 |
| /7 | 2×2 grid in cards, densest body (2 paragraphs each) | 29 |
| /8 | 2×2 grid in cards, icon above each | 30 |
| /11 | 2 column cards, bullet-list body | 33 |
| /12 | 3 column cards, bullet-list body | 34 |
