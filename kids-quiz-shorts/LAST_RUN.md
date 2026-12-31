# Last run
- when   : 2026-12-31 11:15 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | भारत की सिलिकॉन वैली किसे कहा जाता है? 🤔 | India GK Question Answer
- duration_sec: 19.27
- voice_engines: ['gemini']
- youtube_url: https://youtube.com/shorts/z_wZkGifM08
- scheduled_for: 2027-01-01T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2027-01-01T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/z_wZkGifM08
[thumb] set OK -> z_wZkGifM08
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 0/464 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 0/158 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] reuse (cooldown poora): g084 last 2026-09-14
[pick] भारत/g084: भारत की सिलिकॉन वैली किसे कहा जाता है?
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
