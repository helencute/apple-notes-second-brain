# Setup

## 1. Prerequisites

- **Claude Code** (CLI) or **Claude Desktop**
- An **Apple Notes MCP server** connected to Claude — this skill calls `list_notes`, `get_note_content`, and `update_note_content` / `add_note`. Any MCP server exposing these (or equivalently named) tools for Apple Notes will work. Search the Claude Code MCP marketplace, or `claude mcp add`, for an Apple Notes integration if you don't have one yet.
- (Optional) A way to run AppleScript — some MCP setups also expose an "run osascript" tool. This is only needed as a fallback for notes too large to read normally (see SKILL.md Step 6). If you don't have this, everything else still works; you'll just append backlinks manually for oversized notes.
- macOS, since Apple Notes only syncs/edits locally or via iCloud on Apple platforms.

## 2. Install the skill

### Claude Code (CLI)

```bash
git clone https://github.com/<your-username>/apple-notes-second-brain.git
mkdir -p ~/.claude/skills
cp -r apple-notes-second-brain/skills/second-brain ~/.claude/skills/second-brain
```

That's it — the skill is live immediately. No restart needed; Claude Code reads `~/.claude/skills/` directly.

### Claude Desktop

Claude Desktop installs skills from a packaged `.skill` file, not a raw folder — you need to package it first.

1. Clone this repo (or copy `skills/second-brain/` somewhere).
2. If you have the `skill-creator` plugin installed in Claude Code, run:
   ```bash
   cd <path-to-skill-creator>/skills/skill-creator
   python3 scripts/package_skill.py ~/.claude/skills/second-brain --output ~/Desktop/second-brain.skill
   ```
   (First copy the cloned `second-brain` folder into `~/.claude/skills/` as above, then run the packaging command.)
3. In Claude Desktop: **Settings → Customize → Install from file** → select `second-brain.skill`.
4. Whenever you edit `SKILL.md`, re-run step 2 and re-install to pick up changes — Desktop uses a snapshot, not a live file.

## 3. First run

The first time you invoke the skill (e.g. say "update wiki" or "organize my notes"), it will ask a few questions to learn your conventions:

- How you tag or name notes you want folded into the wiki (a hashtag, a folder, a suffix — or "just anything not already a wiki page")
- What separator your wiki pages should use (defaults to `Wiki｜[topic]`)
- What language wiki pages and section headers should be written in

Answer once — the assistant will use these answers for the rest of the session. If you want the choice to persist across sessions without re-asking, note it at the top of one of your Apple Notes, or in a project/global `CLAUDE.md`, e.g.:

```
My second-brain conventions:
- Raw notes to ingest: anything tagged #reading or #capture
- Wiki page format: Wiki | [Topic]
- Language: English
```

## 4. (Optional) Weekly reminder hook

The skill itself only runs when you ask for it — it has no built-in schedule. If you want Claude Code to nudge you periodically, add a `SessionStart` hook that shows a reminder once every 7 days (tracked via a small state file, not a background timer — it just checks on each session start).

1. Open `~/.claude/settings.json` (create it if it doesn't exist).
2. Merge in the contents of [`hooks/session-start-reminder.json`](hooks/session-start-reminder.json) from this repo under your existing `"hooks"` key — **don't overwrite** any hooks you already have; merge arrays.
3. Save. The reminder fires the next time you start a Claude Code session, if 7+ days have passed since the last reminder (tracked in `~/.claude/second-brain-last-reminder.txt`).
4. To change the cadence, edit the `< 7` day-comparison inside the hook's Python one-liner.
5. To disable, remove the hook block from `settings.json` and delete `~/.claude/second-brain-last-reminder.txt`.

This is purely a text reminder — it does not auto-run the ingest. You still reply "update second brain" (or similar) to actually trigger it.

## Troubleshooting

- **"Required" errors on `add_note` / `update_note_content`** — different Apple Notes MCP servers use different parameter names (e.g. `name`/`content` vs `title`/`body`, or `content` vs `new_content`). Check the tool's error message for the exact expected field names.
- **A note is too large to read** (`get_note_content` fails with a buffer/size error — common for image-heavy notes) — the skill falls back to appending backlinks via AppleScript without reading the note's full text. This requires an "run osascript" style MCP tool; without one, you can add the backlink manually.
- **AppleScript syntax errors with non-ASCII variable names** — AppleScript requires plain ASCII identifiers. Keep variable *names* in English; only string *values* need to be in your language.
- **"Can't modify a note in Recently Deleted"** — if you have two notes with the same title (one active, one in Recently Deleted), loop over `folders` and skip the `"Recently Deleted"` folder explicitly, rather than searching all `notes` flatly.
- **Programmatic note-to-note links aren't clickable** — this is an Apple Notes API limitation, not a bug in this skill. Use Apple Notes' own "Add Link" UI feature (right-click → Add Link) to create clickable links; the skill will give you a checklist of which links to add.
