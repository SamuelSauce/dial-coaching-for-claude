---
name: connect-dial
description: Set up Dial Coaching, check an existing Dial connection, or help schedule requested daily and weekly check-ins in Claude.
---

## Verify the connection

Look for Dial's `get_coaching_check_in_snapshot` using normal connected-tool discovery if needed. If it is available, call it with `{}`. A successful snapshot verifies access even when logs are sparse. Use that snapshot for any check-in requested in the same conversation. Confirm the connection in one line when setup was the only request.

If a read cannot run, give the next step that matches what Claude or Dial reports.

- Connector absent or turned off: have the user enable Dial for the conversation or open **Dial Coaching → Connectors → Dial**. The [Dial directory listing](https://claude.ai/directory/connectors/dial) is the direct link.
- Authorization required or expired: have the user choose **Connect** or **Reconnect** and use their existing Dial account through the normal approval flow.
- Organization, permission, or Dial Pro restriction: explain the reported block. Use the existing Claude and Dial approval or entitlement flow if the user wants to resolve it.
- Connector connected but the snapshot tool is missing: explain that this conversation cannot run a live check-in. Use a surface that exposes the snapshot tool. A missing tool alone does not establish that the user's sign-in expired.
- Temporary service or network error: explain that Dial could not be reached and offer to retry.

Once a required step is complete, verify with a fresh snapshot before continuing. Ask only for information or action the user can provide in the normal Claude or Dial flow.

## Schedule on request

Start only after a successful live snapshot and an explicit request for recurrence. Use any cadence, day, time or zone the user stated. If timing details are missing and Dial offers `get_coaching_progress`, read it to fill those details from the enabled coaching plan:

- `cadence: weekly` means a weekly review. `daily` and `max` mean daily check-ins plus a weekly review. An explicit request for one cadence takes precedence.
- For the daily time use `dailyReminderHour` and `dailyReminderMinute`, falling back to `reminderHour` and `reminderMinute` for a daily cadence whose separate time is absent. For the weekly time use `reminderHour` and `reminderMinute`. `reviewWeekday` uses ISO weekdays, with Monday as 1 and Sunday as 7.
- Use the coaching plan's IANA time zone, defaulting to the snapshot's `plan.timeZone` if needed. Ask only for details still missing.

Check for an existing daily or weekly Dial task in [Scheduled](https://claude.ai/scheduled-task). Reuse a matching task or use the native edit flow for a requested change. If you cannot inspect existing tasks, have the user check Scheduled before creating another.

When this Claude surface supports scheduling, use its normal review and Schedule action. Include the cadence, local time and zone, a fresh `get_coaching_check_in_snapshot({})` read per run, and the corresponding daily or weekly workflow. Keep scheduled runs read-only and report access errors in the task result. Leave target changes for interactive review and approval. Report a schedule as active only after Claude confirms it. If scheduling or Dial access is unavailable on the surface, offer on-demand check-ins after Dial access is available.
