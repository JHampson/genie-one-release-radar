# Prompt 2: create the scheduled tasks (run once in chat)

Do this after you've saved the profile in chat with
[`01_first_run_profile.md`](01_first_run_profile.md).

**Scheduled tasks can read memories but can't write them.** So:
- The **weekly digest** is stateless. Each run covers the previous 7 full days, so
  consecutive runs never overlap.
- The **monthly profile check** can't save the profile. It emails the changes and a
  proposed profile. To save it, open the run's thread and reply **"save it"**.

Paste this into Genie One chat. Replace `<TIMEZONE>` with your timezone, for example
`Europe/London` or `America/New_York`. Genie One may ask follow-up questions about the
timing before it creates the tasks.

```text
Create two scheduled tasks for me.

Task 1
- Title: Release Radar – Weekly Digest
- Schedule: every Monday at 08:00, timezone <TIMEZONE>
- Instructions:
  Use the /databricks-release-radar skill to produce the Databricks release digest
  for our platform, covering the 7 full days before today. Read the
  "Release Radar: Workspace Profile" memory, but don't try to save or update any
  memory. If the profile is missing, send only the skill's "setup needed" email.
  Your final response must be only the finished email from the skill's template.

Task 2
- Title: Release Radar – Monthly Profile Check
- Schedule: the first day of every month at 07:00, timezone <TIMEZONE>
- Instructions:
  Use the /workspace-architecture-profile skill to rebuild our workspace architecture
  profile from system tables and compare it with the saved
  "Release Radar: Workspace Profile" memory. Reuse the saved Scope, and keep the
  Company interests and Manual notes sections unchanged. Don't try to save memory,
  because this is a scheduled run. Your final response is a short email with features
  that were added, dropped or changed level, coverage gaps, note conflicts and
  catalog suggestions, followed by the proposed profile, or "No material changes" if
  nothing important changed.
```

## Test the tasks immediately

1. Open **Schedules → Release Radar – Weekly Digest** and click **Run now**. Check
   that the run thread ends with just the email, and that you receive it.
2. Open **Schedules → Release Radar – Monthly Profile Check** and click **Run now**.
   The email should list the changes and end with the proposed profile and
   *"To save this profile, reply 'save it' in this thread."*
3. In that run's thread, reply **save it**. Then ask *"Show me the Release Radar:
   Workspace Profile memory"* to confirm it has today's `Updated:` date.

## Ad hoc questions

The radar skill also works in a normal chat, for any period:

```text
/databricks-release-radar What changed in the last 30 days that affects our Lakebase and ABAC setup?
```

Ad hoc runs don't change anything, so they never affect the weekly email.
