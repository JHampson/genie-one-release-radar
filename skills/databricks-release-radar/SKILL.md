---
name: databricks-release-radar
description: Finds the latest Databricks release notes, upcoming changes, blog posts and tool releases (via feeds where readable, otherwise targeted web search), filters them against the saved workspace profile memory, and writes a personalised email digest that separates action-needed items from improvements and opportunities. Use for scheduled release digests, or when asked "what's new for us", "what changed this week" or "any breaking changes affecting us".
---

# Databricks Release Radar

Produce a short, personalised digest of Databricks changes that matter to *this*
company. The scheduled task emails your final response to the user, so the final
response must be the finished email and nothing else.

## Inputs (from memory)

1. **`Release Radar: Workspace Profile`** is required. It's written by the
   `workspace-architecture-profile` skill.
   - If it's missing, or its `Updated:` date is more than 35 days old, run the
     `workspace-architecture-profile` skill first, then continue.
2. **`Release Radar: Digest State`** is optional. It holds the last run date, the
   items already sent and the long-dated items already announced (format below).

## Steps

### 1. Set the time window

- **Start**: the `Last run` date from Digest State. If that's missing, use 7 days ago.
  Never go back more than 14 days.
- **End**: today.
- If the user's request names a different window (for example "last 30 days"), use
  that instead.

The window applies to **publication dates**. Upcoming-change items have a second,
**effective-date** rule (step 4).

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

Then remove any item whose `key` appears in **Sent items** in Digest State.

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
retirements:

- Include one if it's newly published in the window, **or** if its `effective` date
  is within the next **60 days** and it isn't yet in **Announced** with a
  `reminded` mark.
- An item is announced at most twice: once when it's first seen, and once as a
  reminder when it's within 60 days of taking effect. Mark reminders
  `⏰ Reminder: effective <date>`.
- An item that's already been reminded, or is more than 60 days out and already
  announced, is dropped.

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

### 6. Update Digest State

Save the memory `Release Radar: Digest State`, replacing the earlier version:

```text
RELEASE RADAR: DIGEST STATE (format v2)
Last run: <YYYY-MM-DD>
Sent items (last 3 runs):
- <run date> | <key>
- ...
Announced (long-dated, keep until effective date passes):
- <key> | eff <YYYY-MM-DD> | first <YYYY-MM-DD> | reminded <YYYY-MM-DD or ->
```

- **Sent items:** add every item in today's email, including items behind "+N more",
  and remove entries from runs older than the last 3.
- **Announced:** add or update every long-dated item that was sent. Remove an entry
  once its effective date has passed.
- If Digest State is still in format v1 (`Sent links`), convert it. Keep each URL as
  a key, and add `Announced:` with `- none`.
- Save this **before** writing the final response. Duplicate filtering depends on it.

### 7. Respond

Your final response is the email body from the template, with no preamble, no
explanation of your steps, and no raw feed content.
