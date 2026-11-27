---
name: article-pipeline
description: |
  Complete article writing pipeline v2.1 with pre-writing content diagnosis,
  material richness gate, hook optimization, enhanced review loop (6D + writing
  hygiene + expression efficiency), progressive save, resume support, strategic
  planning, RLHF self-evolution writing, cover title optimization, and
  multi-platform publishing (WeChat, Xiaohongshu, X, LinkedIn, Substack, Weibo).
  Triggers: /article-pipeline, /文章流水线
---

# Article Pipeline v2.1

Complete article writing pipeline: Diagnose → Think → Write → Hook → Review → Illustrate → Publish.

Each phase saves progress to `brief.yaml` — you can pause and resume at any point.

## Trigger Phrases

- `/article-pipeline`
- `/文章流水线`
- "start article pipeline"

## Display Language (Bilingual Support)

The pipeline supports **Chinese (中文)** and **English** display.
At startup, ask the user to choose a display language. Default is **Chinese**.
Store the choice in `brief.yaml` as `pipeline.display_language: "zh"` or `"en"`.

**CRITICAL RULE**: Once the display language is set, ALL user-facing output for the
entire pipeline — progress panels, phase titles, recommendations, questions, options,
closing report, error messages — MUST be rendered in the selected language.
Use `templates/i18n.md` as the reference for key terms, phase names, and common prompts.

This only affects the **display language** of the pipeline UI. The **article content
language** (Chinese or English) is determined by the brand/topic, not the display language.

When resuming from `brief.yaml`, read `pipeline.display_language` and continue in that language.

## Interaction Format

**Every user interaction MUST follow this structure** (see `templates/ask-format.md`):
1. **Re-ground**: Current phase + what just happened (1-2 sentences)
2. **Simplify**: Plain language explanation of the next decision
3. **Recommend**: `RECOMMENDATION: Choose [X] because [reason]`
4. **Options**: Lettered A/B/C

## Phase Overview

```
Phase 0   → Topic Selection (skip if user provides topic)
Phase 1   → Strategic Planning (brand, mode, 4D Arsenal, brief)
Phase 1.5 → Title Optimization (/find-topic)
Phase 1.6 → Fact Check (/fact-check) — mode-dependent
Phase 1.7 → Deep Research (/deep-research) — mode-dependent
Phase 1.8 → Content Diagnosis (material gate, form matching, cognitive gap)
Phase 2   → Content Creation + Review Loop (write → eval 6D+2 → revise)
Phase 2.5 → Opening/Hook Optimization (diagnose → generate 10-15 hooks)
Phase 3   → Finalization (RLHF, humanizer, save index.md)
Phase 4   → Image Generation (cover, illustrations, infographics)
Phase 5   → Multi-Platform Versions + Translation
Phase 5.5 → Cover Title Optimization (/cover-title)
Phase 6   → Publishing + Telemetry + Closing
```

## Prerequisites

| Skill | Purpose | Required |
|-------|---------|----------|
| `chinese-viral-writer` | Chinese viral article writing (RLHF) | **Yes** |
| `content-eval` | Content quality evaluation (6D scoring) | **Yes** |
| `find-topic` | Topic analysis & title optimization | **Yes** |
| `humanizer-zh` | AI tone removal (Chinese + English) | **Yes** |
| `cover-title` | Cover text + content title optimization | Recommended |
| `baoyu-cover-image` | Cover image generation (5 dimensions) | Recommended |
| `baoyu-article-illustrator` | Context-aware article illustrations | Optional |
| `baoyu-infographic` | Data/framework infographics | Optional |
| `baoyu-compress-image` | Image compression before publishing | Optional |
| `baoyu-translate` | Article translation (3 modes) | Optional |
| `wechat-article-formatter-skill` | WeChat HTML formatting | For WeChat |
| `wechat-article-publisher` | WeChat publishing | For WeChat |
| `xiaohongshu-images` | Xiaohongshu image generation | For XHS |
| `xiaohongshu-publisher` | Xiaohongshu auto-draft (CDP) | For XHS |
| `x-article-publisher` | X (Twitter) publishing | For X |
| `linkedin-article-publisher` | LinkedIn publishing | For LinkedIn |
| `substack-publisher` | Substack publishing | For Substack |
| `baoyu-post-to-weibo` | Weibo publishing (CDP) | For Weibo |
| `ai-seo` | SEO/GEO optimization | Optional |
| `topic-curator` | Intelligent topic recommendation | Optional |
| `deep-research` | Deep material research (NotebookLM) | Optional |
| `fact-check` | Pre-writing fact verification | Optional |

