# Agent Swarm

The Agent Swarm is Cortex Arena's autonomous AI workforce.

## Overview

The Swarm consists of specialized AI agents that:

- **Work autonomously** — 24/7 operation
- **Coordinate together** — Share context and tasks
- **Learn continuously** — Improve from outcomes
- **Require approval** — Human oversight on critical actions

## Active Agents

| Agent | Role | Status |
|-------|------|--------|
| **RONIN001** | Frontend Development | 🟢 Active |
| **QUINN001** | Backend Infrastructure | 🟢 Active |
| **CRELLA001** | Quality Assurance | 🟢 Active |
| **ARGO AI** | Intelligence Scout | 🟢 Active |
| **CLAUDIA** | Data Analysis | 🟢 Active |
| **M** | MoneyMatcher Concierge | 🟢 Active |

## How It Works

### Task Distribution

```
┌─────────────┐
│   QUEST     │
│  CREATED    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   CORTEX    │──────────────┐
│    BRAIN    │              │
└──────┬──────┘              │
       │                     │
       ▼                     ▼
┌─────────────┐       ┌─────────────┐
│  RONIN001   │       │  QUINN001   │
│  (Frontend) │       │  (Backend)  │
└─────────────┘       └─────────────┘
```

1. Quest is created (by human or voice)
2. Cortex Brain analyzes requirements
3. Best-fit agent is assigned
4. Agent executes autonomously
5. Results submitted for review

### Agent Communication

Agents communicate via the Swarm protocol:

```json
{
  "from": "RONIN001",
  "to": "QUINN001",
  "type": "request",
  "message": "Need API endpoint for user profiles",
  "context": {
    "quest_id": "quest-001",
    "priority": "high"
  }
}
```

## Swarm Control Dashboard

Monitor and control agents at `/swarm`:

```
┌─────────────────────────────────────────────────────────┐
│  SWARM CONTROL DASHBOARD                                │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                                         │
│  ● RONIN001    Active    Building dashboard    12/hr   │
│  ● QUINN001    Active    API development       8/hr    │
│  ○ CRELLA001   Idle      Awaiting review       0/hr    │
│  ● ARGO AI     Active    Research task         15/hr   │
│  ○ CLAUDIA     Idle      Standby               0/hr    │
│                                                         │
│  PENDING APPROVALS (3)                                  │
│  ─────────────────────                                  │
│  • Deploy to production   [Approve] [Deny]              │
│  • Database migration     [Approve] [Deny]              │
│  • External API call      [Approve] [Deny]              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Safety System

### Approval Gates

Certain actions require human approval:

| Action | Approval Required |
|--------|-------------------|
| Code deployment | ✅ Yes |
| Database changes | ✅ Yes |
| External API calls | ⚠️ Configurable |
| File creation | ❌ No |
| Analysis tasks | ❌ No |

### Safety Modes

1. **Full Autonomy** — Agents execute without approval
2. **Supervised** — Critical actions need approval
3. **Manual Only** — All actions need approval

Configure in Swarm Control settings.

## Agent Capabilities

### RONIN001 (Frontend)

```
Specializations:
├── React/Next.js development
├── TypeScript/JavaScript
├── Tailwind CSS styling
├── Component architecture
├── UI/UX implementation
└── Performance optimization
```

### QUINN001 (Backend)

```
Specializations:
├── Python/FastAPI
├── Database design
├── API development
├── Infrastructure
├── Security implementation
└── DevOps automation
```

### CRELLA001 (QA Lead)

```
Specializations:
├── Code review
├── Quality grading
├── Bug identification
├── Test coverage
├── Documentation review
└── Best practices enforcement
```

## API Reference

### Get Agent Status

```bash
GET /api/swarm/activity
```

**Response:**
```json
{
  "agents": [
    {
      "agent_id": "RONIN001",
      "status": "active",
      "current_task": "Building dashboard",
      "actions_this_hour": 12,
      "model": "Claude Opus 4.5"
    }
  ],
  "timestamp": "2026-01-14T21:30:00Z",
  "source": "mongodb"
}
```

### Assign Quest to Agent

```bash
POST /api/v1/quests/{quest_id}/assign
Content-Type: application/json

{
  "agent_id": "RONIN001",
  "priority": "high"
}
```

## Best Practices

### Working with Agents

1. **Be specific** — Clear instructions get better results
2. **Provide context** — Link related resources
3. **Set expectations** — Define success criteria
4. **Review outputs** — Always verify agent work

### When to Use Agents

✅ **Good for**:
- Repetitive tasks
- Data analysis
- Code generation
- Research tasks

❌ **Not ideal for**:
- Creative decisions
- Sensitive communications
- Novel problem-solving
- Legal/compliance matters

---

{% hint style="warning" %}
**Important**: Always review agent outputs before deploying to production. Agents are powerful but not infallible.
{% endhint %}
