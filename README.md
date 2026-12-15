# Genie One Release Radar

A weekly email of Databricks changes that affect **your** platform.

Databricks publishes hundreds of release notes each quarter. This project uses two
**Genie One skills** and two **scheduled tasks** to:

1. **Profile** what your company actually uses (Lakebase, ABAC, serverless, runtime
   versions, served models, Terraform and more) by running read-only SQL against
   system tables. You save the profile as a Genie One memory from chat.
2. **Scan** the Databricks release notes RSS, upcoming changes, the blog, GitHub tool
   releases and the web.
3. **Filter** the news against the profile and email a short digest:
   - 🔴 **Action needed**: upcoming breaking changes, deprecations, pricing changes,
     and end of support for runtimes or models you use
   - 🟢 **New for what you use**: GA and preview releases for features you rely on
   - 🔵 **Worth a look**: features next to what you use, or that match your stated interests

It needs no tables, jobs, apps or MCP servers. Everything runs inside Genie One.

```
┌──────────────────────────── Genie One ─────────────────────────────┐
│                                                                    │
│  Chat (you) ─────► /workspace-architecture-profile                 │
│                      │  read-only SQL on system.* tables           │
│                      ▼                                             │
│                memory: "Release Radar: Workspace Profile"  ◄─ save │
│                      │                       (chat only)           │
│                      │ read-only                                   │
│  Weekly task ────► /databricks-release-radar                       │
│                      │  release notes, What's coming, blog, GitHub │
│                      │  fixed 7-day window, so no repeats or state │
│                      ▼                                             │
│                email digest (+ chat thread, PDF)                   │
│                                                                    │
│  Monthly task ───► profile check: emails changes + proposed        │
│                    profile, and you reply "save it" in the thread  │
└────────────────────────────────────────────────────────────────────┘
```

## Repository layout

```
skills/
  workspace-architecture-profile/   Skill 1: detects features and saves the profile memory
    SKILL.md
    references/detection_queries.md   10 read-only, aggregated system table queries
    references/feature_catalog.md     maps signals to features and release-note watch terms
    references/memory_format.md       fixed memory structure that skill 2 reads
  databricks-release-radar/         Skill 2: fetches, filters and writes the email
    SKILL.md
    references/sources.md             feed URLs and source priority
    references/email_template.md      email layout
prompts/
  01_first_run_profile.md            build the first profile in chat
  02_create_scheduled_tasks.md       create the weekly and monthly scheduled tasks
```

## Prerequisites

