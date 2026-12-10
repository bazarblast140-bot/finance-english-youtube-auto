# Last run
- when   : 2026-12-10 10:11 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | भारतीय राष्ट्रीय ध्वज का मूल डिज़ाइन किसने तै… 🤔 | India GK Question Answer
- duration_sec: 22.53
- voice_engines: ['gemini']
- youtube_url: https://youtube.com/shorts/MRauMZCN2hg
- scheduled_for: 2026-12-11T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-11T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/MRauMZCN2hg
[thumb] set OK -> MRauMZCN2hg
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 12/464 fresh (~3.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 18/158 fresh (~18.0 din)
[pick] भारत/g371: भारतीय राष्ट्रीय ध्वज का मूल डिज़ाइन किसने तैयार किया?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini bad response (key#1): 'content'
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
[tts] Gemini bad response (key#2): 'content'
🎙  voice: gemini
```

## telegram
```
telegram: sent (http 200)
```
