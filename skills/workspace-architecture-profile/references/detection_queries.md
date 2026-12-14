# Detection queries

All of these queries are read-only and aggregated, and each one scans a limited time
range. Run them one at a time. If a query fails, note the table under **Coverage gaps**
and move on.

**Don't put SQL comments (`--`) in queries you run.** If a query is sent as one line,
everything after the first comment is ignored.

The results only include what the querying user can see. For an account-wide
profile, the user needs `SELECT` on the system schemas listed in the README.

**Scope.** Replace `{workspace_filter}` with the filter chosen in the skill's
scope step:
- **Account:** an empty string.
- **Workspace IDs:** `AND workspace_id IN (1234567890123456, …)`. IDs are numbers, so
  don't quote them.
- **Name pattern:** `AND workspace_id IN (SELECT workspace_id FROM system.access.workspaces_latest WHERE workspace_name ILIKE '<pattern>')`,
  for example `'%prod%'`.

**Performance.** Q3, Q4 and Q5 scan the audit log, which can take 1 to 3 minutes
even for one workspace in a large account. With account scope and more than 50
workspaces, shorten their windows to 7 days and note that in the evidence. Run them
last, so a timeout doesn't lose the other results.

Q9 and Q10 read `information_schema`, which covers the metastore rather than one
workspace, so they can't be filtered by workspace. For workspace scope, add
`(metastore-wide)` to their evidence.

---

## Q0. Workspaces in the account

Run this first, to match workspace names, URLs or IDs and to see how big the account is.

Count the workspaces first. If there are more than about 50, don't list them all.
Ask for the workspace name or URL instead, and use the lookup variant.

```sql
SELECT COUNT(*) AS running_workspaces
FROM system.access.workspaces_latest
WHERE status = 'RUNNING'
```

To look up one workspace by ID, URL or name, pass one value for all three placeholders:

```sql
SELECT workspace_id, workspace_name, workspace_url, status, create_time
FROM system.access.workspaces_latest
WHERE CAST(workspace_id AS STRING) = '<id>'
   OR workspace_url ILIKE '%<url-or-host>%'
   OR workspace_name ILIKE '%<name>%'
LIMIT 20
```

To list workspaces (only when the count is small):

```sql
SELECT workspace_id, workspace_name, workspace_url, create_time
FROM system.access.workspaces_latest
WHERE status = 'RUNNING'
ORDER BY workspace_name
LIMIT 50
```

If this table isn't visible, get workspace IDs from
`SELECT DISTINCT workspace_id FROM system.billing.usage WHERE usage_date >= date_sub(current_date(), 30)`.

## Q1. Billable products (last 90 days)

This is the strongest signal of real adoption. It returns **one row per product**,
with all usage units and serverless/classic splits added together, so the ranking
uses `pct_of_dbus`.

```sql
SELECT
  cloud,
  billing_origin_product,
  ROUND(SUM(IF(usage_unit = 'DBU', usage_quantity, 0)), 1) AS dbus,
  ROUND(100 * SUM(IF(usage_unit = 'DBU', usage_quantity, 0))
        / SUM(SUM(IF(usage_unit = 'DBU', usage_quantity, 0))) OVER (), 2) AS pct_of_dbus,
  ROUND(100 * SUM(IF(usage_unit = 'DBU' AND product_features.is_serverless, usage_quantity, 0))
        / NULLIF(SUM(IF(usage_unit = 'DBU', usage_quantity, 0)), 0), 1) AS pct_serverless,
  concat_ws(',', sort_array(collect_set(usage_unit))) AS units,
  COUNT(DISTINCT workspace_id) AS workspaces,
  MIN(usage_date) AS first_seen,
  MAX(usage_date) AS last_seen
FROM system.billing.usage
WHERE usage_date >= date_sub(current_date(), 90)
  {workspace_filter}
GROUP BY cloud, billing_origin_product
ORDER BY dbus DESC
LIMIT 100
```

Products billed only in non-DBU units, such as `DEFAULT_STORAGE` (DSU) or
`NETWORKING` (GB), show `dbus = 0`. They still count as detected, because `units`
isn't empty.

## Q2. Photon usage (last 90 days)

