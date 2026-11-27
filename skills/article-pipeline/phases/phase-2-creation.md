# Phase 2: Content Creation & Review Loop

## Step 2.1: Initial Draft

Invoke `/chinese-viral-writer` with:
- The confirmed brief from Phase 1
- Research report (if Phase 1.7 was executed): read `{article_path}/research.md`
- Brand persona (if selected)
- Article type template (biography → seven-act, emotional-narrative → eight-act)

For biography articles, pass research integration instructions:
- Use "Writing Integration Notes" for act-by-act material mapping
- Use direct quotes from "Revealing Direct Quotes" section
- Use anecdotes from "Compelling Anecdotes" section
- Address predicted reader questions throughout

**Output**: 800-1500 word draft.

**Save immediately** as `{article_path}/draft-v1.md`.

Update `brief.yaml`:
```yaml
artifacts:
  draft_versions: ["draft-v1.md"]
```

## Step 2.2: Content Review

Invoke `/content-eval` with the current draft.

Evaluation dimensions (6D scoring):
1. Brand consistency (if brand selected)
2. Platform fit
3. Content quality
4. Viral potential
5. User value
6. Compliance

### Additional Quality Checks (integrated from content diagnosis methodology)

After the 6D evaluation, perform these supplementary checks:

#### Writing Hygiene Check
- AI-tone markers: emoji stacking, obscure vocabulary, hollow parallel sentences
- "Dry goods" trap: all advice to "share dry goods" is unprofessional
- Language must be public and verifiable (no private jargon that only you understand)
- Verdict: CLEAN / NEEDS CLEANUP / NEEDS REWRITE

#### Expression Efficiency Check
- Can the core argument be stated in one sentence?
- Is the article spending 99% of effort packaging 1% of content?
- Is it serving product/monetization, or is it self-indulgent?
- Verdict: EFFICIENT / HAS REDUNDANCY / INVERTED PRIORITIES

These checks are advisory — they inform revision direction but don't gate the loop independently.

**Output**: Score (0-10) + dimension feedback + modification suggestions.

**Save immediately** as `{article_path}/eval-v1.md`.

Update `brief.yaml`:
```yaml
revisions:
  scores:
    - round: 1
      score: {score}
      timestamp: "{now}"
      key_feedback: "{one-line summary of main feedback}"
artifacts:
  eval_reports: ["eval-v1.md"]
```

## Step 2.3: Revision Loop

```
WHILE (current_score < score_threshold) AND (revision_count < max_revisions):
    1. Revise article based on eval feedback
    2. Save as draft-v{N+1}.md (DO NOT overwrite previous versions)
    3. Re-invoke /content-eval
    4. Save as eval-v{N+1}.md
    5. Update brief.yaml with new score entry
    6. revision_count += 1
END WHILE
```

**Exit conditions** (any one):
- ✅ Score ≥ threshold → proceed to Phase 3
- ✅ revision_count = max → notify user for manual evaluation

If max revisions reached, ask user:
> Article scored {score}/10 after {count} rounds. The threshold is {threshold}.
>
> RECOMMENDATION: Accept and continue — the marginal improvement from more rounds
> is usually small after 3 iterations.
>
> A) Accept and continue to Phase 3
> B) One more revision round
> C) Manual edit — I'll make changes myself, then re-evaluate

## Save Point

Update `brief.yaml`:
```yaml
revisions:
  count: {final_count}
  scores: [{all_score_entries}]
content:
  word_count: {word_count_of_final_draft}
artifacts:
  draft_versions: ["draft-v1.md", "draft-v2.md", ...]
  eval_reports: ["eval-v1.md", "eval-v2.md", ...]
pipeline:
  current_phase: "phase_2"
  updated_at: "{now}"
```
