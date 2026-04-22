# digestpapers 技能最终使用说明

## ✅ 修改完成

已按你的要求修改 digestpapers 技能:

**核心改变**:
- ❌ **不再调用 web-discovery**
- ❌ **不再搜索、下载、获取数据**
- ✅ **只读取 web-discovery 的数据**
- ✅ **只做分析、评分、总结、生成周报**

## 📋 正确使用方式

### 两步工作流

```bash
# 第一步: 使用 web-discovery 获取数据
/web-discovery "autoresearch" --source all --limit 30
# 生成: discovery-output.json

# 第二步: 使用 digestpapers 分析和生成周报
/digestpapers discovery-output.json
# 生成: digest-autoresearch-2026-04-22.html/md
```

### 完整示例

```bash
# 步骤1: 收集研究数据
/web-discovery "AI agents" --source all --limit 50

# 等待 web-discovery 完成...
# 现在有了 discovery-output.json

# 步骤2: 生成周报
/digestpapers discovery-output.json --max-results 20 --format both

# Claude 会:
# 1. 读取 discovery-output.json
# 2. 为每个条目评分
# 3. 生成摘要
# 4. 创建 HTML + Markdown 周报
```

## 🎯 digestpapers 的职责

### ✅ digestpapers 只做:

1. **读取数据**: 读取 web-discovery 生成的 discovery-output.json
2. **分析评分**: 为每个条目评分 (innovation, quality, relevance, credibility)
3. **生成摘要**: 为每个条目写 2-3 句话的摘要
4. **过滤排序**: 按分数过滤和排序
5. **生成周报**: 创建 HTML 和 Markdown 格式的周报

### ❌ digestpapers 不做:

1. ❌ 不调用 web-discovery
2. ❌ 不执行 WebSearch
3. ❌ 不执行 WebFetch
4. ❌ 不爬取网页
5. ❌ 不下载任何数据

## 📝 命令格式

### 基本用法

```bash
/digestpapers <discovery-output.json>
```

### 完整选项

```bash
/digestpapers <input-file> [选项]

参数:
  <input-file>          web-discovery 生成的 JSON 文件(必需)

选项:
  --max-results N       最多包含 N 个条目(默认:20)
  --format TYPE         输出格式: html|markdown|both(默认:both)
  --output DIR          输出目录(默认:./digests)
  --title TEXT          自定义报告标题
```

### 实际例子

```bash
# 最简单用法
/digestpapers discovery-output.json

# 只要前10个,只输出HTML
/digestpapers discovery-output.json --max-results 10 --format html

# 自定义标题和输出位置
/digestpapers discovery-output.json \
  --title "本周 AI 研究精选" \
  --output ~/weekly-reports

# 使用特定路径的文件
/digestpapers ~/data/discovery-output.json --max-results 15
```

## 🔄 完整工作流程

### 场景: 生成本周 autoresearch 周报

```bash
# 1️⃣ 收集数据 (web-discovery)
/web-discovery "autoresearch" --source all --limit 30
# 输出: discovery-output.json (30个条目)

# 2️⃣ 分析和总结 (digestpapers)
/digestpapers discovery-output.json --max-results 20
# Claude 分析所有30个条目
# 选择得分最高的20个
# 生成摘要
# 保存到 analysis-result.json

# 3️⃣ 生成报告 (自动)
# digestpapers 自动运行 digest-from-discovery.mjs
# 生成:
#   - digest-autoresearch-2026-04-22.html
#   - digest-autoresearch-2026-04-22.md

# 4️⃣ 查看结果
open digests/digest-autoresearch-2026-04-22.html
```

## 📊 数据流

```
web-discovery 技能
       ↓
  WebSearch + WebFetch
       ↓
discovery-output.json ←── digestpapers 从这里读取!
       ↓
  Claude 分析评分
       ↓
analysis-result.json
       ↓
digest-from-discovery.mjs
       ↓
HTML + Markdown 周报
```

## 💡 常见场景

