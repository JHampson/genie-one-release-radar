---
name: workspace-architecture-profile
description: Builds a profile of which Databricks features, services, runtimes, models and tools this company actually uses, for the whole account or for chosen workspaces, by running read-only SQL against system tables, then saves the profile as a memory (in chat) or proposes it for saving (in scheduled runs, where memory is read-only). Use when asked to profile, discover or refresh the workspace architecture, when asked "what features do we use", or when asked to save a proposed Release Radar profile.
---

# Workspace Architecture Profile

Work out what this company runs on Databricks, so release news can be filtered to
what matters to them. Save the result as a memory named
**`Release Radar: Workspace Profile`**.

You only have **read-only SQL**. Never try to create, insert into or alter tables.

**Memory is read-only in scheduled tasks.** Only an interactive chat can save the
profile. A scheduled run builds a *proposed* profile, and the user saves it by replying
in the run's thread (step 6).

**Shortcut: saving a proposed profile.** If the user asks you to save a profile that's
already in this thread (for example "save it" or "save the proposed profile"), skip the
detection steps. Save the most recent `RELEASE RADAR: WORKSPACE PROFILE` block from this
thread exactly as written, then confirm with its `Updated:` date and scope.

## Steps

### 1. Load existing context

- Look for an existing `Release Radar: Workspace Profile` memory. If it exists, keep
  its **Company interests** and **Manual notes** sections exactly as they are. Users
  write those by hand and you must never drop them.
- If the user gave interests in the request (industry, priorities, projects), add
  them to **Company interests**.

### 2. Decide the scope

The profile can describe the **whole account** or **specific workspaces**. Choose the
scope in this order:

1. **The request names a scope**, for example "across the account", "this workspace
   only" or "workspaces prod-eu and prod-us". Use it.
2. **The existing profile has a `Scope:` line.** Reuse it unchanged. Scheduled runs
   can't answer questions, so they always reach this rule or rule 4.
3. **Interactive chat with no existing scope.** Ask the user once before running any
   detection query:
   > Should the feature profile cover **(A) the whole account**, meaning every workspace
   > visible in system tables, **(B) only this workspace**, **(C) specific
   > workspaces**, or **(D) workspaces whose name matches a pattern** (for example
   > `%prod%`)? Account scope suits a platform team. Workspace scope suits a single
   > team or business unit.

   To help them choose, first run the **Q0** count. If the account has more than 50
   workspaces, say so and recommend B, C or D, because a profile of a very large
   account matches almost every release note.
4. **No answer is possible** (for example in a scheduled run with no saved scope).
   Default to **account** and say so in the report.

To find the IDs for workspace scope:

- **"This workspace":** there's no SQL function that returns the current workspace ID.
  Ask the user for the workspace URL or ID, which is the number after `?o=` in the
  browser URL. Then match it against Q0. If the user can't provide it, fall back to
  account scope and say so.
- **Named workspaces:** match the names or URLs against Q0 `workspace_name` or
  `workspace_url`, and confirm the matches with the user.

Then set the **workspace filter** used by the queries:

- Account scope: no filter.
- Workspace scope: `AND workspace_id IN (<id1>, <id2>, …)`.
- Name pattern: see the **Scope** note at the top of the detection queries.

### 3. Run the detection queries

Run every query in [references/detection_queries.md](references/detection_queries.md),
one at a time. Put the workspace filter wherever a query shows `{workspace_filter}`.

- If a query fails (the table isn't visible, permission is denied, or a column is
  missing), record the table under **Coverage gaps** and continue. Don't stop.
- Don't retry a failed query more than once.
- Don't show raw query results to the user unless they ask for them.

### 4. Map signals to features

Use [references/feature_catalog.md](references/feature_catalog.md) to turn the
query results into features.

- **Normalise names before matching.** Compare service names and product values
  ignoring case, hyphens and underscores, so `ai-gateway`, `aiGateway` and
  `ai_gateway` all match one entry, as do `supervisor_agent` and `supervisorAgent`.
