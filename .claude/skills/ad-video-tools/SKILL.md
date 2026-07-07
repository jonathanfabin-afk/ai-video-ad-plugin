---
name: ad-video-tools
description: Tool-specific commands and prompts for the AI video ad pipeline. Use when the user (or the ad-video-director skill) needs step-by-step operational instructions for Veo 3.1, Kling, Chatterbox Multilingual TTS, Kokoro TTS, MusicGen, DaVinci Resolve, or storyboard image tools (Flux/Ideogram/Qwen). Complements ad-video-director — director orchestrates, this skill provides the exact commands.
---

# AI Video Ad Tools — Command Reference

Step-by-step operational guidance for each tool in the pipeline. Invoked by `ad-video-director` during Phase 4 (render). Also usable standalone when the user asks "how do I use Chatterbox for Hebrew?" or similar.

## Video generators

### Veo 3.1 (Google Flow) — free primary

Access: https://labs.google/flow (any Google account, free)

Daily quota: ~50 credits/day → ~12 clips/day at 720p, 8s max per clip. Native audio (English strongest). No watermark on free tier.

Workflow per shot:
1. Open Flow → New project → Text-to-video (or Image-to-video with a reference frame from Phase 3)
2. Paste the shot's `visual` field verbatim as the base prompt
3. Add camera modifier from `camera` field (dolly-in / handheld push / static)
4. Add lighting modifier from `lighting` field
5. Set aspect ratio matching platform (9:16 / 1:1 / 16:9)
6. Add: "cinematic 35mm film, shallow depth of field" as universal quality booster
7. Generate → typically 30–90 seconds queue

If a shot fails 3× in a row, shorten the prompt — Veo (like Kling) degrades on long prompts.

Hebrew: Veo's native audio is English-strongest. Use Veo for silent video; add Hebrew VO separately with Chatterbox.

### Kling 2.x — free overflow / commercial-safe when paid

Access: https://klingai.com (sign up with any email)

Free tier: 66 credits/day, ~10–15 credits per 5-second 720p shot = ~2 clips/day. Small watermark. Bans commercial use in ToS.

Paid: **Kling Standard $6.99/mo** unlocks 660 cred/mo, 1080p, no watermark, commercial rights.

Workflow per shot:
1. klingai.com → Text-to-video or Image-to-video
2. Prompt: paste `visual` field
3. Duration: 5s standard (spending 10 cred), 10s if you have credits (spending ~20 cred)
4. Motion strength: "moderate" default; "strong" for action shots
5. Camera control: pick from Kling's built-in library (dolly, orbit, push) if it matches your `camera` field better than free-form prompting

### Hailuo / MiniMax 2.3 — physics leader (Tier 4 only)

Access: https://hailuoai.video (sign up)

Paid tier: **Hailuo Standard $9.99/mo** — 1080p, commercial, best-in-class physics for motion shots.

Use case in Tier 4: shots involving physical action (dropping objects, water, cloth, running).

### TikTok Symphony — free commercial (TikTok only)

Access: TikTok for Business account required. Symphony includes Seedance 2.0.

Free tier as of April 2026: daily generation quota, 1080p, commercial rights **for TikTok Ads distribution only**. Cannot use output on Meta/YouTube legally.

Mention only if user's Q5 = TikTok.

## Storyboard image generators (Phase 3 pre-work)

### Flux.1 schnell — best free photorealism

Access:
- fal.ai free tier: ~100 images/day
- Replicate free credits: $5 signup credit → ~500 flux-schnell runs

Workflow: one image per shot's `visual` field. Use as reference frame for image-to-video in Veo/Kling.

### Ideogram 3.0 — in-image text (title cards)

Access: https://ideogram.ai free tier ~10 images/day.

Use for opening title cards, CTA end cards, any burned-in text within a still frame.

### Qwen Image Max — character consistency across shots

Access: https://qwen.ai (free tier).

Use case: generate a "character sheet" — same character in 6–10 different poses/expressions. Feed these as image references into Veo/Kling to keep the character consistent across shots.

## Text-to-speech

### Chatterbox Multilingual — Hebrew (free primary)

Install:
```powershell
pip install chatterbox-tts
```

