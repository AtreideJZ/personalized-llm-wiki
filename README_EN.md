# Personalized LLM Wiki

> A Claude Code / Cherry Studio Skill that initializes a customized LLM-Wiki knowledge base in one shot.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## What Is This?

**LLM-Wiki** is a knowledge base architecture concept proposed by [Andrej Karpathy](https://github.com/karpathy). Unlike traditional RAG (retrieval-augmented generation), it has the LLM **incrementally build and continuously maintain** a structured, interlinked collection of Markdown files. The LLM handles all summarization, cross-referencing, indexing, and consistency checking; the human curates sources and asks questions.

What this Skill does: **turns Karpathy's abstract concept into a ready-to-use, highly customized knowledge base.**

It interviews you — understanding your domain, source types, tool preferences, and scale — then generates:

- An adapted **directory structure**
- A customized **CLAUDE.md** (the Schema layer, with 10 battle-tested iron rules baked in)
- **Page templates** for each page type (with frontmatter, section specs, and word-count guidance)
- Initial **index.md** and **log.md**
- Optional: companion **maintenance Skills** (ingest, query, lint, deep-lint)

## The 10 Iron Rules

These rules come from real-world experience in the LLM-Wiki community — each one prevents a specific failure mode that burned a real user. Every generated wiki embeds these rules:

| # | Rule | Problem It Prevents |
|---|------|---------------------|
| 1 | **raw/ is read-only** — the AI must never modify source files | AI edited original shareholder letters, corrupting the ground truth |
| 2 | **Cite to line number** — facts/numbers must be direct quotes + `(raw/xxx.md, L128)` | "47.2%" gets paraphrased to "roughly half", compounding with each citation hop |
| 3 | **Never delete, mark contradictions** — preserve both old and new claims, label the evolution | Deleting old decisions erases the rationale trail permanently |
| 4 | **Three-No / Three-Yes** — don't modify sources, delete content, or create duplicates; do add links, cite sources, and update the index | Vague rules → AI improvises freely |
| 5 | **Dual-layer logging** — per-page update log + centralized operation log | Tracing one page's change history requires searching the entire global log |
| 6 | **≥3 inbound links** — every new page must be linked from at least 3 others | New pages exist but no navigation path leads to them — digital ghost towns |
| 7 | **Deterministic retrieval + probabilistic reasoning** — separate "finding" from "thinking" | Beyond ~50 pages, AI starts "forgetting" early content in the index |
| 8 | **Process embedding** — every workflow entry point starts with a principles checklist | AI "forgets" rules during long sessions or after context compression |
| 9 | **Human owns verification** — AI maintains, human judges | AI confidently outputs wrong content, and wiki-internal consistency masks the error |
| 10 | **Regular health checks** — weekly lint + monthly deep lint (random-sample 5 pages vs. original sources) | Regular lint only checks wiki-internal consistency, not source-wiki drift |

## Quick Start

### Installation

**Claude Code / Cherry Studio:**

Clone this repo and register the skill directory:

```bash
git clone https://github.com/AtreideJZ/personalized-llm-wiki.git
```

For Claude Code, place the skill directory under `.claude/skills/`. For Cherry Studio, import via the skill management panel.

### Usage

Tell your AI:

```
Help me set up an LLM-Wiki
```

Once the Skill activates, the AI asks 5-6 questions to understand your needs:

1. **Purpose** — research / personal growth / book reading / business & team / custom
2. **Source types** — papers, articles, meeting notes, journal entries, book chapters...
3. **Output formats** — Markdown / slides (Marp) / charts / Dataview queries
4. **Tools & environment** — Obsidian / Git / search engine (qmd, grep)
5. **Scale** — small (<50 sources) / medium (50-200) / large (200+)
6. **Starting point** — from scratch / already have sources

The AI then generates a complete, ready-to-use knowledge base and explains how to get started.

## Four Domain Templates

```
Research                      Personal
├── summaries/               ├── journal/
├── entities/                ├── goals/
├── concepts/                ├── habits/
├── hypotheses/              ├── insights/
├── experiments/             ├── books/
└── comparisons/             ├── podcasts/
                             └── projects/

Book Reading                  Business
├── characters/              ├── projects/
├── themes/                  ├── meetings/
├── plots/                   ├── decisions/
├── chapters/                ├── knowledge/
├── quotes/                  ├── competitors/
├── timeline/                └── glossary/
└── analysis/
```

Each domain template pre-defines page types, frontmatter fields, and section structures — all further customized by your interview answers.

## Generated Wiki Structure

```
my-wiki/
├── raw/                      # Raw sources (AI never writes here)
│   └── assets/               # Images and attachments
├── wiki/                     # AI-maintained knowledge pages
│   ├── .templates/           # Page templates (hidden directory)
│   ├── index.md              # Content index (AI-maintained)
│   ├── overview.md           # Global synthesis (AI-maintained)
│   ├── summaries/            # Source summary pages
│   ├── entities/             # Entity pages
│   ├── concepts/             # Concept pages
│   └── ...                   # Domain-specific directories
├── log.md                    # Operation log
└── CLAUDE.md                 # Schema — the controlling document
```

## Design Philosophy

- **The Schema is the most important artifact.** Anyone can create a directory structure. What determines whether a wiki stays healthy long-term is how well the rules and templates are written in CLAUDE.md. This Skill's core value is pre-encoding the LLM-Wiki community's hard-won lessons into the Schema.
- **Iron rules are non-negotiable.** Each rule uses absolute language — "never" not "avoid". AI only respects rules. Vague rules invite improvisation; absolute rules enforce discipline.
- **Customization over presets.** A research wiki and a personal growth wiki look completely different. Interview + domain templates = a wiki that actually fits your workflow.

## Comparison With Other Implementations

After Karpathy's Gist went viral, the community built dozens of implementations: Obsidian plugins, macOS desktop apps, Claude Code Skills, WeChat bots, and more. How this Skill differs:

- **Obsidian plugins** (e.g., obsidian-llm-wiki): Focus on in-Obsidian UI interactions. This Skill focuses on Schema-layer initialization — you can use Obsidian with it, but the Schema is editor-agnostic.
- **Desktop apps** (e.g., OpenWiki): Provide an all-in-one GUI. This Skill is a pure-file solution — the wiki is just Markdown files, versioned with Git, with a toolchain you control.
- **Other Claude Code Skills**: Most handle a single operation (ingest, lint, etc.). This Skill is an **initializer** — it generates a customized Schema and companion Skills without prescribing a specific workflow.

## References

- [Karpathy — LLM Wiki (original Gist)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original concept
- [养了三周，开始出毛病了 (Three Weeks In, Problems Emerge)](https://mp.weixin.qq.com/s/Zoqc9uizk6NsGgAW3ItOTw) — discovering and solving knowledge drift, orphan pages, and search decay
- [7 个避坑指南 (7 Pitfalls to Avoid)](https://mp.weixin.qq.com/s/lPFDirdrt2VWS6nLbQMasg) — boundaries, templates, citations, review processes, version management
- [加上体检和防漂移 (Health Checks and Anti-Drift)](https://mp.weixin.qq.com/s/OTH9rIK7ZeBzK4yvtDvCjA) — lint workflows and drift prevention in practice

## License

MIT
