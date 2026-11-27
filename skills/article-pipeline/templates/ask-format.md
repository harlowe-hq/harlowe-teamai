# Unified AskUserQuestion Format
# Every user interaction in the pipeline MUST follow this 4-part structure.

## Structure

1. **Re-ground** (1-2 sentences): State current phase, what just happened, key result.
   Assume user hasn't looked at this window in 20 minutes.

2. **Simplify** (1 sentence): Explain the next decision in plain language.
   No jargon, no implementation details. A non-technical creator should understand.

3. **Recommend**: Always state a recommendation with reason.
   Format: `RECOMMENDATION: Choose [X] because [one-line reason]`

4. **Options**: Lettered A/B/C with brief descriptions.
   Include effort estimates where relevant.

## Example

```
We just completed Phase 2 (Content Creation). Your article scored 9.1/10
after 2 rounds of revision — passing the 9.0 threshold.

Next step: finalize the article by removing AI-generated writing patterns
to make it sound more natural.

RECOMMENDATION: Continue to Phase 3 — the humanizer step typically takes
under 2 minutes and noticeably improves readability.

A) Continue → Phase 3: Finalize + remove AI tone
B) Skip to → Phase 5: Generate platform versions directly
C) Pause → Save progress, resume later
```

## Anti-patterns

- BAD: Listing options without a recommendation
- BAD: Technical jargon ("invoke /humanizer-zh with SKILL-en.md parameters")
- BAD: Multiple questions in one prompt (ask ONE thing at a time)
- BAD: No context about what just happened
