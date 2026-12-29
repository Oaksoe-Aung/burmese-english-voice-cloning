# ObsessedVoice — Free Burmese + English AI Voice Cloning

**Live studio:** https://obsessedvoice.com/  
**Direct Studio app:** https://obsessedvoice.com/studio

ObsessedVoice is a free, browser-based AI voice cloning studio built for **Burmese (`my`) and English mixed-language scripts** (code-switching). No install, no subscription, and no paid voice credits.

## How it works
- **Model:** [`openbmb/VoxCPM2`](https://huggingface.co/openbmb/VoxCPM2) (Apache-2.0, 2B parameters, 30 languages including Burmese, 48 kHz output)
- **Compute:** Runs directly on **your own free Google Colab T4 GPU**
- **Reference transcription:** Verbatim transcript matching via your own free Gemini API key (`gemini-transcribe-1`)
- **Privacy:** Saved voices, dictionary rules, and output history stay locally in your browser (`IndexedDB` / `localStorage`) — audio is not stored on an ObsessedVoice server

## Features
- Voice cloning from an 8–12s clip (upload, record, or extract from video)
- Voice Design from text prompts + controllable style presets
- Multi-speaker Podcast Mode
- Built-in Burmese Unicode normalizer + Zawgyi detection
- Pronunciation dictionary preset packs + custom rules
- Exports: **MP3**, **WAV (48 kHz)**, chunk-synced **SRT subtitles**, **TXT**, and **ZIP**
- Installable PWA (Chrome/Edge on desktop, Add to Home Screen on mobile)

## Honest free-tier limits
- No subscription or paid credits — uses Google Colab's free rolling GPU quota (typically 12–24h cooldown after heavy use)
- First run on a fresh Colab runtime downloads VoxCPM2 (~4.6 GB, ~2–3 min)
- Free Gemini API key required (users in Myanmar may need a VPN for Google AI Studio)

## Responsible use
Only clone your own voice or voices with explicit permission. Apache-2.0 covers the VoxCPM2 weights — not third-party voice consent.

Built by **Oak Soe Aung** — Founder of OBSESSED.
