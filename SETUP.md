# Tabby Deck — first-time setup

**If you're a human reading this:** you don't have to do any of this by hand. Open Claude Code and
paste this one line:

> Read the SETUP.md file in the tabby-deck folder I just downloaded and set me up.

Claude will do the rest, ask you for the two or three things only you can provide, and tell you
when to restart. If Claude can't find the folder, drag it into the Claude Code window to get its
path.

---

# Instructions for Claude

You are setting up a teammate who may never have configured Claude Code, MCP, or Figma before.
Assume nothing. Do not assume the person knows what a plugin, an MCP server, or a token is.

**Rules for this whole process:**

- Work through the steps in order. **Verify each step before moving on** — never assume a step
  worked because you ran the command.
- Do the work yourself wherever you can (moving folders, running CLI commands, editing JSON). Only
  hand something to the user when it genuinely requires them: signing in, generating a token,
  installing a desktop app, restarting Claude Code.
- **Never print, echo, log, or repeat back the Figma token.** Write it to the config file and
  confirm it's set — nothing more.
- When editing `~/.claude/settings.json`, **merge** — read the file, add your keys, write it back.
  Never overwrite it. It may already have `model`, `enabledPlugins`, permissions, or other servers.
- Several steps need a Claude Code restart, which you cannot do yourself. At each restart gate,
  stop, tell the user exactly what to do, and tell them to come back and say
  *"continue tabby-deck setup from step N"*.
- Explain each step in one plain sentence before you do it. No jargon dumps.

---

## Step 0 — Put the skill in the right place

The skill only loads from one location: `~/.claude/skills/tabby-deck/`.

1. Find where the folder actually is (the user probably unzipped it into `~/Downloads`).
2. Check the shape. A GitHub ZIP unzips to `tabby-deck-main`, sometimes with a second `tabby-deck`
   folder nested inside. What you need is the folder that **directly contains `SKILL.md`**.
3. Move that folder to `~/.claude/skills/tabby-deck` (create `~/.claude/skills` if missing). If a
   `tabby-deck` folder is already there, ask before replacing it — it may be a working copy.

**Verify:** `~/.claude/skills/tabby-deck/SKILL.md` exists, and so do `references/` and
`workflows/`. If `references/catalog/` is missing, the ZIP is incomplete — stop and tell the user
to get a fresh copy.

## Step 0b — Turn on automatic updates

Only if `~/.claude/skills/tabby-deck` is a git clone (`git -C ~/.claude/skills/tabby-deck status`
works). If it came from a ZIP, offer to replace it with a clone first — the repo is public, so
`git clone https://github.com/kirill-kirillov-tabby/tabby-deck.git ~/.claude/skills/tabby-deck`
needs no sign-in (ask before replacing an existing folder).

Add a `SessionStart` hook to `~/.claude/settings.json`. **Merge** into the existing file — keep
every key and any hooks already there:

```json
"hooks": {
  "SessionStart": [
    { "matcher": "startup",
      "hooks": [ { "type": "command", "command": "git -C ~/.claude/skills/tabby-deck pull --ff-only --quiet >/dev/null 2>&1 || true" } ] }
  ]
}
```

**Verify:** the file is still valid JSON (`python3 -m json.tool ~/.claude/settings.json`), and the
command runs cleanly by hand. Tell the user: from now on the skill updates itself each time Claude
Code starts.

## Step 1 — Install the official Figma plugin

This skill drives Figma through Figma's own MCP server and its `figma-use-slides` guidance, both of
which ship in the official Figma plugin. Without it, builds fail immediately.

```bash
claude plugin list
```

If `figma` is not listed, install it:

```bash
claude plugin marketplace add anthropics/claude-plugins-official   # skip if already listed by: claude plugin marketplace list
claude plugin install figma@claude-plugins-official
```

**Restart gate.** Tell the user to quit Claude Code completely and reopen it, then say
*"continue tabby-deck setup from step 2"*.

## Step 2 — Connect their Figma account

The plugin adds a `figma` MCP server but it starts signed out.

1. Call the `whoami` Figma tool.
   - **It returns a handle and email** → they're connected. Skip to Step 3.
   - **The tool doesn't exist at all** → the restart in Step 1 didn't happen. Go back.
   - **It errors with auth/permission** → continue below.
2. Tell the user to run `/mcp`, pick `figma`, and choose **Authenticate**. A browser window opens;
   they sign in to Figma and approve.
3. Call `whoami` again to confirm.

