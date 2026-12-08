# Last run
- when   : 2026-12-08 08:44 UTC
- slot   : paheli
- privacy: public
- upload : success

## metadata
- title: Hindi Paheli Quiz | पहाड़ की ओर पुकारने पर वही शब्द लौट आएँ। वो क्या है? 🤔 | Paheli with Answer
- duration_sec: 20.4
- voice_engines: ['elevenlabs', 'gemini']
- youtube_url: https://youtube.com/shorts/3RmeX216h1o
- scheduled_for: 2026-12-09T10:30:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-09T10:30:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/3RmeX216h1o
[thumb] set OK -> 3RmeX216h1o
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 22/464 fresh (~5.5 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 20/158 fresh (~20.0 din)
[pick] पहेली/ph141: पहाड़ की ओर पुकारने पर वही शब्द लौट आएँ। वो क्या है?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
[tts] Gemini key#2 request failed: ReadTimeout
[tts] Gemini key#2 -> 429 daily quota khatam, is run me band
🎙  voice: elevenlabs, gemini
```

## telegram
```
telegram: sent (http 200)
```
