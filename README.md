# The Tabby Deck — Claude Code skill

Builds presentations in The Tabby Deck Figma system. Two modes:

- **Create** — build a deck from a source doc or brief. Claude writes the copy in Tabby's voice.
- **Redesign** — convert an existing deck into Tabby. Every word stays verbatim; only the visuals change.

Plus **Fix a slide** for targeted fixes on an existing Tabby slide.

---

## Setting up? Let Claude do it

Once the folder is on your machine, open Claude Code and paste:

> Read the SETUP.md file in the tabby-deck folder I just downloaded and set me up.

Claude walks you through everything below — moving the folder to the right place, installing the
Figma plugin, connecting your Figma account, and checking your file access — and asks you only for
the things it can't do itself. The rest of this README is the same thing by hand.

---

## Install

You need the contents of this repo to end up in a folder called `tabby-deck` inside
`~/.claude/skills/`.

**Recommended — git** (lets the skill update itself, see *Updating*):

```bash
git clone https://github.com/kirill-kirillov-tabby/tabby-deck.git ~/.claude/skills/tabby-deck
```

**If you don't** — click the green **Code** button above → **Download ZIP**. Unzip it, rename the
folder from `tabby-deck-main` to `tabby-deck`, and move it into `~/.claude/skills/`.

> To get to that folder in Finder: press `Cmd+Shift+G` and paste `~/.claude/skills`

Either way you should end up with `~/.claude/skills/tabby-deck/SKILL.md`. Restart Claude Code,
and check it's loaded by typing `/` — you should see `tabby-deck` in the list.

## Updating

**Automatic (recommended).** Add this to `~/.claude/settings.json` (merge it with what's already
there — don't replace the file). Every time Claude Code starts, it quietly pulls the latest version:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          { "type": "command", "command": "git -C ~/.claude/skills/tabby-deck pull --ff-only --quiet >/dev/null 2>&1 || true" }
        ]
      }
    ]
  }
}
```

This needs the git install above (a ZIP copy can't update itself). If you're offline or have
edited the skill yourself, the pull is skipped silently and nothing breaks.

**Manual.** `cd ~/.claude/skills/tabby-deck && git pull`, then restart Claude Code.

---

## Before your first deck

`SETUP.md` covers all of this and Claude can run it for you — see above. By hand, it's three
one-time things:

1. **Your own deck file.** Create a new **Figma Slides** file, pick **The Tabby Deck** in the
   template picker, and hit **"Add all slides"** — you'll get ~148 template slides to build from.
   Nothing to request: the template and the Monion illustration + product screen libraries all come
   with your Tabby Figma org account. Start a fresh file for every new deck.

2. **The official Figma plugin** — `claude plugin install figma@claude-plugins-official`, then
   restart Claude Code and run `/mcp` to sign in to Figma. If sign-in fails with "Invalid state
   parameter", use a personal access token instead — `SETUP.md` Step 2 has the config block.

3. **Figma desktop app** — install it, sign in, keep it open while building. Decks are written
   through the plugin API, which is proven on the desktop app.

---

## Using it

Just ask — *"build me a deck from this doc"*, *"redesign this deck into Tabby"*. The skill asks
which mode you want, then asks for the URL of **your own** Slides file (new Figma Slides file →
**The Tabby Deck** template → **Add all slides**). Every deck gets a fresh file, so nobody ever
works in someone else's.

---

## Maintainer notes

*(Kirill)*

This repo is the skill folder itself — root contains `SKILL.md`, `references/`, `workflows/`.
There's no plugin manifest and no marketplace; when Tabby's official plugin marketplace becomes
available to you, this can be repackaged as a proper plugin. The earlier plugin scaffolding is
in this repo's git history at commit `573e253` if you want it back.

**This repo lives at `~/.claude/skills/tabby-deck` — it IS your working copy.** There's no second
copy to keep in sync: the folder Claude Code loads the skill from is the same folder git tracks.

So shipping an update is just:

1. Edit the skill (you're editing it live — changes apply on your next Claude Code session)
2. Commit and push **in GitHub Desktop** — command-line `git push` won't work from here, because
   the credentials live in GitHub Desktop, not in a git credential helper
3. Tell the team to `git pull`

Because you're editing in place, anything uncommitted is already active for you but invisible to
everyone else. If a teammate reports behaviour you can't reproduce, check `git status` first.

**Voice rules are vendored.** `references/copy-rules.md` contains a copy of Tabby's voice rules
from the **tabby-copywriter** skill, which is not in this repo. If you change a house rule or
brand fact in one, change it in the other by hand — nothing syncs automatically.
