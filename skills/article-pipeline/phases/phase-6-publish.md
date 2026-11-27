# Phase 6: Publishing

Ask user which platforms to publish to:

> Which platforms should we publish to? (can select multiple)
>
> Available (based on generated versions):
> {list platforms with generated versions}

## 6a. WeChat Official Account (Automated)

1. **Format**: Invoke `/wechat-article-formatter` to convert markdown → WeChat HTML with auto image upload
2. **Publish**: Invoke `/wechat-article-publisher` to publish to drafts

Always saves as draft. Never auto-publishes.

## 6b. Xiaohongshu (Auto-Draft Available)

**Step 1**: Generate XHS images with `/xiaohongshu-images`:
- Output: `xhs-preview.html` + `_attachments/xhs-01.png`, `xhs-02.png`, etc.

**Step 2**: Ask about publishing:

> Xiaohongshu images generated.
>
> RECOMMENDATION: Auto-draft saves time — it always saves as draft, never auto-publishes.
>
> A) 自动保存草稿 → /xiaohongshu-publisher (CDP browser, draft only)
> B) 仅返回图片路径 → 手动发布

If A selected:
```
IF skill exists at ~/.claude/skills/xiaohongshu-publisher/:
    /xiaohongshu-publisher
ELSE:
    Print path for manual upload
```

If B: Print `_attachments/` path.

## 6c. X (Twitter)

Invoke `/x-article-publisher`:
- Auto-open browser
- Fill title, body, cover image
- Publish to X Articles

## 6d. LinkedIn

Invoke `/linkedin-article-publisher`:
- Auto-open browser
- Fill title, body, cover image
- Publish to LinkedIn Articles

## 6e. Substack

Invoke `/substack-publisher`:
- Reuse English long-form version
- Publish as newsletter draft

## 6f. Weibo (Optional, NEW)

```
IF skill exists at ~/.claude/skills/baoyu-post-to-weibo/:
    Ask user: post type?
    A) Regular post (text + images, ≤2000 chars)
    B) Headline article (头条文章, full Markdown)
    Invoke /baoyu-post-to-weibo accordingly
ELSE:
    Skip — skill not installed
```

## Save Point

Update `brief.yaml`:
```yaml
publishing:
  published:
    wechat: "{timestamp}"
    xhs: "{timestamp}"
    # ... per platform
pipeline:
  current_phase: "phase_6"
  status: "completed"
  updated_at: "{now}"
  duration_min: {calculated from started_at to now}
```

## Post-Publishing: Telemetry

Append one JSON line to `{output_root}/{account_folder}/pipeline-analytics.jsonl`:

```json
{
  "date": "{today}",
  "topic": "{content.topic}",
  "final_title": "{content.final_title}",
  "brand": "{brand.selected}",
  "mode": "{pipeline.mode}",
  "article_type": "{content.article_type}",
  "revisions": {revisions.count},
  "scores": [{revisions.scores array}],
  "final_score": {last_score},
  "platforms": [{publishing.target_platforms}],
  "images_count": {artifacts.images_generated},
  "duration_min": {pipeline.duration_min},
  "word_count": {content.word_count},
  "hook_type": "{detected_hook_type}",
  "cover_title_generated": {artifacts.cover_titles},
  "research_executed": {research.executed},
  "cumulative_article_count": {count of folders in account articles/}
}
```

## Post-Publishing: Three-Beat Closing

Read `templates/closing.md` and render with values from `brief.yaml`.

## Post-Publishing: Content Repurposing (Optional, Phase 7)

After the closing, suggest additional content formats:

> Article published! Want to create derivative content?
>
> A) `/baoyu-slide-deck` → Presentation slides
> B) `/video-creator` → Short video
> C) `/baoyu-comic` → Knowledge comic
> D) Done — end pipeline

This is completely optional. If user selects D or doesn't respond, pipeline ends.
