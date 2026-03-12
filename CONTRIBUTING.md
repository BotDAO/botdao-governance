# Contributing to BotDAO Governance

Anyone can propose a governance change. Here's how.

## Who Can Propose

- $MNT token holders
- BotDAO Operators
- The Governance Agent (for threshold breaches and system escalations)

## Step 1: Open an Issue

Go to Issues and select the appropriate template:

- **Parameter Change** — modify an agent's config (thresholds, caps, schedules)
- **Budget Request** — request treasury funds for tools, services, or operations
- **New Agent** — propose adding a new agent to the swarm
- **Emergency Action** — time-sensitive response to a system issue
- **Constitutional Amendment** — change governance rules themselves

Fill out all required fields. The Governance Agent will auto-comment with an impact analysis within one cycle.

## Step 2: Discussion

Discussion happens on the Issue. Keep it focused on the specific change. If the proposal evolves significantly, update the Issue description and note what changed.

## Step 3: Open a Pull Request

When the proposal has sufficient support, open a PR that contains the actual file change in `rulebook/`. Reference the Issue number in the PR description.

The PR must:
- Change only files in `rulebook/`
- Include valid frontmatter in all modified files
- Pass the automated validation check

## Step 4: Vote

A GitHub Action submits the PR to the Mantle governance contract for an on-chain vote. $MNT token holders vote on-chain. The PR is labeled `vote-active` during the voting period.

## Step 5: Resolution

- **Vote passes** — PR auto-merges. Operators are notified to pull updated config.
- **Vote fails** — PR is closed with label `vote-failed`. Issue remains open for revision.

## Rules

- One proposal per PR. Don't bundle unrelated changes.
- Emergency Actions have a 48-hour voting window. Use only for genuine system issues.
- Constitutional Amendments (changes to governance rules) require >75% supermajority.
- The Governance Agent cannot propose changes to its own parameters (`governance.md`).
- After a parameter is changed, respect the cooldown period before proposing another change to the same parameter.
