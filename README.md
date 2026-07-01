# Apple Notes Second Brain

A Claude Code / Claude Desktop skill that turns Apple Notes into a self-updating personal wiki — inspired by Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) and Zettelkasten note-taking.

You keep capturing raw notes the way you already do (book notes, fleeting thoughts, article clippings, whatever). When you're ready, tell Claude to "update wiki" — it reads your unprocessed notes, synthesises the ideas into topic-based **Wiki pages**, and links back to the sources, so every raw note carries a visible trail to where its ideas ended up.

```
Apple Notes
├── Raw Notes    (book notes, captures, journal entries, ...)  ← you write these
└── Wiki Pages   Wiki｜Investing, Wiki｜Career, ...             ← Claude synthesises these
```

Every synthesised Wiki page lists its sources. Every source note gets a `📎 Filed under Wiki` backlink pointing back to the Wiki page(s) it fed into — a two-way link between your raw thinking and your distilled knowledge.

## Why

Most note-taking systems are either pure inbox (notes pile up, never revisited) or pure structure (you have to decide the taxonomy before you write anything, which kills spontaneous capture). This skill lets you capture freely and periodically reconciles that mess into durable, cross-referenced knowledge — without you doing the synthesis by hand.

## Quick start

```bash
git clone https://github.com/<your-username>/apple-notes-second-brain.git
mkdir -p ~/.claude/skills
cp -r apple-notes-second-brain/skills/second-brain ~/.claude/skills/second-brain
```

Then just say to Claude:

> "update wiki"

or

> "I just finished this book, add it to my second brain"

Full install instructions (including Claude Desktop, which needs an extra packaging step, and an optional weekly-reminder hook) are in **[SETUP.md](SETUP.md)**.

## Requirements

- Claude Code or Claude Desktop
- An Apple Notes MCP server connected (any server exposing note list/read/update tools works)
- macOS

## What it does NOT do

- It does not run on a schedule by itself — you (or an optional hook, see SETUP.md) have to trigger it.
- It cannot create clickable note-to-note links programmatically — that's an Apple Notes API limitation. It gives you a checklist of links worth adding manually.
- It doesn't assume any specific tagging convention (like `#reading`) — it asks you about yours the first time you run it.

## License

MIT
