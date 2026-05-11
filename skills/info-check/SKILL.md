---
name: info-check
description: Web and video search rules for Chinese content. Covers Tavily API, Bilibili, YouTube, and proxy-based search. 联网搜索规则：Tavily API、B站、YouTube 代理搜索。Use when the user asks to search for information online, look up videos, game reviews, tutorials, product evaluations, or any content that requires web access. Use for any factual query needing real-time data: exchange rates, weather, stock prices, tech specs, software versions, documentation, news, product comparisons, reviews. When the user says "查一下", "搜一下", "联网查", "网上找", "帮我查查", "查", "搜索", "查资料", "查信息" or similar phrases indicating they want to look something up online. Also triggers when the question involves specific facts, data, recipes, guides, or information that cannot be reliably answered from memory. 当用户需要查视频、攻略、游戏资讯、产品评测、联网查信息、找资料、搜索、查汇率、查天气、查股价、查参数、查版本、查新闻、查评价、技术文档、新闻事件、查配方、查攻略、查规则时使用。当用户使用"查一下"、"搜一下"、"帮我查查"等表达联网查询意图时自动触发。
---

> ️ **Before using this skill, configure your Tavily API key.**
>
> **Method 1 (recommended):** Edit your `Tavily.md` note:
> ```markdown
> [Tavily](https://www.tavily.com/)
> **Account:** your@email.com
> **Password:** your-password
> **API Token:** tvly-your-key-here
> ```
> The skill will automatically read the `API Token` line from this note.
>
> **Method 2:** Set environment variable `TAVILY_API_KEY` in `.claude/.env`:
> ```
> TAVILY_API_KEY=tvly-your-key-here
> ```
>
> Get a key at https://tavily.com/


# Web Search

Search the web for information, videos, reviews, and tutorials. Covers Tavily API (preferred), Bilibili, YouTube (requires proxy), and other accessible platforms.

> 2026-04-16 创建，2026-04-22 修订
> 适用于所有需要联网查询信息的场景（游戏资讯、视频评价、实时数据等）

## Core Prerequisites

**Code sandbox network constraints:**
- `curl` → ❌ Unavailable (HTTP 000, no outbound connection)
- `WebFetch` → ❌ Unavailable (domain security verification intercepts)
- `WebSearch` → ❌ Unavailable (search backend unresponsive)
- **Node.js `https.get()` → ✅ Available** (only reliable network request method)

## Search Fallback Chain

```
User asks to find information / video content
  ↓
1. Tavily API search (full-source search, includes Google/Bing/YouTube, etc.)
  ↓ Tavily unavailable or results insufficient
2. Try Bilibili (Node.js https.get() + Cookie two-step method)
  ↓ Results insufficient / not target content
3. Probe local proxy ports
  ↓ Port found
4. Search YouTube through proxy
  ↓ Still insufficient
5. Try Fandom Wiki API and other reachable sites
  ↓ Still insufficient
6. Honestly inform user that no more data can be retrieved
```

## Search Result Parsing Principles

**Applies to all platforms (Bilibili/YouTube/Tavily, etc.)**. Titles often contain "memes", "nicknames", or "exaggerations". To avoid misunderstanding, must follow:

1. **Alias disambiguation**: If search results show keywords inconsistent with the query (e.g., "啥子蛇" vs "希希芙"), **must** perform entity attribution verification.
   - Method: Secondary search `"外号" + "游戏名"` or consult wiki/tags.
   - Conclusion: Before confirming different entities, **default to treating as different names for the same entity**, never recommend them as competitors or alternatives.

2. **Description/tags take priority over titles**:
   - Titles are noisy. Must read `description` or `tag` fields for the formal name to correct non-standard naming in titles.

3. **Conservative merge strategy**:
   - If alias relationship cannot be 100% confirmed, output with annotation: `A（疑似 B 的昵称）`, and explain both likely refer to the same entity.
   - Prohibit constructing "Entity A vs Entity B" comparisons when alias is unresolved.

---

## Tavily API Search (Preferred)

**API Key resolution order（多路径兼容）：**
1. 环境变量 `TAVILY_API_KEY`（最可靠，不依赖 cwd）
2. Vault 根目录 `tunnel-config/Tavily.md`（通过 env 变量或 cwd 上溯推算）
3. 用户主目录 `~/.claude/Tavily.md`

**Endpoint**: `POST https://api.tavily.com/search`

