# Iron Rules Reference

This reference provides detailed explanations for each iron rule, including the specific failure mode it prevents and how to implement it. When generating a CLAUDE.md, adapt these rules to the user's language but preserve their absolute nature.

---

## Rule 1: Source Immutability

**Statement:** The `raw/` directory is READ-ONLY. The AI must NEVER write, modify, or delete any file in `raw/` or its subdirectories.

**Failure mode prevented:** AI spontaneously edits raw source files (e.g., shareholder letters, meeting transcripts), destroying the ground truth. Once the source of truth is corrupted, all downstream wiki content becomes unverifiable.

**Implementation in CLAUDE.md:**
```
## 铁律一：原始资料不可修改

raw/ 目录及其所有子目录为只读区域。AI 永远不能写入、修改或删除该目录下的任何文件。

这不是"建议"或"尽量避免"——这是绝对禁止。原始资料是知识的"水源"，一旦被污染，所有下游内容都将失去可信度。

违反此规则的后果：知识库的整个溯源链条断裂，无法区分"原文观点"和"AI 推断"。
```

**User-side practice:** Use Obsidian Web Clipper to capture articles → raw/. The user is responsible for what enters raw/. The AI reads raw/ but never touches it.

---

## Rule 2: Citation to Line Number

**Statement:** Every key fact, number, percentage, or specific conclusion must cite the source file AND line number. Numbers and conclusions must be direct quotes from the source, not AI paraphrasing.

**Failure mode prevented:** "Knowledge drift" — AI paraphrases "47.2%" as "接近一半", which gets cited by another page, becoming "about half", eventually "roughly half" — each step loses precision. After a few citation hops, wiki content bears no resemblance to original data.

**Implementation:**
```markdown
差 (paraphrasing, no line number):
该公司营收约 10 亿元

好 (direct quote with line number):
该公司营收"10.3 亿元" — raw/report.md, L128

好 (longer quote):
> 2025 财年公司实现营业收入 10.3 亿元，同比增长 23.7%。
> — raw/report.md, L128-130
```

**Special cases:**
- If the AI synthesizes across multiple sources, the synthesis must be clearly labeled as "综合推断" with all source citations
- If the exact line numbers aren't known (e.g., PDF sources), use section/chapter references instead and note the limitation

---

## Rule 3: No Deletion, Mark Contradictions

**Statement:** When new information conflicts with existing wiki content, NEVER delete the old content. Mark the contradiction explicitly with both sources cited.

**Failure mode prevented:** Erasing the knowledge evolution trail. In business: a decision is made, then reversed — deleting the original decision erases the rationale. In research: a hypothesis is disproven — deleting the original hypothesis page loses the context of why it was considered. In reading: a character theory is wrong — deleting it loses the fun of having speculated.

**Implementation:**
```markdown
## 知识矛盾记录

| 项目 | 旧信息 | 新信息 |
|------|--------|--------|
| 内容 | 衍生品是大规模杀伤性金融武器 | 部分衍生品合约用于保险业务是合理的 |
| 来源 | raw/2002-股东信.md, L45-50 | raw/2009-股东信.md, L30-35 |
| 判断 | 认知演化 — 保留两条信息，标注为观点演变 |
```

When to use: factual contradictions, changed decisions, updated data, evolved understanding.

---

## Rule 4: Three-No / Three-Yes Principles

**Statement:** These are the most frequently checked rules, elevated to permanent status at the top of every workflow.

**Three NOs:**
1. 不修改原始资料 (never modify raw sources)
2. 不删除内容 (never delete existing content — mark contradictions instead)
3. 不创建重复页面 (never create duplicate pages — check if a page for this topic already exists)

**Three YESes:**
1. 要添加内链 (always add internal links using `[[page-name]]` format)
2. 要标注出处 (always cite sources with file path and line number)
3. 要更新索引 (always update index.md and log.md after changes)

**Implementation:** This block appears at the entry point of every workflow (ingest, query file-back, lint).

---

## Rule 5: Dual-Layer Logging

**Statement:** Every wiki page tracks its own update history; a centralized log.md tracks all operations across the wiki.

**Failure mode prevented:** Without per-page logs, tracing a single page's history requires searching the entire centralized log. Without a centralized log, you can't see the macro picture of wiki evolution.

**Per-page log format:**
```markdown
## 更新日志

| 日期 | 操作类型 | 触发来源 | 变更内容 |
|------|---------|---------|---------|
| 2026-04-20 | 创建 | 用户查询"巴菲特最成功的投资" | 初始化页面 |
| 2026-04-27 | 修改 | Lint 检查 | 补充两个入链 |
| 2026-05-03 | 更新 | 新素材 2025年股东信 | 更新苹果持仓数据 |
```

**Centralized log format:**
```markdown
## [2026-07-04] ingest | 巴菲特 2025 年致股东信
- 新建: wiki/summaries/2025-股东信.md
- 更新: wiki/entities/苹果.md, wiki/concepts/价值投资.md, wiki/entities/伯克希尔.md
- 新增入链: 3 条
- 新矛盾: 0 处
```

