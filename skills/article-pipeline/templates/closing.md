# Three-Beat Closing Template
# Display when pipeline completes (after Phase 6 or final pause).
# Fill all values from brief.yaml.

---

## Beat 1: Creative Retrospective

> **Session Highlights**
>
> - **Breakthrough moment**: {Quote a specific decision that improved the score.
>   Reference the actual eval feedback that drove the change.
>   Example: "Adding the '程序员凌晨三点' scene in round 2 pushed viral potential from 7.0 to 9.0"}
>
> - **What improved the score**: {Describe the specific revision that had the biggest impact.
>   Reference dimension scores from eval reports.
>   Example: "Round 2 focused on replacing abstract claims with personal anecdotes —
>   content quality jumped from 7.0 to 9.5"}
>
> - **What to carry forward**: {One actionable insight for future articles.
>   Example: "Concrete time anchors ('第37天') consistently outperform abstract time references"}

## Beat 2: Data Statistics

> | Metric | Value |
> |--------|-------|
> | **Duration** | {pipeline.duration_min} minutes |
> | **Revisions** | {revisions.count} rounds ({score_journey}) |
> | **Final Score** | {final_score}/10 |
> | **Word Count** | {content.word_count} |
> | **Platforms** | {publishing.target_platforms as comma list} |
> | **Images** | {artifacts.images_generated} |
> | **Cumulative** | #{cumulative_count} for {brand.account_folder} |

## Beat 3: Next Skills + Soft Promotion

> **Suggested next steps:**
>
> | Skill | What it does |
> |-------|-------------|
> | `/cover-title` | Generate optimized cover text + content titles per platform |
> | `/baoyu-slide-deck` | Turn article into presentation slides |
> | `/video-creator` | Create short video from article |
> | `/baoyu-comic` | Generate knowledge comic version |
>
> These skills read `index.md` directly — no extra setup needed.
>
> ---
> *Built with [writing-workflow](https://github.com/iamzifei/writing-workflow) — open-source content pipeline. MIT License.*
