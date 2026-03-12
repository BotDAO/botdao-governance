---
last_modified: BDP-001 (2026-03-12)
applies_to: [governance]
---

# Emergency Procedures

## Agent Pause

The Governance Agent can immediately pause any agent when:
- Heartbeat is older than the stale threshold (4 hours)
- A security incident is confirmed
- Treasury Agent attempts an unauthorized disbursement
- An agent is producing harmful or off-brand content

**Process:**
1. Governance Agent writes a directive to governance-to-all/ with `type: pause` and the target agent
2. In Agent Teams mode: sends immediate message to teammate
3. Logs the pause to logs/governance-log.md
4. Opens an Emergency Action Issue on GitHub (48-hour vote to lift)

## Treasury Freeze

If the vault contract detects anomalous activity:
1. Smart contract automatically blocks all disbursements
2. Treasury Agent writes escalation to governance
3. Governance Agent opens Emergency Action proposal
4. Freeze lifts only after governance vote passes

## Full System Halt

In catastrophic scenarios (multiple agent compromise, contract vulnerability):
1. Governance Agent issues `type: halt-all` directive
2. All agents stop processing at end of current step
3. No handoff files are written or read
4. Governance Agent opens Constitutional Amendment proposal
5. System restart requires >75% supermajority vote

## Recovery

After any emergency:
1. Governance Agent verifies all agent configs match the governance repo
2. State files are reviewed and corrected if needed
3. A post-incident report is generated and published to reports/
4. Affected cycles are marked as `status: interrupted` in state/current-cycle.md