### 场景1: 每周研究摘要

```bash
# 周一: 收集数据
/web-discovery "machine learning" --limit 50

# 周五: 生成周报
/digestpapers discovery-output.json --title "本周机器学习进展"
```

### 场景2: 不同视图

```bash
# 收集数据一次
/web-discovery "AI agents" --limit 50

# 生成多个不同的摘要
/digestpapers discovery-output.json --max-results 30 --title "完整版"
/digestpapers discovery-output.json --max-results 10 --title "精选版"
/digestpapers discovery-output.json --format markdown --title "Markdown版"
```

### 场景3: 不同来源

```bash
# 只看论文
/web-discovery "autoresearch" --source arxiv --limit 20
/digestpapers discovery-output.json --title "arXiv 论文精选"

# 只看代码仓库
/web-discovery "autoresearch" --source github --limit 15
/digestpapers discovery-output.json --title "GitHub 项目精选"
```

## 🚨 重要提醒

### ⚠️ 必须先运行 web-discovery

```bash
# ❌ 错误 - 没有数据文件
/digestpapers "autoresearch"
# Error: Input file not found

# ✅ 正确 - 先收集数据
/web-discovery "autoresearch" --limit 30
/digestpapers discovery-output.json
```

### ⚠️ 文件路径要正确

```bash
# 检查文件是否存在
ls discovery-output.json

# 如果文件在其他位置
/digestpapers ~/data/discovery-output.json

# 或使用相对路径
/digestpapers ./web-discovery/discovery-output.json
```

## 📁 文件说明

### 输入文件

- `discovery-output.json`: web-discovery 的输出,包含原始研究数据

### 输出文件

```
digests/
├── analysis-result.json              # Claude 分析结果
├── digest-<topic>-<date>.html        # HTML 周报
└── digest-<topic>-<date>.md          # Markdown 周报
```

### 文件示例

**discovery-output.json** (web-discovery 生成):
```json
{
  "metadata": {
    "topic": "autoresearch",
    "total_count": 30
  },
  "items": [
    {
      "id": "arxiv:2604.08224",
      "title": "Paper Title",
      "url": "https://...",
      "abstract": "..."
    }
  ]
}
```

**analysis-result.json** (digestpapers 生成):
```json
{
  "topic": "autoresearch",
  "total_scraped": 30,
  "filtered_count": 20,
  "items": [
    {
      "title": "Paper Title",
      "summary": "2-3 句摘要...",
      "scores": {
        "innovation": 0.9,
        "quality": 0.85,
        "relevance": 0.95
      }
    }
  ]
}
```

## 🔧 故障排除

### 问题1: 找不到输入文件

```bash
# 检查文件
ls discovery-output.json

# 如果不存在,先运行 web-discovery
/web-discovery "your-topic" --limit 30
```

### 问题2: 周报为空

```bash
# 检查数据文件有多少条目
cat discovery-output.json | jq '.items | length'

# 如果太少,重新收集更多数据
/web-discovery "your-topic" --limit 50
```

### 问题3: 缺少摘要

确保 Claude 完成了分析步骤:
```bash
# 查看分析结果
cat digests/analysis-result.json | jq '.items[0].summary'
```

## ✨ 总结

### 关键点

1. **两步流程**: web-discovery 收集 → digestpapers 总结
2. **职责清晰**: web-discovery 获取数据,digestpapers 只分析
3. **可重用**: 同一份数据可以生成多个不同的周报
4. **灵活**: 支持不同格式、不同数量、不同标题

### 快速参考

```bash
# 完整流程
/web-discovery "主题" --limit 30        # 收集数据
/digestpapers discovery-output.json   # 生成周报

# 自定义选项
/digestpapers <文件> \
  --max-results 15 \
  --format html \
  --title "自定义标题"
```

---

**版本**: 3.0.0  
**状态**: ✅ 修改完成  
**日期**: 2026-04-22

现在 digestpapers **只负责总结 web-discovery 的内容**,不再做任何数据获取! 🎉
