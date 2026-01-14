# Configuration

Customize Cortex Arena for your team's needs.

## Environment Variables

### Core Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend API URL | `http://localhost:8003` |
| `NEXT_PUBLIC_WS_URL` | WebSocket URL | `null` (disabled) |
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017` |

### Voice Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `VOICE_BACKEND_URL` | Whisper API URL | `http://localhost:8011` |
| `NEXT_PUBLIC_ENABLE_VOICE` | Enable voice features | `true` |

### Feature Flags

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXT_PUBLIC_ENABLE_ANALYTICS` | Enable analytics tracking | `true` |
| `NEXT_PUBLIC_ENABLE_SOUNDS` | Enable sound notifications | `true` |

## Sound Configuration

Cortex Arena includes a sound notification system. Configure it via the UI or programmatically:

```typescript
import { soundManager } from '@/lib/audio';

// Set volume (0-1)
soundManager.setVolume(0.5);

// Enable/disable sounds
soundManager.setEnabled(true);

// Category-specific controls
soundManager.setCategoryEnabled('quest', true);
soundManager.setCategoryEnabled('revenue', true);
soundManager.setCategoryEnabled('agent', true);
soundManager.setCategoryEnabled('system', false);
```

### Available Sound Events

| Sound | Event | Description |
|-------|-------|-------------|
| `quest-created` | New quest | Bright ping |
| `quest-completed` | Quest done | Victory fanfare |
| `lead-generated` | New lead | Cash register |
| `loan-funded` | Loan funded | Jackpot sound |
| `agent-started` | Agent active | Tech boot-up |
| `agent-completed` | Agent done | Success beep |

## Theme Configuration

Customize the visual theme in `tailwind.config.ts`:

```typescript
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        'brand-purple': '#8b5cf6',
        'brand-cyan': '#22d3ee',
        'red-accent': '#ef4444',
        'green-status': '#22c55e',
      },
      fontFamily: {
        orbitron: ['Orbitron', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
    },
  },
};
```

## Navigation Configuration

Customize the main navigation in `components/HeaderNav.tsx`:

```typescript
const mainNav = [
  { name: "Mission Hub", href: "/", icon: Home },
  { name: "QWEN", href: "/qwen", icon: Brain },
  { name: "Activity", href: "/activity", icon: Activity },
  { name: "Transcribe", href: "/transcribe", icon: Mic, highlight: true },
  // Add your custom pages here
];
```

## API Timeouts

Configure API request timeouts:

```typescript
// lib/api.ts
export const API_CONFIG = {
  timeout: 30000,        // 30 seconds
  retries: 3,            // Retry failed requests
  retryDelay: 1000,      // 1 second between retries
};
```

## Database Indexes

For optimal MongoDB performance, create these indexes:

```javascript
// MongoDB indexes
db.quests.createIndex({ "status": 1, "created_at": -1 });
db.quests.createIndex({ "assigned_to": 1 });
db.agent_activity.createIndex({ "agent_id": 1, "last_heartbeat": -1 });
db.activities.createIndex({ "timestamp": -1 });
```

## Caching Configuration

Configure Redis caching (optional):

```env
REDIS_URL=redis://localhost:6379
CACHE_TTL=300  # 5 minutes
```

## Logging

Configure logging levels:

```env
LOG_LEVEL=info  # debug, info, warn, error
LOG_FORMAT=json # json, text
```

## Performance Tuning

### Next.js Optimization

```javascript
// next.config.js
module.exports = {
  experimental: {
    optimizeCss: true,
  },
  images: {
    domains: ['your-cdn.com'],
    formats: ['image/avif', 'image/webp'],
  },
  compress: true,
};
```

### Memory Limits

For PM2, configure memory limits:

```json
// ecosystem.config.js
{
  "name": "cortex-frontend",
  "max_memory_restart": "500M",
  "node_args": "--max-old-space-size=512"
}
```

---

{% hint style="tip" %}
**Pro Tip**: Use environment-specific `.env` files:
- `.env.local` — Local development
- `.env.production` — Production builds
- `.env.test` — Test environment
{% endhint %}
