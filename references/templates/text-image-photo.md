# text and image — photo

**Pick when:** Lifestyle or retail photography tells the story better than a product screen. Photo appears in a rounded card on the right.

> **The text cards ship FIXED (/17 = 304px each) and go half-empty with real copy.** A title plus a one or two line body fills ~80px of a 304px card, leaving a dead band inside every card — Check A2, and the most common defect on this family. Fix by hugging (`card.primaryAxisSizingMode = 'AUTO'`) and bottom-aligning the stack to `y = 980 - height`, exactly as in `references/templates.md` → "Prefer cards over stacked text sections". Bodies default to `Body Big`; keep the shipped `Body Small` when the text needs it to fit (`references/templates.md` → "Card body size"). A large gap between the headline and the bottom-aligned cards is fine here — the full-height photo on the right balances it.
**Image slot:** lifestyle/retail photo (in rounded card frame, right side)
**Slots:** headline, subtitle, 2–3 text sections or icon+text items

| Variant | Description | colIdx |
|---------|-------------|--------|
| /17 | 2 card text sections, moderate body | 82 |
| /18 | 2 bold card text sections, display headline | 83 |
| /19 | 3 icon + text items, larger photo frame | 84 |
