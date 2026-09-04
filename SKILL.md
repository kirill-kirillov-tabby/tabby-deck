---
name: tabby-deck
description: Build guide for The Tabby Deck Figma presentation system. Two modes — Create a deck from a source (rewrite allowed) or Redesign an existing deck into Tabby (content kept verbatim). Use when creating/redesigning a deck, choosing slide templates, selecting visual assets, or fixing issues on an existing deck.
---

<essential_principles>
**These rules apply to every deck, every slide, no exceptions:**

1. **Only use colors from the "The Tabby Deck" variable collection.** Never hardcode any `{r, g, b}` fill. See `references/color-rules.md` for the full palette and how to apply it.
2. Never add a header unless the user explicitly asks
3. Always fill the footer on every slide at creation time — never as a final pass
4. Page numbers must be sequential and match slide position
5. Unused card slots, text blocks, or image frames must be deleted, not left empty
6. **Build the deck in its own named section; keep the templates until the user says the deck is done.** Create a dedicated SLIDE_ROW below the templates (`const deckRow = figma.createSlideRow(); deckRow.name = DECK_TITLE`) and put every created slide in it. Clone each template, then immediately move the clone into the deck row (`deckRow.appendChild(clone)`) — this restores the templates row to its 144-slide order, keeping template node IDs and colIdx stable. **After the first design pass, verify every created slide lives in the deck section — none stranded in the templates row.** **Keep the templates throughout the work** (needed for cloning + stable colIdx); never remove them mid-build. **Delete the templates only when the user explicitly confirms the deck is done** ("the deck is done", "ship it", "delete the templates") — routine approval of the last change ("looks good", "nice", "thanks") is **not** the trigger; if unsure, ask and wait. Then delete, leaving a clean file with just the finished deck section. See build-deck.md Steps 5–6.
7. **Never use uppercase text.** Sentence case or title case only — no ALL CAPS anywhere unless explicitly requested
8. Pass `skillNames: "figma-use-slides"` on every `use_figma` call. **Always work in the file key the user gave you** — their own Slides file, created from The Tabby Deck template ("Add all slides"). Never build in a file key quoted in this skill; those appear only as provenance for the catalogs.
9. **Content rules depend on the mode — see `<operating_modes>`.** In **Redesign** mode every word shown on a slide must be a verbatim substring of the source deck: decompose paragraphs into card slots, extract implied titles from sentences, treat each sentence as a card item, split dense sections across slides, and turn ordinals ("First/Second/Finally") into numbered eyebrow elements (1/2/3) — but never paraphrase, summarize, reword, or invent. In **Create** mode you own the words and may rewrite freely (preserve meaning and facts) — and you **must write them in Tabby's tone of voice: read `references/copy-rules.md` and write the copy in Phase 0.5, before choosing templates.** The decomposition techniques above apply whenever you restructure, in either mode.
10. **Check the templates row is 144 before you build.** A file made with **"Add all slides"** ships **145** slides — the "Tabby Deck Template" title/cover is duplicated as slides 1 and 2, which shifts every colIdx in the family table by +1. Delete the duplicate first (keep one), verify the count is 144, then build. See build-deck.md Step 3a.
11. **Read the catalog before choosing any template.** Open `references/catalog/illustrations.md` and `references/catalog/screens.md` at the start of Step 2. For every slide, identify a visual asset — or write an explicit reason why text-only is better. Picking a text-only template without checking the catalog first is not allowed. A blank visual asset is only valid when accompanied by a written justification (e.g. "pure stat slide — no image adds value"). **Visual-first also governs the text side:** an image on the right does not excuse a slab of stacked text sections on the left — convert them to card panels (`references/templates.md` → "Prefer cards over stacked text sections", build-deck Check A4). This applies in both modes; it's a layout move, so Redesign keeps the words verbatim.
</essential_principles>

<operating_modes>
**Establish the mode before any design work — it sets the content rules for the entire job.** Ask the user (see `<intake>`) if they haven't said which.

- **Create a deck** — building a deck from a source doc, brief, or rough content. **You own the words:** rewrite, rephrase, tighten, merge, and write new heading/connective copy to make the deck sharp and on-message. Preserve the source's meaning and facts; the wording is yours to craft — and it must sound like Tabby, per `references/copy-rules.md` (Tabby's brand voice, house rules and slot-level copy craft; self-contained, no other skill needed).
- **Redesign a deck** — taking an existing deck and converting it into the Tabby system. **You do NOT own the words:** every word shown on a slide must be a verbatim substring of the existing deck. You may restructure to fit Tabby templates — decompose a paragraph into card/column slots, extract an implied title from a sentence, split a dense slide into a template's slots — but never paraphrase, summarize, reword, or invent. The job is the visual conversion (Tabby templates, colors, fonts, chrome, visual assets) with the author's content kept intact.

