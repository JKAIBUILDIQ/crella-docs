# Real-time Dashboards

Cortex Arena includes several real-time dashboards for monitoring and visualization.

## Available Dashboards

### GLYPH — Activity Visualization

**URL**: `/glyph`

GLYPH is an advanced activity visualization system showing:

- Real-time event streams
- Agent activity patterns
- Quest completions
- System health metrics
- Interactive data exploration

```
┌─────────────────────────────────────────────────────────┐
│  GLYPH — ACTIVITY VISUALIZATION                         │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                                         │
│  ┌───────────────────────────────────────────────────┐ │
│  │   ▓▓▓▓░░░░▓▓▓▓▓▓░░░▓▓▓▓▓▓▓▓░░░░▓▓▓▓░░░░░▓▓▓▓▓  │ │
│  │   Activity heatmap over time                      │ │
│  └───────────────────────────────────────────────────┘ │
│                                                         │
│  RECENT ACTIVITY                                        │
│  • Quest completed: "Build Dashboard" (+150 XP)         │
│  • Agent RONIN001 started task                          │
│  • New deal submitted: Austin Portfolio                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### SIGMA HUD — Heads-Up Display

**URL**: `/sigma`

SIGMA provides a tactical HUD with:

- Critical metric panels
- Real-time counters
- Alert notifications
- System status indicators

### Mission Hub — Quest Command Center

**URL**: `/` (Home)

The central command center featuring:

- Active quest overview
- Agent roster
- Quick actions
- Navigation to all features

### Swarm Control — Agent Orchestration

**URL**: `/swarm`

Manage the AI agent swarm:

- Agent status indicators
- Current tasks
- Pending approvals
- Safety controls

### Activity Feed

**URL**: `/activity`

Chronological activity stream:

- Quest events
- Agent actions
- System events
- Triage activities

## Dashboard Features

### Real-time Updates

All dashboards update in real-time using:

- WebSocket connections (when configured)
- Polling fallback (5-10 second intervals)
- Optimistic UI updates

### Sound Notifications

Enable audio feedback for events:

- Quest created: Ascending ping
- Quest completed: Victory fanfare
- Lead generated: Cash register
- Agent completed: Success beep

Configure in Settings (⚙️ icon in header).

### Dark Mode

All dashboards are designed for dark mode:

- Reduces eye strain
- Better for extended monitoring
- Tactical aesthetic

## Customization

### Widget Configuration

Some dashboards support widget customization:

```typescript
// Example widget configuration
const dashboardConfig = {
  layout: 'grid', // or 'list'
  widgets: [
    { id: 'agent-status', position: { x: 0, y: 0 }, size: 'large' },
    { id: 'quest-feed', position: { x: 1, y: 0 }, size: 'medium' },
    { id: 'metrics', position: { x: 0, y: 1 }, size: 'small' },
  ],
};
```

### Color Themes

Customize accent colors:

| Element | Default | Alternative |
|---------|---------|-------------|
| Primary | Cyan (#22d3ee) | Purple (#8b5cf6) |
| Success | Green (#22c55e) | Blue (#3b82f6) |
| Warning | Yellow (#eab308) | Orange (#f97316) |
| Error | Red (#ef4444) | Pink (#ec4899) |

## Performance

### Optimization Tips

1. **Limit visible items** — Show 20-50 items max
2. **Use pagination** — Load more on demand
3. **Disable animations** — If performance is slow
4. **Close unused tabs** — Free up memory

### Data Retention

| Data Type | Retention |
|-----------|-----------|
| Real-time events | 24 hours |
| Activity history | 30 days |
| Analytics | 90 days |
| Audit logs | 1 year |

## Mobile Support

Dashboards are responsive but optimized for desktop:

| Dashboard | Mobile Support |
|-----------|----------------|
| Mission Hub | ✅ Full |
| Activity | ✅ Full |
| GLYPH | ⚠️ Limited |
| SIGMA | ⚠️ Limited |
| Swarm Control | ✅ Full |

---

{% hint style="tip" %}
**Pro Tip**: Use keyboard shortcuts for navigation:
- `G` then `H` — Go to Mission Hub
- `G` then `A` — Go to Activity
- `G` then `S` — Go to Swarm Control
{% endhint %}
