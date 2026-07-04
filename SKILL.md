---
name: personalized-llm-wiki
description: Initialize a customized LLM-Wiki knowledge base based on Karpathy's concept. Use this skill whenever the user wants to set up an AI-maintained personal knowledge base, build a research wiki, create a book-reading companion wiki, set up a business/team knowledge base, or mentions "LLM Wiki", "Karpathy wiki", "AI knowledge base", "personal wiki", "second brain", or "knowledge management system". This skill conducts a structured interview to understand the user's domain and needs, then generates the complete directory structure, a customized CLAUDE.md schema with battle-tested iron rules, page templates, initial index/log files, and optional companion maintenance skills.
---

# LLM Wiki Initializer

## Overview

This skill helps users instantiate Karpathy's LLM-Wiki pattern for their specific domain. The LLM-Wiki is a persistent, compounding knowledge base where an LLM agent incrementally builds and maintains structured markdown files — ingesting raw sources, updating entity/concept pages, maintaining cross-references, and keeping the wiki current. The human curates sources and asks questions; the LLM does the bookkeeping.

This skill produces a **complete, ready-to-use knowledge base** customized for the user's domain, with all the battle-tested rules and safeguards baked in from the start.

## When This Skill Triggers

Use this skill when the user expresses intent to create or set up any kind of LLM-maintained knowledge base. This includes:
- "I want to build a research wiki for my field"
- "Help me set up a personal knowledge base"
- "Create a wiki for the book I'm reading"
- "I need a team knowledge base fed by meeting notes"
- "Set up an LLM Wiki for competitive analysis"
- Any mention of setting up an AI-maintained knowledge repository

Do NOT use this skill for general questions about LLM-Wiki concepts, troubleshooting an existing wiki, or one-off knowledge organization tasks.

## The Interview Process

Conduct the interview in 5-6 questions. Ask one question at a time. Adapt the order and wording based on what the user has already volunteered. Don't ask questions the user has already answered.

### Question 1: Purpose & Domain

"What's the primary purpose of this wiki?"

Present these options with brief descriptions:
- **Research** — going deep on a topic (papers, articles, reports) over weeks/months, building an evolving thesis
- **Personal Growth** — tracking goals, habits, journal entries, self-improvement, building self-knowledge
- **Book Reading** — building a companion wiki for a book or series (characters, themes, plots, quotes)
- **Business / Team** — internal wiki fed by meetings, docs, decisions, competitor intel
- **Custom** — something else entirely

If the user picks "Custom", ask them to describe the domain in 1-2 sentences.

### Question 2: Source Types

"What kinds of content will feed into the raw/ directory?"

Common options by domain, but let the user specify freely:
- Academic papers, preprints
- Web articles, blog posts, newsletters
- Podcast transcripts, video transcripts
- Book chapters
- Meeting notes, call transcripts
- Personal journal entries
- Data files, reports, spreadsheets
- Social media threads, forum discussions

Ask about specific formats too: mostly text? images/screenshots? PDFs? audio transcripts?

### Question 3: Output Formats

"What output formats do you want beyond standard markdown wiki pages?"

Options:
- **Markdown only** — standard wiki pages, no extras
- **Presentations** — Marp slide decks generated from wiki content
- **Charts / Graphs** — matplotlib or similar data visualizations
- **Canvas / Whiteboard** — Obsidian canvas files for visual knowledge maps
- **Data Tables** — Dataview-compatible structured data queries

### Question 4: Tooling & Environment

"What tools are you using or planning to use?"

Ask about:
- **Editor**: Obsidian? VS Code? Something else?
- **Version Control**: Git? (recommended: the wiki is just a git repo)
- **Search**: Will you need search beyond index.md? (qmd recommended for >100 pages)
- **Plugins**: Obsidian Dataview? Web Clipper? Marp?
- **LLM**: Claude Code? ChatGPT/Codex? Other?

### Question 5: Scale

"Roughly how many sources do you expect to process?"

- **Small** (<50 sources, <100 wiki pages) — index.md alone is sufficient
- **Medium** (50-200 sources, 100-500 pages) — index.md + optional search tool
- **Large** (200+ sources, 500+ pages) — search tool strongly recommended, split index

This determines the indexing strategy and whether to set up search infrastructure.

### Question 6: Starting Point

"Do you already have source files to ingest, or are you starting from scratch?"

If they have existing sources, note where they are. If starting fresh, that's fine — the structure will be ready when they have content.

## Core Iron Rules

These rules are **non-negotiable** and must be embedded in every generated CLAUDE.md. They come from real-world experience maintaining LLM Wikis over weeks and months, and each one prevents a specific failure mode that has burned real users.