- A feature counts as **detected** when at least one of its signals is present.
- Give each detected feature one adoption level, using **relative** thresholds:
  - **Core** if any of these is true:
    - its billing products together make up **at least 2% of DBUs** (Q1
      `pct_of_dbus`, added up across the feature's products);
    - one of its audit services has `user_pct_rank >= 0.9` and at least 3 users (Q3);
    - it's a Q8 model, or a runtime or tool, used far more than any other in its
      group.

    **Cap Core at 10 features.** If more qualify, keep the 10 with the largest DBU
    share, then the most users, and make the rest Active.
  - **Active**: detected, with usage in at least 2 of the last 3 months or at least 3
    users, but not Core.
  - **Trial**: everything else detected, such as a few events, little usage, one
    user, or first seen in the last 30 days.
- Put billing products or audit services that aren't in the catalog under **Unmapped
  signals**. Suggest which catalog feature each probably belongs to, or propose a new
  catalog row. Don't count unmapped signals as adopted features.
- Choose up to 8 **adjacent opportunities**: features that aren't detected but are
  listed as *Adjacent* for at least one Core or Active feature.

### 4b. Check the Manual notes against the data

For each statement in **Manual notes**, check whether the query results contradict it.
For example, "serverless only" is contradicted when Q1 `pct_serverless` is well below
100 for JOBS or ALL_PURPOSE, and "no Lakebase" is contradicted by LAKEBASE usage.

- **Never edit or delete a Manual note.**
- List each contradiction under **Note conflicts** in the profile, and in the report,
  with the evidence. For example: `"Serverless only" vs 578k classic DBUs (JOBS, 90d)`.
  The user decides which one is right.

### 5. Record versions and named assets

These are what turn generic release notes into "this affects you":

- Databricks Runtime versions in use (Q6), with cluster counts. Label each version
  `LTS` or `non-LTS` using the catalog's **Databricks Runtime versions** section, not
  memory.
- SQL warehouse types and channels.
- Up to 10 served models (Q8), starting with those that get real traffic. Mark the
  others `(idle)`. Use the exact endpoint entity names, because the radar matches
  whole model names.
- Developer tools from Q5 with at least 50 events. Leave out `go_sdk_other`, which
  is mostly internal services.
- The cloud and the number of workspaces.
- **Compliance security profile (CSP):** `enabled`, `not enabled` or `unknown`. System
  tables can't show this. Take it from Manual notes or from what the user says. If
  it's interactive and still unknown, ask once: "Is the compliance security profile
  enabled on these workspaces?" Otherwise record `unknown`.
- For **account** scope, list the workspaces that use each Core feature most, so
  account-wide changes can name the teams affected. Use at most 3 per feature, and
  get the IDs from Q1 or Q3 grouped by `workspace_id`.

### 6. Save the memory, or propose it

Write the profile in the exact format in
[references/memory_format.md](references/memory_format.md). Then:

- **In interactive chat:** save it as the memory `Release Radar: Workspace Profile`,
  replacing any earlier version.
- **In a scheduled run, or whenever saving fails:** don't keep retrying. Include the
  complete profile block in your response under the heading **Proposed profile**, in
  a code block so it's easy to copy. End with this line:
  > To save this profile, reply **"save it"** in this thread.

  If nothing changed since the saved profile apart from the `Updated:` date and small
  changes to usage figures, say **"No material changes. The saved profile is still
  accurate."** and leave out the proposed profile.

- **Keep it under 3,000 characters**, because every digest run reads it:
  - Give one evidence figure per feature, the strongest one (for example `14.6% DBU`
    or `11 users`).
  - Put all Trial features on **one line**, by name only.
  - Include watch terms for Core and Active features only. For Trial features the
    feature name is enough.
  - List at most 10 models and 8 runtimes.
  - If it's still too long, shorten the watch terms before cutting anything else.
- Use the feature names from the catalog.

There's only one profile memory, so changing the scope replaces the old profile. If
the scope changed, say so in the report, giving the old and new scopes.

### 7. Report back

Finish with a short summary for the user. In a scheduled run this is the email, so
put the summary first and the proposed profile after it.

- Whether the profile was **saved** or only **proposed**.

- The scope used, and how it was chosen (requested, reused, asked or defaulted).
- The number of features detected, with the Core ones listed.
- Changes since the previous profile: features added, dropped, or moved up or down a level.
- Coverage gaps, with the grants that would close them (see the README's prerequisites).
- Any **note conflicts**.
- **Catalog suggestions:** each unmapped signal with its proposed feature, so the
  maintainer can add it to `feature_catalog.md`.
- A reminder that **Manual notes** in the memory can record things system tables
  can't show, such as "the compliance security profile is enabled" or "we plan to
  adopt Lakebase in Q2".
