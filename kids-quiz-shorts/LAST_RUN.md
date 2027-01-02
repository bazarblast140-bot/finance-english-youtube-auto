# Last run
- when   : 2027-01-02 08:43 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | भारत में कुल कितने राज्य हैं? 🤔 | India GK Question Answer
- duration_sec: 19.47
- voice_engines: ['gemini']
- youtube_url: https://youtube.com/shorts/3mC8_hmX5lw
- scheduled_for: 2027-01-03T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2027-01-03T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/3mC8_hmX5lw
[thumb] set OK -> 3mC8_hmX5lw
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 0/464 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 0/158 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] reuse (cooldown poora): g040 last 2026-09-18
[pick] भारत/g040: भारत में कुल कितने राज्य हैं?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini key#1 request failed: ReadTimeout
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
🎙  voice: gemini
```

## telegram
```
telegram: sent (http 200)
```
