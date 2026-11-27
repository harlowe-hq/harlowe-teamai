# Phase 4: Image Generation (Upgraded)

## Step 4.1: Determine Image Needs

Based on article content, determine which image types are needed:

| Image Type | Skill | When to Use |
|-----------|-------|-------------|
| Cover images (per platform) | `/baoyu-cover-image` | Always — generate for all target platform ratios |
| Article illustrations | `/baoyu-article-illustrator` | When article has 2+ distinct sections |
| Infographics | `/baoyu-infographic` | When article contains data, frameworks, or step-by-step processes |

## Step 4.2: Generate Cover Images

Check if `/baoyu-cover-image` skill is available:

```
IF skill exists at ~/.claude/skills/baoyu-cover-image/ OR ~/.codex/skills/baoyu-cover-image/:
    /baoyu-cover-image {article_path}/index.md
ELSE:
    Print: "⚠ baoyu-cover-image not installed. Using legacy image generation."
    GOTO Step 4.5 (legacy fallback)
```

Generates covers for platform ratios:
- WeChat: 2.35:1 (900×383)
- X: 3:1 (1500×500)
- LinkedIn: 1.91:1 (1200×628)
- Xiaohongshu: 3:4 (1242×1660)

## Step 4.3: Generate Article Illustrations (if applicable)

If article has 2+ sections:

```
IF skill exists at ~/.claude/skills/baoyu-article-illustrator/:
    /baoyu-article-illustrator {article_path}/index.md
ELSE:
    Skip — illustrations are optional
```

This skill reads article structure, identifies key visual moments, and generates
context-aware illustrations at section breaks.

## Step 4.4: Generate Infographics (if applicable)

If article contains data, frameworks, or processes:

```
IF skill exists at ~/.claude/skills/baoyu-infographic/:
    /baoyu-infographic {article_path}/index.md
ELSE:
    Skip — infographics are optional
```

## Step 4.5: Legacy Fallback

If skill-based approach unavailable or fails:

1. Generate image prompts and save to `{article_path}/prompts.json`:
   - Reference style guide: `~/.claude/skills/chinese-viral-writer/references/image-prompts.md`
   - Cover image prompts (4 platform ratios)
   - Section illustration prompts
   - Infographic prompts (if applicable)

2. Generate images:
   ```bash
   python ~/.claude/skills/chinese-viral-writer/scripts/generate_images_simple.py {article_path}/prompts.json
   ```

## Step 4.6: Compress All Images

Before proceeding to platform versions:

```
IF skill exists at ~/.claude/skills/baoyu-compress-image/:
    /baoyu-compress-image {article_path}/_attachments/
ELSE:
    Skip — images will be used uncompressed
```

## Save Point

Update `brief.yaml`:
```yaml
artifacts:
  prompts_json: true
  images_generated: {count}
pipeline:
  current_phase: "phase_4"
  updated_at: "{now}"
```
