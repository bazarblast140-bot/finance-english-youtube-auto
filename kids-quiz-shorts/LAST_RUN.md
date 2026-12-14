# Last run
- when   : 2026-12-14 08:37 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | भारत की पहली महिला प्रधानमंत्री कौन थीं? 🤔 | India GK Question Answer
- duration_sec: 19.67
- voice_engines: ['elevenlabs']
- youtube_url: https://youtube.com/shorts/WhJG3K-7Tzs
- scheduled_for: 2026-12-15T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-15T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/WhJG3K-7Tzs
[thumb] set OK -> WhJG3K-7Tzs
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 1/464 fresh (~0.2 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 14/158 fresh (~14.0 din)
[pick] reuse (cooldown poora): g050 last 2026-08-29
[pick] भारत/g050: भारत की पहली महिला प्रधानमंत्री कौन थीं?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini key#1 request failed: ReadTimeout
[tts] Gemini key#1 request failed: ReadTimeout
[tts] Gemini key#2 request failed: ReadTimeout
[tts] Gemini key#2 request failed: ReadTimeout
[tts] Gemini key#1 request failed: ReadTimeout
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
[tts] Gemini key#2 request failed: ReadTimeout
[tts] Gemini key#2 request failed: ReadTimeout
[tts] Gemini key#2 request failed: ReadTimeout
[tts] Gemini key#2 -> 429 daily quota khatam, is run me band
🎙  voice: elevenlabs
```

## telegram
```
telegram: sent (http 200)
```
