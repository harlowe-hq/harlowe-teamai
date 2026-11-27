# Phase 5.5: Cover Title Optimization (NEW)

> **Core principle**: Cover text (封面文案) and content title (内容标题) serve different
> purposes and MUST be different. Cover text targets emotion (贪嗔痴) for natural traffic.
> Content title targets keywords for search traffic. Same text = wasted opportunity.

## Step 5.5.1: Check Skill Availability

```
IF skill exists at ~/.claude/skills/cover-title/:
    Proceed with /cover-title
ELSE:
    Print: "⚠ cover-title skill not installed. Skipping cover title optimization."
    Print: "Install with: bash scripts/install.sh"
    Skip to Phase 6
```

## Step 5.5.2: Invoke Cover Title Skill

```
/cover-title {article_path}/index.md --platforms {generated_platforms} --brand {brand.selected}
```

For each platform version generated in Phase 5, generate:
- **Cover text** (封面文案) — emotion-driven, displayed on thumbnail/image
- **Content title** (内容标题) — keyword-driven, displayed as headline

## Step 5.5.3: Save Cover Titles

Save to `{article_path}/cover-titles.yaml`:

```yaml
cover_titles:
  wechat:
    cover_text: "凌晨3点 我删掉了简历上所有的技能"
    content_title: "2026年个人品牌建设完整指南：AI时代的5个关键策略"
    emotion: "curiosity"
    hook_type: "confession"
  xhs:
    cover_text: "99%的人不知道\n品牌其实是减法"
    content_title: "AI时代个人品牌建设｜3步框架"
    emotion: "superiority"
    hook_type: "scarcity"
  x:
    cover_text: "I deleted every skill from my resume"
    content_title: "The Personal Brand System for the AI Age"
    emotion: "curiosity"
    hook_type: "confession"
  linkedin:
    cover_text: "Brand isn't marketing. It's subtraction."
    content_title: "Building Your Personal Brand in the AI Age: A 3-Step Framework"
    emotion: "authority"
    hook_type: "contrarian"
```

## Step 5.5.4: Optional Cover Image Generation with Text

Ask user:

> Cover titles generated. Want to create cover images with the cover text overlaid?
>
> RECOMMENDATION: Yes — cover images with text have 2-3x higher click-through rate
> on visual platforms like Xiaohongshu and YouTube.
>
> A) Yes — generate cover images with text via /baoyu-cover-image
> B) No — use the cover images from Phase 4 (text-free)

If A: Invoke `/baoyu-cover-image` with cover text for each platform.

**⏸️ WAIT for user to confirm cover titles.**

## Save Point

Update `brief.yaml`:
```yaml
artifacts:
  cover_titles: true
pipeline:
  current_phase: "phase_5.5"
  updated_at: "{now}"
```
