# Phase 1.6: Pre-Writing Fact Check

> **Mode behavior**:
> - `research` mode: **Mandatory**
> - `deep` mode: **Recommended** if topic contains named individuals, statistics, timelines, or emerging tech
> - `quick` mode: **Skip**

## Step 1.6.1: Determine if Needed

```
IF mode == "quick":
    SKIP → proceed to Phase 1.7 or Phase 2
ELIF mode == "research":
    EXECUTE (mandatory)
ELSE (mode == "deep"):
    CHECK topic for fact-check triggers:
    - Named individuals ("Linus 说...", "马斯克表示...")
    - Timeline/events (multi-stage stories, historical events)
    - Statistics (specific numbers, percentages, growth rates)
    - Emerging tech (AI, Web3, new product launches)
    IF triggers found: RECOMMEND execution
    ELSE: SKIP
```

## Step 1.6.2: Invoke Fact Check

```
调用 /fact-check

选题：{content.topic}
素材：{available_materials}
```

## Step 1.6.3: Integrate Results

After `/fact-check` completes:
1. Add verified facts to `brief.fact_check_notes`
2. Note claims needing context (⚠️ nuanced)
3. Flag claims to avoid (❌ contradicted, ❓ unverified)

Save fact check report to `{article_path}/fact-check.md`.

**⏸️ WAIT for fact-check completion.**

## Save Point

Update `brief.yaml`:
```yaml
brief:
  fact_check_notes: [{verified facts and flags}]
artifacts:
  fact_check_md: true
pipeline:
  current_phase: "phase_1.6"
  updated_at: "{now}"
```