### Rule 1: Source Immutability (红线)
The `raw/` directory is **READ-ONLY**. The AI must NEVER write, modify, or delete any file in `raw/`. Use absolute language: "never", not "avoid" or "try not to". This is the source of truth — if it gets corrupted, everything downstream becomes unreliable.

**Reason**: Users reported AI spontaneously editing raw source files (e.g., shareholder letters), destroying the ground truth. Once lost, there's no way to verify wiki content against originals.

### Rule 2: Citation to Line Number (溯源)
Every key fact, number, percentage, or specific conclusion must cite the source file AND line number: `(raw/report.md, L42-45)`. Numbers and conclusions must be **direct quotes from the source**, not AI paraphrasing. Use `> blockquote` format when possible.

**Reason**: Without line-level citation, paraphrased numbers drift. "47.2%" becomes "接近一半", which then gets cited by another page, compounding the error. Line numbers enable quick human verification and automated drift detection.

### Rule 3: No Deletion — Mark Contradictions (不删除，标矛盾)
When new information conflicts with existing wiki content, **never delete** the old content. Instead, mark the contradiction explicitly:

```markdown
## Knowledge Contradiction
- **Old claim**: [original text] — Source: [[path]], L10-15
- **New claim**: [new text] — Source: [[path]], L20-25
- **Resolution**: [explanation or "kept as knowledge evolution"]
```

**Reason**: Deleting old content erases the knowledge evolution trail. Contradictions are valuable data — they show how understanding changed over time.

### Rule 4: Three-No / Three-Yes Principles (三不/三要)
Embedded at the top of every workflow:

- **NO**: modify raw sources, delete existing content, create duplicate pages
- **YES**: add internal links `[[like this]]`, cite sources with line numbers, update index and log files

### Rule 5: Dual-Layer Logging (双层日志)
- **Per-page log**: Every wiki page has an "Update Log" section at the bottom recording date, operation type, trigger source, and change summary
- **Centralized log**: `log.md` records every operation chronologically with consistent prefixes: `## [YYYY-MM-DD] ingest | Title`

**Reason**: Without per-page logs, tracing a single page's history requires searching the entire centralized log. Without a centralized log, you can't see the macro picture of wiki evolution.

### Rule 6: Minimum 3 Inbound Links (≥3入链)
Every new wiki page must have at least **3 inbound links** from other pages. This is checked during the self-review checklist after every ingest.

**Reason**: Pages with fewer than 3 inbound links are effectively dead — no navigation path leads to them. This prevents the "orphan page" problem.

### Rule 7: Deterministic Retrieval, Probabilistic Reasoning (找定理想)
Separate "finding" from "thinking":
- **Finding** (deterministic): Use index.md, grep, frontmatter queries, or search tools to locate relevant pages. Don't have the AI guess which pages are relevant.
- **Thinking** (probabilistic): Once the relevant pages are found, the AI synthesizes, reasons, and connects within that narrowed scope.

**Reason**: As the wiki grows beyond 50 pages, AI's ability to find relevant content from index.md degrades. Deterministic search ensures no knowledge is "forgotten."

### Rule 8: Process Embedding (流程嵌入)
Every workflow (ingest, query, lint) starts with a principles reminder block. The rules are repeated at the entry point of each workflow — repetition is itself a constraint mechanism.

**Reason**: AI doesn't reliably "remember" rules from earlier in the context. Embedding principles at workflow entry ensures they're always in scope when action is taken.

### Rule 9: Human Owns Verification (人类负责验证)
The AI maintains the wiki — writing, cross-referencing, filing, updating. The human is responsible for verification, direction, and judgment. The AI should flag uncertainties, note when it's synthesizing vs. quoting, and surface decisions for human review.

**Reason**: AI confidently produces plausible-sounding but incorrect content. The human must be the final validator, especially for domain-expert judgments.

### Rule 10: Regular Health Checks (定期体检)
Two tiers of health checks:
- **Regular Lint** (weekly or every 10 ingests): Check contradictions, staleness, orphan pages, broken links, uningested sources
- **Deep Lint** (monthly): Random-sample 5 summary pages, compare against original sources line by line, report and fix deviations

## Domain Templates

After the interview, consult the appropriate reference file for domain-specific conventions. Read the file and customize it based on the user's specific answers — these are starting points, not rigid templates.

| Domain | Reference File | Key Page Types |
|--------|---------------|----------------|
| Research | `references/domain-research.md` | paper-summary, entity, concept, hypothesis, experiment, comparison |
| Personal | `references/domain-personal.md` | journal-entry, goal, habit, insight, book-note, podcast-note |
| Book | `references/domain-book.md` | character, theme, plot-thread, chapter-summary, quote, timeline |
| Business | `references/domain-business.md` | project, meeting-notes, decision, competitor, knowledge-item |

