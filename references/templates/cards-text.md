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

**Vertical balance (required check):** `cards/text` cards are TALL (~652px) and content is top-anchored — this family is for **content-rich** cards (eyebrow + title + multi-line body + footnote) that actually fill that height. If your content is thin (title + a short body, or title only), the card ends up half-empty with a large dead band at the bottom — the wrong template, not a layout to patch. **Do NOT vertically center the content — no Tabby card template centers text, and faking it reads as off-brand.** The fix is template selection: switch to `cards/icon` with icon + title + body, whose natural ~465px card the content fills, and whose row bottom-aligns to the footer so the breathing space lands above the cards (under the headline). Also delete any empty growing `Components/Typography styles` spacer slot the template leaves behind.
