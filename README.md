# Agents Repository

This repository implements a fully autonomous multi-agent development system powered by GitHub Copilot. Agents operate 24/7, handling issues, shipping PRs, and maintaining the codebase without human intervention.

## Architecture

```
                ┌─────────────────────┐
                │    ORCHESTRATOR      │  ← Runs on schedule (every 2h)
                │  (reads backlog,     │
                │   dispatches agents) │
                └──────────┬──────────┘
                           │ spawns async copilotCodingAgents
      ┌────────────────────┼────────────────────┐
      ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Backend    │    │   Frontend   │    │  Bug Fixer   │
│  Engineer   │    │  Engineer    │    │              │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           ▼
                ┌─────────────────────┐
                │   Code Reviewer     │  ← Reviews all PRs
                └──────────┬──────────┘
                           ▼
                ┌─────────────────────┐
                │    QA Engineer      │  ← Verifies + tests
                └─────────────────────┘
```

## Agents

| Agent | File | Role | Invoked By |
|-------|------|------|------------|
| **Orchestrator** | `Orchestrator.agent.md` | Reads backlog, dispatches all other agents | GitHub Actions schedule |
| **Product Manager** | `Product Manager.agent.md` | Turns raw ideas into structured GitHub issues | Human or Orchestrator |
| **Backend Engineer** | `Backend Engineer.agent.md` | API, database, business logic implementation | Orchestrator |
| **Frontend Engineer** | `Frontend Engineer.agent.md` | React/TypeScript UI implementation | Orchestrator |
| **QA Engineer** | `QA Engineer.agent.md` | Test writing, PR verification | Orchestrator (post-PR) |
| **Code Reviewer** | `Code Reviewer.agent.md` | PR reviews and approvals | Orchestrator (post-PR) |
| **DevOps Engineer** | `DevOps Engineer.agent.md` | CI/CD, Docker, infrastructure | Orchestrator or human |
| **Bug Fixer** | `Bug Fixer.agent.md` | Root cause analysis and bug fixes | Orchestrator |
| **Plan** | `Plan.agent.md` | Architecture planning before complex tasks | Any agent or human |
| **Beast Mode** | `Beast Mode.agent.md` | Maximum autonomy, any task | Human |
| **Senior Dev Edition** | `Senior Dev Edition.agent.md` | Senior-level full-stack development | Human |

## 24/7 Loop

1. **GitHub Actions** triggers the **Orchestrator** every 2 hours
2. Orchestrator reads open issues from backlog
3. Spawns `copilotCodingAgent` for each unassigned issue
4. Agents create branches, implement changes, open PRs
5. Code Reviewer agent reviews PRs
6. Approved PRs auto-merge if CI passes

## Issue Labels

| Label | Meaning |
|-------|---------|
| `ready` | Scoped and ready for agent pickup |
| `agent:dispatched` | Agent is working on this |
| `agent:in-review` | PR opened, awaiting review |
| `agent:done` | Merged and closed |
| `needs-human` | Escalated, requires human judgment |
| `priority:critical` | Immediate fix required |
| `priority:high` | Next dispatch cycle |
| `priority:medium` | Normal queue |
| `priority:low` | Backlog clear |
| `size:xs` | < 2 hours |
| `size:s` | < 1 day |
| `size:m` | < 3 days |
| `size:l` | < 1 week |

## Using Agents in VS Code

### Invoke an agent in chat
```
@Orchestrator scan the backlog and dispatch agents for the top 3 issues
@Product Manager create issues from this feature request: [paste text]
@Bug Fixer investigate issue #42 and fix it
@Beast Mode implement the entire authentication system
```

### Switch agents mid-conversation
You can `@mention` any agent in Copilot chat to switch context to that specialist.

## Setting Up a New Repository

1. Copy `.github/agents/` to new repo
2. Add required GitHub Secrets (see below)
3. Enable GitHub Copilot
4. Create issues with `ready` label
5. Orchestrator will pick them up automatically

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `GITHUB_TOKEN` | Provided by GitHub Actions |
| `COPILOT_AGENT_ENABLED` | Set to `true` to enable async agent dispatch |

## Writing Good Issues

Issues **must** include:
```
## Summary
One paragraph explaining what needs to be built and why.

## Acceptance Criteria
- [ ] Specific, testable outcome 1
- [ ] Specific, testable outcome 2

## Technical Notes
Any implementation hints, affected files, or constraints.
```

Without clear acceptance criteria, agents may be blocked or produce wrong results.

## Monitoring Agent Activity

- Check **Actions** tab for Orchestrator logs
- Open PRs labeled `agent:dispatched`
- Issues in progress labeled `agent:in-review`
- Use `@Orchestrator status` for pipeline overview

## Human Escalation

Agents escalate to humans when:
- Requirements are ambiguous or contradictory
- Task requires external credentials not in environment
- Same issue has 2+ failed agent attempts
- PR has merge conflicts requiring product decisions

Escalated issues are labeled `needs-human` and agent leaves a comment explaining why.
