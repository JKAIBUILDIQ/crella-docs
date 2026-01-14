# Authentication

Secure your API requests with proper authentication.

## Methods

Cortex Arena supports three authentication methods:

1. **API Keys** — Best for server-to-server
2. **Session Tokens** — Best for web apps
3. **OAuth 2.0** — Best for third-party integrations

## API Keys

### Creating an API Key

1. Log into Cortex Arena
2. Navigate to Settings → API Keys
3. Click "Create New Key"
4. Set permissions and expiration
5. Copy and store securely

### Using API Keys

Include in the `Authorization` header:

```bash
curl -H "Authorization: Bearer sk_live_abc123..." \
  https://api.crella.ai/api/v1/quests
```

Or as a query parameter (not recommended):

```bash
curl "https://api.crella.ai/api/v1/quests?api_key=sk_live_abc123..."
```

### Key Types

| Type | Prefix | Use Case |
|------|--------|----------|
| Live | `sk_live_` | Production |
| Test | `sk_test_` | Development |
| Restricted | `sk_rstr_` | Limited scope |

### Key Permissions

```json
{
  "key_id": "key_abc123",
  "permissions": {
    "quests": ["read", "write"],
    "agents": ["read"],
    "voice": ["read", "write"],
    "admin": false
  }
}
```

## Session Authentication

### Login

```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbG...",
    "refresh_token": "eyJhbG...",
    "expires_in": 3600,
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "role": "admin"
    }
  }
}
```

### Using Session Tokens

```bash
curl -H "Authorization: Bearer eyJhbG..." \
  https://api.crella.ai/api/v1/quests
```

### Refreshing Tokens

```bash
POST /api/auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbG..."
}
```

### Logout

```bash
POST /api/auth/logout
Authorization: Bearer eyJhbG...
```

## OAuth 2.0

### Authorization Code Flow

1. **Redirect user to authorization**:

```
https://api.crella.ai/oauth/authorize?
  client_id=YOUR_CLIENT_ID&
  redirect_uri=https://your-app.com/callback&
  response_type=code&
  scope=quests:read quests:write
```

2. **User authorizes and redirects back**:

```
https://your-app.com/callback?code=AUTH_CODE
```

3. **Exchange code for tokens**:

```bash
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=AUTH_CODE&
client_id=YOUR_CLIENT_ID&
client_secret=YOUR_CLIENT_SECRET&
redirect_uri=https://your-app.com/callback
```

### Scopes

| Scope | Description |
|-------|-------------|
| `quests:read` | Read quest data |
| `quests:write` | Create/update quests |
| `agents:read` | Read agent data |
| `voice:read` | Access transcriptions |
| `voice:write` | Create transcriptions |
| `admin` | Full administrative access |

## Security Best Practices

### DO

- ✅ Store API keys in environment variables
- ✅ Use HTTPS for all requests
- ✅ Rotate keys regularly
- ✅ Use minimum required permissions
- ✅ Implement token refresh logic

### DON'T

- ❌ Commit API keys to version control
- ❌ Share API keys in public channels
- ❌ Use API keys in client-side code
- ❌ Use production keys for testing
- ❌ Ignore token expiration

## Error Responses

### Invalid Authentication

```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or expired authentication token"
  }
}
```

### Insufficient Permissions

```json
{
  "success": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "This action requires 'admin' permission"
  }
}
```

---

{% hint style="warning" %}
**Security Alert**: Never expose API keys in client-side code or public repositories.
{% endhint %}
