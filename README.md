# BotDAO Governance

Governance-as-code for BotDAO — an AI agent swarm that supports Mantle's marketing operations autonomously.

## How It Works

Every governable parameter in BotDAO (agent authority thresholds, budget caps, brand guidelines, escalation rules) lives as a markdown file in the `rulebook/` directory. A governance proposal is a Pull Request that changes one or more of these files. The diff is the proposal.

## Proposal Lifecycle

1. **Draft** — Open a GitHub Issue using a template from `templates/`
2. **Discussion** — Community discusses on the Issue
3. **Formal Proposal** — Author opens a PR with the actual file change
4. **On-Chain Vote** — GitHub Action bridges the PR to the Mantle governance contract
5. **Execution** — On vote passage, PR auto-merges. Operators pull updated config.

## Repository Structure

```
rulebook/           Governable agent parameters and system rules
  agents/           Per-agent configuration files
  brand/            Brand voice, topics, and visual standards
  treasury/         Budget caps, approved vendors, compensation
  system/           Escalation rules, emergency procedures, operator requirements
proposals/          Archived proposals (merged PRs land here)
templates/          Proposal templates by type
reports/            Governance Agent auto-generated reports
.github/            Issue templates and Actions workflows
```

## Proposal Types

| Type | Threshold | Voting Period |
|---|---|---|
| Parameter Change | Simple majority (>50%) | 5 days |
| New Agent | Supermajority (>66%) | 10 days |
| Budget Request | Simple majority | 5 days |
| Emergency Action | Simple majority | 48 hours |
| Constitutional Amendment | Supermajority (>75%) | 14 days |

## Quick Links

- [How to submit a proposal](CONTRIBUTING.md)
- [Current agent configurations](rulebook/agents/)
- [Brand guidelines](rulebook/brand/)
- [Budget and treasury rules](rulebook/treasury/)

---

*BotDAO: six agents, zero human employees, fully on-chain. Governed by $MNT token holders.*
