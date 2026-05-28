---
name: officecli
description: Create, read, edit, and analyze Office documents (.docx, .xlsx, .pptx) using OfficeCLI CLI. Triggers when user mentions Excel/Word/PPT operations: creating or editing spreadsheets, documents, presentations, charts, pivot tables, formulas, data analysis, 表格, 文档, 幻灯片, 图表, 数据透视表, 报表生成, CSV导入, or any Office file manipulation.
---

# OfficeCLI

AI-friendly CLI for .docx, .xlsx, .pptx. Single binary, no Office installation needed.

## Pre-flight (REQUIRED on Windows Git Bash)

**Every `officecli` command MUST include these two exports first**, otherwise PATH won't resolve and internal paths (`/Sheet1/A1`) will be mangled by MSYS2:

```bash
export PATH="$PATH:/c/Users/<YOUR_USERNAME>/AppData/Local/OfficeCLI"
export MSYS2_ARG_CONV_EXCL="*"
```

Chain with `&&` for multi-step operations. Example:
```bash
export PATH="$PATH:/c/Users/SPCUS0027/AppData/Local/OfficeCLI" && export MSYS2_ARG_CONV_EXCL="*" && officecli create demo.xlsx && officecli set demo.xlsx "/Sheet1/A1" --prop value="Hello"
```

Use `OFFICECLI_NO_AUTO_RESIDENT=1` prefix for single-shot commands to avoid file-lock conflicts:
```bash
export PATH="$PATH:/c/Users/SPCUS0027/AppData/Local/OfficeCLI" && export MSYS2_ARG_CONV_EXCL="*" && OFFICECLI_NO_AUTO_RESIDENT=1 officecli get demo.xlsx "/Sheet1/A1" --json
```

Verify: `export PATH="$PATH:/c/Users/SPCUS0027/AppData/Local/OfficeCLI" && officecli --version`

## When to Activate

Activate when the user wants to:
- **创建** Excel/Word/PPT 文件
- **读取/查看** Office 文件内容
- **编辑/修改** 单元格、文本、样式、公式
- **生成图表**、数据透视表、条件格式
- **导入 CSV/TSV** 数据到 Excel
- **批量处理** 文档（模板合并、批量替换）
- **验证/检查** 文档问题
- **导出为 HTML/PNG** 预览

**Chinese triggers**: 表格、文档、幻灯片、图表、数据透视表、报表、导出Excel、生成PPT、Word文档、csv导入、公式计算、批量处理、模板填充

## Core Principle: L1 → L2 → L3

Always prefer higher layers. Add `--json` for structured output.

| Layer | Purpose | Commands |
|-------|---------|----------|
| L1: Read | Semantic views | `view`, `get`, `query`, `validate` |
| L2: DOM | Element operations | `set`, `add`, `remove`, `move`, `swap` |
| L3: Raw XML | Universal fallback | `raw`, `raw-set` |

## Quick Start

### Excel

```bash
officecli create data.xlsx
officecli set data.xlsx /Sheet1/A1 --prop value="Name" --prop bold=true
officecli set data.xlsx /Sheet1/B1 --prop value="Score" --prop bold=true
officecli set data.xlsx /Sheet1/A2 --prop value="Alice"
officecli set data.xlsx /Sheet1/B2 --prop value=95 --prop type=number
officecli set data.xlsx /Sheet1/B3 --prop value="=AVERAGE(B2)" --prop type=formula

# CSV 导入
officecli add data.xlsx / --type sheet --prop name="Imported" --prop csv=input.csv

# 查看内容
officecli view data.xlsx text --cols A,B,C --max-lines 50
```

### Word

```bash
officecli create report.docx
officecli add report.docx /body --type paragraph --prop text="标题" --prop style=Heading1
officecli add report.docx /body --type paragraph --prop text="正文内容..."
officecli set report.docx /body/p[1]/r[1] --prop bold=true --prop font.size=16pt
```

### PowerPoint

```bash
officecli create slides.pptx
officecli add slides.pptx / --type slide --prop title="封面标题"
officecli add slides.pptx '/slide[1]' --type shape --prop text="副标题" --prop x=2cm --prop y=5cm
```

## Excel 常用操作

### 单元格操作

```bash
# 设置值
officecli set data.xlsx '/Sheet1/A1' --prop value="Hello" --prop bold=true --prop color=FF0000

# 公式（自动求值）
officecli set data.xlsx '/Sheet1/C2' --prop value="=SUM(A2:B2)" --prop type=formula

# 合并单元格
officecli set data.xlsx '/Sheet1/A1:B2' --prop merge=true

# 读取
officecli get data.xlsx '/Sheet1/A1' --json
```

### 工作表

```bash
officecli add data.xlsx / --type sheet --prop name="Q2 Report"
officecli set data.xlsx '/Q2 Report' --prop state=hidden
```

### 数据透视表

```bash
officecli add data.xlsx /Sheet1 --type pivottable \
  --prop source="Data!A1:E100" --prop rows=Region,Category \
  --prop values="Sales:sum" --prop cols=Year
```

### 排序

```bash
officecli set data.xlsx /Sheet1 --prop sort="C desc" --prop sortHeader=true
```

### 条件格式 & 图表

```bash
officecli add data.xlsx /Sheet1 --type chart --prop type=bar --prop source="A1:B10"
```

### 数据验证

```bash
officecli add data.xlsx '/Sheet1/A1' --type validation --prop type=list --prop formula1="Yes,No"
```

## 查找替换

```bash
# 全文查找替换
officecli set data.xlsx / --prop find=old --prop replace=new

# 正则替换
officecli set report.docx / --prop 'find=\d{3}-\d{4}' --prop regex=true --prop replace=REDACTED
```

## 模板合并

```bash
# 用 JSON 数据填充模板中的 {{key}} 占位符
officecli merge template.xlsx output.xlsx '{"name":"Alice","total":5000}'
officecli merge template.xlsx output.xlsx data.json
```

## 预览

```bash
# 实时预览（浏览器自动刷新）
officecli watch data.xlsx

# 导出 HTML
officecli view data.xlsx html -o preview.html
```

## 批量操作

```bash
echo '[
  {"command":"set","path":"/Sheet1/A1","props":{"value":"Name","bold":"true"}},
  {"command":"set","path":"/Sheet1/B1","props":{"value":"Score","bold":"true"}}
]' | officecli batch data.xlsx --json
```

## 文档检查

```bash
officecli validate data.xlsx
officecli view data.xlsx issues --json
```

## Help System

**不确定属性名时，先用 help 查，不要猜：**

```bash
officecli help                    # 全部命令
officecli help xlsx               # Excel 所有元素
officecli help xlsx cell          # 单元格属性
officecli help xlsx set cell      # 可设置的属性
```

## Notes

- 路径 **1-based**: `'/Sheet1/A1'`, `'/body/p[3]'`, `'/slide[1]'`
- 所有命令支持 `--json` 获取结构化输出
- Shell 中路径带 `[]` 必须加引号: `'/slide[1]'`
- 文件被 Office/WPS 打开时无法修改，先关闭
- 公式自动求值，无需打开 Excel 刷新