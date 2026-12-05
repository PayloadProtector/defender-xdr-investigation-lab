# Unified RBAC review

**Objective:** Verify what a Tier 1 role can do, who receives it, and which data sources the assignment covers.

## Workload status

The lab portal displayed **Active** for Endpoints & Vulnerability Management, Defender for Office 365, and Exchange Online permissions. Under Microsoft Sentinel, it displayed **No active workspaces**.

## Role reviewed in the lab portal

| Field | Observed configuration |
|---|---|
| Role | XDR ReadOnly T1 |
| Security operations | Security data basics (read) selected. Alert management, response management, and both live response permissions unchecked. |
| Security posture | Vulnerability management and Exposure Management read permissions selected. Exception and remediation management unchecked. |
| Authorization and settings | Read-only selected for Authorization, Security settings, and System settings. |
| Data operations | Data (manage) unchecked. |
| Assignment | Security ReadOnly admins |
| Assignee | Security Operators(Read only) |
| Scope | Defender for Endpoint and Defender for Office 365 were visible in the assignment. The full list was truncated in the evidence. |
| Scope options | Automatic inclusion of future data sources was unchecked. No Sentinel data collections were selected. |

## Compare with the course walkthrough

The **Defender Analyst T1** role illustrated in Task 9 includes **Alerts (manage)** alongside **Security data basics (read)**. The walkthrough leaves **Response (manage)** unchecked. That distinction matters when an analyst needs to manage the alert queue and escalation remains with a responder.

For an IAM review, I would match the permissions to the analyst’s duties, confirm the assigned group, and verify the data scope before approving access.
