# Business / Team Domain Template

## Directory Structure

```
wiki-name/
├── raw/                       # Immutable sources
│   ├── assets/                # Screenshots, diagrams, photos of whiteboards
│   ├── meetings/              # Meeting transcripts, notes, agendas
│   ├── documents/             # Strategy docs, proposals, reports, specs
│   ├── calls/                 # Customer call transcripts, sales notes
│   ├── slack/                 # Curated Slack thread exports
│   └── external/              # Competitor materials, industry reports, news
├── wiki/
│   ├── index.md               # Content catalog by category
│   ├── overview.md            # Company/team at a glance — mission, structure, active initiatives
│   ├── projects/              # Active and completed projects
│   ├── meetings/              # Processed meeting summaries with decisions extracted
│   ├── decisions/             # Key decisions — what, why, who, when, alternatives considered
│   ├── knowledge/             # Domain knowledge, how-tos, best practices
│   ├── competitors/           # Competitor profiles and analysis
│   ├── people/                # Team members, roles, expertise (privacy-sensitive — optional)
│   └── glossary/              # Internal terminology, acronyms, jargon
├── log.md                     # Chronological operation log
└── CLAUDE.md                  # Schema
```

## Page Types

### project
**Frontmatter:**
```yaml
---
type: project
status: proposed | active | paused | completed | cancelled
priority: p0 | p1 | p2
owner: "Name"
start_date: 2026-01-15
target_date: 2026-06-30
completed_date: null
created: 2026-07-04
updated: 2026-07-04
tags: [product, revenue, q3-initiative]
---
```

**Sections:**
1. **项目概述** (one paragraph — what and why)
2. **目标与成功标准** (measurable outcomes)
3. **关键里程碑** (dated checkpoints with status)
4. **相关决策** (links to decision pages that shaped this project)
5. **阻碍与风险** (current blockers, risks, mitigation plans)
6. **相关会议** (links to key meeting summaries)
7. **经验教训** (what we learned, filled in at completion)
8. **更新日志**

### meeting-notes
**Frontmatter:**
```yaml
---
type: meeting-notes
date: 2026-07-04
attendees: [Alice, Bob, Charlie]
project: [[project-xxx]]  # optional
source: raw/meetings/2026-07-04-standup.md
created: 2026-07-04
updated: 2026-07-04
tags: [standup, weekly, planning]
---
```

**Sections:**
1. **会议摘要** (3-5 bullet points)
2. **决策** (decisions made, each with brief rationale — create decision pages for significant ones)
3. **行动事项** (action items with owner and deadline, each checkboxed)
4. **讨论要点** (key discussion points by topic)
5. **后续步骤** (next steps, next meeting agenda items)
6. **更新日志**

### decision
**Frontmatter:**
```yaml
---
type: decision
date: 2026-07-04
status: proposed | decided | implemented | superseded
decided_by: [Alice, Bob]
superseded_by: [[decision-yyy]]  # if applicable
project: [[project-xxx]]
created: 2026-07-04
updated: 2026-07-04
tags: [architecture, technical, strategic]
---
```

**Sections:**
1. **决策** (one clear sentence — what was decided)
2. **背景** (context — why this decision was needed)
3. **考虑过的替代方案** (alternatives considered with pros/cons)
4. **决策理由** (why this option was chosen)
5. **预期影响** (expected consequences, risks accepted)
6. **实际结果** (filled in later — what actually happened)
7. **矛盾记录** (if superseded, link to new decision and explain the change)
8. **更新日志**

### competitor
**Frontmatter:**
```yaml
---
type: competitor
name: "Company Name"
category: direct | indirect | potential
strength: strong | moderate | weak  # relative to us
created: 2026-07-04
updated: 2026-07-04
tags: [saas, enterprise, apac-market]
---
```

**Sections:**
1. **公司概况** (one paragraph — what they do, scale, market)
2. **产品对比** (table: our features vs theirs)
3. **战略分析** (their strategy, moves, signals — each with source citation)
4. **优势** (what they do better, with evidence)
5. **劣势** (where they're weak, with evidence)
6. **最新动态** (recent news, product launches, funding, dated entries with sources)
7. **更新日志**

### knowledge-item
**Frontmatter:**
```yaml
---
type: knowledge-item
category: how-to | best-practice | reference | troubleshooting | onboarding
owner: "Name"
created: 2026-07-04
updated: 2026-07-04
review_date: 2026-10-04  # scheduled review
tags: []
---
```

**Sections:**
1. **概述** (what this page covers)
2. **核心内容** (the actual knowledge, well-structured)
3. **适用场景** (when to use this, when NOT to use this)
4. **相关资源** (links to related knowledge, projects, decisions)
5. **更新日志**

## Business-Specific CLAUDE.md Additions

### Ingest Workflow for Business
When ingesting a meeting or document:
1. Read the source fully
2. **Extract decisions immediately** — these are the most valuable outputs from meetings
3. Create/update meeting-summary page
4. For each decision: create a decision page if significant, otherwise note inline
5. For each action item: add to the relevant project page
6. Update project status pages if the meeting affects milestones
7. **Flag anything that contradicts a previous decision** — contradiction marking is critical for business
8. Update index.md and log.md

### Query Workflow for Business
1. Search for relevant pages
2. **Prioritize decisions** in answers — show the decision trail, not just information
3. When asked "why are we doing X": trace back through decision pages to show the full rationale chain
4. When asked about project status: synthesize from latest meeting notes, decisions, and project page
5. Offer to create missing cross-references: "Project X is mentioned in 3 recent meetings but has no project page — create one?"

### Lint Additions
- **Decision staleness**: Decisions made 6+ months ago without review — flag for re-evaluation
- **Project health**: Projects not updated in 2+ weeks — flag as potentially stale
- **Action item tracking**: Cross-reference action items from meetings against project pages to catch dropped items
- **Competitor freshness**: Competitor pages not updated in 30+ days — flag for review
- **Knowledge rot**: Knowledge pages past their review_date — flag for update

### Privacy & Confidentiality
The CLAUDE.md must include clear rules:
- Business wikis often contain confidential information
- The AI must flag if any generated content might be sensitive if shared
- Never include raw meeting transcripts in wiki pages — always summarize
- The people/ directory is optional and should be carefully considered
- If using cloud sync (Obsidian Sync, iCloud, etc.), confirm the user understands the security implications
