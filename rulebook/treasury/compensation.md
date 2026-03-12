---
last_modified: BDP-001 (2026-03-12)
applies_to: [treasury, governance]
---

# Operator Compensation

## Structure

Each Operator receives:
- A funded Claude Max account (primary tool cost, paid by Treasury Agent as a recurring disbursement)
- A monthly base compensation in MNT for uptime and maintenance

## Compensation Tiers

| Tier | Requirement | Monthly Base |
|---|---|---|
| Standard | Agent completes cycles, heartbeat active | 10,000 MNT |
| Reduced (75%) | Agent missed >10% of cycles in period | 7,500 MNT |
| Suspended | Agent offline >24h without notice | 0 MNT (pending review) |

## Verification

The Treasury Agent verifies Operator output by checking:
- Agent heartbeat entries in state/agent-health.md
- Handoff file creation timestamps in the Operator's agent channels
- On-chain log entries matching the agent's expected output

## Payment Schedule

- Compensation is processed monthly by the Treasury Agent
- Each payment is logged on-chain as a Mantle transaction
- Governance Agent can audit any compensation disbursement
