# Prompt 2: create the scheduled tasks (run once in chat)

Paste this into Genie One chat. Replace `<TIMEZONE>` with your timezone, for example
`Europe/London` or `America/New_York`. Genie One may ask follow-up questions about the
timing before it creates the tasks.

```text
Create two scheduled tasks for me.

Task 1
- Title: Release Radar – Weekly Digest
- Schedule: every Monday at 08:00, timezone <TIMEZONE>
- Instructions:
  Use the /databricks-release-radar skill to produce this week's Databricks release digest
  for our platform. Read the "Release Radar: Workspace Profile" and
  "Release Radar: Digest State" memories. If the profile is missing or older than
  35 days, run /workspace-architecture-profile first. Cover everything published since
  the last run. Update the Digest State memory before you finish. Your final response
  must be only the finished email from the skill's template.

Task 2
- Title: Release Radar – Monthly Profile Refresh
- Schedule: the first day of every month at 07:00, timezone <TIMEZONE>
- Instructions:
  Use the /workspace-architecture-profile skill to refresh our workspace architecture
  profile from system tables and save it to the "Release Radar: Workspace Profile"
  memory. Reuse the Scope saved in the existing profile, and keep the Company
  interests and Manual notes sections unchanged. Your final response is a short email
  listing features that were added, dropped or changed level since the last profile,
  plus any coverage gaps, note conflicts and catalog suggestions.
```

## Test the tasks immediately

Open **Schedules**, choose **Release Radar – Weekly Digest** and click **Run now**.
Check that:

1. The run thread ends with the email and nothing else.
2. You receive the email.
3. A memory called `Release Radar: Digest State` now exists.

Run it a second time. The second email should leave out the items the first one sent.

## Ad hoc questions

The skill also works in a normal chat:

```text
/databricks-release-radar What changed in the last 30 days that affects our Lakebase and ABAC setup?
```

When you run it outside the scheduled task, add *"don't update the Digest State memory"*
if you don't want this run to stop those items from appearing in the next weekly email.
