# Icons (24×24) — catalog + how to swap

The `cards/icon` and `text/process` templates place an icon in each card. **Templates ship with placeholder icons** — almost always `Shopping / BagStroke`, `Documents / Document`, and `Miscellaneous / Signature`, repeated across every card. These are meaningless defaults. **Always swap them for icons that match each card's content** (and are distinct within a slide) — leaving the placeholders is a QA failure.

## How to swap an icon

Icons are library components, swappable by key. Find the icon instance inside the card, import the target by key, and `swapComponent` — this preserves the instance's size, position, and color:

```js
const card = row.children[i];
const icon = card.findAll(n => n.type === 'INSTANCE' && /^Icons \/ 24 x 24/.test(n.name))[0];
const target = await figma.importComponentByKeyAsync('ICON_KEY');
icon.swapComponent(target);
```

Cross-library imports work (some keys below are published from the design-system file, not the Slides file) — no fallback needed in practice.

**Discover what's available in a given file** by harvesting every icon instance across the template slides (their main-component keys are importable):

```js
const templates = figma.currentPage.children.find(c=>c.type==='SLIDE_GRID').children[0].children.slice(0,144);
const map = {};
for (const s of templates)
  for (const inst of s.findAll(n=>n.type==='INSTANCE' && /^Icons \/ 24 x 24/.test(n.name))) {
    const name = inst.name.replace('Icons / 24 x 24 / ','');
    if (!map[name]) map[name] = (await inst.getMainComponentAsync())?.key;
  }
return map;
```

## Number chip (for numbering any card family)

`Number` — a 44×44 numbered chip, key `2e9c070ea5c72e0f29c947ffa817c6c227818a49`. It's what `cards/icon` ships in each card, and it's the right way to number a family that has no numbered variant (e.g. `text/columns` card variants) — don't hand-roll a circle or type "1." into the title.

```js
const num = await figma.importComponentByKeyAsync('2e9c070ea5c72e0f29c947ffa817c6c227818a49');
const inst = num.createInstance();
card.insertChild(0, inst);            // first auto-layout child, above the text box
inst.layoutAlign = 'MIN';             // else it stretches to the card width
inst.setProperties({ 'Number#1171:0': String(i + 1), 'Set size': 'M', 'Set color': 'White' });
card.itemSpacing = 32;                // gap under the chip
```
`Set color: 'White'` is the reading on grey cards. **Adding the chip grows every card**, so afterwards re-run hug → measure → pin (`references/templates.md`) or the row will overlap the footer.

## Known icon keys (Tabby Deck)

Names are `Category / Name`. Verified importable by key as of 2026-07-27.

| Icon | Key | Good for |
|------|-----|----------|
| Communication / Chat | `893bad00aa5c8ea9c69064acb695630b96940d6f` | engagement, messaging, support |
| Communication / Smartphone | `66c7689a03f9ae5c8045077cd05ae2c524e76ed2` | app, mobile |
| Controls / Plus | `4f860bccbe8eff7deb0030584a3adde25d3b5edf` | add, create, quick setup |
| Controls / Edit | `d4486c8ee8237c40c571e630d39dea98f53ef8a4` | control, customize, configure |
| Documents / Document | `2239bcf69f54d2cb81a884cc718a376f0aa74637` | (placeholder default) profile, record |
| Documents / File | `966aa225ec8878a20c04c75ec1500a40a563d9d5` | file, listing |
| Documents / List | `92d32340b74dbc2435ae9212692738831d1cf68c` | list, catalogue, steps |
| Documents / SearchFile | `22f8196eab1ddfcffd7ee392b409694afb3604cb` | discovery, search, get found |
| Feedback / Question | `38dd82058e0773fc12368a408006cb34a63125cd` | help, FAQ, support |
| Finance / Graph | `4da101f9701ea3ddbc501e5aace6632a0b27b231` | performance, growth, metrics |
| Finance / Bank | `c7386ddacb4834655447182de620f0ef6babd5f8` | bank, payments |
| Finance / Bills | `49a42d852d29688eb96e398a48da4ebd217746ad` | invoices, billing |
| Finance / Coin | `1b1d53eab3cb3bfd648f3fdd0bff11c490df3019` | revenue, sales, cost |
| Finance / SplitSmall | `6208ee030eae99119dd4241fa326fac337cc2ffe` | installments, split payments |
| Miscellaneous / Desktop | `0726735ffd33b91e7cc31c342204aa918ee4d441` | dashboard, desktop, web |
| Miscellaneous / Globe | `7532a887343491bb16049dc3c3cfd7bb244a26e6` | online, global reach, web |
| Miscellaneous / Signature | `7b6731103dc672cfefee1d8cbfca4bc3bc48eaaa` | (placeholder default) sign, agreement |
| Miscellaneous / HeartFill | `5a54685de518ad3dc7936b65822b0f467176501c` | favourites, likes, loyalty |
| Navigation / ArrowBack | `9936444accecfb90cb1469d619736888e2b1a9c5` | back, previous |
| Navigation / ArrowOutside | `46be645ac39734f0cedaa19c1ecd2765c655d8c6` | external link, export |
| Navigation / Sorting | `cd445ae0da6dc68bfab8025a29e3b5b85165c4b2` | sort, filter |
| Shopping / BagStroke | `a3b3cfeae640e099d7ea392db395fd4508edb0a6` | (placeholder default) cart, purchase |
| Shopping / BagFill | `e32ca4bca987a0573dfc8a1340ada2aa66867d67` | cart, purchase (filled) |
| Shopping / Gift | `f2d6b52b16d63b515363fa1b878e809cdc11ed67` | rewards, gift, promo |
| Shopping / Store | `ba5e58878c82e359f687d524eec7dcd1d2b814f4` | store, merchant, shop |
| Shopping categories / ChildrenProducts | `1c1cb6ff61d6c82858c87b2fc0e21805fc29ecae` | kids category |
| Shopping categories / Flowers | `16b0d73fe9ef245f445b2e22ff724c710b6072e2` | flowers category |
| Shopping categories / Pharmacy | `ec7f240574a779b00403326b9ab05d500eac18da` | pharmacy/health category |
| Social / UserFill | `c4d2f5198fcca8c7db69a7ae748810503c406f6d` | user, shopper, audience |

If none fit, harvest the live file (script above) — the set can grow — or match by concept from the closest category.
