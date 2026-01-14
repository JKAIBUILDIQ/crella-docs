# Voice API

Transcribe audio, create quests from voice, and translate speech.

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/audio/status` | Check Whisper status |
| POST | `/api/v1/audio/transcribe` | Transcribe audio |
| POST | `/api/v1/audio/translate` | Translate audio |
| POST | `/api/v1/audio/voice-to-quest` | Voice to quest |

## Check Status

Verify the voice service is ready.

```bash
GET /api/v1/audio/status
```

### Example Response

```json
{
  "status": "ready",
  "model": "whisper-large-v3",
  "device": "cuda:0",
  "message": "Whisper model loaded and ready"
}
```

### Status Values

| Status | Description |
|--------|-------------|
| `ready` | Service is ready |
| `loading` | Model is loading |
| `error` | Service error |
| `offline` | Service unavailable |

## Transcribe Audio

Convert audio to text.

```bash
POST /api/v1/audio/transcribe
Content-Type: multipart/form-data
```

### Request

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `audio` | file | Yes | Audio file |
| `language` | string | No | Language code (auto-detect if omitted) |

### Example Request

```bash
curl -X POST "https://api.crella.ai/api/v1/audio/transcribe" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "audio=@meeting.mp3"
```

### Example Response

```json
{
  "success": true,
  "text": "Hello, this is a test transcription of the audio file.",
  "language": "en",
  "duration": 5.4,
  "processing_time": 0.8,
  "word_count": 10
}
```

### Supported Formats

- MP3
- WAV
- M4A
- WebM
- OGG
- FLAC

### Size Limits

| Plan | Max File Size | Max Duration |
|------|---------------|--------------|
| Free | 10 MB | 2 minutes |
| Pro | 50 MB | 15 minutes |
| Enterprise | 100 MB | 60 minutes |

## Translate Audio

Translate non-English audio to English.

```bash
POST /api/v1/audio/translate
Content-Type: multipart/form-data
```

### Example Request

```bash
curl -X POST "https://api.crella.ai/api/v1/audio/translate" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "audio=@spanish_audio.mp3"
```

### Example Response

```json
{
  "success": true,
  "original_text": "Hola, esto es una prueba.",
  "translated_text": "Hello, this is a test.",
  "source_language": "es",
  "target_language": "en",
  "duration": 3.2,
  "processing_time": 1.1
}
```

### Supported Languages

99+ languages including:
- Spanish, French, German
- Chinese, Japanese, Korean
- Arabic, Hindi, Portuguese
- And many more...

## Voice to Quest

Create a quest from spoken description.

```bash
POST /api/v1/audio/voice-to-quest
Content-Type: multipart/form-data
```

### Example Request

```bash
curl -X POST "https://api.crella.ai/api/v1/audio/voice-to-quest" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "audio=@task_description.mp3"
```

### Example Voice Input

> "Create a quest to build the analytics dashboard. High priority. Should take about 8 hours. Assign to RONIN001."

### Example Response

```json
{
  "success": true,
  "quest": {
    "quest_id": "quest-voice-abc123",
    "title": "Build the analytics dashboard",
    "description": "Create analytics dashboard as specified",
    "priority": "high",
    "estimated_hours": 8,
    "suggested_assignee": "RONIN001",
    "tags": ["frontend", "analytics", "dashboard"],
    "raw_transcript": "Create a quest to build the analytics dashboard..."
  }
}
```

### AI Extraction

The voice-to-quest system extracts:

| Field | Detection |
|-------|-----------|
| Title | Key action phrase |
| Priority | "high priority", "urgent", etc. |
| Duration | "8 hours", "2 days", etc. |
| Assignee | Mentioned names/IDs |
| Tags | Technology mentions |
| Due date | "by Friday", "tomorrow", etc. |

## Error Handling

### Common Errors

**No Audio File**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "No audio file provided"
  }
}
```

**Unsupported Format**
```json
{
  "success": false,
  "error": {
    "code": "UNSUPPORTED_FORMAT",
    "message": "File format .xyz is not supported"
  }
}
```

**File Too Large**
```json
{
  "success": false,
  "error": {
    "code": "FILE_TOO_LARGE",
    "message": "File exceeds maximum size of 50MB"
  }
}
```

**Service Unavailable**
```json
{
  "success": false,
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "Voice service is currently unavailable"
  }
}
```

## Best Practices

### For Best Results

1. **Audio Quality**: 16kHz sample rate, mono channel
2. **Noise**: Minimize background noise
3. **Format**: WebM or MP3 for web uploads
4. **Duration**: Keep under 5 minutes for fastest processing

### Optimizing for Voice-to-Quest

- Speak clearly and naturally
- Include priority keywords
- Mention time estimates
- State assignee names clearly

---

{% hint style="info" %}
**Rate Limits**: Voice API has separate rate limits. See [API Overview](overview.md#rate-limiting).
{% endhint %}
