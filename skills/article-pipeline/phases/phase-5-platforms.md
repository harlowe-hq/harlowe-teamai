# Phase 5: Multi-Platform Version Generation

## Step 5.1: Ask User for Platform Selection

> Which platform versions do you need?
>
> RECOMMENDATION: Choose based on your publishing plan. Chinese platforms are the most common.
>
> A) Single platform — choose one
> B) Chinese platforms — wechat.md + xhs-long.md + xhs-short.txt
> C) English platforms — x-en.md + linkedin.md + substack
> D) All platforms — generate everything

## Step 5.2: Generate Platform Versions

Based on selection, generate each version from `index.md`:

| File | Platform | Language | Notes |
|------|----------|----------|-------|
| `wechat.md` | WeChat Official Account | Chinese | Full article, WeChat formatting |
| `x-cn.md` | X Articles | Chinese | X-optimized format |
| `x-en.md` | X Articles | English | **Use /baoyu-translate** (see Step 5.2.1) |
| `linkedin.md` | LinkedIn | English | **Use /baoyu-translate** (see Step 5.2.1) |
| `xhs-long.md` | Xiaohongshu long-form | Chinese | 800-1200 chars |
| `xhs-short.txt` | Xiaohongshu short-form | Chinese | ≤500 chars plain text |

Save each file to `{article_path}/`.

### Step 5.2.1: English Platform Versions (Enhanced)

For `x-en.md` and `linkedin.md`:

```
IF skill exists at ~/.claude/skills/baoyu-translate/:
    Invoke /baoyu-translate in "normal" mode on index.md
    IF brand has glossary (EXTEND.md): pass for term consistency
ELSE:
    Generate English version using LLM bilingual capability
```

Then apply `/humanizer-zh` English mode (SKILL-en.md) to remove AI tone.

### Step 5.2.2: Optional SEO Optimization

For search-driven platforms (WeChat, LinkedIn, Substack):

```
IF skill exists at ~/.claude/skills/ai-seo/:
    Ask user: "是否需要 SEO 优化？（推荐用于搜索驱动平台）"
    IF yes: /ai-seo {article_path}/index.md --platform {platform}
ELSE:
    Skip
```

## Step 5.3: Generate Promotion Materials

Save to `{article_path}/promotion.md`:
- Article summary (120 chars)
- WeChat Moments share copy (Chinese)
- LinkedIn share copy (English + hashtags)

## Save Point

Update `brief.yaml`:
```yaml
artifacts:
  platform_versions: ["wechat.md", "x-cn.md", "x-en.md", ...]
  promotion_md: true
pipeline:
  current_phase: "phase_5"
  updated_at: "{now}"
```
