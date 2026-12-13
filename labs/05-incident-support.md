# 05 — Incident Troubleshooting and Service Desk Operations

**Status: Planned — exercises and evidence not yet completed.**

## Scenario
Act as the technician supporting the existing Windows domain. Simulate one fault at a time, record the initial state, and use snapshots or reversible changes. If possible, have someone else introduce a fault so the diagnosis is not merely a known fix. Record simulated incidents honestly.

## Ticket queue
| ID | Reported symptom | Required outcome |
|---|---|---|
| INC-001 | A user cannot sign in | Identify account or authentication cause, restore authorized access, verify sign-in. Include reset/unlock practice where relevant. |
| INC-002 | A user cannot open the departmental share | Distinguish connectivity, identity and permissions; restore only approved access. |
| INC-003 | A workstation cannot resolve internal names or reach a network resource | Isolate IP/DHCP, gateway or DNS failure; verify name resolution and service access. Include a separate DHCP fault if the first case is DNS-only. |
| INC-004 | A required workstation policy is not applying | Identify the scope, filtering or processing issue; verify resultant policy. |
| INC-005 | An approved application or Windows service fails | Use relevant process, service and event-log evidence; restore functionality without blindly reinstalling. |
| INC-006 | A printer, peripheral or driver is not working | Diagnose a safe simulated or real device issue. A local/virtual printer can be used; disclose limitations. |
| INC-007 | A user cannot establish an authorized remote connection | Check endpoint state, addressing, service and access requirements; fix or escalate without broadly disabling security controls. |

## Workflow for every ticket
- Record symptom, affected user/device, scope, impact and priority.
- Identify plausible causes; select diagnostic checks that distinguish them.
- Capture actual observations and explain the root cause (or what remains unknown).
- Apply the smallest authorized fix, retest the original user task and document closure or escalation.
- Avoid real credentials or personal information in evidence.

## Ticket template
| Field | Entry |
|---|---|
| ID / type | |
| User / asset / symptom | |
| Impact / priority | |
| Diagnostic observations | |
| Root cause or escalation reason | |
| Remediation | |
| Verification / status | |

## Completion criteria
Resolve representative cases across identity, networking, policy, endpoint and access support. Include at least one case where a reasonable initial hypothesis is ruled out, if actually encountered, and one simulated escalation with evidence and handoff notes. A Markdown ticket log is sufficient; no ticketing platform deployment is required.
