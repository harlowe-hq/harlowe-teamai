# Phase 1: Strategic Planning

## Step 1.1: Load RLHF Evolution State

```bash
cat ~/.claude/skills/chinese-viral-writer/references/evolution-state.yaml
```

Load high-score rules, exploration mode status.

## Step 1.2: Brand/Persona Selection

Ask user (following the AskUserQuestion format from `templates/ask-format.md`):

> We're starting the article pipeline for "{topic}".
>
> Choose a brand persona — this determines voice, style, and output folder.
>
> RECOMMENDATION: Choose based on your target audience and language.

Available brands (read from `~/.claude/skills/chinese-viral-writer/brands/`):

| Brand File | Account Folder | Description |
|------------|----------------|-------------|
| Listed dynamically from brands/ directory |
| `_template.md` | — | Create custom brand |
| Skip | default folder | No persona, default style |

If brand selected: set `brand.account_folder` from brand config, load brand file.
If skipped: use default account folder.

## Step 1.3: Mode Detection

Auto-detect mode from topic keywords, or use user override (`--mode`):

| Keywords | Mode |
|----------|------|
| AI, Web3, OpenAI, 马斯克, 新发布, 最新 | `research` |
| 传记, 人物, 生平, 创始人, 人名+故事 | `research` (+ biography type) |
| 感悟, 复盘, 日常, 随想, 碎碎念 | `quick` |
| Other | `deep` |

## Step 1.4: Article Type Detection

| Type | Keywords | Template |
|------|----------|----------|
| `default` | (default) | 张力共鸣法 + 四维武器库 |
| `biography` | 人名+故事/生平/传记 | Gladwell 式七幕结构 |
| `emotional-narrative` | 感情/爱情/分手/经历 | 破碎重生八段式 |

If biography: force `research` mode, load biography template.

## Step 1.5: Create Article Folder

```bash
# Generate slug from topic
SLUG=$(echo "{topic}" | tr ' ' '-' | tr -cd 'a-zA-Z0-9\-_' | head -c 50)
DATE=$(date +%Y-%m-%d)
ARTICLE_PATH="{output_root}/{account_folder}/articles/${DATE}-${SLUG}"
mkdir -p "$ARTICLE_PATH/_attachments"
```

## Step 1.6: Output Strategic Plan (4D Arsenal)

Generate strategic plan using:

| Dimension | Elements |
|-----------|----------|
| **Philosophy** | Intentionality anchor, Will to power, Frame hijacking, Mirror design |
| **Psychology** | Archetype activation, Cognitive bias, Hierarchy of needs, Emotional triggers |
| **Communication** | AIDA funnel, Social currency, Narrative transportation |
| **Sociology** | Social proof, Symbolic interaction, Cultural capital |

**⏸️ WAIT for user confirmation of strategy.**

## Step 1.7: Brief Confirmation

Present brief template for user to confirm or fill:

```yaml
brief:
  core_thesis: ""           # One-sentence core argument (REQUIRED)
  contrarian_angle: ""      # What makes this different (REQUIRED)
  target_emotion:
    type: ""                # Choose from 12 emotion triggers
    intensity: [1-10]
  angles_to_avoid:          # At least 1
    - "贩卖焦虑"
  must_include_points: []   # Key points to cover
```

User can say "跳过" to use defaults (not recommended).

**⏸️ WAIT for user to confirm brief.**

## Save Point

Write initial `brief.yaml` to `{article_path}/brief.yaml` with all fields from this phase:
- `pipeline.*` (version, started_at, mode, status)
- `content.*` (topic, article_type, slug)
- `brand.*` (selected, account_folder, article_path)
- `brief.*` (core_thesis, contrarian_angle, target_emotion, angles_to_avoid, strategy_4d)

```yaml
pipeline:
  current_phase: "phase_1"
  updated_at: "{now}"
```
