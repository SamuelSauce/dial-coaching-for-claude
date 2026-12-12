---
name: run-daily
description: Run a read-only Dial daily coaching check-in using today's food logs, macro targets, weight trend, and workouts.
---

Call Dial's `get_coaching_check_in_snapshot` with `{}`. Use the dates and plan time zone returned by Dial.

In a few lines, prioritize the plan's focus and cover:

- Food and macros. Compare today's logged calories, protein, carbohydrates, and fat with the current targets when available. Label totals as logged so far. Distinguish a day with no entries from unavailable data, and mention missing targets separately.
- Weight. Give the reported weekly change in pounds when available. If Dial returns no change figure, say the trend is unavailable.
- Training. Name the active program when synced and summarize today's completed and scheduled entries when available. Keep planned, completed, and unlogged entries distinct. Use the program status and history completeness to explain gaps.

Close with the single most useful action the user can take today. Keep on-demand and scheduled daily runs read-only.

If the snapshot tool does not appear initially, use Claude's normal connected-tool discovery when available. If the read fails, describe the issue the surface or Dial actually reports and follow the Dial Coaching setup skill for connection or authorization problems. If Dial is connected and this surface offers only `get_coaching_progress`, give a partial check-in using the dated data it returns. If no live read succeeds, say Dial data is unavailable for this run. In a scheduled run, report the issue in the task result.
