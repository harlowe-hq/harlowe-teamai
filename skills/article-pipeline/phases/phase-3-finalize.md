# Phase 3: Finalization & RLHF

## Step 3.1: RLHF Feedback

Incorporate review feedback into RLHF self-evolution system.
This is handled automatically by `/chinese-viral-writer`.

## Step 3.2: Determine Final Structure

Confirm whether article needs section divisions (有章节 / 无章节).

## Step 3.3: Remove AI-Tone Expressions

Detect content language and invoke appropriate skill:

| Content Language | Skill |
|-----------------|-------|
| **Chinese** | `/humanizer-zh` (SKILL.md) |
| **English** | `/humanizer-zh` English mode (SKILL-en.md) |

Removes:
- Excessive transitional words ("首先...其次...最后...")
- Template openings ("在当今社会...", "随着...的发展...")
- Empty conclusions ("综上所述", "总而言之")
- Over-polite language ("让我们来看看...", "值得注意的是...")

**⏸️ WAIT for user confirmation on humanized content.**

## Step 3.4: Save Final Article

Save to `{article_path}/index.md`.

The `index.md` is the **source of truth** — all platform versions in Phase 5 derive from it.

## Save Point

Update `brief.yaml`:
```yaml
artifacts:
  index_md: true
pipeline:
  current_phase: "phase_3"
  updated_at: "{now}"
```
