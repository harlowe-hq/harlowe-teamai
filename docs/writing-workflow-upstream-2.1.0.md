# Writing Workflow v2.1

An open-source content creation pipeline for AI coding agents. One command to go from topic to published article across 7 platforms — with pre-writing content diagnosis, material richness gate, opening/hook optimization, enhanced review loop, cover title optimization, and 33 bundled skills.

Works with **Claude Code**, **Codex CLI**, **Gemini CLI**, and any agent that supports the SKILL.md standard.

```
/article-pipeline
主题：AI 时代的个人品牌建设
```

That's it. The pipeline handles everything else.

---

## What it does

```
Topic → Strategy → Title → Research → Diagnose → Write → Hook →
Review → Finalize → Images → Platform Versions → Cover Titles →
Publish → Analytics
```

| Phase | What happens | Output |
|-------|-------------|--------|
| **0. Topic Selection** | AI recommends topics from your vault + trends | Topic confirmed |
| **1. Strategy** | 4D Arsenal (philosophy/psychology/communication/sociology) | `brief.yaml` |
| **1.5 Title** | Multi-framework title optimization with psychological hooks | Title confirmed |
| **1.6 Fact Check** | Pre-writing verification (research mode) | `fact-check.md` |
| **1.7 Research** | Deep material extraction via NotebookLM | `research.md` |
| **1.8 Content Diagnosis** | Material richness gate (5D), content form matching, topic scope, cognitive gap analysis | `diagnosis.md` |
| **2. Write + Review** | Draft → eval (6D + writing hygiene + expression efficiency) → revise loop | `draft-v1.md`, `eval-v1.md`, ... |
| **2.5 Hook Optimization** | 6D opening diagnosis → 3 methods × 10-15 hook alternatives → Top 3 | Opening optimized |
| **3. Finalize** | RLHF feedback + AI tone removal | `index.md` |
| **4. Images** | Cover images + illustrations + infographics + compression | `_attachments/` |
| **5. Platforms** | Multi-platform versions + professional translation | `wechat.md`, `x-en.md`, `linkedin.md`, ... |
| **5.5 Cover Titles** | Separate cover text (emotion) + content title (keywords) per platform | `cover-titles.yaml` |
| **6. Publish** | WeChat, Xiaohongshu, X, LinkedIn, Substack, Weibo | Drafts published |

Every phase saves progress to `brief.yaml`. Pause anytime, resume later.

---

## Install (30 seconds)

### Step 1: Clone

```bash
git clone https://github.com/iamzifei/writing-workflow.git ~/Dev/writing-workflow
cd ~/Dev/writing-workflow
```

### Step 2: Install

```bash
bash scripts/install.sh
```

This will:
1. Detect your agent (Claude Code / Codex / Gemini)
2. Ask where you want articles saved (any path works, including Windows)
3. Install 33 skill dependencies (tries `git clone`, falls back to bundled packages)
4. Cross-link skills to all detected agents

That's it. Run `/article-pipeline` in your agent.

### Manual install (if you prefer)

<details>
<summary>Click to expand manual installation steps</summary>

```bash
# Core skills (required)
cd ~/.claude/skills
git clone https://github.com/iamzifei/find-topic-skill.git find-topic
git clone https://github.com/iamzifei/chinese-viral-writer.git chinese-viral-writer
git clone https://github.com/iamzifei/chinese-viral-editor.git content-eval
git clone https://github.com/iamzifei/humanizer-zh.git humanizer-zh

# Publishing skills (install what you need)
git clone https://github.com/iamzifei/wechat-article-formatter-skill.git wechat-article-formatter-skill
git clone https://github.com/iamzifei/wechat-article-publisher-skill.git wechat-article-publisher
git clone https://github.com/wshuyi/x-article-publisher-skill.git x-article-publisher
git clone https://github.com/iamzifei/linkedin-article-publisher-skill.git linkedin-article-publisher
git clone https://github.com/iamzifei/substack-publisher-skill.git substack-publisher
git clone https://github.com/iamzifei/xiaohongshu-images-skill.git xiaohongshu-images

# Baoyu skills (image generation, translation, publishing)
git clone https://github.com/JimLiu/baoyu-skills.git /tmp/baoyu-skills
cp -r /tmp/baoyu-skills/skills/baoyu-* ~/.claude/skills/
rm -rf /tmp/baoyu-skills
```

For Codex or Gemini, symlink from Claude's skills directory:
```bash
ln -sf ~/.claude/skills/* ~/.codex/skills/   # Codex
ln -sf ~/.claude/skills/* ~/.gemini/skills/  # Gemini
```
</details>

---

## Usage

### Basic: topic → article → publish

```
/article-pipeline
主题：程序员如何打造副业
```

The pipeline walks you through each phase with guided prompts. At every step:
- **Re-ground**: tells you what just happened
- **Recommend**: suggests the best option
- **Options**: A/B/C choices — just pick a letter

