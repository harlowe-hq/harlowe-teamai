# Phase 1.8: Content Diagnosis (Pre-Writing Quality Gate)

> **Core belief**: Writing a bad article fast is worse than not writing at all.
> Diagnose whether you have the right material, the right form, and the right angle
> BEFORE spending time writing. This phase prevents the "bad content → no traffic →
> produce more → worse content" death spiral.

## Step 1.8.1: Content Form Matching

Evaluate whether a long-form article is the best format for this topic.

| Topic Characteristics | Recommended Form | Rationale |
|---|---|---|
| Opinion output, cognitive conflict | Short video (face-to-camera) | Facial expression and tone are the strongest persuasion tools |
| Tool lists, step-by-step tutorials | Image posts (carousel) | Users need to save and reference repeatedly |
| Deep analysis, long logic chains | Long article or long video | Short formats lose value when compressed |
| Case studies, data presentation | Image post + short video combo | Images for data, video for storytelling |
| Controversial topics | Livestream / Q&A | Interaction generates content with more tension |

**Decision**:
```
IF recommended form != "article":
    WARN user: "This topic may perform better as {recommended_form}. Reason: {rationale}."
    ASK: "Continue with article format, or switch?"
    IF switch: EXIT pipeline, suggest appropriate workflow
    IF continue: proceed with awareness
```

## Step 1.8.2: Material Richness Check (5 Dimensions)

Before writing, audit whether you have enough raw material to support a strong article.
Check each dimension:

| Dimension | What to Look For | Examples |
|---|---|---|
| **Impact Data** | Big numbers, contrasts, percentages | "80 billion", "from 0 to X in 1 year", "99% of people" |
| **Transformation Stories** | Before vs. after, the bigger the contrast the better | Career pivots, mindset shifts, failure-to-success |
| **Quotable Lines** | Standalone insights that are memorable and shareable | Aphorisms, counterintuitive truths, crystallized wisdom |
| **Authority Signals** | Named people, institutions, proven results | Industry leaders, Fortune 500, research citations |
| **Pain Point Resonance** | Target audience anxieties, common mistakes | "You think you're being productive but you're just avoiding execution" |

**Scoring**:
```
material_score = count of dimensions with material (0-5)

IF material_score == 0:
    STOP. Tell user: "Your topic has no supporting material — no data, no stories,
    no quotes, no authority, no pain points. Writing now will produce weak content.
    Go gather material first."
    EXIT to Phase 1 for strategy adjustment.
ELIF material_score <= 2:
    WARN: "Material is thin ({material_score}/5 dimensions covered).
    The article will lack punch. Recommend gathering more material before writing."
    ASK: "A) Proceed anyway  B) Pause to gather more material"
ELIF material_score >= 3:
    PROCEED: "Material check passed ({material_score}/5). Ready to write."
```

Save material inventory to brief:
```yaml
diagnosis:
  material_inventory:
    impact_data: ["list of available data points"]
    transformation_stories: ["list of stories"]
    quotable_lines: ["list of quotes"]
    authority_signals: ["list of authorities"]
    pain_points: ["list of pain points"]
  material_score: {0-5}
```

## Step 1.8.3: Topic Scope Check

Evaluate how broad the audience reach is:

**Checklist**:
- Would someone outside this niche care?
- Would someone without this specific need be curious?
- Are there narrowing terms that limit reach?

**Diagnosis**:
```
IF topic is too narrow (only vertical audience):
    WARN: "Topic scope is narrow — traffic ceiling is low.
    Consider wrapping with a more universal entry point."
    SUGGEST: universal angles that could broaden appeal
ELIF topic is too broad (no specificity):
    WARN: "Topic is too broad — no differentiation.
    Consider narrowing to a specific angle or case."
```

## Step 1.8.4: Cognitive Gap Analysis

Ask: "Have competitors already explained this well?"

| Assessment | Verdict | Action |
|---|---|---|
| Competitors haven't covered this | Clear gap — strong position | Proceed confidently |
| Competitors covered it but poorly | Opportunity to do better | Note specific improvements needed |
| Competitors covered it well | No gap | WARN: "Your audience will think 'I already know this.' You need a differentiated angle or skip this topic." |

## Step 1.8.5: Output Diagnosis Report

```markdown
# Pre-Writing Diagnosis: {topic}

## Content Form
- Recommended: {form}
- Current: Article
- Verdict: {match/mismatch + reasoning}

## Material Richness ({score}/5)
| Dimension | Status | Available Material |
|---|---|---|
| Impact Data | present/missing | {specifics} |
| Transformation Stories | present/missing | {specifics} |
| Quotable Lines | present/missing | {specifics} |
| Authority Signals | present/missing | {specifics} |
| Pain Points | present/missing | {specifics} |

## Topic Scope
- Breadth: {narrow/balanced/broad}
- Note: {specific observation}

## Cognitive Gap
- Competitor coverage: {none/poor/good}
- Your differentiation: {specific angle}

## Verdict
{PROCEED / PROCEED WITH CAUTION / STOP AND RESTRUCTURE}

## If proceeding, prioritize these materials in the opening:
{Ranked list of strongest available materials for the hook}
```

**WAIT for user acknowledgment before proceeding to Phase 2.**

## Save Point

Update `brief.yaml`:
```yaml
diagnosis:
  content_form: "{recommended_form}"
  material_score: {0-5}
  material_inventory: {inventory_object}
  topic_scope: "{narrow/balanced/broad}"
  cognitive_gap: "{none/poor/good}"
  verdict: "{proceed/caution/stop}"
  strongest_materials: [{ranked list}]
pipeline:
  current_phase: "phase_1.8"
  updated_at: "{now}"
```
