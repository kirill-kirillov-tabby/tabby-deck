# text and cards

**Pick when:** Showing 2–4 visual states or items side by side where each needs a short caption. Not limited to product steps — use for any situation with brief text and a strong visual. Avoid if captions are long.
**Image slot per card:** app screenshot, illustration, or photo
**Slots:** slide headline, slide subtitle, per card: visual, title, caption

> **Example:** 3 short benefit statements — instead of a text/columns slide, combine them into 3 cards each with an illustration, making the slide more visual and less text-heavy.

**Card bottom margin — cards ship FIXED-height; longer content collapses the bottom padding.** Template cards are a fixed height sized for the template's short placeholder text (e.g. ~255px with 48px padding all round). Fill them with longer real copy and the content overflows: top padding stays 48px but the bottom drops to a few px (content nearly touches the edge). Fix: let each card **hug its content** so even padding is restored, then reposition the stack to keep it aligned:
```js
for (const c of cards) c.primaryAxisSizingMode = 'AUTO';   // restores even 48px top/bottom
cardsFrame.primaryAxisSizingMode = 'AUTO';
cardsFrame.y = 980 - Math.round(cardsFrame.height);        // bottom-align with the photo / footer line
```
Verify by measuring: `botInset` should equal `paddingBottom`, not ~3px. (This is the opposite of the half-empty-card problem — here content is too tall for the fixed height, not too short.)

**Full product screen → phone mockup. Interface fragment → flat tile.** See `templates.md` →
**"Full product screens get a phone mockup; interface fragments don't"** for the rule. Every variant
90–99 ships **one** card with the mockup (`Put App Screen Here` + `Phone_dark`) and the rest with flat
UI fragment frames (`Cash Account-EN`, `Pay Over Time-EN`). So a row of full screens needs the mockup
**grafted onto the other cards** — a row where one screen has a phone and the others are bare is wrong.

Verified geometry (colIdx 95, `Image` tile 576×450):

| Node | x | y | w | h |
|---|---|---|---|---|
| `Put App Screen Here` | 131 | 64 | 313 | 676 |
| `Phone_dark` | 112 | 48 | 351 | 709 |

The holder is taller than the tile on purpose — the tile clips it, so the phone rises from the card
bottom. 313 is a uniform 0.756× of the 414×896 source screens, so the screen fits the holder exactly.

```js
const tplImg    = row.children[95].children.find(c => c.name === 'Cards').children[1]
                    .children.find(c => c.name === 'Image');
const tplHolder = tplImg.children.find(c => c.name === 'Put App Screen Here');
const tplPhone  = tplImg.children.find(c => c.name === 'Phone_dark');

for (let i = 0; i < cards.length; i++) {
  const img = cards[i].children.find(c => c.name === 'Image');
  for (const c of [...img.children]) c.remove();
  img.fills = tplImg.fills;          // keep all tiles the same shade
  img.clipsContent = true;

  const holder = tplHolder.clone();  // holder FIRST — it renders behind
  img.appendChild(holder);
  holder.x = tplHolder.x; holder.y = tplHolder.y;
  holder.resize(tplHolder.width, tplHolder.height);

  const phone = tplPhone.clone();    // bezel LAST — it overlays the screen
  img.appendChild(phone);
  phone.x = tplPhone.x; phone.y = tplPhone.y;
  phone.resize(tplPhone.width, tplPhone.height);

  const scr = holder.children.find(c => c.type === 'INSTANCE');
  scr.swapComponent(await figma.importComponentByKeyAsync(SCREEN_KEYS[i]));
  const mc = await scr.getMainComponentAsync();          // natural aspect
  const sc = holder.width / mc.width;
  scr.resize(Math.round(mc.width * sc), Math.round(mc.height * sc));
  scr.x = 0; scr.y = 0;
}
```

**Child order is the whole trick:** `Phone_dark` is a bezel overlay, so it must be appended *after*
the holder. Append it first and the phone chrome hides the screen.

**Illustration scaling in card tiles — CONTAIN, don't cover-fill.** A Monion illustration is a whole scene; it must be fully visible, not cropped by the tile edges. Scale it to the tile **width** at its natural aspect ratio and center it vertically — never oversize it to bleed past the frame (the template default cover-fills, which clips the scene). The image tile clips content, so a too-large illustration silently loses its top/bottom.
```js
const ill = imgFrame.children.find(c => c.type === 'INSTANCE' && /Illustration/i.test(c.name));
const mc = await ill.getMainComponentAsync();                 // natural aspect
const w = imgFrame.width, h = Math.round(w * mc.height / mc.width);
ill.resize(w, h);
ill.x = 0; ill.y = Math.round((imgFrame.height - h) / 2);      // center vertically → equal top/bottom margin
```
Concrete: Monion S (natural 640×448) in a 576×498 tile → 576×403, centered, ~48px top/bottom margin. **Photos are the opposite** — they're meant to cover-fill and bleed (the template default), so leave photo tiles as-is.

**2-card variants:**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /1 | Screen fills top, title + body paragraph below | 90 |
| /2 | Screen fills top, caption text inside card at bottom | 91 |
| /3 | Screen fills top, shorter captions below | 92 |
| /4 | Full-bleed card, bold title + body inside bottom footer | 93 |

**3-card variants:**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /5 | Subhead + body below each card | 94 |
| /6 | Shorter subhead + body below | 95 |
| /7 | Large display title + body below | 96 |
| /8 | Large display title + body, cards slightly taller | 97 |

**4-card variants:**

| Variant | Description | colIdx |
|---------|-------------|--------|
| /9 | Numbered steps 1–4, subhead + body below, can mix screens and illustrations | 98 |
| /10 | Numbered steps 1–4, shorter body | 99 |
