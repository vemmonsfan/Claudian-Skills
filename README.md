# Claudian Skills

A collection of Claude Code skills for Obsidian vault management, Chinese content web search, and collaborative writing.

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

### writing-master

Vibe Writing workflow — 4-stage collaborative writing pipeline (Learning → Structure → Writing → Draft).

- **4 Agents**: Learning Agent, Structure Agent, Writing Agent, Final Article Agent
- **Knowledge cards** → **Output cards** → **Canvas whiteboard** → **Final article**
- **Commands**: `/结构` `/迭代` `/润色` `/成稿` `/生成卡片` `/继续`
- **Auto-creates** `写作项目/` directory on first use
- **Includes**: 7 reference docs, 6 writing samples, full Obsidian Canvas integration

See [`skills/writing-master/SKILL.md`](skills/writing-master/SKILL.md) for full details.

### mineru-document-explorer

MinerU-based document search and knowledge base management via qmd CLI.

See [`skills/mineru-document-explorer/SKILL.md`](skills/mineru-document-explorer/SKILL.md) for full details.

## Updating

```bash
cd Claudian-Skills
git pull
```

Then re-copy updated skills to `~/.claude/skills/`.

## License

MIT
