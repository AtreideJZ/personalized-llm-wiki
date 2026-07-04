# Book Reading Domain Template

## Directory Structure

```
wiki-name/
├── raw/                       # Immutable sources
│   ├── assets/                # Book cover, maps, illustrations
│   ├── chapters/              # Chapter text or notes (one file per chapter)
│   └── references/            # Author interviews, companion materials, criticism
├── wiki/
│   ├── index.md               # Content catalog by category
│   ├── overview.md            # Book overview — premise, structure, reading progress
│   ├── characters/            # Character pages — one per significant character
│   ├── themes/                # Theme analysis pages
│   ├── plots/                 # Plot threads and arcs
│   ├── chapters/              # Chapter summaries with key events
│   ├── quotes/                # Notable quotes with context and significance
│   ├── timeline/              # Chronological events (in-universe timeline)
│   ├── locations/             # Significant places (for world-heavy books)
│   └── analysis/              # Deeper analysis, theories, predictions
├── log.md                     # Chronological operation log
└── CLAUDE.md                  # Schema
```

## Page Types

### character
**Frontmatter:**
```yaml
---
type: character
book: "Book Title"
role: protagonist | antagonist | supporting | minor
first_appearance: "Chapter 3"
status: alive | deceased | unknown  # as of current reading position
created: 2026-07-04
updated: 2026-07-04
tags: [house-stark, noble, pov-character]
---
```

**Sections:**
1. **角色概述** (one paragraph — who they are at a high level)
2. **外貌与特征** (physical description with chapter citations)
3. **性格分析** (personality traits with quoted evidence)
4. **关系网络** (links to other character pages with relationship type)
5. **关键事件** (chronological key moments, each with source citation: `(raw/chapters/ch03.md, L42-45)`)
6. **角色弧线** (how they've changed so far, predictions for future development)
7. **经典语录** (key quotes from or about this character)
8. **更新日志**

### theme
**Frontmatter:**
```yaml
---
type: theme
book: "Book Title"
category: moral | social | psychological | philosophical | narrative
created: 2026-07-04
updated: 2026-07-04
tags: []
---
```

**Sections:**
1. **主题概述** (one paragraph defining the theme)
2. **表现形式** (how this theme appears — scenes, characters, symbols, each with citations)
3. **相关角色** (which characters embody or grapple with this theme)
4. **相关情节** (which plot threads explore this theme)
5. **关键场景** (specific scenes that illuminate this theme, with page/chapter citations)
6. **与其他主题的关联** (links to related themes)
7. **更新日志**

### plot-thread
**Frontmatter:**
```yaml
---
type: plot-thread
book: "Book Title"
status: ongoing | resolved | abandoned
start_chapter: "Chapter 1"
last_update_chapter: "Chapter 15"
created: 2026-07-04
updated: 2026-07-04
tags: []
---
```

**Sections:**
1. **情节概述** (one paragraph — the thread at a glance)
2. **关键节点** (chronological key events with chapter citations)
3. **涉及角色** (characters involved in this thread)
4. **未解问题** (open questions, mysteries, unresolved tensions)
5. **预测与猜测** (clearly marked speculation about where this is going)
6. **更新日志**

### chapter-summary
**Frontmatter:**
```yaml
---
type: chapter-summary
book: "Book Title"
chapter: 15
chapter_title: "The Council of Elrond"
created: 2026-07-04
updated: 2026-07-04
tags: []
---
```

**Sections:**
1. **一句话概括** (1 sentence)
2. **关键事件** (numbered list, each with page/paragraph citation)
3. **新角色** (characters introduced in this chapter)
4. **推进的情节线** (which plot threads advance)
5. **重要引文** (key quotes from this chapter)
6. **伏笔与线索** (foreshadowing, clues, things that might matter later)
7. **更新日志**

### quote
**Frontmatter:**
```yaml
---
type: quote
book: "Book Title"
speaker: "Character Name"
chapter: 15
source: raw/chapters/ch15.md, L120-125
created: 2026-07-04
tags: [inspirational, foreshadowing, character-defining]
---
```

**Sections:**
1. **引文** (the quote itself, in blockquote format)
2. **上下文** (what's happening when this is said)
3. **意义** (why this quote matters — character development, theme, plot)
4. **关联** (links to characters, themes, other quotes)
5. **更新日志**

### timeline-entry
For books with complex chronologies (fantasy, historical fiction, multi-timeline narratives).
**Frontmatter:** `date: "Third Age 3018"`, `chapter: 10`, `event_type: battle | meeting | journey | revelation`
**Sections:** 事件描述, 参与者, 前因, 后果, 来源引用

## Book-Specific CLAUDE.md Additions

### Ingest Workflow for Book Chapters
When ingesting a chapter:
1. Read the chapter fully
2. Create/update chapter-summary
3. For each significant event: update plot-thread pages, add timeline entries
4. For each character appearance: update character page with new developments, relationships, quotes
5. For thematic content: update relevant theme pages
6. Check: any predictions from earlier chapters resolved? Update those pages.
7. **Spoiler awareness**: If the user is reading for the first time, NEVER reference future chapters. Mark speculation clearly as "猜测".
8. Update index.md and log.md

### Query Workflow for Book Reading
1. Search for relevant pages
2. Synthesize with chapter citations
3. When asked for analysis: "Based on what we've read so far (through Chapter X)..."
4. Offer connections the reader might have missed: "This scene echoes what happened in Chapter 3 when..."

### Lint Additions
- **Character consistency**: Does any character's page contradict itself across chapters?
- **Unresolved thread check**: Plot threads not updated in 5+ chapters — flag
- **Theme coverage**: Check if all major themes have pages; suggest new ones
- **Quote attribution**: Verify all quotes have correct speaker and chapter

### Special Considerations
- Multiple books in a series: add a `series` frontmatter field and a `series-overview.md` page
- Rereading: create a separate wiki or add a `reread-notes` section to each page
- Non-fiction books: adapt the research template instead; use chapter-summary, concept, and argument pages
