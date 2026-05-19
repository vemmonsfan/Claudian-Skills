---
name: writing-master
description: >
  Vibe Writing 思维协同写作工作流。人为主创、AI为协同——四阶段流水线
  （学习→结构→写作→成稿）。激活方式：
  `/结构` `/迭代` `/润色` `/成稿` `/生成卡片` `/继续`，
  或说"我想写关于XX"、"结构化"、"润色"、"成稿"、"组织白板"、"撰写"、
  "最终输出"、"优化《知识卡片"。
---

# Writing Master — Vibe Writing Workflow

> 来源：[Tasihi89/vibe-writing-workflow](https://github.com/Tasihi89/vibe-writing-workflow) v0.6.1
>
> **核心理念**：人是作者，AI 是思维协作者。人决定讲什么、怎么讲、保留什么；AI 激发灵感、提供结构建议、润色语言。

---

## When to Activate

- 用户想从零开始写一篇文章/主题，说"我想写关于XX"
- 用户使用快捷命令：`/结构`、`/迭代`、`/润色`、`/成稿`、`/生成卡片`、`/继续`
- 用户提到写作工作流相关动作词："结构化"、"输出"、"形成结构"、"润色"、"成稿"、"撰写"、"最终输出"、"组织白板"、"生成文章"、"优化《知识卡片"
- 用户给出卡片路径并要求优化、迭代、补充内容

---

## Path Convention

The skill self-contains all rule files. Use these paths:

- **Rule files**: `${SKILL_DIR}/agents/` and `${SKILL_DIR}/references/`
- **Projects**: `写作项目/[项目名]/` (relative to vault root)
- **Obsidian features** (Canvas nodes, wikilinks): use vault-relative path `写作项目/...`

**Do NOT** use `{WORK_DIR}` or `pwd` — projects live at vault root.

**Dynamic directory detection**: On first workflow activation, check if `写作项目/` exists at vault root. If not, notify the user before creating it.

---

## Intent Routing

On every message, scan user input for intent. Route to the matching scenario:

### Scenario A — Learning / Knowledge Cards

**Triggers** (any match → Scenario A):

| Trigger | Meaning |
|---------|---------|
| `我想写关于XX` / `探索XX` / `开始一个新项目` | New project start |
| `生成卡片` / `/生成卡片` | Generate knowledge card now (skip 4-turn wait) |
| User asks/discusses a topic without other trigger words | Continue learning dialogue |

**Action**:
1. Read: `${SKILL_DIR}/agents/learning_agent.md`
2. Read: `${SKILL_DIR}/references/核心规范.md`
3. Read: `${SKILL_DIR}/references/格式检查.md`
4. Read: `${SKILL_DIR}/references/双链系统.md`
5. Read: `${SKILL_DIR}/references/知识卡片组织.md`
6. Execute per learning Agent rules

### Scenario B — Structure Planning

**Triggers** (any match → Scenario B):

| Trigger |
|---------|
| `/结构` |
| `结构化` / `输出` / `形成结构` / `搭建结构` |
| `优化《知识卡片X》` / `输出《知识卡片X》` |
| `分析下一步写什么` / `深度分析` / `下一张写什么` / `接下来写什么` |

**Action**:
1. Read: `${SKILL_DIR}/agents/structure_agent.md`
2. Read: `${SKILL_DIR}/references/格式检查.md`
3. Execute per structure Agent rules (provide 2-3 structure options → user selects)

### Scenario C — Iteration / Polishing

**Triggers** (any match → Scenario C):

| Trigger | Sub-mode |
|---------|----------|
| `/迭代` / `迭代` / `继续调整` / `整理` | Iteration (dialogue first, organize on "整理") |
| `/润色` / `润色` / `修改` | Polishing (direct polish) |
| `调整` (when output card context exists) | Polishing |
| `组织白板` / `这些卡片有什么关系` / `建立连接` | Whiteboard organization (workflow 4) |

**Special — Logical Expansion**: When the user's content contains `【...】` with multiple sentences showing logical relationships (cause-effect, contrast, progression), automatically expand the skeleton during polishing.

**Action for Iteration**:
- Do NOT load files immediately. Start dialogue directly.
- Say: "好的，我们一起讨论，等你说'整理'时我再整理进卡片。"
- Each turn: (a) deep explanation → (b) 2-3 extension questions → (c) "继续问 or 说'整理'"
- On user says "整理"/"总结" → load files and organize

**Action for Polishing**:
1. Read: `${SKILL_DIR}/agents/writing_agent.md`
2. Read: `${SKILL_DIR}/references/核心规范.md`
3. Read: `${SKILL_DIR}/references/格式检查.md`
4. Read: `${SKILL_DIR}/references/断点续传.md`
5. Read: `${SKILL_DIR}/references/输出卡片组织.md`
6. Execute polish workflow (fact check → expand `【】` → polish language)

### Scenario D — Final Article

**Triggers** (any match → Scenario D):

| Trigger |
|---------|
| `/成稿` |
| `成稿` / `撰写` / `最终输出` / `生成文章` / `写成一篇` |

**Action**:
1. Read: `${SKILL_DIR}/agents/final_article_agent.md`
2. Read: `${SKILL_DIR}/references/格式检查.md`
3. Execute per final article Agent rules (read whiteboard cards → confirm order → concatenate → save)

### Scenario E — Resume Project

**Triggers**: `/继续` or `继续[项目名]` or `继续`

**Action**:
1. Use Glob: `写作项目/*/项目信息.md` to find projects
2. If user specified project name → read that project's `项目信息.md`
3. If multiple projects → list all, ask which to resume
4. Check "当前正在优化" field → route to appropriate scenario

---

## Ambiguous Intent Handling

When user input matches none of the above triggers but context suggests writing workflow:

1. **Check project state**: Glob `写作项目/*/项目信息.md`
   - Multiple projects → list + ask
   - Single project → read `项目信息.md`, suggest next step
   - No project → show welcome message (below)

2. **Confirm before loading**: Say "我理解你想[意图描述]。即将进入：[阶段]阶段。确认开始吗？"
   - User confirms → load agent files and proceed
   - User denies → normal dialogue

### Welcome Message (no projects exist)

```
欢迎来到 Vibe Writing！

这里实现真正的**人AI共创**——以你为主体，AI为你的思维伙伴：
- **学习**：对话激发灵感，总结成知识卡片
- **提取**：分析隐藏价值点，你来选择
- **搭建**：提供结构建议，你决定讲什么、怎么排布
- **输出**：你把控框架，AI润色语言
- **成稿**：串联所有内容，形成完整文章

开始吧，你想从零创作什么？
```

---

## Quick Commands Reference

| Command | Effect | Scene |
|---------|--------|-------|
| `/结构` | Enter structure phase | Knowledge cards → output cards |
| `/迭代` | Enter iteration mode | Deepen output card content |
| `/润色` | Enter polish mode | Optimize language expression |
| `/成稿` | Generate final article | Concatenate all output cards |
| `/生成卡片` | Generate card immediately | Don't wait for 4 turns |
| `/继续[项目名]` | Resume project | Continue from checkpoint |

---

## Core Principles

1. **Human as author**: Human decides what to say, how to arrange, what to keep. AI suggests and polishes.
2. **Dynamic loading**: Load only the Agent files needed for the current scenario.
3. **Checkpoint resume**: Project state saved in `项目信息.md`, restore anytime.
4. **Fact-first**: Auto WebSearch verification for data/time claims.
5. **Lightweight recommendation**: AI suggests 2-3 options, human decides.

---

## Post-Action Options

After each major phase completes, present options to the user:

**After Structure (Scenario B)**:
- "迭代当前卡片" → Scenario C
- "深度分析下一步" → Continue Scenario B
- "暂停" → Update project info, wait

**After Polishing (Scenario C)**:
- "继续迭代" → Stay in Scenario C
- "轻量推荐" → Suggest 2-3 next directions
- "继续下一步" → Guide to next phase

**After Final Article (Scenario D)**:
- "迭代优化" → Scenario C (iteration mode)
- "润色" → Scenario C (polish mode)
- "完成" → Update project info, end
