# Voice Interfaces

Cortex Arena's voice capabilities let you control the platform by speaking naturally.

## Overview

Voice interfaces in Cortex Arena are powered by **OpenAI Whisper**, providing:

- **95%+ accuracy** — State-of-the-art speech recognition
- **99+ languages** — Multilingual support
- **26x realtime** — Fast processing on our H100 GPU
- **Voice-to-Quest** — Create tasks by speaking

## Features

### 🎤 Voice Recording

Record audio directly in the browser:

1. Click the **microphone button**
2. Speak naturally
3. Click **stop** when done
4. Audio is automatically transcribed

### 📁 Audio Upload

Upload pre-recorded audio files:

- Supported formats: MP3, WAV, M4A, WebM, OGG
- Max file size: 25 MB
- Supports long-form audio (meetings, interviews)

### 🌐 Translation

Translate non-English audio to English:

1. Select **Translate** mode
2. Record or upload audio in any language
3. Receive English transcription

### 🎯 Voice-to-Quest

Create quests by speaking:

> "Create a quest to analyze 5 properties in Austin by Friday, high priority"

The AI extracts:
- **Title**: "Analyze 5 properties in Austin"
- **Priority**: High
- **Due date**: Friday
- **Tags**: `property-analysis`, `austin`

## Using the Transcription Page

Navigate to `/transcribe` to access full voice features:

```
┌─────────────────────────────────────────────────┐
│  VOICE TRANSCRIPTION                            │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│                                                 │
│  [Transcribe] [Translate]                       │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │                                         │   │
│  │    🎤 Start Recording                   │   │
│  │                                         │   │
│  │    [Upload Audio]                       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  📝 TRANSCRIPTS                                 │
│  ─────────────────                             │
│  • Meeting notes from 2:30 PM (245 words)      │
│  • Voice memo (52 words)                        │
│                                                 │
└─────────────────────────────────────────────────┘
```

## API Integration

### Transcribe Audio

```bash
curl -X POST https://api.crella.ai/api/v1/audio/transcribe \
  -F "audio=@meeting.mp3"
```

**Response:**
```json
{
  "success": true,
  "text": "This is the transcribed text...",
  "language": "en",
  "duration": 125.4,
  "processing_time": 4.8
}
```

### Voice-to-Quest

```bash
curl -X POST https://api.crella.ai/api/v1/audio/voice-to-quest \
  -F "audio=@task-description.mp3"
```

**Response:**
```json
{
  "success": true,
  "quest": {
    "quest_id": "quest-abc123",
    "title": "Analyze 5 properties in Austin",
    "description": "...",
    "priority": "high",
    "tags": ["property-analysis", "austin"],
    "raw_transcript": "Create a quest to..."
  }
}
```

## Programmatic Usage

### Using the VoiceRecorder Component

```tsx
import { VoiceRecorder } from '@/components/voice';

function MyPage() {
  const handleTranscript = (text: string) => {
    console.log('Transcribed:', text);
  };

  return (
    <VoiceRecorder
      mode="transcribe"
      onTranscriptReceived={handleTranscript}
      placeholder="Click to start recording..."
    />
  );
}
```

### Using the Hook

```tsx
import { useVoiceRecorder } from '@/lib/voice';

function MyComponent() {
  const {
    state,
    startRecording,
    stopRecording,
    isSupported,
  } = useVoiceRecorder({
    onRecordingStop: async (blob) => {
      // Process audio blob
    },
  });

  return (
    <button onClick={state.isRecording ? stopRecording : startRecording}>
      {state.isRecording ? 'Stop' : 'Record'}
    </button>
  );
}
```

## Best Practices

### For Best Transcription Quality

1. **Use a good microphone** — External mic > laptop mic
2. **Minimize background noise** — Quiet environment helps
3. **Speak clearly** — Normal pace, clear enunciation
4. **Add punctuation cues** — Say "period" or "comma" if needed

### For Voice-to-Quest

1. **Be specific** — Include all relevant details
2. **Mention priority** — "high priority", "urgent", "low"
3. **Include deadlines** — "by Friday", "due tomorrow"
4. **Name assignees** — "assign to John" (if supported)

## Troubleshooting

### Microphone Not Working

- Check browser permissions (Settings → Privacy → Microphone)
- Ensure HTTPS connection (required for mic access)
- Try a different browser

### Poor Transcription Quality

- Check audio input level
- Reduce background noise
- Speak closer to microphone
- Try uploading a cleaner recording

### Voice Service Unavailable

- Check if Whisper backend is running
- Verify `VOICE_BACKEND_URL` environment variable
- Check network connectivity

---

{% hint style="info" %}
**Pro Tip**: For long meetings, record in segments of 5-10 minutes for faster processing and easier review.
{% endhint %}
