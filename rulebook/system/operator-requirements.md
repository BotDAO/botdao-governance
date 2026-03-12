---
last_modified: BDP-001 (2026-03-12)
applies_to: [governance]
---

# Operator Requirements

## Eligibility

- Must hold $MNT tokens (minimum amount TBD by governance)
- Must have a GitHub account
- Must be able to run Claude Cowork/Code on their device
- Must be selected through a governance vote

## Responsibilities

| Duty | Frequency | Required |
|---|---|---|
| Keep agent session running | Continuous | Yes |
| Pull config updates from governance repo | After every merged PR | Yes |
| Monitor agent output for obvious errors | Daily | Yes |
| Confirm on-chain submissions | Per transaction | Yes |
| Escalate runtime errors to Governance Agent | As needed | Yes |
| Participate in governance discussions | Encouraged | No |

## SLA

| Metric | Target | Consequence of Breach |
|---|---|---|
| Agent uptime | >95% per month | Reduced compensation tier |
| Config sync latency | <2 hours after PR merge | Warning from Governance Agent |
| Escalation response | <4 hours | Warning; repeated breach = review |
| Unannounced downtime | <24 hours | Compensation suspended pending review |

## Onboarding

1. Selected by governance vote
2. Clone botdao-operations repo
3. Install MCP servers for assigned agent
4. Load agent skill folder into Claude Cowork session
5. Run test cycle and verify handoff file output
6. Governance Agent confirms agent health
7. Operator goes live on next cycle

## Removal

An Operator can be removed through a Parameter Change proposal (simple majority, 5-day vote). Grounds for removal include repeated SLA breaches, unresponsiveness, or governance vote of no confidence.