The verbatim rule + "extract implied titles / decompose structure" techniques (principle 9, build-deck Phase 0) are the **Redesign contract**. In Create mode they're optional tools, not constraints.
</operating_modes>

<intake>
First, establish the mode, then the task:

1. **Create a deck** — build from a source (doc / PDF / brief). Full content freedom — you may rewrite the copy.
2. **Redesign a deck** — take an existing deck and make it Tabby. Content preserved verbatim; reskin into Tabby templates (may split text into slots to fit).
3. **Fix a slide** — a targeted fix on one existing Tabby slide (color, empty slot, card layout, image type).

**Wait for response before proceeding.** If the user's request implies a mode but not explicitly, confirm the mode before designing.
</intake>

<routing>
| Response | Mode | Workflow |
|----------|------|----------|
| 1, "create", "build", "new" | Create | `workflows/build-deck.md` |
| 2, "redesign", "make it Tabby", "convert", "reskin" | Redesign | `workflows/redesign-deck.md` |
| 3, "fix", "issue", "problem" | — | `workflows/fix-slide.md` |

**After reading the workflow, follow it exactly.**
</routing>

<anti_patterns>
These are the five most expensive mistakes — each has caused a deck to need a full rebuild:

1. **Choosing a text-only template without checking the catalog.** Always open `references/catalog/illustrations.md` and `references/catalog/screens.md` before template selection. A text-only slide is only valid when you've checked and found no suitable asset.

2. **Leaving cloned slides in the templates row.** `clone()` inserts the copy adjacent to its original, shifting every later colIdx. Move each clone into the named deck section (`deckRow.appendChild(clone)`) immediately, so the templates row snaps back to its 144-slide order. After the first design pass, verify no created slide is stranded among the templates. Never delete templates mid-build to "clean up" — they must stay for cloning and stable colIdx; remove them only as the final step, when the user confirms the deck is done.

3. **Paraphrasing or shortening source text in Redesign mode.** In a redesign, every word on a slide must be a substring of the source deck — "to fit the layout" is never a reason to edit words; downsize the font or restructure the layout instead. (In **Create** mode you may rewrite copy freely — this constraint is Redesign-only. Confirm the mode first.)

4. **Writing Create-mode copy in the source's voice.** A deck built from a doc will read like the doc — headlines that are section labels ("Our products", "Key benefits"), bodies that open with "This means that…", "We're excited to launch…". In Create mode the words are yours: read `references/copy-rules.md` and write every slot in Tabby's voice **before** you pick templates. Copy written at fill time is always source-shaped.

5. **Hardcoding `{r, g, b}` fill values.** Any fill not bound to a variable from "The Tabby Deck" collection will break on theme changes and fail the color audit. Always look up the token and bind it via `figma.variables.setBoundVariableForPaint()`.
</anti_patterns>

<workflows_index>
| Workflow | Purpose |
|----------|---------|
| build-deck.md | **Create** mode — build a deck from a source (rewrite allowed): analyze → plan → build → QA → deliver |
| redesign-deck.md | **Redesign** mode — convert an existing deck to Tabby (content verbatim): inventory → map+reskin per slide → QA |
| fix-slide.md | Targeted fixes: colors, empty slots, card layout, image type, dense-text redesign |
</workflows_index>

<reference_index>
| Reference | Contents |
|-----------|----------|
| references/color-rules.md | Approved palette from "The Tabby Deck" variable collection; how to apply |
| references/copy-rules.md | **Create mode:** Tabby tone of voice on slides — brand voice, house rules, key brand facts, slot-by-slot copy craft, copy QA |
| references/slides-api.md | Figma Slides API gotchas, multi-template patterns, known traps |
| references/templates.md | Design patterns — read before choosing any template family |
| references/templates/ | Per-family variant tables and selection rules |
| references/catalog/ | Illustrations, screens, logos, avatars, icons with node IDs / keys |
</reference_index>

<success_criteria>
Work is complete when:
- [ ] Every slide has a visual asset or a written justification for why text-only is appropriate
- [ ] **Create mode:** all copy passes the copy QA checklist in `references/copy-rules.md`
- [ ] Every slide screenshot passes visual QA (no overflow, clipping, or empty slots)
- [ ] All fills are variable-bound from "The Tabby Deck" collection
- [ ] Deck built in its own named SLIDE_ROW (section), clearly separated from the templates — no created slide stranded in the templates row
- [ ] Templates kept intact throughout the work; removed only after the user confirms the deck is done
</success_criteria>
