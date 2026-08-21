# The Tabby Deck — Claude Code skill

Builds presentations in The Tabby Deck Figma system. Two modes:

- **Create** — build a deck from a source doc or brief. Claude writes the copy in Tabby's voice.
- **Redesign** — convert an existing deck into Tabby. Every word stays verbatim; only the visuals change.

Plus **Fix a slide** for targeted fixes on an existing Tabby slide.

---

## Install

You need the contents of this repo to end up in a folder called `tabby-deck` inside
`~/.claude/skills/`.

**If you use git** — one command:

```bash
git clone https://github.com/kirill-kirillov-tabby/tabby-deck.git ~/.claude/skills/tabby-deck
```

**If you don't** — click the green **Code** button above → **Download ZIP**. Unzip it, rename the
folder from `tabby-deck-main` to `tabby-deck`, and move it into `~/.claude/skills/`.

> To get to that folder in Finder: press `Cmd+Shift+G` and paste `~/.claude/skills`

Either way you should end up with `~/.claude/skills/tabby-deck/SKILL.md`. Restart Claude Code,
and check it's loaded by typing `/` — you should see `tabby-deck` in the list.

## Updating

When Kirill says a new version is out:

```bash
cd ~/.claude/skills/tabby-deck && git pull
```

Or re-download the ZIP and replace the folder. Restart Claude Code afterwards.

---

## Before your first deck

The skill is only the instructions — it can't ship Figma access or your credentials. Three
one-time things:

### 1. Figma access

Ask Kirill for access to these files, or the skill will fail partway through a build:

| File | Why | Key |
|---|---|---|
| Tabby Deck — Slides templates | You duplicate this at the start of every deck | `SiiQDLIBkdGKf0yXPpbOoV` |
| Illustrations library | Monion illustrations import from here | `eUc6thWRD84hjs1W5cXEhe` |
| Screens library | Product screenshots import from here | `5p9uRBAKrhRT2bICES69d2` |

### 2. Figma desktop app

The skill writes to Figma through the plugin API, which only works in the **desktop app**, not
the browser. Install it, sign in, keep it open while building.

### 3. Figma token

Generate a personal access token at figma.com → Settings → Security → Personal access tokens,
then add this to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "figma-pat": {
      "type": "http",
      "url": "https://mcp.figma.com/mcp",
      "headers": {
        "X-Figma-Token": "YOUR_TOKEN_HERE"
      }
    }
  }
}
```

Restart Claude Code. Use a token, not the OAuth sign-in — OAuth fails here with an
"Invalid state parameter" error.

---

## Using it

Just ask — *"build me a deck from this doc"*, *"redesign this deck into Tabby"*. The skill asks
which mode you want, then asks you to duplicate the templates Slides file and paste the URL of
**your copy**. Every deck is built in a fresh duplicate, so nobody works in the same file.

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