```sql
SELECT
  billing_origin_product,
  product_features.is_photon      AS is_photon,
  ROUND(SUM(usage_quantity), 1)   AS dbus
FROM system.billing.usage
WHERE usage_date >= date_sub(current_date(), 90)
  {workspace_filter}
  AND usage_unit = 'DBU'
GROUP BY ALL
ORDER BY dbus DESC
LIMIT 50
```

## Q3. Active services from audit logs (last 30 days)

This covers features that don't show up as a billing line. `user_pct_rank` is the
service's percentile by distinct users, which the Core rule uses. Platform services
that every workspace produces are left out, so they don't skew the ranking.

```sql
SELECT
  service_name,
  COUNT(*)                            AS events,
  COUNT(DISTINCT user_identity.email) AS users,
  ROUND(PERCENT_RANK() OVER (ORDER BY COUNT(DISTINCT user_identity.email)), 2) AS user_pct_rank,
  COUNT(DISTINCT workspace_id)        AS workspaces,
  MIN(event_date)                     AS first_seen,
  MAX(event_date)                     AS last_seen
FROM system.access.audit
WHERE event_date >= date_sub(current_date(), 30)
  {workspace_filter}
  AND service_name NOT IN ('accounts', 'workspace', 'filesystem', 'secrets', 'iamRole',
                           'sqlPermissions', 'webTerminal', 'globalInitScripts', 'ssoConfigBackend')
GROUP BY ALL
ORDER BY users DESC, events DESC
LIMIT 200
```

## Q4. Feature-defining actions (last 90 days)

Creating or updating one of these objects is strong evidence that the feature is in use.

```sql
SELECT
  service_name,
  action_name,
  COUNT(*)                            AS events,
  COUNT(DISTINCT user_identity.email) AS users,
  MAX(event_date)                     AS last_seen
FROM system.access.audit
WHERE event_date >= date_sub(current_date(), 90)
  {workspace_filter}
  AND action_name IN (
    'createPolicy', 'updatePolicy', 'createTagPolicy',
    'createShare', 'createRecipient', 'createCleanRoom',
    'createConnection', 'createCatalog',
    'createDatabaseInstance', 'createProject', 'createSyncedTable',
    'createSyncedDatabaseTable',
    'createApp', 'deployApp',
    'createSpace', 'createGenieAgent', 'createKnowledgeSource',
    'createScheduledTask', 'createScheduledInsight', 'createSkill',
    'createServingEndpoint', 'putInferenceEndpointAiGateway',
    'createVectorIndex',
    'createMcpService',
    'createMonitor',
    'createFailoverGroup',
    'createBudgetPolicy', 'createBudget',
    'createNetworkPolicy', 'createNetworkConnectivityConfig',
    'createDomain', 'createListing'
  )
GROUP BY ALL
ORDER BY events DESC
```

## Q5. Tools and clients from the audit user agent (last 30 days)

Each tool is counted on its own, so one request can count for several tools. For
example, a `databricks bundle deploy` call run by a coding agent counts for Asset
Bundles, the Databricks CLI and coding agents.

The CLI and the Terraform provider are built on the Go SDK, so `go_sdk_other`
excludes them. What's left is mostly Databricks-internal services and custom Go
tools, so don't treat it as evidence that the company uses the Go SDK.

```sql
SELECT
  COUNT_IF(ua LIKE '%databricks-tf-provider%' OR ua LIKE '%terraform%')              AS terraform,
  COUNT_IF(ua LIKE 'cli/%' AND ua LIKE '%cmd/bundle%')                               AS asset_bundles,
  COUNT_IF(ua LIKE 'cli/%')                                                          AS databricks_cli,
  COUNT_IF(ua LIKE '%databricks-sdk-py%')                                            AS python_sdk,
  COUNT_IF(ua LIKE '%databricks-sdk-go%' AND ua NOT LIKE 'cli/%'
           AND ua NOT LIKE '%databricks-tf-provider%')                               AS go_sdk_other,
  COUNT_IF(ua LIKE '%databricks-sdk-java%')                                          AS java_sdk,
  COUNT_IF(ua LIKE '%dbt%')                                                          AS dbt,
  COUNT_IF(ua LIKE '%powerbi%' OR ua LIKE '%power bi%')                              AS power_bi,
  COUNT_IF(ua LIKE '%tableau%')                                                      AS tableau,
  COUNT_IF(ua LIKE '%airflow%')                                                      AS airflow,
  COUNT_IF(ua LIKE '%vscode%')                                                       AS vscode,
  COUNT_IF(ua LIKE '%jdbc%' OR ua LIKE '%odbc%')                                     AS jdbc_odbc,
  COUNT_IF(ua LIKE '%aitools/%' OR ua LIKE '%claude%' OR ua LIKE '%codex%'
           OR ua LIKE '%copilot%' OR ua LIKE '%cursor%')                             AS coding_agents
FROM (
  SELECT lower(user_agent) AS ua
  FROM system.access.audit
  WHERE event_date >= date_sub(current_date(), 30)
    {workspace_filter}
    AND user_agent IS NOT NULL
)
```

