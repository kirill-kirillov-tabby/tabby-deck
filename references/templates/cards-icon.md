# cards/icon

**Pick when:** A list of 2–6 items with **too much text for bold `H3` cards** (`cards/text` fails its fit test), and an icon helps differentiate each item. This is step 2 of the ladder in `references/templates.md` → "Text-only card rows: bold headlines first" — `cards/text` with `H3` titles comes first. Keep the `Number` chip only when the items are a sequence. Remove any unused slots rather than leaving them empty.
**Choose variant by:** item count.
**Slots (all optional except title):** icon, title, body

> **Example:** Remove the body slot entirely to get a clean icon + number + title process flow — ideal when step names are self-explanatory and body text would add clutter.

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | 2 cards | 60 |
| /2 | 3 cards | 61 |
| /3 | 4 cards | 62 |
| /4 | 5 cards | 63 |
| /5 | 6 cards | 64 |

**Icons are placeholders — always swap them.** Cloned `cards/icon` cards carry meaningless default icons (usually `Shopping / BagStroke`, `Documents / Document`, `Miscellaneous / Signature`, repeated). Swap each for an icon that matches its card's meaning and is distinct within the slide. Keys + a concept map are in [`references/catalog/icons.md`](../catalog/icons.md); swap via `importComponentByKeyAsync` + `instance.swapComponent`.

**Vertical balance:** keep **icon + title + body** (plus the number for sequences) so each card is content-rich, and the card hugs to its natural height (~465px) with content nearly filling it top-to-bottom (number at top, icon+title+body below). Let the row hug that height (`counterAxisSizingMode = 'AUTO'`) and bottom-align to the footer; the intentional breathing space then sits **above** the cards, under the headline — that is the template's rhythm, not a bug. **Never vertically center card content** — no Tabby template does, and it looks off-brand. If you drop the body slot (title-only), the card gets short and the row still bottom-aligns; that's fine — just don't stretch cards to a tall fixed height and center them to compensate.