Skills marked Optional degrade gracefully — the pipeline skips their phase with a warning if not installed.

---

## Startup: Initialize or Resume

**Step 0: Language Selection**

If resuming (brief.yaml exists), read `pipeline.display_language` from it and skip this step.

Otherwise, ask the user to choose a display language:

> 🌐 Choose display language / 选择界面语言：
>
> A) 中文（默认）
> B) English

Default: Chinese (`zh`). Store as `pipeline.display_language` in brief.yaml.
From this point on, all output follows the selected language.

**Step 1: Parse user input**

Determine:
- Did the user provide a **topic**? (e.g., "写一篇关于AI品牌的文章")
- Did the user provide a **path** to an existing article folder?
- Did the user specify **mode** (`--mode quick/deep/research`)?
- Did the user specify **brand** (e.g., "人设：{brand-cn}")?
- Did the user specify **platforms** (e.g., "平台：微信+小红书")?
- Did the user specify **language** (`--lang en` or `--lang zh`)?

**Step 2: Check for resume**

```
IF user provided a path to an existing article folder:
    IF brief.yaml exists in that folder:
        Read brief.yaml
        Display Progress Panel (read templates/progress-panel.md for format)
        Show current status and which phases are completed

        Ask user:
        > Detected an existing pipeline at {path}.
        > Status: {pipeline.status} | Last phase: {pipeline.current_phase}
        >
        > RECOMMENDATION: Continue from where you left off.
        >
        > A) Continue from Phase {next_phase}
        > B) Restart from scratch (keeps existing files)
        > C) Show full brief.yaml details

        IF A: Set state from brief.yaml, jump to next incomplete phase
        IF B: Reset brief.yaml, proceed to Phase 0/1
        IF C: Display brief.yaml, then ask A/B again
    ELSE:
        # Existing folder without brief.yaml — reconstruct state
        Scan folder for existing artifacts:
        - index.md exists → phase_3+ done
        - wechat.md exists → phase_5 done
        - prompts.json exists → phase_4 done
        Create brief.yaml from detected state
        Offer to continue from detected checkpoint
ELSE:
    # Fresh start
    Proceed to Phase 0 (if no topic) or Phase 1 (if topic provided)
```

**Step 3: Check required skills**

Verify these exist (check for SKILL.md in the skill directory):
- `chinese-viral-writer`
- `content-eval`
- `find-topic`
- `humanizer-zh`

If any missing: warn user and suggest running `bash scripts/install.sh`.

---

## Phase Execution

For each phase, read and follow the instructions in the corresponding phase file:

| Phase | Instruction File |
|-------|-----------------|
| Phase 0 | `phases/phase-0-topic.md` |
| Phase 1 | `phases/phase-1-strategy.md` |
| Phase 1.5 | `phases/phase-1.5-title.md` |
| Phase 1.6 | `phases/phase-1.6-factcheck.md` |
| Phase 1.7 | `phases/phase-1.7-research.md` |
| Phase 1.8 | `phases/phase-1.8-content-diagnosis.md` |
| Phase 2 | `phases/phase-2-creation.md` |
| Phase 2.5 | `phases/phase-2.5-hook.md` |
| Phase 3 | `phases/phase-3-finalize.md` |
| Phase 4 | `phases/phase-4-images.md` |
| Phase 5 | `phases/phase-5-platforms.md` |
| Phase 5.5 | `phases/phase-5.5-cover.md` |
| Phase 6 | `phases/phase-6-publish.md` |