- A Databricks workspace with **Genie One**, with web search enabled (it's on by default).
- System tables enabled for the account, and `SELECT` access for the user who owns the
  scheduled tasks:

  | Schema | Used for |
  |---|---|
  | `system.billing` | billed products, serverless and Photon usage (strongest signal) |
  | `system.access` | audit services, feature-defining actions and client tools |
  | `system.compute` | runtime versions and SQL warehouse types |
  | `system.serving` | served model names, for model retirement notices |
  | `system.information_schema` | table types and formats, row filters, column masks, tags |

  An admin can grant these, for example:

  ```sql
  GRANT USE CATALOG ON CATALOG system TO `release-radar-users`;
  GRANT USE SCHEMA, SELECT ON SCHEMA system.billing TO `release-radar-users`;
  GRANT USE SCHEMA, SELECT ON SCHEMA system.access  TO `release-radar-users`;
  GRANT USE SCHEMA, SELECT ON SCHEMA system.compute TO `release-radar-users`;
  GRANT USE SCHEMA, SELECT ON SCHEMA system.serving TO `release-radar-users`;
  ```

  Missing access doesn't stop the skill. The affected queries are skipped and listed
  as **coverage gaps** in the profile and in the email footer.

## Setup

### 1. Install the skills

Install both skill folders, `skills/workspace-architecture-profile` and
`skills/databricks-release-radar`, with one of these options.

**Option A: let Genie Code install them from GitHub (simplest, no download).**
Open Genie Code in your workspace and paste:

```text
Install the two skills from https://github.com/JHampson/genie-one-release-radar
as my personal skills.

For each folder under skills/ (workspace-architecture-profile and
databricks-release-radar), create a skill with the same name and copy SKILL.md and
every file under references/ exactly as they are. Don't rewrite, summarise or merge
the files, because the skills rely on their exact wording, queries and tables.

When you're done, list each installed skill with its files and their sizes.
```

Check that each skill has all its files: `workspace-architecture-profile` has
`SKILL.md` plus 3 reference files, and `databricks-release-radar` has `SKILL.md` plus
2. To update later, run the same prompt again, adding *"replace the existing skills"*.

**Option B: upload in the UI.**
In Genie One, go to **Customizations → Skills → New → Upload Skills** and upload the
`skills/` folder from a clone or download of this repo. Both skills are picked up
because each folder has a `SKILL.md`.

**Option C: Databricks CLI (personal skills).**

```bash
databricks workspace import-dir skills/workspace-architecture-profile \
  "/Workspace/Users/<you@company.com>/.assistant/skills/workspace-architecture-profile"
databricks workspace import-dir skills/databricks-release-radar \
  "/Workspace/Users/<you@company.com>/.assistant/skills/databricks-release-radar"
```

**Option D: for the whole workspace (admins).**
Import the skills into `/Workspace/.assistant/skills/` instead, so every user with view
permission sees them. You can also publish them to a Unity Catalog schema with
**Share** (Beta), so users can install them from **Browse skills**.

Check the install by typing `/` in Genie One chat. Both skills should be listed.

### 2. Build the first profile

Run the prompt in [`prompts/01_first_run_profile.md`](prompts/01_first_run_profile.md).
Choose the **scope**: the whole account, this workspace, or named workspaces. The
choice is saved in the profile and reused by the monthly check. Fill in your
**company interests** (industry, priorities, planned adoption) and any
**manual notes**, which record things system tables can't show, such as "the compliance
security profile is enabled". Check the detected features and correct anything that's
wrong.

Run this **in chat**, because scheduled tasks can't save memories. Make sure the
response says the profile was **saved**.

### 3. Create the scheduled tasks

Run the prompt in [`prompts/02_create_scheduled_tasks.md`](prompts/02_create_scheduled_tasks.md).
It creates:

| Task | Schedule | Output |
|---|---|---|
| Release Radar – Weekly Digest | Mondays 08:00 | digest email |
| Release Radar – Monthly Profile Check | 1st of the month 07:00 | email listing profile changes, plus a proposed profile |

Open **Schedules → Release Radar – Weekly Digest → Run now** to test it. Genie One
emails the task owner the final response of each run, with a PDF attached.

When the monthly check finds changes, open its run thread and reply **"save it"** to
store the proposed profile. Replying in the thread is interactive, so the memory can
be saved there.

## Customising

| To change | Edit |
|---|---|
| What the digest considers relevant | the **Company interests** and **Manual notes** sections of the profile memory (ask Genie One to update them) |
| How features are detected or which release-note terms they match | `skills/workspace-architecture-profile/references/feature_catalog.md` |
| News sources, such as industry or partner feeds | `skills/databricks-release-radar/references/sources.md` |
| The digest layout or length | `skills/databricks-release-radar/references/email_template.md` |
| How often it runs | the scheduled task in **Schedules** |

After editing a skill file, upload it again or re-import it.

Products get renamed often (for example AI Gateway → Unity Gateway, Delta Sharing →
OpenSharing, DLT → Spark Declarative Pipelines). When a rename happens, add the new
name to the feature's **watch terms** in the catalog.

## How it works

**Read-only by design.** Genie One has read-only SQL, and **scheduled tasks can read
memories but not write them**. So there's only one memory, and it's written only
from chat:

- `Release Radar: Workspace Profile`: adopted features with level and evidence, runtimes,
  models, tools, adjacent opportunities, CSP status, company interests and manual notes.

**Primary sources first, interest searches second.** The skill tries the Databricks
release notes RSS feed (`docs.databricks.com/<cloud>/en/feed.xml`) first. Genie One
can't read RSS directly, so it usually falls back to targeted web searches of the
monthly release notes page and the What's coming page, whose items have dated
headings and `#anchors`. These come out of a separate **source budget** (4 searches),
so they never use up the 5 **interest** searches. Any item without a reliable date is
dropped.

**No duplicates, no nagging, no state.** Each weekly run covers exactly the 7 full
days before the run date, so consecutive runs never overlap. Upcoming changes,
end-of-support and retirement notices appear at most twice: once in the week they're
published, and once as a ⏰ reminder in the run whose 7-day *reminder band*
(24 to 30 days ahead) contains their effective date. On a weekly schedule, each date
falls in exactly one band.

## Limitations

- **Workspace scope can't filter everything.** Billing, audit, compute and serving
  queries are filtered by workspace. Table metadata, row filters, column masks and tags
  come from `information_schema`, which covers the whole metastore, so they're marked
  `(metastore-wide)`.
- **Audit log queries can be slow.** They take 1 to 3 minutes per query even for a single
  workspace in a very large account. With account scope across many workspaces, the skill
  shortens the audit windows to 7 days.

- **The profile only covers what the task owner can see.** System tables return only
  rows the querying user has access to. A user with limited grants gets a partial
  profile, shown under coverage gaps.
- **Memory is per user.** Each user who runs the tasks has their own profile.
- **Scheduled tasks can't write memory.** Profile changes found by the monthly check
  are only saved when you reply "save it" in the run's thread. A missed or late weekly
  run isn't caught up, because there's no record of the last run. Use an ad hoc chat
  run for that week, such as *"/databricks-release-radar for 1–7 December"*.
- **Genie One can't read RSS feeds directly.** The skill falls back to web search of the
  release notes pages. That works, but coverage is only as good as the search results.
  For guaranteed completeness, a small scheduled job could load `feed.xml` into a table
  for the skill to read with SQL.
- **Some features have no system table signal.** Examples are Auto Loader, Lakeflow
  Designer and the compliance security profile. Record them under **Manual notes**.
- **Signal names can change.** Check the `billing_origin_product` and audit
  `service_name` values in the catalog against your workspace. New values show up
  under **Unmapped signals** in the profile so you can add them.
- **Azure** has no docs.databricks.com RSS feed. The skill uses the AWS feed (most notes
  apply to every cloud) and checks the Azure release notes page on learn.microsoft.com.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Skills don't appear when you type `/` | Check the install path and that each folder contains `SKILL.md`. Turn off unused skills (the limit is 100 skills in chat at once). |
| The profile has many coverage gaps | Grant the system schemas listed in the prerequisites to the task owner. |
| The digest is empty every week | Check that the profile's watch terms cover your features, and add company interests. |
| The digest repeats items | Check that the task runs exactly once a week. The 7-day window assumes a weekly schedule. For other schedules, see step 1 of the radar skill. |
| The email says "setup needed" | No profile memory was found. Run `prompts/01_first_run_profile.md` in chat and confirm it was saved. |
| The monthly check says the memory wasn't updated | That's expected. Reply **"save it"** in the run's thread. |
| The email includes "I ran these steps…" | The task instructions must say the final response is only the email. Copy them from `prompts/02_create_scheduled_tasks.md`. |

## Disclaimer

This is a personal, community project. It isn't an official Databricks product and
isn't supported by Databricks. Feature names, system table columns and billing or
audit values change over time, so check the detection queries against your own
workspace before relying on the results.

## Licence

[Apache License 2.0](LICENSE)
