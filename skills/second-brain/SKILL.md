---
name: second-brain
description: Maintains an Apple Notes second brain — reads raw notes (book notes, fleeting captures, journal entries, etc.), synthesises them into topic-based Wiki pages, and adds backlinks to the source notes. Use whenever the user says "update wiki", "ingest notes", "second brain", "update second brain", "organize my notes", or mentions wanting to synthesise their Apple Notes into a wiki/knowledge base. Also triggers when they finish reading a book or capturing a new note and want it folded into the knowledge base.
---

# Second Brain — Apple Notes Wiki System

This turns Apple Notes into both an inbox and a wiki, inspired by Karpathy's LLM Wiki + Zettelkasten principles: raw notes are captured freely, then periodically synthesised into durable, topic-based "wiki" pages that cross-reference their sources.

## Architecture

```
Apple Notes
├── Raw Notes    (book notes, fleeting captures, journal entries, ...)  ← Input
└── Wiki Pages   Wiki｜[topic]  or  Wiki | [topic]                      ← Synthesised output
```

Wiki pages are identified by a `Wiki｜` or `Wiki | ` prefix (match whichever separator the user's existing pages use — check on first run). Topics are **not fixed** — don't assume a hardcoded topic list. Discover existing wiki pages by listing all notes and finding those with the wiki prefix; new topics get created as the user's knowledge grows into new areas.

**What counts as a "raw note" is user-specific.** Don't assume conventions like `#閱讀筆記` or a note literally named "Fleet Note" — those are one person's tagging habits, not a universal standard. On first run in a new vault (see Step 0), learn the user's actual conventions instead of guessing.

## Step 0 — Learn the user's conventions (first run only)

If this is the first time running the skill for this user (no wiki pages exist yet, or the user's raw-note pattern is unclear), ask briefly:
- "How do you tag or name notes you want folded into the wiki? (e.g. a hashtag, a suffix, a specific folder, or just 'anything not already a Wiki page')"
- "What separator do your Wiki pages use, or should I create ones as `Wiki｜[topic]`?"
- "What language should wiki pages and section headers be written in?"

Remember the answer within the conversation (and suggest the user could also note it in a CLAUDE.md or the top of one of their notes so future sessions don't need to re-ask). If the user has no existing convention, default to treating **anything that is not itself a Wiki page and has no `📎 收錄於 Wiki` / "Filed under Wiki" backlink section** as a candidate raw note, and confirm the candidate list with the user before ingesting.

## Ingest Process

### Step 1 — Discover what needs ingesting

List all notes with `list_notes`. Then identify:

**Raw sources to check:** notes matching the user's convention from Step 0 (or, absent one, any note that isn't a Wiki page).

**Existing wiki pages:** any note whose name starts with the wiki prefix established in Step 0.

For each raw note, check whether it already has a backlink section at the bottom (default marker: `📎 收錄於 Wiki` or an English equivalent like "📎 Filed under Wiki" — use whichever the user has already established). If it does, treat it as already ingested — skip it unless the user asks to re-ingest, or the note's content has changed since the backlink was added.

Ask the user: "I found X new/unprocessed notes. Ingest all of them, or specific ones?"

### Step 2 — Read source notes

Read each source note with `get_note_content`. For notes that are too large (image-heavy, token limit exceeded), note the title and skip the read — you can still append a backlink at the end using AppleScript (Step 6).

### Step 3 — Classify by wiki topic

Each note may contribute to one or more wiki topics. A note that's part investing, part mindset can go to both a finance wiki page and a personal-growth wiki page. If no existing wiki topic fits, propose creating a new one — don't force content into an ill-fitting existing page.

### Step 4 — Read existing wiki pages

Before updating, always read the current wiki page content so new knowledge is integrated rather than overwriting existing synthesis.

### Step 5 — Update wiki pages

For each affected wiki page:
- Add new insights to the relevant sections
- Create new sections if needed
- Update any cross-reference section (e.g. "connections across sources")
- Add new open questions to an "open questions" section if the page has one
- Update the "last updated" date
- Add the new source to the sources list (as plain text — see Note on Links)

Use HTML, not Markdown — Apple Notes renders HTML tags but shows Markdown syntax as literal characters.

**HTML formatting rules:**
- Headings: `<h1>`, `<h2>`
- Bold: `<b>text</b>`
- Lists: `<ul><li>text</li></ul>`
- Paragraphs: `<div>text</div>`
- Line breaks: `<br>`
- Do NOT use `##`, `**`, `---` — these render as raw characters in Apple Notes

If a wiki page doesn't exist yet for a topic, create it using the template at the bottom of this skill, adapting language and section names to match the user's existing pages (or their Step-0 answer if there are none yet).

### Step 6 — Add backlinks to source notes

After updating wiki pages, go back to each source note and append a backlink section at the bottom. This is the step that's easiest to forget, and it's essential — it's what makes the connection between raw notes and wiki pages two-way and discoverable.

**Backlink format (HTML), adapt language to the user's existing convention:**
```html
<br>
<div><h2>📎 收錄於 Wiki</h2></div>
<div>Wiki｜[topic name]</div>
```

If a note contributes to multiple wiki topics, list each on its own `<div>` line:
```html
<br>
<div><h2>📎 收錄於 Wiki</h2></div>
<div>Wiki｜[topic A]</div>
<div>Wiki｜[topic B]</div>
```

**For notes too large to read via `get_note_content`:** use AppleScript via an "run osascript" tool (e.g. `mcp__Control_your_Mac__osascript` or equivalent) to append without reading the full content:

```applescript
tell application "Notes"
    set backlinkHTML to "<br><div><h2>📎 收錄於 Wiki</h2></div><div>Wiki｜[topic]</div>"
    set allFolders to folders
    repeat with f in allFolders
        if name of f is not "Recently Deleted" then
            repeat with n in notes of f
                if name of n is "[Note Title]" then
                    set body of n to (body of n) & backlinkHTML
                end if
            end repeat
        end if
    end repeat
end tell
```

Note: AppleScript variable names must be plain ASCII — non-Latin identifiers cause syntax errors. Keep the strings (values) in the user's language; keep variable names in English.

**If a backlink already exists**, check whether this particular wiki topic is already listed under it. Only add if missing — don't duplicate.

### Step 7 — Output summary and manual link checklist

After all updates, summarise what was done and list the links the user should add manually via Apple Notes' "Add Link" feature.

⚠️ **Note on Links**: Apple Notes' API cannot create clickable internal note-to-note links programmatically — links added via `<a href="applenotes://...">` render but are not clickable. Use plain text for source/topic references in the wiki and backlink sections, then give the user a manual checklist of links worth adding by hand (Right-click → Add Link → type note title).

## Output Format

```
✅ Wiki update complete

Scanned: X raw notes
Ingested: [note name] → Wiki｜[topic]
Skipped (already filed): [note name]

Updated:
- Wiki｜[topic] (added: [source])

Backlinks added to:
- [note name] → Wiki｜[topic]

🔗 Manual links to add (Right-click → Add Link → type title):
  Wiki｜[topic] sources section → link to "[note name]"
  [note name] backlink section → link to "Wiki｜[topic]"
```

## Wiki Page Structure (HTML template)

Adapt section names and language to match the user's existing pages or their Step-0 preference — the structure below is a starting point, not a fixed schema.

```html
<div><h1>Wiki｜[topic]</h1></div>
<div>Last updated: YYYY-MM-DD</div>
<br>
<div><h2>📚 Sources</h2></div>
<div>[source 1] · [source 2] · [source 3]</div>
<br>
<div><h2>💡 Core ideas</h2></div>
<div><b>Idea one.</b> Explanation. (source)</div>
<br>
<div><h2>[Subtopic]</h2></div>
<ul>
<li>Insight</li>
</ul>
<br>
<div><h2>🔗 Cross-source connections</h2></div>
<ul>
<li><b>Theme</b>: shared thread across sources A × B</li>
</ul>
<br>
<div><h2>❓ Open questions</h2></div>
<ul>
<li>Question</li>
</ul>
```
