# Board Operator's Guide: PMF Forge

This guide describes how to set up and govern the PMF Forge company within the Paperclip UI.

## Setup Sequence
1. **Create the Company**: Match the name and description in `COMPANY.md`.
2. **Define the Top-level Goal**: Use the "Investor-Ready Startup System" goal and success criteria from `COMPANY.md`.
3. **Establish the Org Chart**: 
    - Create the CEO first.
    - Create the four direct reports (Product, Build, Design, Growth & Capital) under the CEO.
    - Match roles and budget allocations defined in `COMPANY.md`.
4. **Deploy Skills**: Upload or connect the 15+ skills from the `skills/` directory.
5. **Phase the Issue Creation**: Start with Phase 1 from `TASK_TREE.md`, then expand.

## Governance Rules
As the Board Operator, your role is to review strategic decisions and intervene only when necessary.

### When to Approve
- CEO's initial strategic plan.
- New agent hiring requests or org tree expansion.
- Material shifts in budget or goals.

### When to Intervene/Override
- **Agent Loops**: If an agent is repeating the same logic or output unnecessarily.
- **Budget Burn**: If budget is being depleted without corresponding artifact progress.
- **Status Stagnation**: If blocked issues aren't being escalated or resolved.
- **Low Quality**: If outputs are thin, recycled, or ignore success criteria.

### Heartbeat Strategy
- **CEO**: 2x daily schedule + event triggers (comments, approvals).
- **Product**: Event-driven + 1x daily review.
- **Build/Design**: Assignment trigger only.
- **Growth & Capital**: Event-driven + 1x daily during "fundraising mode".