Generate Hebrew VO:
```python
from chatterbox.tts import ChatterboxMultilingualTTS

model = ChatterboxMultilingualTTS.from_pretrained(device="cpu")

# Optional: voice-clone from a 6-second WAV of the target voice
# audio_prompt_path = "path/to/reference-voice.wav"

for i, line in enumerate(narration_hebrew):
    audio = model.generate(
        line["text"],
        language_id="he",
        # audio_prompt_path=audio_prompt_path,  # uncomment for cloning
        exaggeration=0.5,  # 0.3 subtle, 0.7 dramatic
    )
    model.save_audio(audio, f"vo_shot_{i+1}_he.wav")
```

Delivery notes from the brief (whisper / urgent / warm) → tune `exaggeration`. Watermark is inaudible (only detectable by automated analysis).

**Quality gate:** play the first 2 lines to a native Hebrew speaker BEFORE generating the full script. If accent or prosody sounds robotic, either adjust `exaggeration` or fall back to ElevenLabs Starter ($5/mo).

### ElevenLabs Starter — Hebrew (paid, best quality)

Cost: $5/mo. 10,000 characters/month (~7 minutes of audio).

Workflow: elevenlabs.io → Studio → paste Hebrew script → pick voice → generate. Multilingual v2 model has strong Hebrew.

### Kokoro TTS — English only

**Do NOT use for Hebrew.** Kokoro supports EN/ES/FR/HI/IT/JA/PT-BR/ZH only.

For English VO:
```powershell
python -m kokoro-tts.cli "English narration text" --voice af_bella --output vo_en.wav
```

## Music generation

### MusicGen — free, commercial-safe (default)

Install:
```powershell
pip install audiocraft
```

Generate:
```python
from audiocraft.models import MusicGen
from audiocraft.data.audio import audio_write

model = MusicGen.get_pretrained("facebook/musicgen-medium")
model.set_generation_params(duration=30)  # match ad duration

# Paste the entire music_brief as one prompt
prompt = (
    "cinematic orchestral build, 90 bpm, hopeful, "
    "quiet strings intro, drum entry at 0:12, "
    "brass climax at 0:22, resolution at 0:28"
)

wav = model.generate([prompt])
audio_write("music_bed", wav[0].cpu(), model.sample_rate, strategy="loudness")
```

Generate 5–10 variations, pick the one whose mood arc syncs with your shot cuts.

MIT license → safe for paid ads.

### Udio free — draft only, NOT for paid ads

If user knows the ad won't run in paid distribution: Udio free (10/day) delivers noticeably better orchestral texture. But its free tier bans commercial use.

## Video assembly — DaVinci Resolve 20.1

Free download: https://www.blackmagicdesign.com/products/davinciresolve

Install Hebrew-shaping fonts first (free on Google Fonts):
- **Rubik** or **Heebo** — both handle Hebrew ligatures correctly.

Timeline setup:
- 9:16 TikTok/Shorts → 1080×1920
- 1:1 Meta feed → 1080×1080
- 16:9 YouTube → 1920×1080

Cut workflow:
1. Edit page → drop Veo/Kling clips in shot order
2. Trim to match brief's shot durations
3. Sync VO WAVs to shots
4. Fairlight page → music at -6dB relative to VO; side-chain compress music with VO trigger

Hebrew RTL subtitle burn-in:
1. Author SRT externally (hand-type or use Subanana/Simon Says free trial)
2. UTF-8 encoding
3. Deliver page → Subtitles → Import SRT
4. Font: Rubik or Heebo; Direction: RTL; Size: 60–80pt for 1080p
5. Position: bottom 20–25% (safe zone; bottom 15% covered by platform UI)

Color pass (10-min polish):
1. Color page → apply free LUT (Kling/Veo output tends flat)
2. Bump contrast slightly
3. Warm highlights 5–8 units — most ads look better slightly warm

Export:
- Deliver page → Preset: H.264 Master
- Resolution: matches timeline
- Video bitrate: 15–25 Mbps for 1080p
- Audio: AAC 320 kbps stereo
- Filename: `AD_[product]_[platform]_[variant].mp4`

## Universal catches

- **Free-tier limits drift monthly** — verify daily credit counts before scheduling.
- **Watermarks on free video generators** are small but visible. If ad quality matters, upgrade at least to Kling Standard ($6.99).
- **Hebrew text-in-frame** from any AI video generator will look wrong. Add all Hebrew text as burned-in subtitles from a properly-authored SRT.
- **Commercial rights on free tiers** vary. Assume "no" unless the tool's ToS explicitly says otherwise (Veo is ambiguous; Kling/Runway/Pika/Hailuo/Vidu/Luma all explicitly ban commercial on free).
