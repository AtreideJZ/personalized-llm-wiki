# Personal Knowledge Management Domain Template

## Directory Structure

```
wiki-name/
├── raw/                       # Immutable sources
│   ├── assets/                # Images, screenshots
│   ├── articles/              # Saved articles, blog posts
│   ├── podcasts/              # Podcast notes, transcripts
│   ├── books/                 # Book notes (if not a dedicated book wiki)
│   └── journal/               # Raw journal entries (if transcribing from paper)
├── wiki/
│   ├── index.md               # Content catalog by category
│   ├── overview.md            # Personal synthesis — "Who am I, what am I working on"
│   ├── journal/               # Processed journal entries with insights extracted
│   ├── goals/                 # Active, completed, and abandoned goals
│   ├── habits/                # Habit tracking and reflection
│   ├── insights/              # Key insights, mental models, "aha moments"
│   ├── books/                 # Book summaries with personal takeaways
│   ├── podcasts/              # Podcast episode summaries with personal takeaways
│   ├── people/                # Key people and relationship notes (optional, privacy-sensitive)
│   └── projects/              # Personal projects — what, why, status, lessons
├── log.md                     # Chronological operation log
└── CLAUDE.md                  # Schema
```

## Page Types

### journal-entry
**Frontmatter:**
```yaml
---
type: journal-entry
date: 2026-07-04
created: 2026-07-04
updated: 2026-07-04
mood: 7/10
energy: medium
source: raw/journal/2026-07-04.md
tags: [reflection, decision, idea]
related_goals: [[goal-xxx]]
related_habits: [[habit-xxx]]
---
```

**Sections:**
1. **今日要点** (3-5 bullet points — the essence)
2. **关键收获** (what I learned or realized today)
3. **情绪与状态** (mood patterns, energy level, notable states)
4. **决策记录** (any decisions made and their reasoning)
5. **跟进事项** (action items, things to revisit)
6. **关联** (links to goals, habits, insights this entry relates to)
7. **更新日志**

### goal
**Frontmatter:**
```yaml
---
type: goal
status: active | completed | paused | abandoned
category: career | health | learning | relationships | creative | financial
created: 2026-01-15
target_date: 2026-12-31
completed_date: null
progress: 40%  # rough percentage
tags: []
---
```

**Sections:**
1. **目标描述** (one clear sentence)
2. **为什么重要** (the deeper motivation)
3. **成功标准** (measurable criteria for "done")
4. **关键里程碑** (checkpoints with dates)
5. **进展记录** (chronological progress log, each entry dated)
6. **阻碍与反思** (what's blocking, what I've learned)
7. **关联** (related habits, insights, journal entries)
8. **更新日志**

### habit
**Frontmatter:**
```yaml
---
type: habit
category: health | productivity | learning | social | creative
status: active | building | maintenance | paused
streak_current: 12
streak_best: 30
created: 2026-03-01
tags: []
---
```

**Sections:**
1. **习惯描述** (one clear sentence)
2. **触发条件** (when/where/how — the habit loop anchor)
3. **追踪方式** (how I measure consistency)
4. **进展与模式** (what correlates with success/failure)
5. **调整记录** (changes made to the approach and why)
6. **关联** (related goals, insights)
7. **更新日志**

### insight
**Frontmatter:**
```yaml
---
type: insight
source: article | podcast | conversation | reflection | book | experience
source_file: raw/articles/xxx.md  # if applicable
created: 2026-07-04
status: draft | reviewed | applied
impact: high | medium | low
tags: []
---
```

**Sections:**
1. **洞察** (the key realization, one paragraph)
2. **来源** (where it came from, with citation if from a source)
3. **为什么重要** (why this changes how I think or act)
4. **应用场景** (where this insight applies in my life)
5. **相关洞察** (links to related insights)
6. **更新日志**

### book-note
Similar to paper-summary but focused on personal takeaways over academic rigor.
Additional frontmatter: `rating: 1-10`, `status: reading | finished | abandoned`
Additional section: **对我的影响** (how this book changed my thinking or behavior)

### podcast-note
Additional frontmatter: `episode: "Title"`, `podcast: "Show Name"`, `date_listened: 2026-07-04`
Additional section: **行动启发** (concrete things I'll do differently)

## Personal-Domain CLAUDE.md Additions

### Ingest Workflow for Personal
When ingesting a journal entry/article/podcast note:
1. Read the source
2. Extract **personal insights** — what does this mean for MY goals, habits, growth?
3. Identify **patterns** — does this connect to something I've noted before?
4. **Surface emotions and values**, not just facts — personal wikis are about self-understanding
5. Update relevant goal/habit pages if this source affects them
6. Be sensitive: flag anything that seems deeply personal and ask "should I include this?"

### Query Workflow for Personal
1. Search for relevant pages
2. Synthesize with a focus on **patterns and connections across time**
3. Offer reflections: "Based on your journal entries from the past month, I notice..."
4. Always tie answers back to goals and values when possible

### Lint Additions
- **Pattern gap**: Any recurring theme in journal entries that doesn't have a dedicated page?
- **Goal staleness**: Goals not updated in 30+ days — flag for review
- **Habit correlation**: Check for correlations between mood/energy and habit adherence across journal entries

### Privacy Warning
The CLAUDE.md must include a strong privacy section. Personal wikis contain sensitive data. Rules:
- Never share wiki content externally
- Flag if a cloud-synced directory might expose private data
- The raw/journal/ directory is especially sensitive — confirm directory permissions
