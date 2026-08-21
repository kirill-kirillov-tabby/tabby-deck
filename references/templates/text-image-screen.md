# text and image — screen (floating phone)

**Pick when:** Slide pairs headline/text with a product screen (floating phone mockup, no hand).

> **Visual-first:** on /3–/6 the bottom "text sections" are plain stacked text boxes and read as a wall of text. Convert them to card panels — see `references/templates.md` → **"Prefer cards over stacked text sections"**. Keep the screen on the right; only the left column changes.
**Image slot:** product screen (floating phone mockup)
**Slots:** headline, subtitle or body sections

**Frame sizing:** The image frame is horizontally scalable — narrow it to give the text column more room. **The phone does NOT auto-recenter** (its nodes are absolutely positioned inside the frame), so after `img.resize(newW, 880)` you must recenter the phone yourself or it clips/hugs one edge. Center all three phone nodes and keep a margin:
```js
for (const c of img.children) {
  if (c.name === 'Phone_light' || c.name === 'Phone_dark') c.x = Math.round((newW - 457) / 2); // 457 = phone width
  if (c.name === 'Put App Screen Here') c.x = Math.round((newW - 457) / 2) + 25;                // screen sits 25px inside the phone
}
```
Then position the frame at the right edge: `img.x = 1920 - 64 - newW`. Widen the `Text box` to fill the freed space (`textBox.resize(newTextW, textBox.height)`).

**The colored (lime green) background is the IMAGE FRAME's fill, NOT the slide's** — the slide fill is white. Never do `img.fills = slide.fills` to "match" it; that paints the panel white and the green disappears. To keep/restore the green, copy the fill from a green variant's Image frame (`img.fills = greenTemplate.children.find(c=>c.name==='Image').fills`) — it carries the bound color variable. On the green variants the panel becomes a rounded card; a narrowed panel with the phone centered inside reads cleanly.

**White background:**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | Giant headline + multi-line subtitle | 66 |
| /2 | Medium headline + dense body paragraph | 67 |
| /3 | Headline + subtitle + 2 text sections | 68 |
| /4 | Headline + 2 dense text sections | 69 |
| /5 | Headline + subtitle + 3 numbered sections | 70 |
| /6 | Headline + subtitle + 4 numbered sections | 71 |

**Lime green background:**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /7 | Large headline + multi-line subtitle | 72 |
| /8 | Medium headline + dense body paragraph | 73 |