**Complete template (ready to reuse):**
```bash
node -e "
const https = require('https');
const fs = require('fs');
const path = require('path');
const os = require('os');

// ===== Tavily API Key Resolution (Multi-Path) =====
// 设计原因：sandbox 的 process.cwd() 可能不是 vault 根目录，导致单路径读取失败
// 解决：按优先级尝试多个路径，任一成功即停止
function resolveTavilyApiKey() {
  // 1. 环境变量（最可靠，不依赖 cwd）
  if (process.env.TAVILY_API_KEY) return process.env.TAVILY_API_KEY;

  // 2. 通过 Claude 环境变量定位 vault 根目录
  //    Claude Code 通常提供这些变量之一指向项目根
  const vaultEnv = process.env.CLAUDE_PROJECT_DIR
    || process.env.CLAUDE_WORKING_DIRECTORY
    || process.env.WORKDIR
    || '';
  if (vaultEnv) {
    try {
      const notePath = path.join(vaultEnv, 'tunnel-config', 'Tavily.md');
      const content = fs.readFileSync(notePath, 'utf8');
      const match = content.match(/\\*\\*API Token:\\*\\*\\s*(.+)/);
      if (match) return match[1].trim();
    } catch(e) {}
  }

  // 3. 从 cwd 上溯查找（适合 cwd 在 vault 子目录的场景）
  //    最多上溯 5 级，寻找包含 tunnel-config/ 的目录
  try {
    let dir = process.cwd();
    for (let i = 0; i < 5; i++) {
      const candidate = path.join(dir, 'tunnel-config', 'Tavily.md');
      if (fs.existsSync(candidate)) {
        const content = fs.readFileSync(candidate, 'utf8');
        const match = content.match(/\\*\\*API Token:\\*\\*\\s*(.+)/);
        if (match) return match[1].trim();
      }
      const parent = path.dirname(dir);
      if (parent === dir) break; // 已到根目录
      dir = parent;
    }
  } catch(e) {}

  // 4. 用户主目录
  try {
    const homePath = path.join(os.homedir(), '.claude', 'Tavily.md');
    const content = fs.readFileSync(homePath, 'utf8');
    const match = content.match(/\\*\\*API Token:\\*\\*\\s*(.+)/);
    if (match) return match[1].trim();
  } catch(e) {}

  return '';
}

const apiKey = resolveTavilyApiKey();
if (!apiKey) {
  console.log('ERROR: Tavily API key not found. Tried:');
  console.log('  1. Environment variable TAVILY_API_KEY');
  console.log('  2. VAULT/tunnel-config/Tavily.md (via CLAUDE_PROJECT_DIR)');
  console.log('  3. CWD-upward search for tunnel-config/Tavily.md');
  console.log('  4. ~/.claude/Tavily.md');
  console.log('Set one of the above to fix.');
  process.exit(1);
}

const data = JSON.stringify({
  query: '搜索关键词',
  search_depth: 'basic',
  max_results: 5
});
const options = {
  hostname: 'api.tavily.com',
  path: '/search',
  method: 'POST',
  headers: {
    'Authorization': 'Bearer ' + apiKey,
    'Content-Type': 'application/json'
  }
};
const req = https.request(options, res => {
  let body = '';
  res.on('data', chunk => body += chunk);
  res.on('end', () => {
    try {
      const j = JSON.parse(body);
      if (j.results) {
        j.results.forEach((r, i) => {
          console.log((i+1) + '. ' + r.title);
          console.log('   URL: ' + r.url);
          console.log('   摘要: ' + (r.content||'').substring(0, 200));
          console.log();
        });
      } else {
        console.log('Response:', body.substring(0, 500));
      }
    } catch(e) { console.log('Error:', e.message); }
  });
});
req.on('error', e => console.log('Request error:', e.code));
req.write(data);
req.end();
"
```

**Endpoint extensions:**
- **Extract webpage content**: `POST https://api.tavily.com/extract`
- **Deep research**: `search_depth: 'advanced'`
- **Advantage**: Full-source search (Google/Bing/multiple sources), not limited to a single platform

---

## Bilibili Search (Main Alternative)

**⚠️ Must use Node.js `https.get()`, `curl` is unavailable in code sandbox (HTTP 000).**

**API Endpoints:**
- Search: `https://api.bilibili.com/x/web-interface/search/type?search_type=video&keyword=关键词&page=1`
- Video detail: `https://api.bilibili.com/x/web-interface/view?bvid=BV号`
- Comments: `https://api.bilibili.com/x/v2/reply?type=1&oid=BV号&sort=1&pn=1&ps=10`

**Required steps (fetch Cookie first, then search):**
Bilibili search API requires Cookie, otherwise returns 412 rate-limit block. **Must visit `www.bilibili.com` to get Cookie first, then use it for search requests.**

**Complete template (ready to reuse):**
```bash
node -e "
const https = require('https');
const keyword = encodeURIComponent('搜索关键词');

// Step 1: 先访问首页获取 Cookie
https.get('https://www.bilibili.com', {headers:{'User-Agent':'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'}}, r1 => {
  const cookies = r1.headers['set-cookie'];
  r1.resume();
  const cookieStr = cookies ? cookies.map(c => c.split(';')[0]).join('; ') : '';

  // Step 2: 携带 Cookie 搜索
  https.get('https://api.bilibili.com/x/web-interface/search/type?search_type=video&keyword=' + keyword + '&page=1', {
    headers: {
      'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
      'Referer': 'https://search.bilibili.com/',
      'Cookie': cookieStr
    }
  }, r2 => {
    let d=''; r2.on('data',c=>d+=c);
    r2.on('end',()=>{
      try {
        const j = JSON.parse(d);
        if (j.code === 0 && j.data?.result) {
          j.data.result.slice(0, 8).forEach(v => {
            console.log('---');
            console.log('标题:', v.title.replace(/<\/?em>/g, ''));
            console.log('UP主:', v.author);
            console.log('播放:', v.play);
            console.log('BV号:', v.bvid);
            console.log('简介:', (v.description||'').replace(/<\/?em>/g, '').substring(0, 150));
          });
        } else { console.log('API code:', j.code, j.message); }
      } catch(e) { console.log('Parse error:', e.message); }
    });
  });
});
"
```

