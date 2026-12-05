# Microsoft Defender XDR Investigation Lab

**Ibrahima Bah · SOC investigation and IAM portfolio project**

I completed TryHackMe’s [XDR: Introduction](https://tryhackme.com/room/xdrintroduction) room and used the Microsoft Defender lab tenant to review Unified RBAC and investigate remote network activity with Kusto Query Language (KQL).

## What I did

| Area | Work performed | Result |
|---|---|---|
| Unified RBAC | Checked workload status and inspected permissions, group assignment, and data scope for a Tier 1 role | Verified the read permissions and the absence of the alert-management and response permissions I inspected |
| Advanced Hunting | Ran the shared **Last 30d Network Attempts** query against one lab device | Returned **996 summary rows**. One expanded row showed **18 RDP-related events**, with **zero matching successful or failed logons** |
| AI agent security | Ran a community hunt for hard-coded credentials with **Last 24 hours** selected | Returned **zero matches** in the data searched |
| Incident triage | Checked the lab’s incident queue for the walkthrough’s sample incident | The queue showed **0 items**. I used the walkthrough to document how I would approach incident 119 |

## Investigation finding

The RDP activity warranted a closer look. The event count came from a grouped row, and the authentication counters were both zero. I reported the network activity and recorded the authentication outcome as **unconfirmed**. I would next query endpoint logon telemetry for the same device, remote IP, and time window.

## Repository contents

- [Investigation notes](docs/investigation.md) describe the hunts, evidence, and incident triage workflow.
- [Unified RBAC review](docs/rbac-review.md) documents the role, its assignment, and the least-privilege check.
- [Remote logon follow-up](queries/remote-logon-followup.kql) is a reusable query template for an authorized Defender lab. It is a proposed follow-up and has not been run against the lab tenant.

The evidence is transcribed from the lab screens. Tenant, device, and network identifiers are omitted.
