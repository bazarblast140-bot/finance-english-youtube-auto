# Last run
- when   : 2026-12-24 09:44 UTC
- slot   : evening
- privacy: public
- upload : success

## metadata
- title: India GK Quiz in Hindi | भारत में सबसे ज़्यादा बोली जाने वाली भाषा कौन… 🤔 | India GK Question Answer
- duration_sec: 19.33
- voice_engines: ['elevenlabs', 'gemini']
- youtube_url: https://youtube.com/shorts/4FniAFC_wI4
- scheduled_for: 2026-12-25T12:00:00Z

## upload output (tail)
```
[upload] privacy=private + publishAt=2026-12-25T12:00:00Z
[upload] token scopes: youtube, youtube.force-ssl, youtube.readonly, youtube.upload
[upload] channel: QUIZ PATHSHALA
[upload] done -> https://youtube.com/shorts/4FniAFC_wI4
[thumb] set OK -> 4FniAFC_wI4
[upload] comment abhi skip: video private/scheduled hai (YouTube 403 deta). Public hone ke baad catch-up pending comment daalega.
```

## pick / hook (repeat + bank stock)
```
[pick] stock quiz: 0/464 fresh (~0.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] stock paheli: 4/158 fresh (~4.0 din) — WARNING: 7 din se kam. Naye sawaal data/questions.json me jodo; tab tak sabse purane sawaal (least-recently-used) dobara jaayenge.
[pick] reuse (cooldown poora): g155 last 2026-09-05
[pick] भारत/g155: भारत में सबसे ज़्यादा बोली जाने वाली भाषा कौन सी है?
[hook] on-screen: क्या आप सही जवाब दे पाएंगे?
```

## voice
```
[tts] Gemini bad response (key#1): 'content'
[tts] Gemini bad response (key#1): 'content'
[tts] Gemini key#1 -> 429 daily quota khatam, is run me band
🎙  voice: elevenlabs, gemini
```

## telegram
```
telegram: sent (http 200)
```
