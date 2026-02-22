# Multi-Agent System

This repository uses an autonomous multi-agent development system powered by **GitHub Copilot**. Agents run 24/7, pulling from the issue backlog and shipping PRs without waiting for human intervention.

---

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

---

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

---

## How the 24/7 Loop Works

1. **GitHub Actions** triggers the **Orchestrator** on a schedule (default: every 2 hours)
2. The Orchestrator reads open issues from the backlog
3. For each unassigned issue, it spawns a **`copilotCodingAgent`** with detailed instructions
4. Each coding agent runs **asynchronously on GitHub's infrastructure** — independent of VS Code
5. Agents create branches, implement changes, and open PRs
6. The Orchestrator spawns a **Code Reviewer** agent for each new PR
7. Approved PRs are auto-merged if CI passes

---

## Issue Labels

The system uses labels to manage state:

| Label | Meaning |
|-------|---------|
| `ready` | Scoped and ready for an agent to pick up |
| `agent:dispatched` | An async coding agent is working on this |
| `agent:in-review` | PR opened, awaiting code review |
| `agent:done` | Merged and closed |
| `needs-human` | Agent escalated — requires human judgment |
| `priority:critical` | Drop everything and fix this |
| `priority:high` | Should be in next dispatch cycle |
| `priority:medium` | Normal queue |
| `priority:low` | Do when backlog is clear |
| `size:xs` | < 2 hours |
| `size:s` | < 1 day |
| `size:m` | < 3 days |
| `size:l` | < 1 week |

---

## Using the Agents in VS Code

### Invoke an agent in chat
```
@Orchestrator scan the backlog and dispatch agents for the top 3 issues
```

```
@Product Manager create issues from this feature request: [paste text]
```

```
@Bug Fixer investigate issue #42 and fix it
```

```
@Beast Mode implement the entire authentication system
```

### Switch agents mid-conversation
You can `@mention` any agent at any time in the Copilot chat to switch context to that specialist.

---

## Setting Up a New Repository

1. Copy the `.github/agents/` directory to your new repo
2. Add the required GitHub Secrets (see below)
3. Enable GitHub Copilot on the repository
4. Create issues with the `ready` label
5. The Orchestrator will pick them up automatically

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `GITHUB_TOKEN` | Auto-provided by GitHub Actions |
| `COPILOT_AGENT_ENABLED` | Set to `true` to enable async agent dispatch |

---

## Writing Good Issues for Agents

For an agent to work autonomously, issues **must** include:

```markdown
## Summary
One paragraph explaining what needs to be built and why.

## Acceptance Criteria
- [ ] Specific, testable outcome 1
- [ ] Specific, testable outcome 2

## Technical Notes
Any implementation hints, affected files, or constraints.
```

**Without clear acceptance criteria, agents will be blocked or produce wrong results.**

---

## Monitoring Agent Activity

- Check the **Actions** tab for Orchestrator run logs
- Open PRs from agents are labeled `agent:dispatched`
- Issues being worked on are labeled `agent:in-review`
- Use `@Orchestrator status` for a real-time pipeline overview

---

## Human Escalation

An agent escalates to a human when:
- Requirements are ambiguous or contradictory
- A task requires external credentials not in the environment
- The same issue has had 2+ failed agent attempts
- A PR has merge conflicts requiring product decisions

Escalated issues are labeled `needs-human` and the agent leaves a comment explaining why.
