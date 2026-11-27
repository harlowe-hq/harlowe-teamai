# Phase 1.7: Deep Material Research

> **Mode behavior**:
> - `research` + `biography`: **Mandatory**
> - `research` + other: **Recommended** (ask user)
> - `deep`: **Optional** (suggest if topic warrants)
> - `quick`: **Skip**

## Step 1.7.1: Determine if Needed

```
IF mode == "quick":
    SKIP → proceed to Phase 2
ELIF mode == "research" AND article_type == "biography":
    EXECUTE (mandatory)
ELIF mode == "research":
    ASK: "是否需要深度素材研究？（推荐）"
ELSE (mode == "deep"):
    IF topic involves complex narrative or multiple sources:
        SUGGEST: "检测到选题可能受益于深度研究，是否执行？"
    ELSE: SKIP
```

## Step 1.7.2: Collect Materials

Ask user for material URLs:

> 请提供研究素材链接（YouTube、网页、PDF 等）。每行一个链接。输入「完成」结束。

Minimum: 1 source. Recommended: 3-5 for biography.

**⏸️ WAIT for user to provide materials.**

## Step 1.7.3: Invoke Deep Research

```
调用 /deep-research

topic: {content.topic}
article_type: {content.article_type}
materials: {research.materials}
fact_check_notes: {brief.fact_check_notes}
```

The skill will:
1. Check NotebookLM MCP availability (fallback to WebSearch)
2. Create notebook and add sources
3. Execute structured queries (8 for biography, 6 for general)
4. Compile `research.md`

## Step 1.7.4: Integrate Results

1. Save report to `{article_path}/research.md`
2. Add key findings to `brief.must_include_points`
3. For biography: map findings to seven-act structure
4. Present summary to user

**⏸️ WAIT for user confirmation. Ask if strategy needs adjustment.**

## Save Point

Update `brief.yaml`:
```yaml
research:
  executed: true
  materials: [{url_list}]
  report_path: "{article_path}/research.md"
brief:
  research_findings: [{key_findings}]
artifacts:
  research_md: true
pipeline:
  current_phase: "phase_1.7"
  updated_at: "{now}"
```
