# Phase 2.5: Opening/Hook Optimization

> **Core belief**: A bad opening means no one reads your content — no matter how good
> the body is. But writing a bad opening is 90% because the content itself has problems.
> The opening is the "free sample" of your content.

## When to Execute

```
ALWAYS execute after Phase 2 (content creation loop) produces a passing draft.
The hook optimization works on the final draft from Phase 2, before Phase 3 finalization.
```

## Step 2.5.1: Extract Current Opening

Read the first 3-5 sentences of the current draft. This is the "opening" to diagnose.

## Step 2.5.2: Diagnose Current Opening (6 Dimensions)

| Dimension | Check | Common Problems |
|---|---|---|
| **Independence** | Can you understand it without reading the title? | Assumes reader saw the title; lacks topic establishment |
| **Hook** | Is there a grab in the first 5 seconds / 2 sentences? | Flat delivery, no data/quote/contrast |
| **Suspense** | Does it give away the answer? | States conclusion upfront, kills curiosity |
| **Credibility** | Why should the reader trust you? | No authority/results/experience established |
| **Readability** | Can it be read aloud naturally? | Self-Q&A patterns, overly literary language, abstract concepts |
| **Promise Match** | Does the opening promise what the article delivers? | Title asks A, article answers B |

**Output diagnosis**:
```markdown
## Current Opening Diagnosis

**Opening**: "{first 3-5 sentences}"

**Issues**:
- [ ] Independence: {problem or OK}
- [ ] Hook: {problem or OK}
- [ ] Suspense: {problem or OK}
- [ ] Credibility: {problem or OK}
- [ ] Readability: {problem or OK}
- [ ] Promise Match: {problem or OK}

**Core Problem**: {the 1-2 most critical issues}
```

## Step 2.5.3: Content Quality Gate

Before generating alternatives, verify the draft has enough material to support a strong opening.
Reference the material inventory from Phase 1.8.

```
IF material_score < 2 AND opening diagnosis has 3+ issues:
    WARN: "Opening can't be fixed because the underlying content lacks material.
    Consider going back to add data, stories, or quotes to the article body first."
    ASK: "A) Go back to revise content  B) Proceed with best-effort hook optimization"
```

## Step 2.5.4: Generate Hook Alternatives (3 Methods, 10-15 total)

### Method 1: Material Extraction (from existing content)

Extract the strongest materials from the article body and reorder them as openings.

| Hook Type | Priority | Pattern |
|---|---|---|
| Show results + reversal | Highest | "Last year I did X (big number). Everyone asks how. Actually I just figured out one thing..." |
| Data impact | High | Lead with the biggest, most surprising number |
| Contrast/transformation | High | Before vs. after, the bigger the gap the better |
| Quotable line | High | A standalone insight that makes people stop scrolling |
| Authority + opinion | Medium | "A {notable person} taught me one sentence..." |
| Pain point + suspense | Medium | "Researched for 3 months, anxious for 3 years, regretted for 30 years" |

Generate 3-5 openings from extracted materials.

### Method 2: Material Augmentation (add what's missing)

If existing materials are insufficient, suggest additions:

**What can be augmented**:
- Real data or results ("I talked to 300 people and found...")
- Specific cases or comparisons
- Counterintuitive conclusions

Generate 3-5 openings with augmented materials. Clearly mark what was added.

### Method 3: Suspense Engineering

Transform conclusions into questions to create curiosity:

**Principles**:
- Don't give the answer
- Use "why" instead of "proves that"
- Use "question" instead of "conclusion"

**Examples**:
- BAD: "Li Yapeng failed 10+ projects in 30 years, proving connections don't equal money"
- GOOD: "Kind-hearted Li Yapeng knows half of the entertainment industry. Why can't he make money in 30 years?"

Generate 3-5 openings using suspense engineering.

## Step 2.5.5: Output Hook Alternatives

```markdown
## Hook Alternatives (X total)

### Method 1: Material Extraction (X hooks)

| # | Opening | Material Used |
|---|---------|---------------|
| 1 | {opening text} | {what material was used} |
| 2 | {opening text} | {what material was used} |

### Method 2: Material Augmentation (X hooks)

| # | Opening | What Was Added |
|---|---------|----------------|
| 1 | {opening text} | {what was augmented} |
| 2 | {opening text} | {what was augmented} |

### Method 3: Suspense Engineering (X hooks)

| # | Opening | Suspense Created |
|---|---------|------------------|
| 1 | {opening text} | {what question/curiosity was created} |
| 2 | {opening text} | {what question/curiosity was created} |

---

## Top 3 Recommendations

**#1**: {opening text}
- Rationale: {why this is the best}
- Advantage: {vs other options}

**#2**: {opening text}
- Rationale: {why recommended}

**#3**: {opening text}
- Rationale: {why recommended}
```

**WAIT for user to select a hook or provide their own.**

## Step 2.5.6: Apply Selected Hook

Replace the opening of the current draft with the selected hook.
Save updated draft (do NOT overwrite — create new version if needed).

## Save Point

Update `brief.yaml`:
```yaml
hook:
  original_opening: "{original first sentences}"
  diagnosis: {diagnosis_object}
  selected_hook: "{selected opening text}"
  hook_type: "{show_results/data_impact/contrast/quotable/authority/suspense}"
  method: "{extraction/augmentation/suspense}"
artifacts:
  hook_alternatives_count: {count}
pipeline:
  current_phase: "phase_2.5"
  updated_at: "{now}"
```
