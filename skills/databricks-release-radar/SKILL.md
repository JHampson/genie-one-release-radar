---
name: databricks-release-radar
description: Finds the latest Databricks release notes, upcoming changes, blog posts and tool releases (via feeds where readable, otherwise targeted web search), filters them against the saved workspace profile memory, and writes a personalised email digest without needing to write any state that separates action-needed items from improvements and opportunities. Use for scheduled release digests, or when asked "what's new for us", "what changed this week" or "any breaking changes affecting us".
---

# Databricks Release Radar

Produce a short, personalised digest of Databricks changes that matter to *this*
company. The scheduled task emails your final response to the user, so the final
response must be the finished email and nothing else.

**This skill never writes memory.** Memory is read-only in scheduled tasks, so the
skill avoids repeats with fixed, non-overlapping time windows instead of a record of
what was sent.

## Input (from memory, read-only)

**`Release Radar: Workspace Profile`** is required. Users save it in chat with the
`workspace-architecture-profile` skill.

- **If it's missing**, don't build a digest. Respond with only this short email:
  > **Release Radar: setup needed.** No workspace profile was found. Open Genie One
  > chat and run `/workspace-architecture-profile`, then save the profile. The next
  > scheduled digest will use it.
- **If its `Updated:` date is more than 45 days old**, carry on with it, and add
  "Profile is <n> days old. Refresh it in chat with /workspace-architecture-profile"
  to the email footer. Don't rebuild the profile during the digest run.

## Steps

### 1. Set the time windows

Fixed windows stop consecutive weekly runs from overlapping, with no state needed.

- **Publication window:** the **7 full days before today**, from `today − 7` to
  `today − 1` inclusive. Items published today wait for next week's run.
- **If the request names a period**, such as "last 30 days" or "since 1 December",
  use it instead. That's for ad hoc chat runs.
- **Reminder band:** upcoming changes whose **effective date** falls between
  `today + 24` and `today + 30` inclusive. With a weekly schedule, each item lands in
  this 7-day band in exactly one run, so it gets one reminder about 4 weeks before it
  takes effect.

If the schedule isn't weekly, set both windows to the schedule's interval (for
example 1 day for a daily task), so they still don't overlap.

### 2. Gather the items

Follow [references/sources.md](references/sources.md). There are two search budgets,
and they're kept separate:

- **Source budget, up to 4 searches or fetches.** Use it for the Databricks release
  notes, the What's coming page, GitHub releases for tools in the profile, and the
  blog. Try to read the feed URLs directly. If you can't read feeds, use web search
  aimed at the same pages instead. The search queries to use are in sources.md.
- **Interest budget, up to 5 searches.** Use it for the profile's **Company
  interests** and Core features. Never spend it on the primary sources.

**Every item needs a date.** For each item, record:

- `published`: the date it was released or announced, taken from the feed's
  `pubDate`, the section heading on the release notes page, or the article date.
- `effective`: for upcoming changes, end of support and retirements, the date the
  change takes effect, if it's stated.
- `key`: a stable identifier. Use the URL **including its `#anchor`** if it has one.
  Otherwise use the page URL plus the item title, lowercased with spaces replaced by
  `-`. Many items share one page (the What's coming page, the monthly release notes
  page), so a plain page URL is **not** enough to identify an item.

Treat a page's "last updated" date as **not** being an item date. If an item has no
reliable `published` date, drop it. The only exception is a 🔴 candidate, which you
keep and label `date unverified`.

Keep an item if its `published` date is inside the publication window, or if its
`effective` date is inside the reminder band. Drop everything else.

If a source fails, carry on and list it under "Sources unavailable" in the email footer.

### 3. Classify each item

Give each item one **type**, based on its link path, title and categories:

| Type | Clues |
|---|---|
| `breaking` | the link contains `whats-coming`; the title contains "breaking", "deprecat", "end of life", "end of support", "retire", "removed", "will no longer", "required", "default change" or "will soon be enabled by default" |
| `pricing` | "billed", "pricing", "charges", "SKU", "billing" |
| `ga` | "generally available", "GA" |
| `preview` | "Public Preview", "Beta", "Private Preview" |
| `model` | a model becoming available or being retired |
| `other` | anything else |

### 4. Match against the profile

Match each item's title, description and categories against the profile.

- **Feature watch terms** and **company interests**: case-insensitive substring
  matching is fine.
- **Model names: match whole names only.** "gpt-5" must not match "gpt-5-4" or
  "gpt-5-mini". Turn endpoint names into their marketing names with the alias rules
  in [references/sources.md](references/sources.md#model-name-aliases), then match
  the complete name. Treat a family-wide retirement (for example "all Claude 3.x
  models") as matching every listed model in that family.
- **Runtimes**: match the exact `major.minor` version. A moving alias such as `18.x`
  matches any 18.* release note, but not an end-of-support notice for a specific
  minor version.

Put each item into one group:

- 🔴 **Action needed**: `breaking` or `pricing` items that match an adopted feature,
  a runtime or model in use, or a billed product.
- 🟢 **New for what you use**: `ga`, `preview` or `other` items that match a
  **Core** or **Active** feature.
- 🔵 **Worth a look**: items that match an **adjacent opportunity**, a **Trial**
  feature, or the **company interests**. Show at most 5, choosing the most significant
  (GA before preview).
- **Drop** everything else.

**Long-dated items.** These rules apply to upcoming changes, end of support and
retirements. Each one appears at most twice, with no state needed:

1. In the run whose publication window contains its `published` date, as a normal item.
2. In the run whose reminder band contains its `effective` date, marked
   `⏰ Reminder: effective <date>`. If both happen in the same run, show it once with
   the reminder mark.

An item with no stated effective date gets no reminder.

**Other rules:**

- Compliance security profile items: use the profile's `CSP:` line. With `enabled`,
  treat them normally. With `not enabled`, drop them. With `unknown`, put at most one
  CSP item in 🔵, and note that CSP status is unknown.
- Region availability items count only if they mention the cloud in the profile.
- If several items cover the same capability (for example a release note and a blog
  post), merge them into one entry and keep the most authoritative link.

### 5. Write the email

Follow [references/email_template.md](references/email_template.md) exactly.

- Each entry gets a title link and one line on **why it matters to this company**,
  citing the profile evidence. Example: "You run 34 clusters on 15.4 LTS."
- With **account** scope, name the affected workspaces when the profile lists them
  under **Top workspaces**. For example: "Lakebase is Core in prod-eu and prod-us."
- Sort 🔴 by `effective` date (soonest first; undated last), then by the adoption
  level of the matched feature (Core, then Active, then Trial).
- **Limits:** at most 6 🔴, 6 🟢 and 5 🔵 items, and about 600 words in total. Add
  "+N more" with the release notes link for anything cut.
- If nothing relevant was found, still send the short "no relevant changes" version
  from the template, so the user knows the task ran.

### 6. Respond

Your final response is the email body from the template, with no preamble, no
explanation of your steps, and no raw feed content. Don't try to save any memory.
