# Setup

1. Open Obsidian → "Open folder as vault" → select this unzipped folder.
2. Settings → Files & Links → set **Default location for new notes** to whatever folder makes sense (or leave as-is and just move files manually at first).
3. Settings → Community plugins → turn on community plugins, then install:
   - **Dataview** — lets pages auto-query the vault (used in Home MOC). Most important one.
   - **Templater** — turns the files in `90-Templates/` into real templates with working {{date}} etc. Set the template folder to `90-Templates` in its settings.
   - **Tasks** (optional) — better checkbox/task tracking across notes, useful for the Insurance Job scheduling.
   - **Calendar** (optional) — visual calendar tied to your `01-Daily/` notes.
4. Delete this README once you're comfortable.

# How to use it day to day

- Every day, duplicate `90-Templates/Daily Note Template.md` into `01-Daily/` (Templater automates this with a hotkey).
- When something new comes up mid-day that you don't want to categorize yet, just drop a quick note in `00-Inbox/`. Process the inbox weekly — move each note to the right Area/Resource folder and delete the file once it's linked from somewhere.
- Every new idea, task, or piece of research gets its own note. Link it to the relevant MOC with `[[Note Name]]`. Don't worry about "where does this go" perfectionism — Obsidian's search finds things regardless of folder.
- Open **Graph view** (left sidebar icon) once you have ~20-30 notes — that's where you'll actually see the cross-links between your trading startup, market research, etc.

# Where Claude Code comes in later

Once your usage limit resets, this vault becomes much more powerful with Claude Code because it's just a folder of markdown files on your machine. Point Claude Code at this folder and you can ask it to, for example:
- "Read through my Backtesting Notes and Market Research folder and draft a MOC summarizing what strategies I've explored so far"
- "Find any notes that reference trading strategies but aren't linked from the Trading Strategies MOC, and link them"
- "Turn today's messy daily note into properly split, tagged, linked notes in the right folders"
- "Scan the vault for orphaned notes (nothing links to them) and suggest where they belong"

That's the real "Claude Code + Obsidian" workflow — Claude does the organizing/linking labor on the raw markdown, you just write.