### With brand and platforms

```
/article-pipeline
主题：远程工作三年的感悟
人设：my-brand
平台：微信 + 小红书
```

### Resume an interrupted pipeline

```
/article-pipeline ~/Documents/articles/my-account/articles/2026-03-21-ai-brand/
```

The pipeline reads `brief.yaml`, shows your progress, and continues from where you left off.

### Rewrite from source material

```
/article-pipeline
借鉴下面这篇文章重写：
[paste article or URL]
```

### Quick mode (skip research, simplified brief)

```
/article-pipeline --mode quick
主题：今天的一个感悟
```

### Research mode (forced fact-check + deep research)

```
/article-pipeline --mode research
主题：Linus Torvalds 的开源哲学
```

---

## See it work

```
You:    /article-pipeline
        主题：AI 时代，普通人如何找到自己的定位

Agent:  ═══════════════════════════════════════════════
        📝 Article Pipeline — Phase 1
        ═══════════════════════════════════════════════
        Topic: AI 时代，普通人如何找到自己的定位
        Brand: default | Mode: deep

        Choose a brand persona for this article.

        RECOMMENDATION: Skip if this is your first article.
        You can always create custom brands later.

        A) Skip — use default style
        B) Choose from installed brands
        C) Create new brand from template

You:    A

Agent:  [Generates 4D Arsenal strategy — philosophy/psychology/communication/sociology]
        [Asks you to confirm or adjust the strategy]

You:    Confirmed

Agent:  ═══════════════════════════════════════════════
        📝 Article Pipeline — Phase 1.5
        ═══════════════════════════════════════════════
        [✅] Phase 1  Strategy — Brief confirmed
        [▶️] Phase 1.5 Title — Analyzing...

        📊 Viral potential: 7.5/10

        Title suggestions:
        1. 「AI 正在淘汰的不是你的工作，而是你的借口」 → Hook: reversal
        2. 「普通人的 AI 时代生存指南：不是更努力，而是更聪明」 → Hook: framework
        3. 「ChatGPT 用了三个月，我终于知道自己的定位了」 → Hook: personal narrative

        RECOMMENDATION: Title 1 — strongest emotional trigger.

        Pick a title (1/2/3) or type your own:

You:    1

Agent:  [Diagnoses content: material 4/5, scope balanced, cognitive gap found]
        [Writes draft → saves draft-v1.md]
        [Reviews (6D + hygiene + efficiency) → score 7.5/10 → saves eval-v1.md]
        [Revises based on feedback → saves draft-v2.md]
        [Reviews → score 9.2/10 ✓ → saves eval-v2.md]
        [Diagnoses opening → generates 12 hook alternatives]
        [User picks "show results + reversal" hook]

        ═══════════════════════════════════════════════
        📝 Article Pipeline — Phase 3
        ═══════════════════════════════════════════════
        [✅] Phase 1.8 Diagnosis — Material 4/5, proceed
        [✅] Phase 2   Write+Review — 7.5 → 9.2 (2 rounds)
        [✅] Phase 2.5 Hook — "show results + reversal"
        [▶️] Phase 3   Finalize — Removing AI tone...

        A) Continue → Phase 3: Finalize
        B) Skip to Phase 5
        C) Pause — save and stop

You:    A

Agent:  [Removes AI writing patterns with /humanizer-zh]
        [Saves index.md]
        [Generates cover images + illustrations]
        [Generates WeChat + XHS versions]
        [Generates cover titles per platform]
        [Publishes to WeChat drafts ✅]
        [Generates XHS images ✅]

        ═══════════════════════════════════════════════
        Session Highlights

        Adding the「凌晨三点被 ChatGPT 吓醒」scene in round 2
        pushed viral potential from 7.0 to 9.0 — concrete imagery
        beats abstract claims every time.

        | Metric     | Value                  |
        |------------|------------------------|
        | Duration   | 14 minutes             |
        | Revisions  | 2 rounds (7.5 → 9.2)  |
        | Platforms  | WeChat, Xiaohongshu    |
        | Images     | 5                      |
        | Article #  | 31 for this account    |

        Next steps:
        → /cover-title — optimize for Douyin/YouTube
        → /baoyu-slide-deck — turn into slides
        → /video-creator — create short video

        Built with writing-workflow — MIT License
        ═══════════════════════════════════════════════
```

---

## Output structure

Each article gets its own folder with full revision history:

