# Prompt 1: build the workspace profile (run once in chat)

Paste this into a new Genie One chat. Edit the **Scope**, **Company interests** and **Manual notes** lines first.

```text
/workspace-architecture-profile

Build our workspace architecture profile and save it to memory.

Scope: <"the whole account" | "this workspace only: <workspace URL or ID>" | "workspaces <name>, <name>">

Company interests: <e.g. "Retail. Priorities: real-time inventory, reducing platform cost,
GenAI for customer service. Planning to adopt Lakebase and Databricks Apps in 2027.">

Manual notes: <e.g. "Compliance security profile is enabled. Unity Catalog only, no legacy
Hive metastore. Primary region eu-west-1.">

When you're done, show me the detected features grouped by level and any coverage gaps.
```

**Choosing a scope.** Use **the whole account** for a platform or CoE team that wants
everything. Use **this workspace** or **named workspaces** for one team or business unit,
or in a shared account (such as a demo account) where account scope would mean thousands
of unrelated workspaces. For "this workspace", give the URL from your browser. The number
after `?o=` is the workspace ID. If you leave the Scope line out, the skill asks you.

The scope is saved in the profile memory and reused by the monthly profile check. To
change it later, run the skill again in chat with a new Scope line.

**Run this in chat, not as a scheduled task.** Only interactive chats can save
memories. Check that it says the profile was **saved**. If it shows a *proposed*
profile instead, reply **"save it"**.

Review the result. If something is missing or wrong, tell Genie One to fix it. For
example: *"Add to Manual notes in the Release Radar profile: we use Auto Loader
heavily."* The skill keeps Manual notes whenever it rebuilds the profile.