**Response structure (JSON):**
```json
{
  "code": 0,
  "data": {
    "result": [
      {
        "title": "<em>关键词</em>相关标题",
        "bvid": "BV1xxx",
        "author": "UP主名",
        "play": 播放数,
        "video_review": 弹幕数,
        "description": "视频简介"
      }
    ]
  }
}
```

**Video detail API** (also requires Cookie):
```bash
node -e "
const https = require('https');
https.get('https://www.bilibili.com', {headers:{'User-Agent':'Mozilla/5.0'}}, r1 => {
  const ck = r1.headers['set-cookie']; r1.resume();
  const ckStr = ck ? ck.map(c => c.split(';')[0]).join('; ') : '';
  https.get('https://api.bilibili.com/x/web-interface/view?bvid=BV号', {
    headers: { 'User-Agent': 'Mozilla/5.0', 'Cookie': ckStr }
  }, r2 => { let d=''; r2.on('data',c=>d+=c); r2.on('end',()=>{ console.log(d); }); });
});
"
```
Returns `data.title`, `data.desc`, `data.stat.view/like/coin/favorite/reply`, `data.duration`, `data.pubdate`

**Comments API:**
```
GET https://api.bilibili.com/x/v2/reply?type=1&oid=BV号&sort=1&pn=1&ps=10
```
Returns `data.replies[].member.uname`, `.content.message`, `.like`

### Bilibili Common Search Keywords

| Type | Examples |
|------|------|
| Version/Update | `{游戏名} 新版本`、`{游戏名} 更新`、`{游戏名} 前瞻` |
| Guide/Tutorial | `{游戏名} 攻略`、`{游戏名} 新手`、`{游戏名} 打法` |
| Review/Evaluation | `{游戏名} 测评`、`{游戏名} 评测`、`{游戏名} 值得买吗` |
| Activity/News | `{游戏名} 活动`、`{游戏名} 公告` |
| Gacha/Characters (mobile) | `{游戏名} 卡池`、`{游戏名} 角色` |
| Physical/Board game | `{游戏名} 开箱`、`{游戏名} 规则讲解` |

### Official Account Verification (Auxiliary)

Search game name, from `result_type: "bili_user"` find official account mid via `official_verify.type === 1`.

### Unavailable Methods (❌ Do Not Try)

- **Dynamic list API** → Returns `-412` rate-limit block
- **Legacy dynamic API** → Returns empty data
- **Space page direct fetch** → Client-side rendering, no embedded data

---

## YouTube Search (⚠️ Requires Proxy)

**Prerequisite: Probe local proxy port first**

```bash
# Scan common proxy ports, output OPEN for usable ones
for port in 7890 7891 1080 10801 10809 20170 1090 8888 9090; do
    node -e "const net=require('net');const c=new net.Socket();c.setTimeout(500);c.connect($port,'127.0.0.1',()=>{console.log('OPEN');c.destroy()});c.on('error',()=>process.exit(1))" 2>/dev/null
done
```
**Record results for session reuse.**

**Search page:**
```bash
curl --proxy http://127.0.0.1:端口 -sL "https://www.youtube.com/results?search_query=关键词" -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
```
Extract `ytInitialData = {...}` from response, parse `contents.twoColumnSearchResultsRenderer.primaryContents.sectionListRenderer.contents`

**Video detail page:**
```bash
curl --proxy http://127.0.0.1:端口 -sL "https://www.youtube.com/watch?v=VIDEO_ID" -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
```
Extract `twoColumnWatchNextResults.results.results.contents` from `ytInitialData`

**Notes:**
- YouTube comments require login; no comments returned without login
- `curl` in code sandbox cannot connect directly to external networks (HTTP 000), **must go through proxy**
- Node.js `https.get()` does not use system proxy; use `curl --proxy` or explicitly specify proxy host/port

---

## Proxy-Reachable Platforms (⚠️ curl --proxy)

| Platform | Notes |
|----------|-------|
| Google Search | HTTP 200, but JS challenge; curl response limited |
| DuckDuckGo | HTTP 200, full content, directly parseable |
| Wikipedia | HTTP 200, full content, directly parseable |

## Unreachable Platforms (❌ Do Not Repeatedly Try)

| Platform | Reason |
|----------|--------|
| Reddit | 403 Forbidden (anti-crawl) |
| Trustpilot | JS verification (requires browser) |
| G2 | Captcha (requires browser) |
| Proxy tunnel `proxy.vemmons-proxy.com` | Whitelist limited to bilibili.com |
