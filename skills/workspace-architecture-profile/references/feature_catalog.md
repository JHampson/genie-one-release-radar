# Feature catalog

This catalog maps the signals from the detection queries to features, and features to
the **watch terms** used to match release notes. Products get renamed often, so the
watch terms include old and new names.

Column guide:
- **Billing**: values of `billing_origin_product` from Q1. *serverless* means
  `is_serverless = true`.
- **Audit**: `service_name` values from Q3, or `action_name` values from Q4.
- **Other**: other query evidence.
- **Feed categories**: `<category>` values used in the Databricks release notes RSS feed.
- **Adjacent**: related features to suggest as opportunities when this feature is used.

If a signal isn't listed here, report it under **Unmapped signals**. Don't guess.

**Ignore these audit services.** Every workspace produces them, so they aren't
evidence of adoption: `accounts`, `workspace`, `filesystem`, `secrets`, `iamRole`,
`sqlPermissions`, `webTerminal`, `globalInitScripts`, `ssoConfigBackend` and
`unityCatalog` read-only activity. Count Unity Catalog as adopted only when Q9 shows
managed tables or Q4 shows `createCatalog`. Don't report ignored services as unmapped.

## Data governance and sharing

| Feature | Watch terms | Billing | Audit | Other | Feed categories | Adjacent |
|---|---|---|---|---|---|---|
| Unity Catalog | Unity Catalog, metastore, managed tables, catalog commits, lineage, Discover, domains | | `unityCatalog`, `coordinatedCommits`, `domains`, `discover` | | Unity Catalog, Data Governance | ABAC, Data Classification, Data quality monitoring |
| ABAC and fine-grained access | ABAC, attribute-based access control, policies, governed tags, tag policies, row filters, column masks | `FINE_GRAINED_ACCESS_CONTROL` | `createPolicy`, `updatePolicy`, `createTagPolicy` | Q10 row filters or column masks > 0 | Unity Catalog, Security, Data Governance | Data Classification |
| Data Classification | data classification, sensitive data, PII, `ai_mask` | `DATA_CLASSIFICATION` | `dataClassification` | | Data Classification | ABAC |
| Data quality monitoring | data quality monitoring, Lakehouse Monitoring, anomaly detection | `DATA_QUALITY_MONITORING`, `LAKEHOUSE_MONITORING` | `dataMonitoring`, `createMonitor` | | Data Governance | Data Classification |
| Predictive optimization | predictive optimization, liquid clustering, automatic statistics, VACUUM, OPTIMIZE | `PREDICTIVE_OPTIMIZATION` | `predictiveOptimization` | | Delta Lake, Storage | |
| Default storage | default storage, Databricks-managed storage, serverless workspaces storage | `DEFAULT_STORAGE` | | | Storage, Administration | |
| OpenSharing (Delta Sharing) | OpenSharing, Delta Sharing, shares, recipients, SecureConnect, Global Distribution | `DATA_SHARING` | `deltaSharing`, `dataSharing`, `createShare`, `createRecipient` | | Delta Sharing | Clean Rooms, Marketplace |
| Clean Rooms | Clean Rooms | `CLEAN_ROOM` | `clean-room`, `createCleanRoom` | | Clean Rooms | OpenSharing |
| Marketplace | Marketplace, listings, data products | | `marketplaceConsumer`, `marketplaceProvider`, `createListing` | | Marketplace | OpenSharing |
| Lakehouse Federation | Lakehouse Federation, query federation, foreign catalogs, connections, `remote_query` | | `createConnection` | Q9 `table_type = FOREIGN` | Lakehouse Federation, Data Connectivity | Lakeflow Connect |
| Iceberg and UniForm | Iceberg, UniForm, Iceberg REST catalog, external access to managed tables | | `uniformIcebergRestCatalog`, `iceberg*` actions | Q9 `data_source_format = ICEBERG` | Formats (Delta/Iceberg), Delta Lake | |
| Disaster recovery | disaster recovery, failover groups, replication | `DISASTER_RECOVERY` | `disasterRecovery`, `createFailoverGroup` | | Administration | |

## Data engineering

