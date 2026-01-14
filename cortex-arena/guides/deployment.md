# Deployment

Deploy Cortex Arena to production.

## Deployment Options

1. **Vercel** — Easiest for Next.js
2. **Docker** — Full control
3. **VPS + PM2** — Traditional approach
4. **AWS/GCP/Azure** — Enterprise scale

## Vercel Deployment

### 1. Connect Repository

1. Go to [vercel.com](https://vercel.com)
2. Click "Import Project"
3. Select your GitHub repository
4. Configure environment variables

### 2. Environment Variables

In Vercel dashboard, add:

```
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
MONGODB_URI=mongodb+srv://...
```

### 3. Deploy

Vercel automatically deploys on push to `main`.

## Docker Deployment

### Dockerfile

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
EXPOSE 3000
CMD ["node", "server.js"]
```

### Build and Run

```bash
# Build image
docker build -t cortex-arena .

# Run container
docker run -d \
  -p 3000:3000 \
  -e MONGODB_URI="..." \
  --name cortex-arena \
  cortex-arena
```

## VPS Deployment (PM2)

### 1. Setup Server

```bash
# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2
npm install -g pm2
```

### 2. Clone and Build

```bash
git clone https://github.com/JKAIBUILDIQ/cortex-arena.git
cd cortex-arena
npm install
npm run build
```

### 3. Configure PM2

```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'cortex-frontend',
    script: 'node_modules/next/dist/bin/next',
    args: 'start -p 3000',
    env: {
      NODE_ENV: 'production',
    },
  }]
};
```

### 4. Start Application

```bash
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

## Nginx Configuration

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
}
```

## SSL Certificate

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com

# Auto-renewal
sudo certbot renew --dry-run
```

## Health Checks

### Endpoint

```
GET /api/health
```

### Response

```json
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime": 86400
}
```

### Monitoring Services

- **UptimeRobot** — Free monitoring
- **Datadog** — Advanced monitoring
- **New Relic** — APM

## Performance Optimization

### Next.js Settings

```javascript
// next.config.js
module.exports = {
  compress: true,
  poweredByHeader: false,
  generateEtags: true,
  images: {
    domains: ['your-cdn.com'],
    formats: ['image/avif', 'image/webp'],
  },
};
```

### CDN Setup

Use a CDN for static assets:
- Cloudflare (free tier available)
- AWS CloudFront
- Vercel Edge Network

## Scaling

### Horizontal Scaling

```bash
# PM2 cluster mode
pm2 start ecosystem.config.js -i max
```

### Vertical Scaling

Increase server resources:
- CPU cores
- Memory
- Disk I/O

## Rollback

### PM2

```bash
# Save current version
pm2 save

# Rollback
git checkout previous-tag
npm run build
pm2 restart all
```

### Docker

```bash
# Keep previous image
docker tag cortex-arena:latest cortex-arena:backup

# Rollback
docker stop cortex-arena
docker run -d --name cortex-arena cortex-arena:backup
```

---

{% hint style="warning" %}
**Important**: Always test deployments in a staging environment first.
{% endhint %}
