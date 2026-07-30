# HaytonsGB 👋

Content creator and streamer, building **local-first desktop tools** — software that runs
entirely on your own machine, with no accounts, no uploads and no subscriptions.

Everything here started because a tool I wanted for my own content either cost a monthly fee or
wanted my data.

## What I've built

### 🎬 [FlowClip](https://github.com/HaytonsGB/FlowClip)
A clip editor for TikTok and YouTube Shorts. Rather than cropping a 16:9 gameplay clip to a
vertical slice and losing most of the frame, you compose the output from regions — facecam,
gameplay and minimap stacked into 9:16. Auto-captions run locally with Whisper, so there's no
per-minute charge and nothing leaves your PC.

`Electron` · `TypeScript` · `FFmpeg` · `whisper.cpp`

### 🎙️ [FlowLocal](https://github.com/HaytonsGB/FlowLocal)
Voice dictation for Windows. Hold a hotkey, speak, and clean text appears wherever your cursor
is. All transcription happens on your PC — no audio ever leaves the machine.

`Python` · `faster-whisper` · `CTranslate2`

## Why local-first

Speech-to-text and video editing are the two things creators most often rent by the month, and
both run perfectly well on hardware people already own. These are what that looks like when you
stop paying rent for it.

I build these for my own clips first, so they get fixed when they annoy me.

Both are MIT licensed. Download, fork, or tell me what's broken —
[issues](https://github.com/HaytonsGB/FlowClip/issues) are welcome.
