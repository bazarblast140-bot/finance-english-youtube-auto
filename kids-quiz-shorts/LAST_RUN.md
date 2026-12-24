# Last run
- when   : 2026-12-24 10:58 UTC
- slot   : morning
- privacy: public
- upload : success

## metadata
- title: GK Quiz in Hindi | मोबाइल फ़ोन का आविष्कार किसने किया? 🤔 | GK Question Answer
- duration_sec: 19.03
- voice_engines: ['gemini']
- youtube_url: https://youtube.com/shorts/83_0GuYk8dU
- scheduled_for: 2026-12-25T02:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-25T02:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/83_0GuYk8dU
[thumb] set OK -> 83_0GuYk8dU
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 0/464 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 3/158 fresh (~3.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] reuse (cooldown poora): g070 last 2026-09-07
[pick] सामान्य ज्ञान/g070: मोबाइल फ़ोन का आविष्कार किसने किया?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
[tts] Gemini bad response (key#2): 'content'
🎙  voice: gemini
```

## telegram
```
telegram: sent (http 200)
```
