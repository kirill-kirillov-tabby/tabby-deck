# Color Rules — The Tabby Deck

## Rule: Only use colors from "The Tabby Deck" variable collection

The collection lives in the Figma file at `figma.variables`. Before setting any fill, verify the color exists there. **Never write a `{r, g, b}` literal for a fill** — look it up in the collection first.

## Palette structure

- `Brand/Neutral/0–1000` — white through black
  - `0` = white, `50` = standard card grey, `800`–`1000` = dark/black
- `Brand/Primary/` — Green, Coral, Gold, Olive, Sky, Pearl (slide accent colors)
- `Brand/Additional/` — Red, Green, Blue, Yellow, Olive, Pink, Tabby Green (each in /100–/500 shades)

## How to apply

| Use case | Token |
|---|---|
| Standard card background | `Brand/Neutral/50` |
| Highlight / dark card / "our side" | `Brand/Neutral/800` or `Brand/Neutral/900` |
| Slide background (white) | `Brand/Neutral/0` |
| Image frame backing | Leave template fill as-is — already correct |

**When a template clone carries a fill** (e.g. a Coral, Sky, or Green image frame), leave it — the template set it from the system.

**Any fill not matching a collection value is wrong** — including lime green shades not present in `Brand/Additional/Tabby Green` or `Brand/Primary/Green`. Identify the nearest approved token and correct it before delivering.

## How to verify a fill programmatically

```js
// Get all variable collections in the file
const collections = await figma.variables.getLocalVariableCollectionsAsync();
const tabbyColl = collections.find(c => c.name === 'The Tabby Deck');

// List all variable names to check what's available
const vars = await figma.variables.getLocalVariablesAsync();
const tabbyVars = vars.filter(v => v.variableCollectionId === tabbyColl.id);
return tabbyVars.map(v => v.name);
```
