# 使用指南：web-discovery + digestpapers 生成周报

## 📋 概述

这个重构后的架构将研究论文收集和周报生成分为两个独立的技能:

1. **web-discovery**: 从多个源搜索和获取原始数据
2. **digestpapers**: 读取数据,生成摘要和周报

## 🚀 完整工作流程

### 第一步:使用 web-discovery 获取数据

```bash
cd ~/.claude/skills/web-discovery/scripts
node discovery-fetcher.mjs "autoresearch" --source all --limit 30 --output data.json
```

**参数说明:**
- `"autoresearch"`: 搜索主题
- `--source all`: 搜索所有源 (arxiv, github, pwc, blogs, conferences)
- `--limit 30`: 每个源最多30个结果
- `--output data.json`: 输出文件路径

**这一步生成:**
- `search-queries.json`: WebSearch 查询列表

### 第二步:Claude 执行 WebSearch 查询

(在对话中进行)

```
请阅读 search-queries.json 并执行所有 WebSearch 查询,
将结果保存到 search-results.json
```

Claude 会:
1. 读取查询文件
2. 为每个查询调用 WebSearch 工具
3. 保存所有搜索结果

### 第三步:生成 WebFetch 查询

```bash
node discovery-fetcher.mjs --phase fetch
```

**这一步生成:**
- `fetch-queries.json`: WebFetch 内容提取查询列表

### 第四步:Claude 执行 WebFetch 查询

(在对话中进行)

```
请阅读 fetch-queries.json 并执行所有 WebFetch 查询,
提取每篇论文和仓库的详细信息
```

Claude 会:
1. 读取 fetch 查询文件
2. 为每个 URL 调用 WebFetch 工具提取内容
3. 合并所有数据到标准化格式
4. 保存为 `discovery-output.json`

### 第五步:Claude 分析和评分

(在对话中进行)

```
请阅读 discovery-output.json,为每个条目评分:
- Innovation (创新性): 0-1
- Quality (质量): 0-1
- Relevance (相关性): 0-1
- Team Credibility (团队可信度): 0-1

并为每个条目生成 2-3 句话的摘要。
将结果保存到 analysis-result.json
```

Claude 会:
1. 评估每个条目的各项指标
2. 生成简洁的摘要
3. 按总分排序
4. 保存分析结果

### 第六步:生成周报

```bash
cd ~/.claude/skills/digestpapers/scripts
node digest-from-discovery.mjs \
  ~/analysis-result.json \
  --output ./digests \
  --format both \
  --max-items 20 \
  --title "AutoResearch Weekly Digest"
```

**参数说明:**
- 第一个参数: 分析结果文件路径
- `--output ./digests`: 输出目录
- `--format both`: 生成 HTML 和 Markdown 两种格式
- `--max-items 20`: 周报最多包含20个条目
- `--title`: 自定义标题

**这一步生成:**
- `digest-autoresearch-2026-04-22.html`: HTML 周报
- `digest-autoresearch-2026-04-22.md`: Markdown 周报

## 📂 文件说明

### web-discovery 生成的文件

```
web-discovery/scripts/
├── search-queries.json       # Phase 1: WebSearch 查询
├── search-results.json       # Phase 2: WebSearch 结果
├── fetch-queries.json        # Phase 3: WebFetch 查询
└── discovery-output.json     # Phase 4: 最终数据(标准化格式)
```

### digestpapers 生成的文件

```
digests/
├── analysis-result.json      # Claude 分析和评分结果
├── digest-topic-date.html    # HTML 周报
└── digest-topic-date.md      # Markdown 周报
```

## 📊 数据格式

### discovery-output.json (web-discovery 输出)

```json
{
  "metadata": {
    "generated_at": "2026-04-22T10:00:00Z",
    "topic": "autoresearch",
    "total_count": 50,
    "sources": {
      "arxiv": 15,
      "github": 20,
      "blogs": 10,
      "pwc": 5
    }
  },
  "items": [
    {
      "id": "arxiv:2604.08224",
      "title": "Paper Title",
      "url": "https://...",
      "source_type": "arxiv",
      "authors": ["..."],
      "abstract": "...",
      "published_at": "2026-04-15T...",
      "metadata": {
        "arxiv_id": "2604.08224",
        "pdf_url": "..."
      }
    }
  ]
}
```

### analysis-result.json (Claude 分析后)