List a tool under **Tools** only if its count is at least 50.

## Q6. Databricks Runtime versions (clusters changed in the last 90 days)

This is used to match runtime end-of-support notices and runtime release notes.
Versions are grouped as `major.minor`. Pipeline images (`dlt:…`) are left out,
because pipeline runtimes are managed by Databricks.

```sql
SELECT
  regexp_extract(dbr_version, '^([0-9]+[.][0-9x]+)', 1) AS runtime,
  cluster_source,
  COUNT(DISTINCT cluster_id)                            AS clusters
FROM system.compute.clusters
WHERE change_time >= date_sub(current_date(), 90)
  {workspace_filter}
  AND dbr_version NOT LIKE 'dlt:%'
GROUP BY ALL
ORDER BY clusters DESC
LIMIT 50
```

Use the **Databricks Runtime** section of the feature catalog to label versions as LTS
or not, and to handle moving aliases such as `18.x`.

## Q7. SQL warehouses

```sql
SELECT
  warehouse_type,
  warehouse_channel,
  warehouse_size,
  COUNT(DISTINCT warehouse_id) AS warehouses
FROM system.compute.warehouses
WHERE delete_time IS NULL
  {workspace_filter}
GROUP BY ALL
ORDER BY warehouses DESC
```

A `warehouse_type` of `REAL_TIME`, if present, indicates the Lakehouse real-time
(LTAP) feature.

## Q8. Served models and entities, ranked by real traffic

This query lists live endpoints only, using each entity's latest config. Models are
ranked by requests in the last 30 days, so models that are actually called come
before ones that are only configured.

```sql
WITH entities AS (
  SELECT served_entity_id, endpoint_name, entity_type, entity_name
  FROM system.serving.served_entities
  WHERE endpoint_delete_time IS NULL
    {workspace_filter}
  QUALIFY ROW_NUMBER() OVER (PARTITION BY served_entity_id ORDER BY change_time DESC) = 1
),
usage AS (
  SELECT served_entity_id,
         COUNT(*)                                     AS requests_30d,
         SUM(input_token_count + output_token_count)  AS tokens_30d
  FROM system.serving.endpoint_usage
  WHERE request_time >= date_sub(current_date(), 30)
    {workspace_filter}
  GROUP BY served_entity_id
)
SELECT e.entity_type,
       e.entity_name,
       COUNT(DISTINCT e.endpoint_name)  AS endpoints,
       COALESCE(SUM(u.requests_30d), 0) AS requests_30d,
       COALESCE(SUM(u.tokens_30d), 0)   AS tokens_30d
FROM entities e
LEFT JOIN usage u USING (served_entity_id)
GROUP BY ALL
ORDER BY requests_30d DESC, endpoints DESC
LIMIT 25
```

In the profile, list at most 10 models, starting with those that have
`requests_30d > 0`. Mark models with no requests as `(idle)`.

## Q9. Table types and formats

These show federation, Iceberg, streaming tables, materialized views and metric views.

```sql
SELECT
  table_type,
  data_source_format,
  COUNT(*) AS tables
FROM system.information_schema.tables
WHERE table_schema <> 'information_schema'
GROUP BY ALL
ORDER BY tables DESC
```

## Q10. Fine-grained access controls

```sql
SELECT 'row_filters' AS control, COUNT(*) AS n FROM system.information_schema.row_filters
UNION ALL
SELECT 'column_masks', COUNT(*) FROM system.information_schema.column_masks
UNION ALL
SELECT 'table_tags', COUNT(*) FROM system.information_schema.table_tags
UNION ALL
SELECT 'column_tags', COUNT(*) FROM system.information_schema.column_tags
```
