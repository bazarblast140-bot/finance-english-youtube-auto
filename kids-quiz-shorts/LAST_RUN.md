# Last run
- when   : 2026-12-29 11:20 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | खजुराहो के मंदिर किस राज्य में हैं? 🤔 | India GK Question Answer
- duration_sec: 19.1
- voice_engines: ['gemini']
- youtube_url: https://youtube.com/shorts/Tooh7RrSZPE
- scheduled_for: 2026-12-30T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-30T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/Tooh7RrSZPE
[thumb] set OK -> Tooh7RrSZPE
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 0/464 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 0/158 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] reuse (cooldown poora): g157 last 2026-09-10
[pick] भारत/g157: खजुराहो के मंदिर किस राज्य में हैं?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini key#1 request failed: ReadTimeout
🎙  voice: gemini
```

## telegram
```
telegram: sent (http 200)
```
