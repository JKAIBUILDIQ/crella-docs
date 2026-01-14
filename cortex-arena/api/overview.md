# API Overview

Cortex Arena provides a comprehensive REST API for integration and automation.

## Base URL

```
Production: https://api.crella.ai
Development: http://localhost:8003
```

## Authentication

### API Keys

Include your API key in the header:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://api.crella.ai/api/v1/quests
```

### Session Tokens

For web applications, use session-based authentication:

```bash
curl -X POST https://api.crella.ai/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "..."}'
```

## Response Format

All responses follow a consistent format:

### Success Response

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2026-01-14T21:00:00Z",
    "request_id": "req_abc123"
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      { "field": "email", "message": "Invalid email format" }
    ]
  },
  "meta": {
    "timestamp": "2026-01-14T21:00:00Z",
    "request_id": "req_abc123"
  }
}
```

## Common Endpoints

### System Health

```bash
GET /api/v1/health
```

Returns system status and version information.

### Version Info

```bash
GET /api/v1/meta
```

Returns API metadata and feature flags.

## Rate Limiting

| Plan | Requests/Hour | Requests/Day |
|------|---------------|--------------|
| Free | 100 | 1,000 |
| Pro | 1,000 | 10,000 |
| Enterprise | Unlimited | Unlimited |

Rate limit headers:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705280400
```

## Pagination

List endpoints support pagination:

```bash
GET /api/v1/quests?page=1&limit=20
```

Response includes pagination metadata:

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8,
    "has_next": true,
    "has_prev": false
  }
}
```

## Filtering & Sorting

### Filtering

```bash
GET /api/v1/quests?status=in_progress&priority=high
```

### Sorting

```bash
GET /api/v1/quests?sort=-created_at  # Descending
GET /api/v1/quests?sort=created_at   # Ascending
```

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `UNAUTHORIZED` | 401 | Invalid or missing authentication |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Invalid request data |
| `RATE_LIMITED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |

## SDK & Libraries

### JavaScript/TypeScript

```bash
npm install @cortex-arena/sdk
```

```typescript
import { CortexClient } from '@cortex-arena/sdk';

const client = new CortexClient({
  apiKey: 'YOUR_API_KEY'
});

const quests = await client.quests.list();
```

### Python

```bash
pip install cortex-arena
```

```python
from cortex_arena import Client

client = Client(api_key='YOUR_API_KEY')
quests = client.quests.list()
```

## Webhooks

Subscribe to real-time events:

```bash
POST /api/v1/webhooks
{
  "url": "https://your-app.com/webhook",
  "events": ["quest.created", "quest.completed"]
}
```

See [Webhooks](webhooks.md) for full documentation.

---

{% hint style="info" %}
**Need help?** Check our [API Reference](quests.md) or [open an issue](https://github.com/JKAIBUILDIQ/cortex-arena/issues).
{% endhint %}
