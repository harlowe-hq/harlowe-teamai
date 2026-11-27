# Phase 0: Topic Selection

> **Skip condition**: If user provides a topic, skip to Phase 1.
> **Execute when**: User does not provide a topic, or says "帮我选题" / "推荐选题".

## Step 0.1: Detect Input

Analyze user input to determine if a topic was provided:

- **Topic provided**: User gives specific topic/title, provides material to rewrite, or says "用第N个选题写文章"
- **No topic**: User only specifies account, says "帮我选题", or input is just the trigger phrase

## Step 0.2: Invoke Topic Curator (if no topic)

```
调用 /选题推荐 {account_name}
```

This skill will:
1. Call `/find-topic` to analyze trending topics
2. Scan `00_inbox/` for raw ideas
3. Scan `{account_folder}/ideas.md` for pending topics
4. Scan `{account_folder}/materials/` for available materials
5. Check `{account_folder}/articles/` to avoid duplicates
6. Read `metrics.yaml` files for historical performance data
7. Generate Top 5 recommended topics with scores and reasons

## Step 0.3: User Selection

Present recommendations. Wait for user to:
- **Select a topic**: "用第 N 个选题" → set as current topic
- **Provide own topic**: user types a different topic
- **Request refresh**: "换一批" → re-invoke `/选题推荐`

**⏸️ WAIT for user selection.**

## Save Point

Update `brief.yaml`:
```yaml
content:
  topic: "{selected_topic}"
pipeline:
  current_phase: "phase_0"
  updated_at: "{now}"
```
