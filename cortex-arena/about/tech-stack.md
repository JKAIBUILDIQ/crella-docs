# Technology Stack

The technologies powering Cortex Arena.

## Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 14.x | React framework |
| **React** | 18.x | UI library |
| **TypeScript** | 5.x | Type safety |
| **Tailwind CSS** | 3.x | Styling |
| **Framer Motion** | 11.x | Animations |

### Key Libraries

```json
{
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.2.0",
    "typescript": "^5.3.0",
    "tailwindcss": "^3.4.0",
    "framer-motion": "^11.0.0",
    "lucide-react": "^0.300.0",
    "swr": "^2.2.0"
  }
}
```

## Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.12 | Runtime |
| **FastAPI** | 0.100+ | API framework |
| **Uvicorn** | 0.25+ | ASGI server |
| **Pydantic** | 2.x | Validation |

### Key Libraries

```python
# requirements.txt
fastapi>=0.100.0
uvicorn[standard]>=0.25.0
pydantic>=2.0.0
motor>=3.3.0  # Async MongoDB
redis>=5.0.0
python-jose>=3.3.0  # JWT
```

## Database

| Technology | Purpose |
|------------|---------|
| **MongoDB** | Document storage |
| **Redis** | Caching, sessions |

### MongoDB Collections

- `quests` — Quest data
- `agent_activity` — Agent status
- `activities` — Activity feed
- `users` — User accounts

## AI/ML

| Technology | Purpose |
|------------|---------|
| **OpenAI Whisper** | Speech recognition |
| **Claude** | Agent intelligence |
| **GPT-4** | Agent intelligence |

### Voice Processing

```python
# Whisper configuration
model = whisper.load_model("large-v3")
# Device: NVIDIA H100 GPU
# Speed: 26x realtime
# Accuracy: ~95%
```

## Infrastructure

| Component | Technology |
|-----------|------------|
| **Hosting** | DigitalOcean |
| **Reverse Proxy** | Nginx |
| **Process Manager** | PM2 |
| **SSL** | Let's Encrypt |
| **DNS** | Cloudflare |

### Server Specs

```
Production Server
├── CPU: 8 cores
├── RAM: 32 GB
├── Storage: 500 GB SSD
├── GPU: NVIDIA H100 (voice processing)
└── OS: Ubuntu 22.04 LTS
```

## DevOps

| Tool | Purpose |
|------|---------|
| **Git** | Version control |
| **GitHub** | Repository hosting |
| **PM2** | Process management |
| **Docker** | Containerization |

### CI/CD Pipeline

```yaml
# Deployment workflow
1. Push to main branch
2. Run tests
3. Build application
4. Deploy to server
5. Restart services
```

## Monitoring

| Tool | Purpose |
|------|---------|
| **PM2** | Process monitoring |
| **Custom Dashboard** | System metrics |
| **Error Tracking** | Bug monitoring |

## Development Tools

| Tool | Purpose |
|------|---------|
| **VS Code** | Code editor |
| **ESLint** | Linting |
| **Prettier** | Formatting |
| **TypeScript** | Type checking |

### Recommended Extensions

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next",
    "formulahendry.auto-rename-tag"
  ]
}
```

## Why This Stack?

### Next.js

- Server-side rendering
- API routes
- Excellent performance
- Great developer experience

### FastAPI

- Async by default
- Automatic OpenAPI docs
- Fast and lightweight
- Python ecosystem

### MongoDB

- Flexible schema
- Great for documents
- Easy scaling
- Good with Node/Python

### Whisper

- State-of-the-art accuracy
- Open source
- Multilingual support
- Fast inference

---

{% hint style="tip" %}
**Performance**: This stack handles 1000+ requests/second with sub-100ms response times.
{% endhint %}
