# cards/text

**Pick when:** A numbered list of 2–6 items where items need more structure than plain columns — e.g. they have a category label, title, description, and/or footnote. Use only the fields the content actually needs; remove unused slots rather than leaving them empty.
**Choose variant by:** item count.
**Slots (all optional except title):** eyebrow, title, body, footnote

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | 2 cards | 55 |
| /2 | 3 cards | 56 |
| /3 | 4 cards | 57 |
| /4 | 5 cards | 58 |
| /5 | 6 cards | 59 |

**This is the default family for text-only card rows — with bold `H3` titles.** The cards are TALL (~652px) and content is top-anchored. Short content fills them by going big, not by switching family: set each title to `H3` (the display size, same as the slide headline), and the card reads as a bold statement. Follow the ladder in `references/templates.md` → "Text-only card rows: bold headlines first":
- **Steps / a sequence** → use `cards/steps`, which adds arrows between the cards. Keep the `Number` chip here only when the arrows don't suit the slide.
- **A short item** (one sentence) → the whole sentence is the `H3` title; delete the body slot. Don't split it into a bold fragment + a regular continuation.
- **An item with real detail** → short `H3` title + `Body Big` body.
- Hide or delete the eyebrow and footnote slots unless the content genuinely has them.

**Fit test:** every card's content must end at least 32px above the card bottom. If a card overflows at `H3`, step the bodies to `Body Small` first. If it still overflows, there's too much text for bold-headline cards — move down the ladder (`cards/icon`, or numbered step cards with `Subhead` titles), don't shrink one card.

**The fit test also fails when a word breaks mid-word.** In a 4-card row, the title column is only 360px, and a long word at `H3` splits with no hyphen (`proces` / `sed`). Screenshot and read every title. A broken word, or a title of 5+ lines, means the text is too heavy for `H3`, even if the numbers pass.

Verified counter-example (4 Merchant Portal steps with 1–7 line bodies): `H3` + `Body Big` overflowed 3 of 4 cards. `H3` + `Body Small` "fit" only by stretching the row and breaking "processed". `cards/icon` /3 (colIdx 62) with numbered green chips, `Subhead` titles and `Body Small` bodies was the right result (cards 535px, bottom-aligned). Test `Body Big` there too; it made card 4 973px tall, so it stayed `Body Small`.

**Do NOT vertically center the content** — no Tabby card template centers text. Some space at the bottom of a card with a shorter title is fine; the row stays the full ~652px height.

Verified example (4 refund steps, colIdx 57): `In the Business App, press the 'orders' tab.` as a single `H3` title; `Find the correct order` (`H3`) + `using the customer's phone number, order number or email address.` (`Body Big`). Tallest card content ~588px of 652.
