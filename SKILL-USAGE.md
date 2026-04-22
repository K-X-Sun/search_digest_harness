# digestpapers 技能使用指南

## 🎯 技能概述

`digestpapers` 是一个 Claude Code 技能,用于:
1. 通过 `web-discovery` 获取研究论文和仓库数据
2. 分析和评分每个条目
3. 生成周报(HTML + Markdown)

## ✅ 已完成的修改

### 核心文件

1. **skill.md** - 完整的技能定义文档
   - 位置: `~/.claude/skills/digestpapers/skill.md`
   - 包含: 用法、参数、工作流程、评分标准

2. **digest-from-discovery.mjs** - 报告生成脚本
   - 位置: `~/.claude/skills/digestpapers/scripts/digest-from-discovery.mjs`
   - 功能: 读取分析数据,生成 HTML/Markdown 周报

3. **run.sh** - 技能执行脚本(可选)
   - 位置: `~/.claude/skills/digestpapers/run.sh`
   - 功能: 辅助脚本,显示执行步骤

## 📝 在 Claude Code 中使用

### 基本用法

在 Claude Code 中输入:

```
/digestpapers "autoresearch"
```

Claude 会执行以下步骤:

#### 第一步:调用 web-discovery

```
/web-discovery "autoresearch" --source all --limit 30
```

这会生成 `discovery-output.json`,包含从多个源获取的30个条目。

#### 第二步:分析数据

Claude 会:
1. 读取 `discovery-output.json`
2. 为每个条目评分(innovation, quality, relevance, team_credibility)
3. 生成 2-3 句话的摘要
4. 按总分排序
5. 保存到 `analysis-result.json`

**分析提示词示例**:

```
请分析 discovery-output.json 中的每个条目:

评分标准(0-1):
1. Innovation (创新性): 
   - 新颖的方法或架构
   - 独特的贡献
   - 解决新问题

2. Quality (质量):
   - 方法论的严谨性
   - 清晰度
   - 评估的全面性

3. Team Credibility (团队可信度):
   - 作者/机构声誉
   - GitHub stars (仓库)

4. Relevance (相关性):
   - 与 "autoresearch" 主题的相关程度

为每个条目生成 2-3 句摘要,突出:
- 主要贡献
- 关键创新点
- 重要性

保存前20个最高分条目到 analysis-result.json
```

#### 第三步:生成报告

```bash
node scripts/digest-from-discovery.mjs \
  ./digests/analysis-result.json \
  --output ./digests \
  --format both \
  --max-items 20
```

生成:
- `digest-autoresearch-2026-04-22.html`
- `digest-autoresearch-2026-04-22.md`

## 🎨 高级用法

### 自定义选项

```
/digestpapers "machine learning agents" \
  --max-results 15 \
  --format html \
  --source arxiv \
  --limit 50
```

**参数说明**:
- `--max-results 15`: 周报最多15个条目
- `--format html`: 只生成 HTML 格式
- `--source arxiv`: 只搜索 arXiv 论文
- `--limit 50`: 获取50个原始条目

### 只生成特定格式

```
# 只生成 Markdown
/digestpapers "AI agents" --format markdown

# 只生成 HTML
/digestpapers "multiagent systems" --format html

# 生成两种格式(默认)
/digestpapers "LLM research" --format both
```

### 自定义标题和输出目录

```
/digestpapers "autoresearch" \
  --title "本周 AutoResearch 精选" \
  --output ~/weekly-reports
```

## 📋 完整工作流程示例

### 场景: 生成本周 AI Agents 研究摘要

**第一步: 调用技能**

在 Claude Code 中:
```
/digestpapers "AI agents" --max-results 15 --format both
```

**第二步: Claude 自动执行**

1. 调用 web-discovery:
   ```
   /web-discovery "AI agents" --source all --limit 30
   ```

2. 等待 WebSearch 和 WebFetch 完成

3. 分析数据:
   - 读取 30 个条目
   - 评分和生成摘要
   - 选出 top 15

4. 生成报告:
   - HTML: `digest-ai-agents-2026-04-22.html`
   - Markdown: `digest-ai-agents-2026-04-22.md`

**第三步: 查看结果**

```bash
# 在浏览器中打开 HTML
open digests/digest-ai-agents-2026-04-22.html

# 查看 Markdown
cat digests/digest-ai-agents-2026-04-22.md
```

## 📊 输出格式示例

### HTML 报告特性

- ✅ **响应式设计**: 支持手机/平板/电脑
- ✅ **按类型分组**: 论文 / 仓库 / 博客 分开显示
- ✅ **彩色标签**: 区分不同数据源
- ✅ **分数可视化**: Innovation, Quality, Relevance
- ✅ **统计概览**: 总数、来源统计
- ✅ **直接链接**: 一键跳转到原文

### Markdown 报告特性