If the user's domain doesn't fit any template, synthesize from the closest matches and the user's description.

## Generating the Knowledge Base

After the interview is complete, generate all artifacts in the user's specified directory (ask if not specified; default to a new directory in their current workspace).

### 1. Directory Structure

Create the structure. At minimum:

```
wiki-name/
├── raw/                  # Immutable sources (AI NEVER writes here)
│   └── assets/           # Downloaded images, attachments
├── wiki/                 # AI-maintained knowledge pages
│   ├── index.md          # Content-oriented catalog
│   ├── overview.md       # Global synthesis (create as stub)
│   └── [page-type]/      # One subdirectory per page type
├── log.md                # Chronological operation log
└── CLAUDE.md             # Schema — the controlling document
```

Add domain-specific subdirectories under `wiki/` based on the selected domain template.

### 2. CLAUDE.md (The Schema)

This is the most important artifact. It makes the LLM a disciplined wiki maintainer rather than a generic chatbot. Generate it with these sections:

1. **Wiki Purpose** — One paragraph describing what this wiki is for
2. **Core Principles (铁律)** — All 10 iron rules, stated as absolutes
3. **Directory Structure** — Map of what goes where, with read/write rules
4. **Page Templates** — For each page type: required sections, frontmatter fields, style guidelines
5. **Naming Conventions** — File naming rules for consistency
6. **Workflows** — Detailed step-by-step for: Ingest, Query, Lint (regular), Deep Lint
7. **Self-Check Checklist** — 7-item checklist run after every change
8. **Format Traps** — Common mistakes to avoid (populate based on domain)
9. **Terminology** — Domain-specific terms defined for the AI

Embed the principles reminder block at the start of every workflow section. Use absolute language for rules (NEVER, MUST, ALWAYS) and explanatory language for guidelines.

### 3. Page Templates

Create one template file per page type in `wiki/.templates/` (hidden directory for templates). Each template includes:
- YAML frontmatter with all required fields and placeholder values
- Section headings matching the CLAUDE.md specification
- Inline comments showing expected content, word count ranges, and style notes
- Update log section at the bottom

### 4. Initial Files

**`wiki/index.md`**: Content-oriented catalog organized by page type. Start with a header, a brief description of each category, and a placeholder for the first entry.

**`wiki/overview.md`**: A stub with frontmatter and a placeholder: "[This page will be written after the first few sources are ingested.]"

**`log.md`**: Append-only operation log. Start with a header explaining the format:
```
# Operations Log
Entries use format: ## [YYYY-MM-DD] type | Description
```

### 5. Optional: Companion Maintenance Skills

If the user expresses interest (or if the domain benefits from it), offer to create companion skills for the core operations:

- **`<wiki>-ingest`**: Reads a source from raw/, extracts key info, updates wiki pages, index, and log. Embeds the iron rules at workflow entry.
- **`<wiki>-query`**: Searches wiki for relevant pages, synthesizes answers with citations, offers to file good answers back as new wiki pages.
- **`<wiki>-lint`**: Runs the 5+ item health check (contradictions, staleness, orphans, broken links, coverage) and outputs a report.
- **`<wiki>-deep-lint`**: Random-samples summary pages, compares against original sources line by line.

Use the `skill-creator` to generate these. Customize the workflow steps and checklists based on the domain.

## Post-Initialization Guidance

After generating everything, summarize what was created and explain:

1. **How to start**: Drop a source file into `raw/`, then say "ingest raw/filename.md" to the AI
2. **First ingest is special**: The AI will create the first real wiki pages, and you should review them carefully — this is when you calibrate the AI's style and emphasis
3. **Iterate the schema**: CLAUDE.md is a living document. If the AI consistently does something wrong, add a rule. If a template doesn't fit, modify it.
4. **Health cadence**: Regular lint weekly, deep lint monthly
5. **Version control**: `git init` and commit regularly. The wiki is just markdown files — git gives you history, branching, and rollback for free.

## Notes

- The generated CLAUDE.md is the most important file. Spend extra care on it — detailed templates with word counts, concrete examples, and clear boundaries make the difference between a wiki that stays healthy and one that drifts.
- Adapt the iron rules to the user's language and cultural context, but don't soften the absolutes. "永远不要修改 raw/" is more effective than "尽量避免修改 raw/".
- If the user already has an existing wiki and wants to upgrade it with these rules, adapt rather than regenerate from scratch. Add the missing rules, templates, and checklists to their existing CLAUDE.md.
