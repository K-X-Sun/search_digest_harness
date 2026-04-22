---
name: digestpapers
description: >-
  Read web-discovery data and generate weekly digest. Analyzes items, scores quality,
  generates summaries, creates HTML/Markdown reports. Does NOT fetch data - use web-discovery first.
version: 3.0.0
argument-hint: "<discovery-output.json> [--max-results N] [--format html|markdown|both]"
---

# digestpapers - Research Digest Generator

## Purpose

**Read existing web-discovery data and generate digest reports**. This skill:
1. Reads discovery-output.json from web-discovery
2. Analyzes and scores each item (innovation, quality, relevance)
3. Generates concise summaries
4. Creates beautiful HTML/Markdown reports

**Important**: This skill does NOT fetch data. Run `/web-discovery` first to collect data.

## Usage

```
/digestpapers <discovery-output.json> [options]
```

### Arguments

- `<discovery-output.json>`: Path to web-discovery output file (required)

### Options

- `--max-results <N>`: Maximum items in final report (default: 20)
- `--format <type>`: Output format - `html`, `markdown`, or `both` (default: both)
- `--output <dir>`: Output directory for reports (default: ./digests)
- `--title <text>`: Custom report title (default: auto-generated from data)

## Two-Step Workflow

```bash
# Step 1: Collect data with web-discovery (do this first)
/web-discovery "harness engineering for AI coding" --source all --limit 30
   → Generates discovery-output.json (30 items from multiple sources)

# Step 2: Digest the data with digestpapers
/digestpapers discovery-output.json --max-results 15 --format both

# Claude analyzes the data:
#   → Scores each paper/repo on innovation, quality, relevance
#   → Generates 2-3 sentence summaries
#   → Filters to top 15 items
#   → Saves to analysis-result.json
#   → Generates HTML and Markdown reports
```

### Examples

```bash
# Two-Step Workflow
# Step 1: Fetch data with web-discovery
/web-discovery "harness engineering for AI coding" --source all --limit 30

# Step 2: Generate digest
/digestpapers discovery-output.json

# Basic Usage
# Read existing web-discovery data and generate digest
/digestpapers ./discovery-output.json

# Custom Options
# Limit report to 10 items, Markdown only
/digestpapers discovery-output.json --max-results 10 --format markdown

# Using Different Data Files
# Digest arXiv-only data
/web-discovery "AI agents" --source arxiv --limit 20
/digestpapers discovery-output.json --title "arXiv AI Papers"
```

## Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `input_file` | string | Yes | - | Path to discovery-output.json from web-discovery |
| `--max-results` | integer | No | 20 | Maximum items in final report |
| `--format` | string | No | "both" | Output format: "html", "markdown", or "both" |
| `--output` | string | No | "./digests" | Output directory for reports |
| `--title` | string | No | auto | Custom report title |

> **Two-Skill Architecture**
> - **web-discovery**: Handles all data collection (WebSearch/WebFetch/Playwright)
> - **digestpapers**: Handles analysis and report generation (reads JSON files only)

## How It Works

### Prerequisites: Run web-discovery First

Before using digestpapers, you must collect data with web-discovery:

```bash
/web-discovery "harness engineering for AI coding" --source all --limit 30
```

This generates `discovery-output.json` with raw research data.

### Step 1: Claude Reads Data

Claude reads the provided `discovery-output.json` file.

### Step 2: Claude Analyzes Each Item

For each item in the data:

1. **Scores** across four dimensions (0-1 scale):
   - **Innovation**: Novel approaches, unique contributions
   - **Quality**: Methodological rigor, clarity
   - **Team Credibility**: Author reputation, GitHub stars
   - **Relevance**: Alignment with search topic

2. **Generates Summary**: 2-3 sentence digest highlighting key contributions and main points

3. **Ranks Items**: Sorts by overall score (weighted average)

4. **Saves Analysis**: Writes to `analysis-result.json`

### Step 3: Generate Reports

The skill runs `digest-from-discovery.mjs` to create:
- **HTML Report**: Beautiful responsive webpage
- **Markdown Report**: GitHub-friendly format

## Files

```
digestpapers/
├── SKILL.md                     # This file - main documentation
├── skill.json                   # Skill metadata and configuration
├── schemas/
│   └── discovery-output.schema.json  # JSON schema for input data
├── scripts/
│   └── digest-from-discovery.mjs     # Report generator (reads JSON, creates HTML/MD)
└── digests/                     # Output directory
    ├── analysis-result.json     # Claude's analysis with scores and summaries
    └── digest-*.html/md         # Final reports
```

## Workflow Example

```
# Step 1: Collect data with web-discovery (do this first)
User: /web-discovery "harness engineering for AI coding" --source all --limit 30
   → Generates discovery-output.json (30 items from multiple sources)

# Step 2: Digest the data with digestpapers
User: /digestpapers discovery-output.json --max-results 15 --format both

1. Claude reads discovery-output.json

2. Claude analyzes:
   → Scores each paper/repo on innovation, quality, relevance
   → Generates 2-3 sentence summaries
   → Filters to top 15 items
   → Saves to analysis-result.json

3. digestpapers generates reports:
   → digests/digest-harness engineering for AI coding-2026-04-22.html
   → digests/digest-harness engineering for AI coding-2026-04-22.md
```

## Output

### HTML Report
- Professional responsive design
- Organized by type (Papers/Repositories/Articles)
- Color-coded source tags (arXiv/GitHub/etc.)
- Score visualizations
- Statistical overview
- Direct links to original sources

### Markdown Report
- Clean GitHub-flavored markdown
- Same content as HTML
- Easy to share and version control

### Analysis JSON Structure
```json
{
  "generated_at": "2026-04-22T...",
  "topic": "harness engineering for AI coding",
  "total_scraped": 30,
  "filtered_count": 15,
  "items": [
    {
      "title": "Paper Title",
      "authors": "Author Name",
      "abstract": "...",
      "url": "https://...",
      "summary": "2-3 sentence summary generated by Claude",
      "source_type": "arxiv",
      "published_date": "2026-04-15",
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

### Scoring System
Items are scored across four dimensions (0-1 scale):
- **Innovation**: Novel approaches, unique contributions
- **Quality**: Methodological rigor, clarity
- **Team Credibility**: Author/institution reputation, GitHub stars
- **Relevance**: Alignment with search topic

Overall score is a weighted average used for ranking.

## Requirements

- Node.js >= 18.0.0
- Input: discovery-output.json from web-discovery skill

## Best Practices

1. **Two-Step Process**: Always run web-discovery first, then digestpapers
2. **Save Discovery Data**: Keep discovery-output.json for future re-analysis
3. **Review Analysis**: Check `analysis-result.json` before final report
4. **Version Control**: Commit JSON files to track historical digests
5. **Custom Titles**: Use meaningful titles for better organization
6. **Regular Cadence**: Collect data weekly, generate multiple digest views

## Advanced Usage

### Batch Processing

```bash
# Collect data once
/web-discovery "AI agents" --source all --limit 50

# Generate multiple digest views from same data
/digestpapers discovery-output.json --max-results 20 --title "Top 20"
/digestpapers discovery-output.json --max-results 10 --title "Top 10"
```

### Using Different Data Sources

```bash
# arXiv-only digest
/web-discovery "harness engineering for AI coding" --source arxiv --limit 30
/digestpapers discovery-output.json --title "arXiv Papers Only"

# GitHub-only digest
/web-discovery "harness engineering for AI coding" --source github --limit 20
/digestpapers discovery-output.json --title "GitHub Repositories"
```

## License

MIT
