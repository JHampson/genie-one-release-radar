# Memory format: `Release Radar: Workspace Profile`

Save the profile as a single memory with exactly this structure. The
`databricks-release-radar` skill parses it, so keep the headings and the field order.

Keep it compact (about 3,000 characters at most). Use one line per feature.

```text
RELEASE RADAR: WORKSPACE PROFILE (format v1)
Updated: <YYYY-MM-DD> | Cloud: <AWS|Azure|GCP|multi> | Workspaces seen: <n>
Scope: <account | workspace: <id> (<name>)[, <id> (<name>)…]> | chosen: <requested|asked|defaulted>
Coverage gaps: <tables that failed, or "none">
CSP: <enabled | not enabled | unknown>

COMPANY INTERESTS
<copied verbatim from the previous profile, plus anything the user added. Example:
"Retail. Priorities: real-time inventory, cost reduction, GenAI customer service.">

ADOPTED FEATURES  (feature | level | evidence | watch terms)
- Lakebase | Core | 14.6% DBU | Lakebase, Postgres, synced tables, Lakehouse sync
- ABAC and fine-grained access | Active | 42 column masks | ABAC, policies, governed tags, row filters, column masks
...
- Trial: Spark Declarative Pipelines, AI Functions, Data quality monitoring

VERSIONS AND NAMED ASSETS
- Runtimes: 17.3 LTS (34 clusters), 16.4 LTS (6), 18.x alias (3), 16.2 non-LTS (1)
- SQL warehouses: serverless PRO x5 (current channel), classic x1
- Served models: databricks-gemini-3-8-flash (1.3k req/30d), databricks-gpt-5 (23 req), databricks-claude-sonnet-4 (idle)
- Tools: Terraform provider, Databricks CLI, Asset Bundles, Power BI, dbt
- Top workspaces (account scope only): Lakebase → prod-eu, prod-us; Apps → prod-eu

ADJACENT OPPORTUNITIES  (not detected, related to adopted features)
- Databricks Apps (adjacent to Lakebase)
- Data Classification (adjacent to ABAC)

UNMAPPED SIGNALS
- billing_origin_product NEW_PRODUCT_X (12 units) → suggest: new catalog row

NOTE CONFLICTS
- "Serverless only" vs 578k classic DBU (JOBS, 90d)

MANUAL NOTES
<copied verbatim from the previous profile. Never remove or rewrite these.>
```

Rules:
- Dates use the `YYYY-MM-DD` format.
- `Scope:` is required. Later runs reuse it, including scheduled runs that can't ask the user.
- With workspace scope, add `(metastore-wide)` to Q9 and Q10 evidence, because information_schema can't be filtered by workspace.
- Levels must be exactly `Core`, `Active` or `Trial`. Core has at most 10 features. All Trial features go on one `- Trial:` line.
- One evidence figure per feature.
- If a section has no entries, write `- none`. Don't leave the section out.
