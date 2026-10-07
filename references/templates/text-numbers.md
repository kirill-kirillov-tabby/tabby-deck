# text/numbers

**Pick when:** Key metrics or statistics to highlight. Gray cards = equal weight; lime green card = hero/most important stat.
**Choose variant by:** stat count, whether one stat is the hero, and value length — longer numbers (e.g. "109,000") need wider cards, so prefer layouts with fewer, larger cards over cramming many stats into a narrow grid.
**Slots:** slide headline, slide subtitle (optional), per card: label + value

**Label + value that read as one sentence keep the sentence's order** — a number-first sentence ("1 in 5" + "of campaign offers…") puts the value first. See "Follow the sentence's reading order" in `templates.md`.

**Also pick it when a text slide hides one stat.** "Good to know" slides often have one fact that is a number ("Refunds may take 5 to 7 days."). Use /4 or /6: the stat goes in the lime card (label `Subhead`, value `H2`), and the other facts go in the grey cards as title (`Subhead`) + body (`Body Small` if the text is long, so the stat stays dominant). Widen the grey column (verified: 1184 grey / 576 lime) so their text fits.

**Four facts next to the stat → a 2×2 grey grid**, not four stacked cards (four stacked cards in 690px leave ~150px each, which can't hold a title and body). Recipe, on the grey column frame: `layoutMode = 'HORIZONTAL'`, `layoutWrap = 'WRAP'`, `itemSpacing = counterAxisSpacing = 32`, cards `FIXED` 576 wide. **Size each row to its content**: top row = its tallest card's text + 96 (48 padding × 2), and bottom row = 690 − 32 − top. Cards within a row stay equal in height; the two rows don't need to match. Verified: top 240, bottom 418.

**All-equal (gray cards only):**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | 6 stats — 3×2 grid | 40 |
| /2 | 4 stats — 2×2 grid, values very large | 41 |
| /8 | 4 stats — row format, display headline | 47 |
| /9 | 3 stats — row, large | 48 |

**One hero stat (lime green) + supporting stats:**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /3 | 3 gray + 1 lime green full-width hero | 42 |
| /4 | 3 gray stacked left + 1 tall lime green right | 43 |
| /5 | 2 gray + 1 lime green full-width hero | 44 |
| /6 | 2 gray stacked left + 1 tall lime green right | 45 |
| /7 | 1 gray + 1 lime green — just 2 stats, equal rows | 46 |
| /10 | 1 gray + 1 lime green — 2 stats side by side, compact | 49 |
