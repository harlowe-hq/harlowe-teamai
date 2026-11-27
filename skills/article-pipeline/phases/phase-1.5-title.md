# Phase 1.5: Topic Analysis & Title Optimization

## Step 1.5.1: Invoke Find Topic

```
调用 /find-topic
```

Analyze topic using multi-disciplinary frameworks:

| Framework | Analysis |
|-----------|----------|
| **Viral Potential** | Breakout potential score (1-10), emotional resonance |
| **Philosophy** | Heidegger, Nietzsche, Foucault lenses |
| **Psychology** | Jungian archetypes, 12+ psychological hooks |
| **Sociology** | Social proof, cultural capital, symbolic interaction |
| **Platform Trends** | Current hot topics, algorithm preferences |

## Step 1.5.2: Present Results

Output:
1. **Topic Assessment**: Viral potential score (1-10)
2. **Deep Insights**: Key insights from theoretical frameworks
3. **Title Suggestions**: 3-5 optimized titles with:
   - Title text
   - Psychological hook type used
   - Expected click-through rationale
4. **Angle Suggestions**: Potential writing angles

**⏸️ WAIT for user to confirm final title and writing angle.**

## Save Point

Update `brief.yaml`:
```yaml
content:
  final_title: "{confirmed_title}"
pipeline:
  current_phase: "phase_1.5"
  updated_at: "{now}"
```
