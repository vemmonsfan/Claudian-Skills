# Claudian Skills

A collection of Claude Code skills for Obsidian vault management and Chinese content web search.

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

## Updating

```bash
cd Claudian-Skills
git pull
```

Then re-copy updated skills to `~/.claude/skills/`.

## License

MIT