**If OAuth fails** — the known failure is a browser error saying **"Invalid state parameter"**, and
retrying does not fix it. Switch to a personal access token instead:

1. Ask the user to go to figma.com → their avatar → **Settings** → **Security** →
   **Personal access tokens** → **Generate new token**. Scopes: **File content — read and write**
   (a read-only token will pass the checks in Step 4 and then fail mid-build).
2. Ask them to paste it. Add this server to `~/.claude/settings.json`, merging into any existing
   `mcpServers` block:

   ```json
   {
     "mcpServers": {
       "figma-pat": {
         "type": "http",
         "url": "https://mcp.figma.com/mcp",
         "headers": { "X-Figma-Token": "THE_TOKEN" }
       }
     }
   }
   ```

3. **Restart gate.** Quit and reopen Claude Code, then *"continue tabby-deck setup from step 3"*.
   Confirm with `whoami` when they're back.

Both servers expose the same tools, so it makes no difference to the skill which one is connected.

## Step 3 — Figma desktop app

Check whether `/Applications/Figma.app` exists. If it doesn't, tell the user to install the desktop
app from figma.com/downloads and sign in with the same account.

Tell them plainly: **keep the desktop app open while a deck is being built.** Decks are built
through Figma's plugin API, and this is the setup it's been proven on.

## Step 4 — Their own deck file, and the real smoke test

Nobody builds in someone else's file. Everyone in the Tabby Figma org already has the template, so
this is self-serve — there is no access to request, and you should not tell them to ask anyone for
one.

1. Ask the user to create a **new Figma Slides file**, choose **The Tabby Deck** in the template
   picker, and hit **"Add all slides"**. That lands all ~148 template slides in their file.
2. Ask them to paste the URL of that file. Pull the file key out of it (the long string after
   `/slides/`).
3. Run a read-only `use_figma` call against **their** key (`skillNames: "figma-use-slides"`) that
   returns the number of slides in the row inside the `SLIDE_GRID`. **Judge by the slide count, not
   the name** — `figma.root.name` reads as `"Document"` on a fresh Slides file regardless of what
   the user called it, and that is not a fault.

   - **148 or 149 slides** → everything works. **149 is normal and not a problem** — the template
     inserts the cover twice, and the skill deletes the duplicate at the start of a build. Leave it
     alone here.
   - **A handful of slides, or no `SLIDE_GRID`** → they created a blank Slides file, or skipped
     "Add all slides". Have them redo step 1.
   - **A permission error** → they're signed in to Figma with the wrong account. Run `whoami` and
     check the email is their Tabby one.

Tell them the file they just made is a real, usable deck file — and that **each new deck starts
with a fresh one**, so they never build two decks in the same file.

## Step 5 — Confirm the skill is loaded, then hand over

Ask the user to type `/` in Claude Code and confirm `tabby-deck` appears in the list. If it doesn't
and Step 0 checked out, they need one more restart.

Then report a short status table — skill installed, Figma plugin, Figma sign-in, desktop app, own
deck file — with anything outstanding named explicitly and who unblocks it. Finish by telling them how
to actually use it: just ask, *"build me a deck from this doc"* or *"redesign this deck into
Tabby"*, and the skill takes it from there.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `tabby-deck` never appears after `/` | Folder is in the wrong place or misnamed | `~/.claude/skills/tabby-deck/SKILL.md` must exist exactly; restart |
| No `use_figma` / `whoami` tools | Plugin installed but Claude Code not restarted | Quit and reopen — reloading the window is not enough |
| "Invalid state parameter" in the browser | Figma OAuth flow fails on this setup | Use the token fallback in Step 2 — retrying OAuth won't help |
| Writes fail partway with a permission error | Read-only Figma token | Regenerate the token with File content **write** and update `settings.json` |
| Figma opens but the file has almost no slides | Blank Slides file — the template was never applied | New Slides file → template picker → **The Tabby Deck** → **Add all slides** |
| The file has 149 slides, not 148 | The template inserts the cover twice | Expected. The skill deletes the duplicate when a build starts — don't fix it by hand |
| Every asset imports as an empty frame | Illustrations/Screens libraries not reachable | Import one component by key from each library (Illustrations `eUc6thWRD84hjs1W5cXEhe`, Screens `5p9uRBAKrhRT2bICES69d2`) and delete it. Note `get_libraries`/`search_design_system` are Design-file only and reject Slides files. If the imports fail, ask Kirill about org library access |
