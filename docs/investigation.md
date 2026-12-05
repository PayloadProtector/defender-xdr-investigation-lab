# Advanced Hunting and incident investigation

## Remote network activity

1. Opened **Advanced hunting → Queries → Shared queries**.
2. Ran **Last 30d Network Attempts**. The query selected one endpoint using a device ID and applied its lookback in KQL.
3. Expanded a result row and compared the RDP service label with the logon counters.

| Evidence | Observation |
|---|---|
| Query output | 996 result rows |
| Sample row | One remote IP, service labeled RDP |
| First and last seen | November 4 and November 24, 2026, as displayed in the portal |
| TotalEvents | 18 |
| LogonSuccess | 0 |
| LogonFailed | 0 |

The RDP label indicates remote desktop-related activity in the query output. The counters yielded no matching authentication outcomes for the sampled IP and device. An event count alone cannot determine whether a password was tried or whether the device was compromised. For a follow-up, I would check the underlying endpoint events and compare their timestamps, logon types, outcomes, and any recorded accounts.

## AI agent credential hunting

I loaded a community query that looks for patterns consistent with credentials embedded in AI agent configurations. The portal showed zero rows with **Last 24 hours** selected. I would check the available telemetry and effective query time range before using the result to make a claim about secret exposure.

## Incident 119 walkthrough

The lab incident view showed zero items with an empty search field and no visible filters. I could not open incident 119 in that session. The course walkthrough illustrates a hands-on-keyboard incident associated with a compromised account.

My triage workflow for a case like this would be to:

1. Read the **Attack story** and note the first and last activity.
2. Compare **Alerts** and **Activities** with the accounts and devices listed under **Assets**.
3. Check **Evidence and Response** and **Disruption actions taken** for evidence and automated actions.
4. Use Advanced Hunting to look for related activity and record which findings are confirmed, which are uncertain, and what needs escalation.
