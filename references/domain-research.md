# Research Domain Template

## Directory Structure

```
wiki-name/
├── raw/                       # Immutable sources
│   ├── assets/                # Images, charts from papers
│   ├── papers/                # Academic papers, preprints
│   ├── articles/              # Web articles, blog posts
│   └── reports/               # Industry reports, datasets
├── wiki/
│   ├── index.md               # Content catalog by category
│   ├── overview.md            # Evolving synthesis / thesis
│   ├── summaries/             # One summary page per source
│   ├── entities/              # People, organizations, products
│   ├── concepts/              # Key concepts, theories, frameworks
│   ├── hypotheses/            # Working hypotheses, predictions
│   ├── experiments/           # Experiment designs, results
│   └── comparisons/           # Head-to-head comparisons
├── log.md                     # Chronological operation log
└── CLAUDE.md                  # Schema
```

## Page Types

### paper-summary
**Frontmatter:**
```yaml
---
type: paper-summary
title: "Paper Title"
authors: [Author One, Author Two]
year: 2024
source: raw/papers/xxx.pdf
venue: "Conference/Journal Name"
created: 2026-07-04
updated: 2026-07-04
status: draft  # draft | reviewed | confirmed
confidence: medium  # low | medium | high
tags: [topic-a, method-b]
---
```

**Sections:**
1. **一句话总结** (1 sentence max)
2. **核心贡献** (3-5 bullet points)
3. **方法概要** (2-3 paragraphs, plain language)
4. **关键发现** (numbered findings with source line citations)
5. **局限性** (explicit limitations noted by authors or observed)
6. **与本 Wiki 其他工作的关联** (links to related concepts/entities/hypotheses)
7. **原文引用** (key quotes with line numbers)
8. **更新日志** (update log table)

### entity
**Frontmatter:**
```yaml
---
type: entity
name: "Entity Name"
category: person | organization | product | dataset
sources: [raw/papers/xxx.md, raw/articles/yyy.md]
created: 2026-07-04
updated: 2026-07-04
status: draft | reviewed | confirmed
tags: []
---
```

**Sections:**
1. **一句话描述**
2. **关键事实** (numbered, each with source citation to line number)
3. **与其他实体的关系** (links to other entity pages)
4. **相关概念** (links to concept pages)
5. **更新日志**

### concept
Same structure as entity but category is concept-specific (theory, framework, method, metric, phenomenon).
Additional section: **与其他概念的比较** (links to comparisons or related concepts with brief differences).

### hypothesis
**Additional frontmatter fields:** `status: active | confirmed | rejected | superseded`, `confidence: low | medium | high`, `testable: true | false`

**Sections:** 陈述, 依据, 验证方式, 相关实验结果, 演化历史, 更新日志

### experiment
**Frontmatter:** `status: planned | running | completed`, `hypothesis: [[hypothesis-page]]`

**Sections:** 目的, 假设, 方法, 结果, 结论, 局限性, 更新日志

### comparison
**Sections:** 对比对象, 对比维度 (table format), 关键差异 (narrative), 结论, 更新日志

## Research-Specific CLAUDE.md Additions

### Ingest Workflow for Research
When ingesting a paper:
1. Read the source fully
2. **Discuss key takeaways with the user** before writing — research requires human judgment on what's important
3. Create/update paper-summary page with line-number citations
4. Extract entities: for each significant entity mentioned, create or update its page
5. Extract concepts: for each key concept/theory/framework, create or update its page
6. Check against existing hypotheses: does this paper support, challenge, or supersede any existing hypothesis?
7. Update index.md
8. Append to log.md
9. Run self-check checklist

### Query Workflow for Research
1. Search index.md for relevant pages
2. Read identified pages
3. Synthesize answer with **inline citations** to wiki pages
4. Explicitly separate: "established findings" from "working hypotheses" from "open questions"
5. If the answer reveals a new connection or insight, **offer to file it** as a new wiki page

### Lint Additions
- **Hypothesis drift**: Check if any hypothesis page's status should change based on new evidence
- **Citation freshness**: Flag any paper-summary citing a paper that has a newer version on arxiv
- **Method comparison opportunities**: Flag pairs of papers using different methods on the same problem — suggest creating a comparison page

### Format Traps (Research-Specific)
- Numbers without error margins treated as exact
- Correlation reported as causation without flagging
- "State of the art" claims without date context (SOTA is time-bound)
- Preprint findings treated as peer-reviewed
