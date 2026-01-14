# Architecture

Technical architecture of Cortex Arena.

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                  │
│              Web Browser │ Mobile │ API Consumers               │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CORTEX ARENA FRONTEND                         │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Next.js 14  │  │   React 18   │  │ Tailwind CSS │          │
│  │  App Router  │  │  Components  │  │   Styling    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │    Voice     │  │    Sound     │  │   Framer     │          │
│  │  Recording   │  │   Manager    │  │   Motion     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY                                 │
│                   Nginx / Load Balancer                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│  CORTEX BACKEND  │ │   VOICE SERVICE  │ │  AGENT SWARM     │
│                  │ │                  │ │                  │
│  FastAPI Python  │ │  Whisper Model   │ │  LLM Agents      │
│  Business Logic  │ │  Transcription   │ │  Task Execution  │
│  API Endpoints   │ │  Translation     │ │  Coordination    │
└────────┬─────────┘ └────────┬─────────┘ └────────┬─────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   MongoDB    │  │    Redis     │  │ File Storage │          │
│  │  Documents   │  │    Cache     │  │    Assets    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

## Component Breakdown

### Frontend (Next.js 14)

```
Frontend Layer
├── App Router
│   ├── Server Components
│   ├── Client Components
│   └── API Routes
├── Features
│   ├── Voice Recording
│   ├── Sound Manager
│   ├── Real-time Updates
│   └── Dashboard Visualization
└── UI Framework
    ├── Tailwind CSS
    ├── Framer Motion
    └── Custom Components
```

### Backend (FastAPI)

```
Backend Layer
├── API Services
│   ├── Quest Management
│   ├── Agent Coordination
│   ├── User Authentication
│   └── Analytics
├── Business Logic
│   ├── Quest Processing
│   ├── XP Calculation
│   ├── Quality Grading
│   └── Swarm Orchestration
└── External Integrations
    ├── LLM Providers
    ├── Voice Services
    └── Storage Services
```

### Voice Service

```
Voice Service
├── Audio Processing
│   ├── Format Conversion
│   ├── Noise Reduction
│   └── Segmentation
├── Whisper Model
│   ├── Transcription
│   ├── Translation
│   └── Language Detection
└── Quest Generation
    ├── NLP Processing
    ├── Entity Extraction
    └── Quest Structuring
```

### Agent Swarm

```
Agent Swarm
├── Orchestration
│   ├── Task Distribution
│   ├── Load Balancing
│   └── Health Monitoring
├── Agents
│   ├── RONIN001 (Frontend)
│   ├── QUINN001 (Backend)
│   ├── CRELLA001 (QA)
│   └── ARGO AI (Scout)
└── Communication
    ├── Message Queue
    ├── Event Bus
    └── Coordination Protocol
```

## Data Flow

### Quest Creation Flow

```
1. User speaks quest description
                │
                ▼
2. Audio recorded in browser
                │
                ▼
3. Audio sent to Voice Service
                │
                ▼
4. Whisper transcribes audio
                │
                ▼
5. NLP extracts quest details
                │
                ▼
6. Quest created in database
                │
                ▼
7. Agent assigned via Swarm
                │
                ▼
8. UI updates in real-time
```

### Agent Task Flow

```
1. Quest assigned to agent
                │
                ▼
2. Agent receives task context
                │
                ▼
3. Agent works autonomously
                │
                ▼
4. Actions logged to database
                │
                ▼
5. Work submitted for review
                │
                ▼
6. CRELLA001 grades quality
                │
                ▼
7. XP awarded, stats updated
```

## Database Schema

### Core Collections

```javascript
// Quests Collection
{
  _id: ObjectId,
  quest_id: "quest-abc123",
  title: "Build dashboard",
  description: "...",
  status: "in_progress",
  priority: "high",
  assigned_to: "RONIN001",
  xp_reward: 200,
  created_at: ISODate,
  completed_at: ISODate
}

// Agent Activity Collection
{
  _id: ObjectId,
  agent_id: "RONIN001",
  status: "active",
  current_task: "...",
  actions_this_hour: 12,
  last_heartbeat: ISODate
}

// Activities Collection
{
  _id: ObjectId,
  type: "quest_completed",
  actor: "RONIN001",
  data: { ... },
  timestamp: ISODate
}
```

## Security Architecture

```
Security Layers
├── Network Security
│   ├── HTTPS/TLS
│   ├── Firewall Rules
│   └── DDoS Protection
├── Application Security
│   ├── Authentication
│   ├── Authorization
│   └── Input Validation
├── Data Security
│   ├── Encryption at Rest
│   ├── Encryption in Transit
│   └── Access Control
└── Operational Security
    ├── Audit Logging
    ├── Monitoring
    └── Incident Response
```

## Scalability

### Horizontal Scaling

- Frontend: Vercel Edge Network
- Backend: Kubernetes pods
- Database: MongoDB sharding

### Vertical Scaling

- Voice Service: GPU acceleration
- Agent Swarm: Increased concurrency
- Cache: Redis cluster

---

{% hint style="info" %}
This architecture is designed for scalability, reliability, and performance.
{% endhint %}