| Feature | Watch terms | Billing | Audit | Other | Feed categories | Adjacent |
|---|---|---|---|---|---|---|
| Lakeflow Jobs | Lakeflow Jobs, Jobs, Workflows, tasks, task values, continuous jobs | `JOBS` | `jobs` | | Jobs | Serverless compute |
| Spark Declarative Pipelines | Spark Declarative Pipelines, SDP, Lakeflow Declarative Pipelines, DLT, Delta Live Tables, streaming tables, materialized views, pipeline editor | `DLT` | `deltaPipelines`, `ucPipelinesService` | Q9 `STREAMING_TABLE`, `MATERIALIZED_VIEW` | Pipelines, Data Engineering | Lakeflow Connect, Lakeflow Designer |
| Lakeflow Connect | Lakeflow Connect, managed connectors, Salesforce, SQL Server, Workday, SharePoint, query-based connectors, Zerobus | `LAKEFLOW_CONNECT` | `ingestion`, `zerobus`, `createConnector` | | Lakeflow Connect, Ingestion | Spark Declarative Pipelines |
| Lakeflow Designer | Lakeflow Designer, visual ETL | | | Manual notes only | Lakeflow Designer | |
| Auto Loader | Auto Loader, `cloudFiles`, file events | | | Manual notes only | Auto Loader | |
| Serverless compute | serverless compute, serverless notebooks, serverless jobs, environment version, base environments, JAR tasks on serverless | *serverless* on `JOBS`, `INTERACTIVE` or `DLT`; `BASE_ENVIRONMENTS`; `SERVERLESS_WORKLOAD` | `serverless`, `serverlessCompute` | | Serverless, Compute | |
| Classic compute and Databricks Runtime | Databricks Runtime, DBR, LTS, end of support, Photon, access mode, dedicated or standard clusters, init scripts | `ALL_PURPOSE`, `JOBS` not *serverless* | `clusters`, `instancePools` | Q6 `dbr_version` | Databricks Runtime, Compute | Serverless compute |
| Notebooks and Git folders | notebooks, Git folders, Repos, workspace files | | `notebook`, `repos`, `workspaceFiles` | | Notebooks, Git Folders | |
| Developer tooling | Asset Bundles, Declarative Automation Bundles, Databricks CLI, SDK, Terraform provider, VS Code extension, dbt | | | Q5 tools | Bundles, Developer Tools, API | |

## Analytics and BI

| Feature | Watch terms | Billing | Audit | Other | Feed categories | Adjacent |
|---|---|---|---|---|---|---|
| Databricks SQL | Databricks SQL, DBSQL, SQL warehouse, serverless SQL, SQL editor, query history, metric views | `SQL` | `databrickssql` | Q7 warehouses; Q9 `METRIC_VIEW` | dbsql, Databricks SQL, SQL | AI/BI dashboards, Genie spaces |
| AI/BI dashboards | AI/BI dashboards, Lakeview, dashboards, Pages | | `dashboards` | | aibi, dashboards | Genie spaces |
| Genie spaces | Genie, Genie spaces, Genie agents, ontology, curated questions | `GENIE` | `aibiGenie`, `genie`, `createSpace`, `createGenieAgent` | | genie, genieagents, Genie | Genie One |
| Genie One and Genie Code | Genie One, Genie Code, Databricks Assistant, Databricks One, skills, scheduled tasks | | `genieChat`, `scheduledInsights`, `createScheduledTask`, `createScheduledInsight`, `createSkill`, `aiGatewaySkills` | | Genie Code, Assistant, databricksone, Databricks One | MCP services |
| BI tool integrations | Power BI, Tableau, JDBC, ODBC, drivers, Partner Connect | | | Q5 BI tools or drivers | Drivers, Integrations, Partner Connect | Databricks SQL |

## Apps, operational data and AI

