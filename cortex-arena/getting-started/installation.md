# Installation

Complete installation guide for Cortex Arena in production environments.

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **CPU** | 4 cores |
| **RAM** | 8 GB |
| **Storage** | 20 GB SSD |
| **Node.js** | 18.0+ |
| **MongoDB** | 6.0+ |

### Recommended (Production)

| Component | Requirement |
|-----------|-------------|
| **CPU** | 8+ cores |
| **RAM** | 16+ GB |
| **Storage** | 100 GB SSD |
| **GPU** | NVIDIA (for voice/AI) |
| **Node.js** | 20.x LTS |
| **MongoDB** | Atlas or 7.0+ |

## Installation Methods

### Method 1: Standard Installation

```bash
# Clone repository
git clone https://github.com/JKAIBUILDIQ/cortex-arena.git
cd cortex-arena

# Install dependencies
npm install

# Build for production
npm run build

# Start production server
npm start
```

### Method 2: Docker Installation

```bash
# Clone repository
git clone https://github.com/JKAIBUILDIQ/cortex-arena.git
cd cortex-arena

# Build Docker image
docker build -t cortex-arena .

# Run container
docker run -d \
  -p 3000:3000 \
  -e MONGODB_URI="mongodb://..." \
  -e NEXT_PUBLIC_API_URL="https://api.yourdomain.com" \
  --name cortex-arena \
  cortex-arena
```

### Method 3: PM2 (Recommended for VPS)

```bash
# Install PM2 globally
npm install -g pm2

# Clone and build
git clone https://github.com/JKAIBUILDIQ/cortex-arena.git
cd cortex-arena
npm install
npm run build

# Start with PM2
pm2 start npm --name "cortex-frontend" -- start

# Save PM2 configuration
pm2 save
pm2 startup
```

## Environment Configuration

Create `.env.local` with the following variables:

```env
# ============================================
# CORTEX ARENA CONFIGURATION
# ============================================

# API Endpoints
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
NEXT_PUBLIC_WS_URL=wss://api.yourdomain.com
NEXT_PUBLIC_CORTEX_API=https://api.yourdomain.com

# Voice API (Whisper)
VOICE_BACKEND_URL=http://localhost:8011

# Database
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/cortex_arena

# Authentication (optional)
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=https://yourdomain.com

# Feature Flags
NEXT_PUBLIC_ENABLE_VOICE=true
NEXT_PUBLIC_ENABLE_ANALYTICS=true
```

## Backend Services

Cortex Arena requires several backend services:

### 1. Cortex Backend (FastAPI)

```bash
cd /path/to/cortex-backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8003
```

### 2. Voice Service (Whisper)

```bash
cd /path/to/voice-service
python -m pip install -r requirements.txt
python server.py --port 8011
```

### 3. MongoDB

Use MongoDB Atlas (recommended) or self-host:

```bash
# Docker
docker run -d \
  -p 27017:27017 \
  -v mongodb_data:/data/db \
  --name mongodb \
  mongo:7.0
```

## Nginx Configuration

For production, use Nginx as a reverse proxy:

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8003;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## SSL/TLS Setup

Use Let's Encrypt for free SSL certificates:

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Auto-renewal
sudo certbot renew --dry-run
```

## Verification

After installation, verify everything is working:

```bash
# Check frontend
curl -I https://yourdomain.com

# Check API
curl https://yourdomain.com/api/v1/health

# Check voice service
curl http://localhost:8011/api/v1/audio/status
```

## Troubleshooting

### Common Issues

**Port already in use**
```bash
lsof -i :3000
kill -9 <PID>
```

**MongoDB connection failed**
- Check MongoDB is running
- Verify connection string
- Check firewall rules

**Build errors**
```bash
rm -rf .next node_modules
npm install
npm run build
```

---

{% hint style="warning" %}
**Security Note**: Never commit `.env.local` to version control. Add it to `.gitignore`.
{% endhint %}
