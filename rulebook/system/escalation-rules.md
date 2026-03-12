---
last_modified: BDP-001 (2026-03-12)
applies_to: [all]
---

# Escalation Rules

## When Agents Must Escalate

Any agent must write to their `handoffs/[agent]-to-governance/` channel when:

| Trigger | Priority | Expected Response |
|---|---|---|
| Action exceeds authority threshold | high | Governance creates proposal |
| Security incident detected | urgent | Governance pauses affected agents |
| Budget exhaustion imminent | high | Governance proposes reallocation |
| Inter-agent conflict | normal | Governance reviews and directs |
| Two consecutive low-confidence outputs | normal | Governance reviews agent config |
| Unknown vendor in disbursement request | high | Governance reviews vendor list |
| Content touches "approved with caution" topic | normal | Governance reviews before publish |

## Priority Levels

| Priority | Response Time | Governance Action |
|---|---|---|
| urgent | Immediate (next cycle) | Can pause agents without vote |
| high | Within 2 cycles | Creates proposal within 24h |
| normal | Within 5 cycles | Logged and reviewed in weekly summary |

## Escalation Format

All escalations must be written as markdown handoff files with:
- Frontmatter: id, from, to (governance), timestamp, cycle, priority, status
- Body: description of the trigger, affected agents, recommended action, supporting data
