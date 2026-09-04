Workflow: Redesign a Deck (Redesign mode)

Convert an existing deck into the Tabby system **without rewriting its content**. This is the "make it Tabby" path.

<content_contract>
**The words are the author's, not yours.** Every word shown on a Tabby slide must be a verbatim substring of the source deck. You may:
- decompose a paragraph into a template's card/column/section slots,
- extract an implied title from a sentence (a concise verbatim phrase; connective framing may be dropped in the title only — see build-deck.md Phase 0),
- turn ordinals ("First/Second/Finally") into numbered eyebrow elements,
- split one over-dense source slide into two Tabby slides.

**`references/copy-rules.md` does not apply in this mode.** Tabby tone of voice governs Create-mode
copy only; here the author's voice stands as written. The one thing carried over is judgement about
*which* verbatim words earn a slot — never how they're phrased. If the copy badly violates house
style (all caps, "installments", exclamation marks), flag it to the user and offer a fix; don't
apply one unasked.

You may NOT paraphrase, summarize, reword, re-order words, invent copy, or "tighten" a sentence. If a line doesn't fit, downsize the font or restructure the layout — never edit the words. (If the user explicitly asks to change specific text, that's a one-off exception.)
</content_contract>

<required_reading>
1. `references/color-rules.md` — approved palette
2. `references/templates.md` — design patterns + family index; **"Vary template families across the deck"** and **"Use the template's native slots"**
3. `references/slides-api.md` — API gotchas and traps
4. `references/catalog/illustrations.md`, `references/catalog/screens.md`, `references/catalog/icons.md` — visual assets
</required_reading>

<intake>
Ask for:
- **The source deck** — a URL, PDF, PPTX, or Figma file. This is the content of record.
- **The Tabby Slides file** — the user's **own** file, created from the Tabby template: new Figma Slides file → template picker → **The Tabby Deck** → **"Add all slides"**. A fresh file per deck. The deck is built in a new SLIDE_ROW below the templates (essential principle 6).
- **Deck title** for the footer (infer from the source's first slide/title; ask only if absent).

Read the entire source deck before touching Figma.
</intake>

<process>

**Step 1 — Inventory the source deck (verbatim)**

For every source slide, capture its exact text — headline, body, bullets, captions, numbers — as verbatim strings. Build a slide-by-slide table:

| Src slide | Verbatim text (exact) | Content shape (1 stat / 3 items / paragraph / quote / table…) | Any visual it already has |
|---|---|---|---|

Preserve the source's slide order and count by default. Only plan to split a source slide into two when its content genuinely cannot fit one Tabby template with the font at a readable size — and keep every word.

**Step 2 — Map each slide to a Tabby template (reskin + fit)**

For each source slide, pick the closest Tabby template by content shape (`references/templates.md` family index + per-family files). Then:
- **Fit, don't rewrite:** distribute the verbatim text into that template's native slots (headline / subtitle / card title+body / columns). Extract implied titles where a slot needs one; keep bodies verbatim.
- **Visual-first on text+image slides:** if the left column ends up as headline + subtitle + stacked text sections, graft the card panels (`references/templates.md` → "Prefer cards over stacked text sections"). Redistributing verbatim text into card slots is a layout move and is fully allowed here — the words don't change.
- **Vary families across the deck** — don't map every text slide to cards. Alternate cards / columns / statement / text+image so the reskinned deck has rhythm (see templates.md).
- **Assets:** if the source slide has a product screenshot or a clear visual concept, use the matching Tabby screen/illustration/photo from the catalog. Otherwise pick a thematically fitting asset, or justify text-only (principle 11).

Output: the same inventory table with a chosen template family/variant + asset per slide.

**Step 3 — Build**

Run `build-deck.md` **Step 3a** first — a file created with "Add all slides" has 145 slides (duplicated title cover); delete the duplicate so the row is 144 before cloning anything. Then follow `build-deck.md` Steps 3–4 for the mechanics (clone template by stable node ID into the deck row, fill via the `Type text#138:22` property, preload Tabby fonts, swap placeholder icons, fill the footer + sequential page numbers at creation time). The build mechanics are identical to Create mode — only the **content is constrained to verbatim**.

Per-slide fitting techniques live in `workflows/fix-slide.md` (dense-text → structured layout; card balance; illustration scaling) and the per-family template docs.

**Step 4 — QA**

Run `build-deck.md`'s QA checks (Check A/A2/A3/B/C/D). Additionally, **diff the text**: every word on each Tabby slide must trace back to the source slide verbatim. If you had to change a word to make it fit, that's a bug — fix the layout instead.

**Step 5 — Hand over, and remove the templates only on an explicit "done"**

Keep the templates row intact through every revision round — you need it to clone and to keep colIdx stable, and a redesign almost always comes back for fixes.

When the user explicitly confirms the whole deck is done, run **`build-deck.md` Step 6** to delete the templates row, leaving a clean file with just the finished deck. That step defines what counts as "done" ("looks good" does not) and carries the guarded deletion script — follow it exactly rather than improvising a `remove()`.

</process>

<success_criteria>
- [ ] Every word on every slide is a verbatim substring of the source deck (no paraphrase/invention)
- [ ] Source slide order/count preserved (splits only where content couldn't fit, all words kept)
- [ ] Template families varied across the deck (not all cards)
- [ ] Tabby chrome applied: footer on every content slide, sequential page numbers, no header unless the source had one — and the cover's header/footer left exactly as its template ships them (cover /2 carries the logo in the header, not the footer)
- [ ] All fills variable-bound; deck built in its own named section (SLIDE_ROW), separate from the templates
- [ ] Templates marked `isSkippedSlide = true`, deck slides `false`, so Present plays only the deck (build-deck.md Step 5)
- [ ] Templates kept intact while iterating; removed only when the user confirms the deck is done (build-deck.md Steps 5–6)
- [ ] Every slide passes visual QA (no overflow, clipping, empty slots, placeholder icons)
</success_criteria>
