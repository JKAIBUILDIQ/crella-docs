# Quick Start

Get Cortex Arena running in under 5 minutes.

## Prerequisites

Before you begin, ensure you have:

- **Node.js 18+** — [Download here](https://nodejs.org/)
- **npm** or **yarn** — Comes with Node.js
- **Git** — [Download here](https://git-scm.com/)

## Step 1: Clone the Repository

```bash
git clone https://github.com/JKAIBUILDIQ/cortex-arena.git
cd cortex-arena
```

## Step 2: Install Dependencies

```bash
npm install
```

Or if you use yarn:

```bash
yarn install
```

## Step 3: Environment Setup

Create a `.env.local` file:

```bash
cp .env.example .env.local
```

Edit `.env.local` with your configuration:

```env
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:8003
NEXT_PUBLIC_WS_URL=ws://localhost:8003

# Voice API (optional)
VOICE_BACKEND_URL=http://localhost:8011

# MongoDB (optional - for persistence)
MONGODB_URI=mongodb://localhost:27017/cortex_arena
```

## Step 4: Start Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🎉 You're Live!

You should see the Cortex Arena Mission Hub:

<figure><img src="../.gitbook/assets/mission-hub-screenshot.png" alt="Mission Hub"><figcaption><p>Cortex Arena Mission Hub</p></figcaption></figure>

## Quick Tour

### Mission Hub (Home)

The central command center showing:
- Active quests and their status
- Agent roster and availability
- Quick actions and shortcuts

### Voice Recording

Click the **🎤 Transcribe** button in the nav to:
- Record voice memos
- Transcribe meetings
- Create quests by speaking

### Agent Dashboard

Visit `/swarm` to see:
- All AI agents and their status
- Current tasks being executed
- Pending approvals

### Activity Feed

Check `/activity` for:
- Real-time system events
- Quest completions
- Agent actions

## What's Next?

<table data-card-size="large" data-view="cards">
  <thead>
    <tr>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Full Installation</strong></td>
      <td>Production setup with all features enabled</td>
    </tr>
    <tr>
      <td><strong>Voice Features</strong></td>
      <td>Set up Whisper for voice transcription</td>
    </tr>
    <tr>
      <td><strong>API Integration</strong></td>
      <td>Connect to the backend services</td>
    </tr>
    <tr>
      <td><strong>Configuration</strong></td>
      <td>Customize for your team's needs</td>
    </tr>
  </tbody>
</table>

---

{% hint style="success" %}
**Stuck?** Check our [FAQ](../about/faq.md) or [open an issue](https://github.com/JKAIBUILDIQ/cortex-arena/issues).
{% endhint %}