```json
{
  "generated_at": "2026-04-22T11:00:00Z",
  "topic": "autoresearch",
  "total_scraped": 50,
  "filtered_count": 20,
  "items": [
    {
      // ... 所有 discovery-output.json 的字段
      "summary": "Claude 生成的 2-3 句摘要...",
      "scores": {
        "innovation": 0.9,
        "quality": 0.85,
        "team_credibility": 0.75,
        "relevance": 0.95,
        "overall": 0.87
      }
    }
  ]
}
```

## 💡 使用技巧

### 1. 自动化脚本

可以跳过手动分析,使用占位符脚本:

```bash
# 使用占位符分数(不推荐用于正式周报)
cd ~/.claude/skills/digestpapers/scripts
node analyze-discovery-data.mjs \
  discovery-output.json \
  --max-results 20 \
  --min-innovation 0.5 \
  --output analysis-result.json
```

### 2. 分阶段执行

```bash
# 只搜索 arXiv 论文
node discovery-fetcher.mjs "AI agents" --source arxiv --limit 10

# 只搜索 GitHub 仓库
node discovery-fetcher.mjs "AI agents" --source github --limit 15
```

### 3. 自定义过滤条件

```bash
# 高质量论文过滤
node analyze-discovery-data.mjs \
  discovery-output.json \
  --min-innovation 0.7 \
  --min-quality 0.8 \
  --min-relevance 0.6 \
  --max-results 10
```

### 4. 生成不同格式

```bash
# 只生成 HTML
node digest-from-discovery.mjs analysis-result.json --format html

# 只生成 Markdown
node digest-from-discovery.mjs analysis-result.json --format markdown

# 生成两种格式
node digest-from-discovery.mjs analysis-result.json --format both
```

## 📝 周报示例

生成的 HTML 周报包含:

✅ 响应式设计,支持移动端  
✅ 按类型分组 (论文/仓库/博客/会议)  
✅ 显示分数和标签  
✅ 包含摘要和原始摘要  
✅ 统计信息概览  
✅ 直接链接到原文  

生成的 Markdown 周报包含:

✅ GitHub 兼容的 Markdown 格式  
✅ 清晰的章节划分  
✅ 完整的元数据  
✅ 易于分享和版本控制  

## 🔧 故障排除

### 问题1: discovery-output.json 格式不对

**解决方案**: 确保 web-discovery 成功执行了所有 WebFetch 查询。检查:
```bash
cat discovery-output.json | jq '.items | length'
```

### 问题2: 缺少摘要或分数

**解决方案**: 确保 Claude 在对话中完成了分析步骤,或者运行:
```bash
node analyze-discovery-data.mjs discovery-output.json
```

### 问题3: 周报中条目太少

**解决方案**: 降低过滤阈值或增加 web-discovery 的 limit 参数:
```bash
node discovery-fetcher.mjs "topic" --limit 50
```

## 🎯 最佳实践

1. **定期更新**: 每周运行一次完整流程
2. **版本控制**: 将生成的 JSON 文件加入 git
3. **备份周报**: 保存历史周报用于追踪趋势
4. **调整阈值**: 根据实际需求调整质量阈值
5. **人工审核**: Claude 分析后,人工审查重要条目

## 📈 高级用法

### 合并多次搜索

```bash
# 搜索不同主题
node discovery-fetcher.mjs "autoresearch" --limit 20 --output data1.json
node discovery-fetcher.mjs "multi-agent systems" --limit 20 --output data2.json

# 手动合并 JSON 文件
# 然后统一分析
```

### 自定义周报模板

修改 `digest-from-discovery.mjs` 中的 HTML/Markdown 生成函数来自定义周报样式。

### 集成到 CI/CD

```yaml
# .github/workflows/weekly-digest.yml
name: Weekly Research Digest
on:
  schedule:
    - cron: '0 0 * * 1'  # 每周一运行
jobs:
  generate-digest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Generate digest
        run: |
          node web-discovery/scripts/discovery-fetcher.mjs "AI research"
          # ... 其他步骤
```

## 📚 相关文档

- `REFACTORING-SUMMARY.md`: 重构总结
- `TEST-RESULTS.md`: 测试结果
- `INTEGRATION.md`: 详细集成指南
- `discovery-output.schema.json`: 数据格式定义

---

**最后更新**: 2026-04-22  
**版本**: 3.0.0
