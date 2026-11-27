# Progress Panel Template
# Display this at every phase transition. Fill values from brief.yaml.

```
═══════════════════════════════════════════════
📝 Article Pipeline — Phase {current_phase}
═══════════════════════════════════════════════
Topic: {content.topic}
Brand: {brand.selected or "default"} → {brand.account_folder}
Mode:  {pipeline.mode} | Type: {content.article_type}
Score: {latest_score}/10 | Revisions: {revisions.count}/{revisions.max}

{phase_checklist}
═══════════════════════════════════════════════
```

## Phase Checklist Format

For each phase, show one of:
- `[✅]` — Completed (show brief summary)
- `[▶️]` — Currently active
- `[ ]` — Upcoming
- `[⏭️]` — Skipped (by mode or user choice)

## Example

```
[✅] Phase 0   选题            — "AI 时代个人品牌建设"
[✅] Phase 1   战略规划         — Brief confirmed, 4D strategy set
[✅] Phase 1.5 标题优化         — "你不是缺品牌，你缺的是系统"
[⏭️] Phase 1.6 事实核查         — Skipped (deep mode)
[⏭️] Phase 1.7 深度研究         — Skipped
[✅] Phase 1.8 内容诊断         — Material 4/5, scope balanced, gap found
[✅] Phase 2   写作+审稿        — Score: 7.2 → 9.1 (2 rounds)
[✅] Phase 2.5 开头优化         — Hook: "show results + reversal" selected
[▶️] Phase 3   定稿+去AI味      — In progress...
[ ] Phase 4   配图生成
[ ] Phase 5   多平台版本
[ ] Phase 5.5 封面标题
[ ] Phase 6   发布
```

## Phase Navigation (show after panel)

```
A) Continue → Phase {next}: {next_description}
B) Skip to → specify phase number
C) Pause → save brief.yaml, resume later
```