```
{your_output_path}/{account}/articles/2026-03-21-ai-replace/
├── brief.yaml              # Pipeline state — enables resume
├── index.md                # Final article (source of truth)
├── diagnosis.md            # Pre-writing content diagnosis (Phase 1.8)
├── draft-v1.md             # First draft
├── draft-v2.md             # Revised draft
├── eval-v1.md              # First review report
├── eval-v2.md              # Second review report
├── cover-titles.yaml       # Cover text + content titles per platform
├── research.md             # Deep research report (if executed)
├── fact-check.md           # Fact check report (if executed)
├── prompts.json            # Image generation prompts
├── promotion.md            # Share copy for social
├── metrics.yaml            # Post-publish performance data
├── _attachments/
│   ├── cover-wechat.png    # 2.35:1
│   ├── cover-x.png         # 3:1
│   ├── cover-linkedin.png  # 1.91:1
│   ├── cover-xhs.png       # 3:4
│   └── section-*.png       # Illustrations
├── wechat.md
├── x-cn.md
├── x-en.md
├── linkedin.md
├── xhs-long.md
├── xhs-short.txt
└── xhs-preview.html
```

Account-level analytics accumulate in `pipeline-analytics.jsonl` — feeds into `/retro` for trend analysis.

---

## Three modes

| Mode | When | What's different |
|------|------|-----------------|
| `quick` | Daily thoughts, reflections | Skip fact-check + research. Simplified brief. |
| `deep` | Most articles (default) | Full pipeline. Fact-check if topics warrant it. |
| `research` | Tech, biography, controversy | Mandatory fact-check. Deep research with sources. |

Auto-detected from keywords, or override with `--mode research`.

---

## Platforms supported

| Platform | Chinese | English | Auto-publish |
|----------|---------|---------|-------------|
| WeChat Official Account | ✅ | — | ✅ (draft) |
| Xiaohongshu | ✅ | — | ✅ (draft) or manual |
| X (Twitter) | ✅ | ✅ | ✅ |
| LinkedIn | — | ✅ | ✅ |
| Substack | — | ✅ | ✅ (draft) |
| Weibo | ✅ | — | ✅ (draft) |

Cover title optimization (`/cover-title`) also supports YouTube, TikTok, Douyin, Instagram, Facebook, WeChat Video.

---

## Key features

### Pre-writing content diagnosis (NEW in v2.1)
Before writing a single word, Phase 1.8 checks whether your content is ready:
- **Material richness gate** — 5 dimensions (impact data, stories, quotes, authority, pain points). Score 0/5 = hard stop. ≤2/5 = warning.
- **Content form matching** — Is an article even the right format? Maybe it's better as a short video or carousel.
- **Topic scope check** — Too narrow (low ceiling) or too broad (no differentiation)?
- **Cognitive gap analysis** — If competitors already explained it well, you need a different angle.

### Opening/hook optimization (NEW in v2.1)
Phase 2.5 diagnoses your article's opening across 6 dimensions (independence, hook, suspense, credibility, readability, promise match), then generates 10-15 alternatives using three methods:
1. **Material extraction** — surface the strongest material from your article body
2. **Material augmentation** — add data/cases/contrasts that are missing
3. **Suspense engineering** — turn conclusions into questions

Top 3 recommended with rationale. The opening is the "free sample" of your content — get it wrong and no one reads the rest.

### Enhanced review loop (NEW in v2.1)
The 6D evaluation in Phase 2 now includes two additional checks:
- **Writing hygiene** — catches AI-tone markers, emoji stacking, hollow parallel sentences, the "dry goods" trap
- **Expression efficiency** — can the core argument be stated in one sentence? Is the article serving a purpose or self-indulgent?

### Progressive save + resume
Every phase saves to `brief.yaml`. Crash, timeout, or just need lunch — resume with:
```
/article-pipeline {article_folder_path}
```

### Draft versioning
Drafts are never overwritten: `draft-v1.md` → `draft-v2.md` → `draft-v3.md`. Review reports match: `eval-v1.md` → `eval-v2.md`. Full revision chain for every article.

### Cover title optimization
Cover text and content title are generated **separately** per platform:
- **Cover text** = emotion-driven (for human eyes scrolling feeds)
- **Content title** = keyword-driven (for search algorithms)
- They must always be different — same text wastes one of two click-through opportunities.

### Upgraded image generation
Multi-skill layered approach:
- `/baoyu-cover-image` — 5-dimension cover images (type, palette, rendering, text, mood)
- `/baoyu-article-illustrator` — context-aware illustrations at section breaks
- `/baoyu-infographic` — 21 layouts × 20 styles for data-heavy content
- `/baoyu-compress-image` — optimize before publishing

Falls back to legacy Python script if skills unavailable.

### Professional translation
English versions use `/baoyu-translate` (3 modes: quick, normal, refined) with custom glossary support, followed by `/humanizer-zh` English mode for natural tone.

### Pipeline analytics
Every completed run logs to `pipeline-analytics.jsonl`:
```json
{"date":"2026-03-21","topic":"AI品牌","revisions":2,"scores":[7.5,9.2],"final_score":9.2,"platforms":["wechat","xhs"],"duration_min":14,"hook_type":"反转认知"}
```
Use `/retro` or `/deep-review` to analyze trends — which hooks score highest, RLHF improvement over time, productivity patterns.