- ✅ **GitHub 格式**: 标准 Markdown
- ✅ **清晰结构**: 分级标题
- ✅ **完整元数据**: 作者、日期、分数
- ✅ **易于分享**: 复制粘贴友好
- ✅ **版本控制**: 适合 git 管理

## 🔍 评分标准详解

### Innovation Score (创新性)

| 分数 | 标准 |
|------|------|
| 0.8-1.0 | 全新方法、突破性进展、首次解决问题 |
| 0.5-0.7 | 渐进式改进、组合现有技术、新应用领域 |
| 0.0-0.4 | 常规方法、小改进、复现研究 |

### Quality Score (质量)

| 分数 | 标准 |
|------|------|
| 0.8-1.0 | 严谨方法论、清晰解释、全面评估、完整文档 |
| 0.5-0.7 | 充分方法论、部分评估、基本文档 |
| 0.0-0.4 | 弱方法论、有限评估、文档不足 |

### Team Credibility (团队可信度)

**论文**:
- 顶级机构: 0.8-1.0
- 知名研究者: 0.6-0.7
- 未知作者: 0.4-0.5

**仓库**:
- 10k+ stars: 0.9-1.0
- 5k-10k stars: 0.7-0.8
- 1k-5k stars: 0.5-0.6
- <1k stars: 0.3-0.4

### Relevance Score (相关性)

| 分数 | 标准 |
|------|------|
| 0.8-1.0 | 直接相关、核心贡献匹配、关键词完美对齐 |
| 0.5-0.7 | 相关领域、部分匹配、邻近领域 |
| 0.0-0.4 | 间接相关、仅关键词匹配、不同焦点 |

## 🛠️ 实现细节

### digestpapers 技能做了什么

1. **解析参数**
   ```javascript
   topic = "autoresearch"
   maxResults = 20
   format = "both"
   source = "all"
   limit = 30
   ```

2. **调用 web-discovery**
   ```
   /web-discovery "autoresearch" --source all --limit 30
   ```

3. **等待数据获取**
   - WebSearch: 搜索多个源
   - WebFetch: 提取详细内容
   - 输出: discovery-output.json

4. **Claude 分析**
   - 读取 JSON
   - 评分每个条目
   - 生成摘要
   - 过滤和排序
   - 保存: analysis-result.json

5. **生成报告**
   ```bash
   node digest-from-discovery.mjs \
     analysis-result.json \
     --format both \
     --max-items 20
   ```

6. **返回结果**
   ```
   ✅ Generated weekly digest for "autoresearch"
   📊 Analyzed 30 items, selected 20
   📄 Reports saved to ./digests/
      - digest-autoresearch-2026-04-22.html
      - digest-autoresearch-2026-04-22.md
   ```

## 📂 文件结构

```
~/.claude/skills/digestpapers/
├── skill.md                      ← 技能定义(已更新)
├── run.sh                        ← 执行脚本(可选)
├── scripts/
│   ├── digest-from-discovery.mjs ← 报告生成器
│   └── analyze-discovery-data.mjs ← 占位符分析器(可选)
└── schemas/
    └── discovery-output.schema.json ← 数据格式

项目目录/digests/
├── discovery-output.json         ← web-discovery 输出
├── analysis-result.json          ← Claude 分析结果
├── digest-topic-date.html        ← HTML 周报
└── digest-topic-date.md          ← Markdown 周报
```

## 🐛 故障排除

### 问题1: 技能无法识别

**检查**: 技能是否正确安装
```bash
ls ~/.claude/skills/digestpapers/skill.md
```

**解决**: 确保 skill.md 存在且格式正确

### 问题2: web-discovery 未找到

**检查**: web-discovery 技能是否安装
```bash
ls ~/.claude/skills/web-discovery/
```

**解决**: 确保两个技能都已安装

### 问题3: 报告为空

**检查**: analysis-result.json 是否有数据
```bash
cat digests/analysis-result.json | jq '.filtered_count'
```

**解决**: 确保 Claude 完成了分析步骤

### 问题4: 缺少摘要

**检查**: 条目是否有 summary 字段
```bash
cat digests/analysis-result.json | jq '.items[0].summary'
```

**解决**: 重新运行 Claude 分析步骤

## 💡 最佳实践

1. **定期执行**: 每周运行一次
2. **保存历史**: 使用 git 管理生成的 JSON 文件
3. **自定义标题**: 使用有意义的标题
4. **调整参数**: 根据需求调整 limit 和 max-results
5. **人工审核**: 生成后人工查看重要条目

## 🚀 下一步

1. 尝试运行: `/digestpapers "你的主题"`
2. 查看生成的 HTML 周报
3. 调整参数以获得最佳结果
4. 设置定期任务自动生成

## 📚 相关文档

- `skill.md`: 完整的技能定义
- `USAGE-GUIDE.md`: 命令行使用指南
- `INTEGRATION.md`: 与 web-discovery 集成
- `FINAL-SUMMARY.md`: 修改总结

---

**版本**: 3.0.0  
**状态**: ✅ 可用  
**最后更新**: 2026-04-22
