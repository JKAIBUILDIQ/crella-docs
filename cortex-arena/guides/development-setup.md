# Development Setup

Complete guide to setting up your development environment.

## Prerequisites

### Required

- **Node.js 18+** — JavaScript runtime
- **npm or yarn** — Package manager
- **Git** — Version control

### Recommended

- **VS Code** — Code editor
- **Docker** — For backend services
- **MongoDB Compass** — Database GUI

## Quick Setup

```bash
# Clone repository
git clone https://github.com/JKAIBUILDIQ/cortex-arena.git
cd cortex-arena

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local

# Start development server
npm run dev
```

## Editor Setup

### VS Code Extensions

Install these extensions for the best experience:

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next"
  ]
}
```

### VS Code Settings

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

## Environment Variables

Create `.env.local` with:

```env
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:8003
NEXT_PUBLIC_WS_URL=

# Voice API (optional)
VOICE_BACKEND_URL=http://localhost:8011

# Database (optional)
MONGODB_URI=mongodb://localhost:27017/cortex_arena

# Feature Flags
NEXT_PUBLIC_ENABLE_VOICE=true
NEXT_PUBLIC_ENABLE_SOUNDS=true
```

## Running the Application

### Development Mode

```bash
npm run dev
```

Opens at http://localhost:3000 with hot reload.

### Production Build

```bash
npm run build
npm start
```

### Run Tests

```bash
npm run test        # Unit tests
npm run test:watch  # Watch mode
npm run test:e2e    # E2E tests
```

### Linting

```bash
npm run lint        # Check for issues
npm run lint:fix    # Auto-fix issues
```

## Backend Services

### Option 1: Use Mock API

No backend required for basic development.

### Option 2: Run Local Backend

```bash
# Clone backend repo
git clone https://github.com/JKAIBUILDIQ/cortex-backend.git
cd cortex-backend

# Install dependencies
pip install -r requirements.txt

# Start server
uvicorn main:app --port 8003
```

### Option 3: Use Docker

```bash
docker-compose up -d
```

## Database Setup

### MongoDB (Optional)

```bash
# Using Docker
docker run -d -p 27017:27017 --name mongodb mongo:7.0

# Using MongoDB Atlas (recommended)
# Sign up at mongodb.com/atlas
```

## Troubleshooting

### Port Already in Use

```bash
# Find process using port
lsof -i :3000

# Kill process
kill -9 <PID>
```

### Dependencies Issues

```bash
# Clear node_modules and reinstall
rm -rf node_modules .next
npm install
```

### TypeScript Errors

```bash
# Check TypeScript
npm run type-check

# Restart TS server in VS Code
Cmd+Shift+P → "TypeScript: Restart TS Server"
```

### Environment Variables Not Loading

- Ensure file is named `.env.local`
- Restart dev server after changes
- Check for typos in variable names

## Project Structure

```
cortex-arena/
├── app/                 # Next.js app router pages
│   ├── api/            # API routes
│   ├── (routes)/       # Page routes
│   └── layout.tsx      # Root layout
├── components/          # React components
│   ├── audio/          # Sound components
│   ├── voice/          # Voice components
│   └── ...
├── lib/                 # Utility libraries
│   ├── audio/          # Sound manager
│   ├── voice/          # Voice API client
│   └── ...
├── public/              # Static files
│   ├── images/         # Image assets
│   └── sounds/         # Sound files
├── docs/                # Documentation
└── styles/              # Global styles
```

## Common Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Start dev server |
| `npm run build` | Production build |
| `npm start` | Start production |
| `npm run lint` | Run linter |
| `npm run test` | Run tests |
| `npm run type-check` | Check types |

---

{% hint style="tip" %}
**Pro Tip**: Use `npm run dev -- --turbo` for faster development server (experimental).
{% endhint %}
