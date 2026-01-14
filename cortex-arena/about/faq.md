# FAQ

Frequently asked questions about Cortex Arena.

## General

### What is Cortex Arena?

Cortex Arena is an AI-powered operations platform that combines voice interfaces, autonomous AI agents, and gamified task management to boost productivity.

### Who is it for?

- Development teams
- Operations teams
- Business analysts
- Anyone wanting to work smarter

### Is it free?

We offer:
- **Free tier** — Basic features, limited usage
- **Pro tier** — Full features, higher limits
- **Enterprise** — Custom solutions

## Voice Features

### What languages are supported?

Whisper supports 99+ languages including:
- English, Spanish, French, German
- Chinese, Japanese, Korean
- Arabic, Hindi, Portuguese
- And many more

### How accurate is transcription?

Approximately 95% accuracy with:
- Clear audio
- Good microphone
- Minimal background noise

### Can I upload audio files?

Yes! Supported formats:
- MP3
- WAV
- M4A
- WebM
- OGG

### What's the maximum audio length?

| Plan | Max Duration |
|------|--------------|
| Free | 2 minutes |
| Pro | 15 minutes |
| Enterprise | 60 minutes |

## Agents

### Are agents autonomous?

Yes, agents work independently but:
- Critical actions require approval
- All work is reviewed by QA
- You maintain full control

### Can I create custom agents?

Not yet, but it's on our [roadmap](roadmap.md).

### How are agents powered?

Agents use leading AI models:
- Claude (Anthropic)
- GPT-4 (OpenAI)
- Local models for specific tasks

## Quests

### How is XP calculated?

```
Base XP × Priority Multiplier × Quality Bonus

Priority Multipliers:
- Critical: 2.0x
- High: 1.5x
- Medium: 1.0x
- Low: 0.8x

Quality Bonuses:
- A Grade: +50%
- B Grade: +20%
- C Grade: 0%
- F Grade: -50%
```

### What are the rank levels?

| XP Range | Rank |
|----------|------|
| 0-100 | Recruit |
| 101-500 | Operator |
| 501-2000 | Specialist |
| 2001-5000 | Expert |
| 5001-10000 | Master |
| 10001+ | Legend |

## Technical

### What browsers are supported?

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Does it work offline?

Basic features work offline:
- Viewing cached content
- Drafting quests

Features requiring connection:
- Voice transcription
- Agent execution
- Real-time updates

### Is my data secure?

Yes:
- HTTPS encryption
- Data encrypted at rest
- Regular security audits
- SOC 2 compliance (in progress)

### Can I self-host?

Enterprise customers can deploy on-premises. Contact sales for details.

## Troubleshooting

### Voice recording doesn't work

1. Check browser permissions
2. Ensure HTTPS connection
3. Try a different browser
4. Check microphone hardware

### Dashboard shows stale data

1. Refresh the page
2. Check network connection
3. Clear browser cache
4. Check WebSocket status

### Agent is stuck

1. Check Swarm Control dashboard
2. Review pending approvals
3. Check for errors in logs
4. Contact support if persistent

## Support

### How do I get help?

- **Documentation**: You're here!
- **GitHub Issues**: Bug reports
- **Email**: support@crella.ai
- **Discord**: Coming soon

### How do I report a bug?

1. Go to GitHub Issues
2. Click "New Issue"
3. Select "Bug Report"
4. Fill out the template
5. Submit

### How do I request a feature?

1. Go to GitHub Issues
2. Click "New Issue"
3. Select "Feature Request"
4. Describe your idea
5. Submit

---

{% hint style="info" %}
**Can't find your answer?** Open a GitHub issue or email support@crella.ai.
{% endhint %}