| Feature | Watch terms | Billing | Audit | Other | Feed categories | Adjacent |
|---|---|---|---|---|---|---|
| Lakebase | Lakebase, Lakebase Postgres, Postgres, database instances, projects, synced tables, LTAP, Lakehouse sync, Lakebase autoscaling | `DATABASE`, `LAKEBASE` | `databaseInstances`, `lakebase`, `postgres`, `createDatabaseInstance`, `createSyncedTable` | | Lakebase | Databricks Apps, online feature store |
| Lakehouse real-time (LTAP) | Lakehouse//RT, Lakehouse real-time, LTAP, real-time mode, real-time warehouse, LTAP direct writes | `LAKEHOUSE_REAL_TIME` | | Q7 `warehouse_type = REAL_TIME` | Lakebase, Databricks SQL | Lakebase |
| Databricks Apps | Databricks Apps, app resources, user authorization, horizontal scaling | `APPS` | `apps`, `createApp`, `deployApp` | | Databricks Apps | Lakebase |
| Databricks Sandbox | Databricks Sandbox, execution sandbox, Lakebox, code sandbox for agents | | `executionSandboxManager`, `lakebox` | | Generative AI | Agent Bricks and agents |
| Model serving | Model Serving, serving endpoints, custom models, real-time inference, provisioned throughput | `MODEL_SERVING` | `serverlessRealTimeInference`, `createServingEndpoint` | Q8 `CUSTOM_MODEL` | Model Serving | Unity Gateway |
| Unity Gateway and foundation models | Unity Gateway, AI Gateway, Foundation Model APIs, pay-per-token, external models, guardrails, budgets, smart routing, plus every **model name from Q8** | `AI_GATEWAY`, `FOUNDATION_MODEL` | `ai-gateway`, `putInferenceEndpointAiGateway`, `aiGatewaySkills` | Q8 `FOUNDATION_MODEL`, `EXTERNAL_MODEL` | Unity Gateway, AI Gateway, Generative AI | AI Functions, Agent Bricks |
| AI Search (Vector Search) | AI Search, Vector Search, vector index, high QPS | `VECTOR_SEARCH` | `vectorSearch`, `createVectorIndex` | | AI Search | Agent Bricks |
| Agent Bricks and agents | Agent Bricks, Knowledge Assistant, Supervisor Agent, Agent Framework, agent evaluation, review app | `AGENT_BRICKS`, `AGENT_BRICKS_KNOWLEDGE_ASSISTANT`, `AGENT_BRICKS_REAL_TIME_INFERENCE`, `AGENT_EVALUATION`, `SUPERVISOR_AGENT` | `knowledgeAssistant`, `supervisorAgent`, `agentEvaluation`, `agentFramework`, `agents`, `createKnowledgeSource` | | Agent Framework, Generative AI | MCP services, AI Search |
| AI Functions | AI Functions, `ai_query`, `ai_parse_document`, `ai_forecast`, `ai_classify`, `ai_extract`, batch inference | `AI_FUNCTIONS`, `BATCH_INFERENCE` | | | Generative AI | Unity Gateway |
| MCP services | MCP, managed MCP, MCP services, connectors | | `managedMcp`, `mcpService`, `createMcpService` | | Generative AI, Integrations | Genie One |
| MLflow and Feature Store | MLflow, experiments, traces, Unity Catalog models, Feature Store, online feature store, online tables | `FEATURE_STORE`, `ONLINE_TABLES` | `mlflowExperiment`, `modelRegistry`, `featureStore` | | MLflow, Machine Learning | Model serving |
| AI Runtime and serverless GPU | AI Runtime, serverless GPU, GPU compute, fine-tuning, model training | `AI_RUNTIME`, `FOUNDATION_MODEL_TRAINING` | | | Machine Learning & AI | |

## Platform, security and cost

| Feature | Watch terms | Billing | Audit | Other | Feed categories | Adjacent |
|---|---|---|---|---|---|---|
| Networking | Private Link, serverless network policies, network connectivity configuration (NCC), egress, IP access lists, serverless networking charges | `NETWORKING` | `createNetworkPolicy`, `createNetworkConnectivityConfig` | | Networking | |
| Identity and access | SSO, SCIM, OAuth, service principals, account groups, session timeout, workspace permissions | | always relevant, no adoption signal needed | | Identity management, Security | |
| Cost controls | budgets, budget policies, usage dashboards, tags, system tables | | `budgets`, `budgetPolicyCentral` | | Administration, System tables & audit logs | |
| Lakewatch | Lakewatch, detections, SIEM, security monitoring | | `lakewatch` | | Lakewatch | |
| Lakebridge | Lakebridge, migration, transpile | | `lakebridge` | | Migration | |

## Databricks Runtime versions

Use this to label Q6 runtimes. **Last checked: 14 Dec 2026.** If a version in Q6
isn't listed here, check the supported versions table at
https://docs.databricks.com/aws/en/release-notes/runtime/ and label it `unknown`
if you can't confirm it.

| Version | LTS | Notes |
|---|---|---|
| 13.3 | LTS | oldest LTS family; check end-of-support date |
| 14.3 | LTS | end of support 1 Feb 2027 |
| 15.4 | LTS | |
| 16.4 | LTS | |
| 17.3 | LTS | |
| 16.2, 18.1, 18.2 and other minor versions | non-LTS | short support window; upgrade notices matter |

**Moving aliases** (`18.x`, `19.x`) always run the latest release of that major
version. Match them against any release note for that major version, but not
against end-of-support notices for a specific minor version.

## Always relevant

These match even when no feature is detected:

- Release notes under `whats-coming` (upcoming changes, removals and breaking
  changes) for any detected feature.
- Pricing or billing changes for any billed product in Q1.
- End of support for any Databricks Runtime version in Q6.
- Retirement of any model name in Q8.
- Security advisories.
