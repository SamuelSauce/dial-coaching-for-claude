---
name: review-week
description: Review seven days of Dial nutrition, weight, and workout progress and present supported adjustments for approval.
---

Call Dial's `get_coaching_check_in_snapshot` with `{}`. Use the plan's time zone and prioritize its focus.

- Use `nutritionSummary.previousSevenDays` for nutrition. Give logging coverage and, where useful, compare logged-day averages with current calorie and macro targets. Keep partial coverage visible and distinguish days with no entries from days with unavailable data.
- Give the reported weekly weight change in pounds when available. If Dial returns no change figure, say the trend is unavailable. A single weekly change alone cannot establish a sustained trend.
- Summarize completed workouts from the returned period and name the active program when synced. Distinguish planned, completed, and unlogged workouts. Use the program status and history completeness to explain gaps.

Close with one practical next step. If evidence is sparse or progress appears consistent with the user's goal, suggest keeping the current targets. Base any suggested target change on the user's existing Dial goal, sufficient logging, and a sustained trend that diverges from the goal. Keep guidance about the person's Dial logs and goals.

If the snapshot tool does not appear initially, use Claude's normal connected-tool discovery when available. If the read fails, describe the issue the surface or Dial actually reports and follow the Dial Coaching setup skill for connection or authorization problems. If Dial is connected and this surface offers only `get_coaching_progress`, give a partial review using the periods and data it returns. If no live read succeeds, say Dial data is unavailable for this run.

Scheduled reviews use reads only. Report any read issue in the task result. If an adjustment is worth exploring, invite the user to continue in an interactive conversation.

## Save a nutrition target change after approval

Use this flow when the user wants to consider saving a nutrition target change in the current conversation. If the connector cannot prepare or apply targets, explain the available next step in Dial.

1. Read `get_coaching_progress` for the current plan revision and any pending proposal. Use a matching current proposal when one already exists. If there is a different pending proposal, tell the user before preparing a replacement.
2. If the evidence supports a coaching adjustment and the tools are available, use `prepare_nutrition_targets` with `source: coach_recommendation`, the current revision (or `0` if no plan exists), a new operation ID, the reason, and either calories or complete targets. This prepares a proposal without updating targets. Reuse the operation ID for a retry of the same operation.
3. Present the proposal's exact before-and-after values and ask whether to save it. Apply it with `decide_nutrition_targets` and `decision: accept` only after the user approves those exact values. Use the proposal ID, the latest plan revision, and a new operation ID. If the proposal or its values changed, show the current values and ask for approval again. Report a save only after Dial confirms it.
