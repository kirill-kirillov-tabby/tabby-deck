# table-of-content

**Pick when:** The input deck explicitly includes a table of contents. Do not add one by default.
**Slots:** section names with number badges, 2 columns

- **Item limit:** Not fixed — duplicate cells as needed. Stop before the gap between the TOC grid and the headline (or any top content) drops below 100px.
- **Fill order:** Row-first. Fill left cell then right cell across each row before moving to the next row.
- **The template has a headline slot but no subtitle slot.** If the source pairs a subtitle (or a list label like "In today's session:") with the headline, clone the headline typography instance and place it by hand. Then re-apply `resize(1792, h)` after every `setProperties` — changing `Set size` makes the instance hug and it silently loses its width, wrapping a one-line headline onto three. Style the subtitle `Body Big` and leave ~48px under an `H1`/`H2` headline (`references/templates.md` → "Every slide subtitle is `Body Big`").
- **Bottom-align the grid to 980**, then hang any list label ~40px above it. Watch the numbered chips: they run a few px taller than their text line, so a box bottom-aligned to exactly 980 pushes the last chip into the footer band — leave ~16px of clearance.

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | 2-column numbered section grid | 11 |
