# Reels Studio

Automated 9:16 reel-making workspace powered by Google Antigravity, HyperFrames, FFmpeg, Whisper, and Edge TTS.

## Setup

Make sure **Node.js (22+)** and **Python (3.10+)** are installed on your system, then run these commands inside the `Reels Studio` folder:

```bash
npm install
pip install -r requirements.txt
mkdir raw-videos projects export
```

## How to Make a Reel

1. Write your reel story or script (or drop your own voice-over into `raw-videos/`).
2. Open this folder in **Google Antigravity** and paste your story/prompt.
3. Approve the permissions when Antigravity asks (**read each command carefully before approving**).
4. Preview the result, and boom — your reel is ready to export.

## Editing & Tweaking

Want to change a specific clip, font, caption, timing, or sound effect? Just talk to Antigravity naturally — the same way you'd chat with ChatGPT or any other AI — and tell it exactly what you want adjusted.

## Customizing Your Style

I've included a sample reference reel inside `style-reference/` and a `style.md` file with the editing rules. You can replace the video in `style-reference/` with your own 9:16 reels (ones you're allowed to study) and ask Antigravity to update `style.md`, or edit `style.md` directly anytime.