### Graceful degradation
Optional skills (image generation, translation, SEO, cover titles) are auto-detected. If a skill isn't installed, the pipeline skips that step with a warning and continues. Only 4 skills are truly required: `chinese-viral-writer`, `content-eval`, `find-topic`, `humanizer-zh`.

---

## Distribution

### Package for sharing

```bash
bash scripts/package.sh
```

Creates `writing-workflow-2.1.0.zip` with:
- All pipeline skills and phase files
- 33 bundled vendor packages (for offline install)
- Personal data stripped (brands, paths, accounts)
- PII verification scan (fails on leaks)

### Install from package

```bash
unzip writing-workflow-2.1.0.zip
cd writing-workflow
bash scripts/install.sh
```

The installer asks for your output path — works on macOS, Linux, and Windows (Git Bash/WSL).

---

## Configuration

| Setting | Default | Override |
|---------|---------|---------|
| Review score threshold | 9.0 | "审稿通过分数设为 8.5" |
| Max revisions | 3 | "最多修改 5 次" |
| Output root | `~/.writing-workflow/config.yaml` | `--output {path}` |

### Create custom brand personas

```bash
cp ~/.claude/skills/chinese-viral-writer/brands/_template.md \
   ~/.claude/skills/chinese-viral-writer/brands/my-brand.md
# Edit the file with your brand voice, tone, and style
```

---

## Architecture

```
article-pipeline-skill/
├── SKILL.md                    # Orchestrator — phase routing, resume, navigation
├── phases/                     # Modular phase instructions (46-160 lines each)
│   ├── phase-0-topic.md
│   ├── phase-1-strategy.md
│   ├── phase-1.5-title.md
│   ├── phase-1.6-factcheck.md
│   ├── phase-1.7-research.md
│   ├── phase-1.8-content-diagnosis.md   # NEW: material gate + form match
│   ├── phase-2-creation.md              # UPDATED: 6D+2 review
│   ├── phase-2.5-hook.md               # NEW: opening optimization
│   ├── phase-3-finalize.md
│   ├── phase-4-images.md
│   ├── phase-5-platforms.md
│   ├── phase-5.5-cover.md
│   └── phase-6-publish.md
├── templates/                  # Shared patterns
│   ├── brief-schema.yaml       # Pipeline state schema
│   ├── progress-panel.md       # Visual progress display
│   ├── ask-format.md           # Unified interaction format
│   └── closing.md              # Three-beat completion template
└── references/

scripts/
├── install.sh                  # One-command installer
├── package.sh                  # Distribution packager
└── deps.yaml                   # Dependency manifest
```

Inspired by [gstack](https://github.com/garrytan/gstack)'s skill architecture — progressive artifact save, artifact-driven skill discovery, guided UX, and telemetry patterns.

---

## RLHF self-evolution

The writing system learns from your feedback:

| Signal | Score | Trigger |
|--------|-------|---------|
| Praise | +1.0 | "这里写得好" |
| Accept | +0.5 | No edits, direct publish |
| Minor edit | 0.0 | 1-2 revision rounds |
| Major edit | -0.5 | 3+ rounds |
| Reject | -1.0 | "这里不行" |

High-scoring rules get promoted, low-scoring rules get demoted. The more you use it, the better it gets.

---

## FAQ

**Q: Pipeline keeps scoring below 9 after 3 rounds?**
Accept the current version and continue — the marginal improvement after 3 rounds is usually small. Or lower the threshold: "审稿通过分数设为 8.5"

**Q: Image generation fails?**
The pipeline falls back to the legacy Python script automatically. If you want the upgraded skill-based images, ensure `baoyu-cover-image` is installed: `ls ~/.claude/skills/baoyu-cover-image/`

**Q: Can I use it on Windows?**
Yes — `install.sh` works in Git Bash or WSL. The pipeline itself runs inside your AI agent which is platform-independent.

**Q: How do I add a new platform?**
Create a new phase file in `phases/` following the pattern of `phase-6-publish.md`. The modular architecture makes this straightforward.

---

## Related projects

- [chinese-viral-writer](https://github.com/iamzifei/chinese-viral-writer) — Core writing skill (4D Arsenal + RLHF)
- [content-eval](https://github.com/iamzifei/chinese-viral-editor) — 6-dimension content evaluation
- [find-topic](https://github.com/iamzifei/find-topic-skill) — Topic analysis with multi-disciplinary frameworks
- [baoyu-skills](https://github.com/JimLiu/baoyu-skills) — Image generation, translation, publishing skills
- [gstack](https://github.com/garrytan/gstack) — The software factory that inspired this architecture

---

## License

MIT