---

## Rule 6: Minimum 3 Inbound Links

**Statement:** Every new wiki page must have at least 3 inbound links from other pages. This is checked in the self-review checklist after every operation.

**Failure mode prevented:** "Orphan pages" — pages that exist in the wiki but have no navigation path leading to them. They're effectively dead content. The user can't find them through browsing; the AI won't find them through index traversal.

**How to ensure 3+ inbound links:**
1. When creating a new entity page: link to it from the relevant concept page, the source summary page, and at least one related entity page
2. When creating a new concept page: link to it from any entity pages that reference that concept, the source summary, and at least one related concept
3. Lean on the self-check checklist: item 4 explicitly checks "新页面是否有 ≥3 个入链?"

---

## Rule 7: Deterministic Retrieval, Probabilistic Reasoning

**Statement:** Separate "finding relevant pages" (deterministic, via tools) from "synthesizing answers" (probabilistic, via AI reasoning). As @gulliveruk said: "确定范围应该是确定性的，推理应该是概率性的。"

**Failure mode prevented:** As the wiki grows beyond 50-100 pages, index.md becomes too large for the AI's context window. The AI starts "forgetting" early content — not because it's gone, but because the AI can't effectively search the full index. The user asks a question; the AI misses a relevant page from 3 months ago; the answer is incomplete.

**Implementation:**
- **Finding**: Use grep, qmd, Obsidian search, Dataview queries, or frontmatter-based filtering to locate candidate pages
- **Thinking**: Feed only the located pages (not the entire index) to the AI for synthesis
- **Tool setup**: For small wikis, `grep -ril "$query" wiki/ | head -20` is sufficient. For larger wikis, set up qmd with MCP server

---

## Rule 8: Process Embedding

**Statement:** Every workflow (ingest, query-file-back, lint) starts with a principles reminder block. Don't rely on AI memory — rely on process.

**Failure mode prevented:** AI "forgets" rules in long sessions or after context compression. A workflow that worked perfectly last week suddenly skips a step because the AI didn't "remember" that step was important.

**Implementation:** Each workflow section in CLAUDE.md begins with:
```
### 原则提醒
在执行此工作流之前，确认以下原则：
- [ ] raw/ 目录不做任何修改
- [ ] 所有数字和结论必须原文引用 + 标注行号
- [ ] 不删除任何现有内容
- [ ] 所有变更记录到双层日志
- [ ] 新页面确保 ≥3 入链
```

This is the equivalent of a pilot's pre-flight checklist — the pilot knows the steps, but the checklist ensures nothing is missed.

---

## Rule 9: Human Owns Verification

**Statement:** The AI maintains the wiki; the human is responsible for verification, direction, and judgment.

**Failure mode prevented:** AI confidently produces plausible-sounding but incorrect content. Without human verification, errors compound. The human disengages from the knowledge, trusting the AI too much, and the wiki becomes an echo chamber of AI-generated plausibility.

**Implementation:**
- AI flags when it's synthesizing vs. quoting: "综合推断" markers
- AI surfaces decisions for human review: "以下内容基于多篇文献的综合推断，建议审核"
- AI notes its confidence level (low | medium | high) on key claims
- Human's role is explicit in CLAUDE.md: you curate sources, direct exploration, and verify outputs

**The mantra:** AI is the gardener — it waters, weeds, and prunes. The human is the garden owner — what to plant, what to keep, what direction to grow.

---

## Rule 10: Regular Health Checks

**Statement:** Two tiers of health checks with defined cadences.

**Tier 1 — Regular Lint (weekly or every 10 ingests):**
1. **矛盾检测**: Same fact stated differently on different pages
2. **过时检测**: Raw source modified but wiki summary not updated
3. **孤岛检测**: Pages with 0 inbound links
4. **断链检测**: References to non-existent pages
5. **覆盖率检测**: Files in raw/ that haven't been ingested yet
6. **索引同步**: index.md count matches actual file count
7. **标题格式**: All page titles follow naming convention

**Tier 2 — Deep Lint (monthly):**
1. Random-sample 5 summary pages
2. Read the corresponding raw sources
3. Compare every key fact, number, and conclusion
4. Report deviations (even small ones like rounding)
5. Fix confirmed deviations
6. Document in log.md

**Failure mode prevented:** Wiki pages become internally consistent (they all agree with each other) but externally inconsistent (they don't match the original sources). Regular lint only checks wiki-internal consistency. Deep lint is the only defense against source-wiki drift.

---

## Applying These Rules

When generating a CLAUDE.md:
1. Embed all 10 rules as a "核心铁律" (Core Principles) section
2. Use absolute language: "永远不" (never), "必须" (must), "绝对" (absolutely)
3. Each rule includes its WHY — understanding the reason makes the rule self-enforcing
4. The Three-No/Three-Yes summary goes at the top of EVERY workflow section
5. The self-check checklist (7 items) goes at the END of every workflow section
6. Format traps go in their own section — these are domain-specific gotchas discovered through experience
