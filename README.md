# Claudian Skills

A collection of Claude Code skills for Obsidian vault management, Chinese content web search, collaborative writing, and frontend design.

## Installation

```bash
# Clone the repository
git clone https://github.com/vemmonsfan/Claudian-Skills.git

# Install a single skill
cp -r Claudian-Skills/skills/info-check ~/.claude/skills/

# Or install all skills
cp -r Claudian-Skills/skills/* ~/.claude/skills/
```

> **Windows (Git Bash):** `cp -r` works. Alternatively use `xcopy /E /I`.

## Skills

### info-check

Web and video search rules for Chinese content.

- **Tavily API** — preferred full-source search
- **Bilibili** — two-step Cookie + search API
- **YouTube** — proxy-based search
- **Search result parsing** — alias disambiguation, conservative merge strategy

See [`skills/info-check/SKILL.md`](skills/info-check/SKILL.md) for full details.

### impeccable

Production-grade frontend interface design and iteration. Based on Anthropic's frontend-design skill.

- **Commands**: `craft`, `shape`, `critique`, `audit`, `polish`, `bolder`, `quieter`, `distill`, `harden`, `animate`, `colorize`, `typeset`, `layout`, `delight`, `overdrive`, `clarify`, `adapt`, `optimize`, `live`
- **2 registers**: brand (landing pages, campaigns, portfolios) and product (dashboards, tools, app UI)
- **Design laws**: OKLCH color, scene-driven theme selection, typography hierarchy, fluid layout, purposeful motion
- **Absolute bans**: side-stripe borders, gradient text, glassmorphism, hero-metric templates, identical card grids
- **Chinese triggers**: 设计UI, 做页面, 做前端, 做界面, 展示界面, 宣讲, 演示, 汇报展示, 创建...界面
- **Prep-step aware**: triggers even with "先读笔记, 然后做界面" workflows

See [`skills/impeccable/SKILL.md`](skills/impeccable/SKILL.md) for full details.

### writing-master

Vibe Writing workflow — 4-stage collaborative writing pipeline (Learning → Structure → Writing → Draft).

- **4 Agents**: Learning Agent, Structure Agent, Writing Agent, Final Article Agent
- **Knowledge cards** → **Output cards** → **Canvas whiteboard** → **Final article**
- **Commands**: `/结构` `/迭代` `/润色` `/成稿` `/生成卡片` `/继续`
- **Auto-creates** `写作项目/` directory on first use
- **Includes**: 7 reference docs, 6 writing samples, full Obsidian Canvas integration

See [`skills/writing-master/SKILL.md`](skills/writing-master/SKILL.md) for full details.

### officecli

Create, read, edit, and analyze Office documents (.docx, .xlsx, .pptx) using OfficeCLI CLI — no Office installation needed.

- **Excel**: cell operations, formulas, pivot tables, charts, conditional formatting, CSV import, sorting, data validation
- **Word**: paragraphs, headings, text formatting, find & replace, template merge
- **PowerPoint**: slides, shapes, text positioning
- **Advanced**: batch JSON operations, HTML export, live preview (`watch`), document validation
- **Chinese triggers**: 表格, 文档, 幻灯片, 图表, 数据透视表, 报表生成, CSV导入

See [`skills/officecli/SKILL.md`](skills/officecli/SKILL.md) for full details.

### mineru-document-explorer

MinerU-based document search and knowledge base management via qmd CLI.

See [`skills/mineru-document-explorer/SKILL.md`](skills/mineru-document-explorer/SKILL.md) for full details.

### sounds-sfx

Find and download free sound effects from Mixkit, Kenney, Freesound, and Pixabay.

- **Sources**: Mixkit (general, WAV) → Pixabay (large catalog, MP3) → Kenney (UI/game packs) → Freesound (rare foley, MP3)
- **Parallel downloads** with a local search index for result keys
- **License-aware**: CC0 is free; BY requires credit; BY-NC is flagged for commercial use
- **Audition links**: `--urls` adds preview links so users can listen before downloading
- **Chinese triggers**: 音效, 拟音, SFX, 找个音效, 加音效

See [`skills/sounds-sfx/SKILL.md`](skills/sounds-sfx/SKILL.md) for full details.

### motion-showreel

Code-rendered motion videos — logo stings, kinetic typography, product teasers, UI motion demos, and chapter-based films up to 20 minutes — delivered as MP4 plus editable source.

- **Pipeline**: deterministic `render(t)` page → frame capture → ffmpeg
- **40-style library**: ink wash, CRT/VHS, isometric infographic, paper cut, glitch, liquid shader, and more
- **Audio**: independent music/SFX sources, user narration or TTS (Gemini / MiniMax) from a user-supplied script
- **Editor workspace**: preview first; export only after the user approves
- **Requirements**: Node.js, ffmpeg, and Playwright browsers (`scripts/setup.sh`)
- **Chinese triggers**: 做动效视频, 制作片头, 动态排版, 音画同步, 作品集视频

See [`skills/motion-showreel/SKILL.md`](skills/motion-showreel/SKILL.md) for full details.

## Updating

```bash
cd Claudian-Skills
git pull
```

Then re-copy updated skills to `~/.claude/skills/`.

## License

MIT

## Credits

`motion-showreel` is adapted from [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) (MIT License). Showcase images are loaded from that repository.
