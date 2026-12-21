# Last run
- when   : 2026-12-21 09:13 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | भारत में पहली रेलगाड़ी कब चली थी? 🤔 | India GK Question Answer
- duration_sec: 25.1
- voice_engines: ['elevenlabs', 'gemini']
- youtube_url: https://youtube.com/shorts/Zr-4xGAEmXw
- scheduled_for: 2026-12-22T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-22T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/Zr-4xGAEmXw
[thumb] set OK -> Zr-4xGAEmXw
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 0/464 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 7/158 fresh (~7.0 din)
[pick] reuse (cooldown poora): g049 last 2026-09-04
[pick] भारत/g049: भारत में पहली रेलगाड़ी कब चली थी?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini bad response (key#1): 'content'
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
[tts] Gemini bad response (key#2): 'content'
[tts] Gemini bad response (key#2): 'content'
🎙  voice: elevenlabs, gemini
```

## telegram
```
telegram: sent (http 200)
```
