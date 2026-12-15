# Email template

The scheduled task emails your final response, so write it as a finished email in
Markdown. Leave out any section that has no items, except the footer.

## Standard digest

```markdown
# Databricks Release Radar: <DD Mon> – <DD Mon YYYY>

**<n> changes relevant to your platform** · <a> action needed · <b> new for what you use · <c> worth a look

## 🔴 Action needed
- **[<Title>](<link>)**. <Type: Upcoming change | Deprecation | Pricing | End of support>, effective <date | "date unverified">.<" ⏰ Reminder" if this is the 60-day reminder>
  *Why it matters:* <one line citing profile evidence, e.g. "You run 34 clusters on 15.4 LTS.">
  *Suggested action:* <one concrete step>

## 🟢 New for what you use
- **[<Title>](<link>)**. <GA | Public Preview | Beta | New>.
  *Why it matters:* <one line, e.g. "Lakebase is Core for you (3 workspaces).">

## 🔵 Worth a look
- **[<Title>](<link>)**. <GA | Preview>. *Why:* <adjacent to X | matches your interest in Y>

---
<sub>Scope: <account | workspace name(s)> · Profile updated <YYYY-MM-DD> · Sources: release notes, blog<, GitHub: cli, terraform><, web search> ·
Sources unavailable: <list or "none"> · Matching uses system tables visible to <user>; coverage gaps: <from profile or "none">.
<" · Profile is <n> days old. Refresh it in chat with /workspace-architecture-profile" if older than 45 days> ·
To change what's tracked, edit the "Release Radar: Workspace Profile" memory in chat (Company interests or Manual notes).</sub>
```

## No relevant changes

```markdown
# Databricks Release Radar: <DD Mon> – <DD Mon YYYY>

No changes this period matched your platform. <n> release notes were checked.

Most notable general update: **[<Title>](<link>)**

---
<sub>Scope: <account | workspace name(s)> · Profile updated <YYYY-MM-DD> · Sources: <list> · Sources unavailable: <list or "none"></sub>
```

## Style

- Section limits: 🔴 6, 🟢 6, 🔵 5. Put "+N more: [release notes](<monthly page link>)" at the end of any section that was cut.

- Use plain, direct sentences. Don't use marketing language or exclamation marks.
- Write dates as `14 Dec 2026`.
- Use one line per "why" or "action".
- Every item must link to its source.
