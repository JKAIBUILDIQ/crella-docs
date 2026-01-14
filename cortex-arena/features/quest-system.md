# Quest System

The Quest System is Cortex Arena's gamified approach to task management.

## What is a Quest?

A Quest is a task with superpowers:

- **XP Rewards** — Earn experience points on completion
- **Priority Tiers** — Critical, High, Medium, Low
- **AI Analysis** — Automatic effort estimation
- **Sound Effects** — Satisfying audio feedback
- **Leaderboards** — Compete and climb ranks

## Quest Lifecycle

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   CREATED   │───▶│   CLAIMED   │───▶│ IN_PROGRESS │───▶│  COMPLETED  │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
      │                                      │
      │                                      ▼
      │                              ┌─────────────┐
      └─────────────────────────────▶│   BLOCKED   │
                                     └─────────────┘
```

### Status Definitions

| Status | Description |
|--------|-------------|
| **Created** | Quest exists but not assigned |
| **Claimed** | Someone has taken ownership |
| **In Progress** | Actively being worked on |
| **Completed** | Successfully finished |
| **Blocked** | Waiting on external dependency |
| **Cancelled** | No longer needed |

## Creating Quests

### Via Voice

Simply speak your quest:

> "Create a quest: Build the user authentication system, high priority, estimate 8 hours"

### Via UI

1. Navigate to Mission Hub (`/`)
2. Click **"Request New Quest"**
3. Fill in details:
   - Title
   - Description
   - Priority
   - Tags
   - Estimated hours
4. Submit

### Via API

```bash
curl -X POST https://api.crella.ai/api/v1/quests \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Build user auth",
    "description": "Implement OAuth2 authentication",
    "priority": "high",
    "estimated_hours": 8,
    "tags": ["backend", "auth"]
  }'
```

## Priority System

| Priority | Color | Response Time | XP Multiplier |
|----------|-------|---------------|---------------|
| **Critical** | 🔴 Red | < 1 hour | 2.0x |
| **High** | 🟠 Orange | < 4 hours | 1.5x |
| **Medium** | 🟡 Yellow | < 24 hours | 1.0x |
| **Low** | 🟢 Green | Best effort | 0.8x |

## XP & Rewards

### Earning XP

| Action | XP |
|--------|-----|
| Complete Quest | Base XP × Priority Multiplier |
| Early Completion | +20% bonus |
| Quality Bonus (A grade) | +50% bonus |
| Streak Bonus (3+ in row) | +10% per quest |

### XP to Rank

| XP Range | Rank |
|----------|------|
| 0 - 100 | Recruit |
| 101 - 500 | Operator |
| 501 - 2,000 | Specialist |
| 2,001 - 5,000 | Expert |
| 5,001 - 10,000 | Master |
| 10,001+ | Legend |

## Quest Components

### QuestCard

The visual representation of a quest:

```tsx
<QuestCard quest={{
  quest_id: "quest-001",
  title: "Build Dashboard",
  description: "Create analytics dashboard",
  priority: "high",
  status: "in_progress",
  xp_reward: 150,
  assigned_to: "RONIN001"
}} />
```

### Quest Actions

- **View Details** — Open full quest view
- **Claim Quest** — Take ownership
- **Ask AI Help** — Get AI assistance
- **Complete** — Mark as done

## AI Integration

Quests leverage AI for:

### Auto-Estimation

AI analyzes quest descriptions to estimate:
- Effort (hours)
- Complexity (low/medium/high)
- Required skills

### Smart Assignment

AI suggests best-fit assignees based on:
- Past performance on similar quests
- Current workload
- Skill match

### Quality Grading

After completion, AI grades quality:
- **A** — Excellent (90-100%)
- **B** — Good (80-89%)
- **C** — Satisfactory (70-79%)
- **F** — Needs improvement (<70%)

## Best Practices

### Writing Good Quest Titles

✅ **Good**: "Implement user login with OAuth2"
❌ **Bad**: "Fix login"

✅ **Good**: "Analyze 5 Austin properties for DSCR"
❌ **Bad**: "Do analysis"

### Setting Priorities

- **Critical**: Production is down, customer impact
- **High**: Blocking other work, tight deadline
- **Medium**: Normal priority, reasonable timeline
- **Low**: Nice to have, no urgency

### Quest Size

- Ideal: 2-8 hours
- Too small (<1 hour): Combine into larger quest
- Too large (>1 week): Break into sub-quests

---

{% hint style="success" %}
**Gamification Works**: Teams using the Quest System report 40% higher task completion rates.
{% endhint %}
