---
name: web-to-note
description: Fetch URL content, analyze value for the specific user based on their existing notes, and create personalized Obsidian notes. Use when user provides a URL and wants to save it as a note. Triggers on "save this link", "capture this page", "turn this into a note", "把这个存到笔记", or any URL followed by note-related request.
---

# Web To Note

Fetch any URL, analyze its value for THIS user based on their existing knowledge, create personalized note with connections.

## Workflow

```
1. Scan Slipbox → Understand user's knowledge system
2. Fetch URL content
3. Analyze: What value does this bring to THIS user?
4. Create personalized note with connections in 0-Inbox
```

## Step 1: Understand User's Knowledge

**BEFORE fetching URL:**

```
Glob("2-Slipbox/*.md") → Read 3-5 recent notes → Extract:
- Topics they care about (from #topic/ tags)
- Their expertise level
- Knowledge gaps this might fill
- Notes this could connect to
```

## Step 2: Fetch Content

| Method | When |
|--------|------|
| WebFetch | Default for articles, docs |
| dev-browser | Anti-scraping, JS-heavy, login-required |
| MCP tools | douyin-mcp for 抖音, ref for docs |
| pdf skill | PDF files |

**Special handling:**

| URL Type | Method |
|----------|--------|
| 抖音视频 | dev-browser or douyin-mcp |
| 微信公众号 | dev-browser |
| GitHub | WebFetch raw URL |

## Step 3: Analyze Value

Answer these questions:

1. **Relevance**: How does this connect to user's existing notes?
2. **Gap Fill**: What new knowledge does this add?
3. **Actionable**: What can user DO with this?
4. **Connection Points**: Which existing notes should link here?

## Step 4: Create Note

Create in `0-Inbox/[Title].md`:

```markdown
# [Distilled Title]

#status/seedling #type/[type] #source/web #topic/[topic]

## 对我的价值

[1-2 sentences: Why this matters to YOU specifically]

## 核心观点

[2-3 paragraphs in your own words]

## 关键要点

- Point 1
- Point 2
- Point 3

## 可行动项

- [ ] [Action based on user's context]

## 关联笔记

- [[Note 1]] - 关联原因
- [[Note 2]] - 关联原因

## 原始来源

[URL]
```

## Type Tags

| Content | Tag |
|---------|-----|
| 概念/原理 | `#type/concept` |
| 步骤指南 | `#type/howto` |
| 工具/库 | `#type/reference` |
| 反思/复盘 | `#type/reflection` |

## Error Handling

| Problem | Solution |
|---------|----------|
| WebFetch blocked | Use dev-browser |
| Login required | dev-browser Extension Mode |
| No value found | Ask: "这个内容和你的知识体系关联不大，你希望从什么角度切入？" |
