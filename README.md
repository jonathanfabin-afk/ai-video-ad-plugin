# AI Video Ad Plugin

End-to-end AI video ad production for solo operators. Free-first. Bilingual (English + Hebrew). No GPU required.

The user says what they're selling. The plugin walks them through positioning → hook → storyboard → narration → music → assembly → measurement. Ends with a shipped MP4 and a reusable brief for next time.

## What's inside

| Component | What it does |
|---|---|
| `ad-video-director` skill | The orchestrator. Intake, brief generation, tier decision, render guidance, assembly, measurement. |
| `ad-video-tools` skill | Command-level reference for every tool in the pipeline (Veo, Kling, Chatterbox, MusicGen, DaVinci Resolve). |
| `marketing-director` agent | Routes marketing work through the right skills. Written by Jonathan Fabin. |
| `product-marketing-context`, `marketing-psychology`, `ad-creative`, `video`, `analytics-tracking` skills | The 5 marketing skills the pipeline chains through. Bundled from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT). See `CREDITS.md`. |

## Install

### Via Claude Code plugin marketplace (recommended)

```
/plugin marketplace add jonathanfabin-afk/ai-video-ad-plugin
/plugin install ai-video-ad@ai-video-ad-plugin
```

### Manual install (copy to skills directory)

Clone the repo, then copy `.claude/skills/*` and `.claude/agents/*` into your `~/.claude/skills/` and `~/.claude/agents/` respectively.

```powershell
git clone https://github.com/jonathanfabin-afk/ai-video-ad-plugin.git
Copy-Item -Recurse .\ai-video-ad-plugin\.claude\skills\* $HOME\.claude\skills\
Copy-Item .\ai-video-ad-plugin\.claude\agents\marketing-director.md $HOME\.claude\agents\
```

Reload Claude Code afterwards.

## Prerequisites

**Required (one-time setup for the free tier):**

- Google account (for Veo 3.1 via https://labs.google/flow)
- Python 3.10+ with `pip` (for Chatterbox and MusicGen local)
- DaVinci Resolve 20.1 free — https://www.blackmagicdesign.com/products/davinciresolve
- Rubik or Heebo font installed (for Hebrew subtitles) — free on Google Fonts

**Optional (Tier 1+):**

- ElevenLabs Starter subscription ($5/mo) for pro Hebrew VO
- Kling Standard subscription ($6.99/mo) for commercial video rights

## First use

Open Claude Code in any directory and say:

> I want to create a video ad for my product.

Or:

> /ad-video-director

The skill will:

1. Ask you the 8 intake questions
2. Route through the marketing skills to produce an `ad-brief.md`
3. Show you the tool tier decision table (free → $27/mo)
4. Walk you through generating each layer with the tools of your chosen tier
5. Guide you through DaVinci Resolve assembly with Hebrew RTL support
6. Hand you UTM tracking + KPI thresholds

Total time for a 30-second ad, Tier 0 (free): 1–2 days (limited by daily credit caps on Veo/Kling).
Total time for the same ad, Tier 2 ($6.99/mo): 3–5 hours end-to-end.

## Language support

- **English** — full support end-to-end. VO via Veo native audio, Kokoro (if installed), Chatterbox EN, or ElevenLabs.
- **Hebrew** — full support with Chatterbox Multilingual (free) or ElevenLabs Starter (paid). Subtitles authored externally and burned in DaVinci Resolve with a Hebrew-shaping font.
- **Kokoro TTS does NOT support Hebrew** — use Chatterbox or ElevenLabs.

## Tool tier at a glance

| Tier | Cost/mo | Commercial rights | Notes |
|---|---|---|---|
| 0 — Free | $0 | Gray area | Personal-scale ads only |
| 1 — $5 | $5 | Same as Tier 0 | Cheapest quality upgrade (Hebrew VO) |
| 2 — $6.99 | $7 | ✅ Full | First fully commercial-safe tier |
| 3 — ~$17 | $17 | ✅ Full | Kling Standard + ElevenLabs Starter |
| 4 — ~$27 | $27 | ✅ Full + SOTA hero shots | Ceiling stack |

Full table with per-column detail is inside the `ad-video-director` skill.

## What this plugin does NOT do

- Long-form video (>90s) — this is for short-form ads only.
- Live-action shoots — no real cameras, actors, or locations.
- Edit existing video — this is a generation pipeline, not an editor.
- Paid ad platform bidding / targeting — see `paid-ads` skill separately.

## License

MIT. See `LICENSE`.

Bundled marketing skills are also MIT — see `CREDITS.md` for attribution.

## Contributing

Issues and PRs welcome at https://github.com/jonathanfabin-afk/ai-video-ad-plugin.
