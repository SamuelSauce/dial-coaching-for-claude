# Dial Coaching

Dial Coaching helps you review your food logs and macro targets, recorded weight trends, workout history, and active program in Claude. Ask for a quick daily check-in or a weekly review of your progress and next steps. Check-ins use a fresh snapshot from the Dial account you already use.

## Connect Dial

If Dial is already connected in Claude, ask for a check-in. A successful read verifies your connection, even if your logs are sparse.

To connect for the first time, open **Dial Coaching → Connectors → Dial** and follow the prompts to approve access to your existing Dial account. If the connector is missing from the plugin page, use the [Dial listing in Claude](https://claude.ai/directory/connectors/dial). Your existing Dial permissions and subscription determine which data and actions are available.

If Claude reports that your connection needs attention, follow its connection prompt and retry the read. If the connection works but logs you expected are missing, check that the account matches the one you use in Dial and that your logs have synced. [Dial connection support](https://dial.macromatic.space/support)

## Try a check-in

- “Check whether Dial Coaching can read my Dial data.”
- “Give me my daily Dial check-in for today.”
- “Review my week in Dial and suggest one adjustment for next week.”

Daily check-ins read your data. A weekly review can recommend changes. Claude asks you to approve the specific change before saving it through a supported Dial action.

## Schedule a check-in

After a successful check-in, ask Claude to schedule it. Claude can use your saved Dial coaching cadence, times and time zone when those settings are available. If your Claude plan and surface offer scheduling, review the timing in Claude’s **Schedule** prompt. Use the existing task for that cadence if one is already set up. Scheduled check-ins read a fresh Dial snapshot and provide coaching without saving changes to Dial. You can also run either check-in on demand. [Claude Scheduled tasks](https://claude.ai/scheduled-task)

## Data and permissions

Claude requests the available snapshot from the Dial connector at `https://dial.macromatic.space/mcp` and uses the returned records to prepare your check-in. Claude can read the coaching plan for scheduling preferences and can prepare a nutrition target proposal when you want to consider a change. If you approve a supported weekly change, Claude sends the relevant structured values to Dial. The plugin contains instructions and a reference to the Dial connector. It runs no local code, keeps no separate data store, and sends no data to any additional service. Dial account records follow Dial’s retention policies. Claude manages conversations and scheduled task instructions under its own settings and policies. [Dial connection privacy](https://dial.macromatic.space/privacy) · [Anthropic privacy](https://www.anthropic.com/legal/privacy-policy)