**At every phase transition**:
1. Display the Progress Panel (format in `templates/progress-panel.md`)
2. Offer navigation: A) Continue / B) Skip to... / C) Pause
3. If Pause: update `brief.yaml` with `status: "paused"`, print resume command

**If user chooses Pause**:
```
Update brief.yaml:
  pipeline.status: "paused"
  pipeline.current_phase: "{last_completed_phase}"
  pipeline.updated_at: "{now}"

Print:
  "Pipeline paused. To resume:"
  "  /article-pipeline {article_path}"
```

---

## Mode Selection

Three modes, auto-detected from topic or manually specified:

| Mode | Use Case | Phases Affected |
|------|----------|----------------|
| `quick` | Daily thoughts, reflections | Skip 1.6, 1.7. Simplified brief. |
| `deep` | Default. Most content. | Full pipeline. 1.6 recommended if triggers found. |
| `research` | Tech, controversy, biography, data-heavy | 1.6 mandatory. 1.7 mandatory for biography, recommended for others. |

Auto-detection keywords:

| Keywords | Mode |
|----------|------|
| AI, Web3, OpenAI, 马斯克, 新发布, 最新 | `research` |
| 传记, 人物, 生平, 创始人, 人名+故事/人生/背后 | `research` + biography type |
| 感悟, 复盘, 日常, 随想, 碎碎念 | `quick` |
| Other | `deep` |

User override: `--mode research` or "深度研究一下..."

---

## Output File Structure

```
{output_root}/{account_folder}/articles/{YYYY-MM-DD}-{slug}/
├── brief.yaml                       # Pipeline state (resume, telemetry)
├── index.md                         # Final article (source of truth)
├── diagnosis.md                     # Pre-writing content diagnosis (Phase 1.8)
├── research.md                      # Deep research report (Phase 1.7)
├── fact-check.md                    # Fact check report (Phase 1.6)
├── draft-v1.md                      # First draft
├── draft-v2.md                      # Revised draft
├── eval-v1.md                       # First eval report
├── eval-v2.md                       # Second eval report
├── cover-titles.yaml                # Cover text + content titles per platform
├── metrics.yaml                     # Post-publish platform performance
├── prompts.json                     # Image generation prompts
├── promotion.md                     # Share copy
├── _attachments/                    # Images
│   ├── cover-wechat.png
│   ├── cover-x.png
│   ├── cover-linkedin.png
│   ├── cover-xhs.png
│   ├── section-*.png
│   └── xhs-*.png
├── wechat.md
├── x-cn.md
├── x-en.md
├── linkedin.md
├── xhs-long.md
├── xhs-short.txt
└── xhs-preview.html
```

Account-level telemetry:
```
{output_root}/{account_folder}/pipeline-analytics.jsonl
```

---

## Configuration

| Setting | Default | Override |
|---------|---------|---------|
| Review score threshold | 9.0 | "审稿通过分数设为 8.5" |
| Maximum revisions | 3 | "最多修改 5 次" |
| Output root | From `~/.writing-workflow/config.yaml` | `--output {path}` |

---

## Usage Examples

### Quick start (with topic)
```
/article-pipeline
主题：AI 时代的个人品牌建设
```

### With brand and platforms
```
/article-pipeline
主题：远程工作三年的感悟
人设：{brand-cn}
平台：微信 + 小红书
```

### Resume interrupted pipeline
```
/article-pipeline ~/obsidian/my-account/articles/2026-03-21-ai-brand/
```

### Content rewrite
```
/article-pipeline
借鉴下面这篇文章重写：
[paste original article]
```
