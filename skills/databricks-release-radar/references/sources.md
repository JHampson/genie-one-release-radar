# Sources

Gather the sources in this order. Pick the cloud from the profile's `Cloud:` field.

**If you can't read feeds directly**, which is the usual case in Genie One, use the
**web-search fallback** given for each source. Fallback searches come out of the
*source budget* (4), not the *interest budget* (5).

## 1. Databricks release notes RSS (primary)

This is one feed with one `<item>` per release note. It covers product release notes,
upcoming changes (`whats-coming`), Databricks Runtime, serverless, Databricks SQL,
AI/BI, Lakebase, Unity Gateway, Data Classification and Lakewatch. Each item has
`<title>`, `<link>`, `<pubDate>`, `<description>` and `<category>` elements.

| Cloud | Feed |
|---|---|
| AWS | https://docs.databricks.com/aws/en/feed.xml |
| GCP | https://docs.databricks.com/gcp/en/feed.xml |
| Azure | No docs.databricks.com feed. Use the **AWS feed** (most notes apply to every cloud) and check https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/ for Azure-only items. |

Useful link paths for classification:
- `/release-notes/whats-coming`: upcoming changes and removals. Always classify as `breaking`.
- `/release-notes/runtime/`: Databricks Runtime maintenance and new versions.
- `/release-notes/serverless`: serverless compute versions.
- `/sql/release-notes`: Databricks SQL.
- `/ai-bi/release-notes`: dashboards and Genie.

The feed is large (more than 1,000 items). Read the items in order, newest first, and
stop at the first item older than the window start.

**Web-search fallback (2 searches):**
1. The monthly product release notes page,
   `https://docs.databricks.com/<cloud>/en/release-notes/product/<YYYY>/<month>`, for
   example `…/aws/en/release-notes/product/2026/december`. Search for
   `Databricks release notes <Month YYYY>`. Each item sits under a dated heading
   (`December 14, 2026`) with its own `#anchor`. Use the heading date as `published`,
   and the URL plus `#anchor` as `key`. If the window crosses a month boundary, check
   the previous month's page too.
2. The upcoming changes page, `https://docs.databricks.com/<cloud>/en/release-notes/whats-coming`.
   Search for `Databricks "What's coming" release notes`. Get each item's `effective`
   date from its text, such as "starting January 15, 2027". Use the URL plus the item
   `#anchor` (or its title) as `key`.

The page's "last updated" date isn't an item date. Ignore it.

## 2. Databricks blog RSS

- https://www.databricks.com/feed

This feed mixes product announcements with customer stories and thought leadership.
Keep only posts that announce or explain a product capability, or that match the
**company interests**.

## 3. GitHub release feeds (only for tools in the profile)

| Tool in profile | Feed |
|---|---|
| Databricks CLI, Asset Bundles | https://github.com/databricks/cli/releases.atom |
| Terraform provider | https://github.com/databricks/terraform-provider-databricks/releases.atom |
| Python SDK | https://github.com/databricks/databricks-sdk-py/releases.atom |
| Go SDK | https://github.com/databricks/databricks-sdk-go/releases.atom |
| Java SDK | https://github.com/databricks/databricks-sdk-java/releases.atom |
| dbt | https://github.com/databricks/dbt-databricks/releases.atom |

Report only releases with breaking changes, deprecations or notable new features.
Skip patch releases that only fix bugs.

**Web-search fallback (1 search):** `site:github.com databricks <tool> releases`, for
the tool with the most usage in the profile. Use the release tag date as `published`
and the release URL as `key`.

**Web-search fallback (shares the 4th source search):** `site:databricks.com/blog
<Core feature> <Month YYYY>`. Only include posts that show a date.

## 4. Open web search (interest budget, last, at most 5 searches)

Use it for:
- Company-interest news, such as "Databricks retail real-time inventory" if the
  interests say retail and real-time inventory.
- Major Core-feature announcements that the feeds may not have yet, for example
  conference keynotes.

Search rules:
- Prefer databricks.com, docs.databricks.com, learn.microsoft.com, the FinOps Foundation
  and reputable industry press.
- Only include an item if you can find a publication date inside the window.
- Don't include rumours, forum speculation or competitor marketing.

## Adding sources

To add company-specific or industry sources, such as an internal engineering blog, a
partner's release notes or an industry news feed, list them here with their feed URLs.
Then add any matching terms to **Company interests** in the profile memory.

## Model name aliases

Endpoint names in the profile, such as `databricks-claude-sonnet-4-5`, differ from
the names used in release notes ("Claude Sonnet 4.5"). Convert them before matching:

1. Remove the `databricks-` prefix.
2. Split into **vendor/family** and **version**, and turn the dashes in the version
   into dots: `claude-sonnet-4-5` becomes "Claude Sonnet 4.5", `gpt-5-4` becomes
   "GPT-5.4", `gemini-3-1-flash-lite` becomes "Gemini 3.1 Flash-Lite", and
   `meta-llama-3-3-70b-instruct` becomes "Llama 3.3 70B Instruct".
3. Match the **whole** converted name, or the whole endpoint name. A bare family or
   major version doesn't match: "GPT-5" matches `databricks-gpt-5`, but not
   `databricks-gpt-5-4` or `databricks-gpt-5-mini`.
4. Family-wide notices ("all Claude 3.x models", "Llama 3.1 family") match every
   listed model in that family.

| Endpoint name | Release-note name |
|---|---|
| `databricks-gpt-5` | OpenAI GPT-5 |
| `databricks-gpt-5-4` | OpenAI GPT-5.4 |
| `databricks-claude-sonnet-4-5` | Anthropic Claude Sonnet 4.5 |
| `databricks-claude-opus-4-8` | Anthropic Claude Opus 4.8 |
| `databricks-gemini-3-8-flash` | Google Gemini 3.8 Flash |
| `databricks-meta-llama-3-1-405b-instruct` | Meta Llama 3.1 405B Instruct |
| `databricks-gte-large-en` | GTE Large (English) embedding model |

