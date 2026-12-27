# Reels Studio Style Guide

Derived from the 4 reference reels in [style-reference/](file:///c:/Users/DILJITH%20D%20K/OneDrive/Desktop/Reels%20Studio/style-reference). **Apply these rules to every reel produced in this workspace unless explicitly overridden for a specific video.**

---

## 1. Format & Technical Specs

| Setting | Default Rule | Reference Evidence |
|---|---|---|
| Aspect ratio | **9:16 vertical** | All 4 refs (`720×1280`) |
| Resolution | **1080×1920** export (`720×1280` minimum) | Refs are `720×1280` |
| Frame rate | **30 fps** (`24 fps` acceptable for slower dialogue beats) | `ref1`, `ref3`, `ref4` = 30 fps; `ref2` = 24 fps |
| Target duration | **10–12 seconds** (tight, zero filler) | `10.0s`, `10.4s`, `11.9s`, `12.0s` (avg `11.1s`) |
| Video / Audio codec | H.264 MP4 + AAC stereo, **44.1 kHz** | All 4 refs |
| Loudness target | **-14.0 LUFS** integrated, **≤ -1.0 dBTP** true peak | Refs range `-14.3` to `-13.6 LUFS` |

---

## 2. Cuts & Pacing

Match the cut pattern to the comedy mechanic — never cut just to add motion.

1. **Escalating Reaction Ping-Pong (Visual Gags — e.g., `ref1`)**
   - Use **hard shot/reverse-shot cuts** between action and a deadpan reaction close-up.
   - Shot length: **0.6s – 1.7s** (average **~1.3s**), tightening before the climax (shortest cut `0.60s` right before the payoff).
   - Structure: Setup (`~2.2s`) → Close-up reaction (`~1.0s`) → Escalating back-and-forth (`0.6s–1.6s`) → Climax payoff (`~1.7s`).

2. **3-Beat Setup / Hold / Punchline (Dialogue or Contrast Gags — e.g., `ref2`, `ref3`)**
   - **2 hard cuts total** (3 shots).
   - Structure:
     - **Beat 1 (Setup):** `2.2s – 2.7s`
     - **Beat 2 (Absurd Hold / Escalation):** `4.5s – 6.8s` — hold longer than feels comfortable (e.g., loud crunching or nonstop pings) so the joke builds tension.
     - **Beat 3 (Punchline or Loop Button):** `2.7s – 3.1s` — either a deadpan spoken line (`ref2`) or a silent cut back to Beat 1 for a seamless loop (`ref3`).

3. **Single Continuous Shot (Performance Gags — e.g., `ref4`)**
   - **0 cuts** when one escalating vocal/physical meltdown carries the whole reel (`~10s`).
   - Still hit a clear **midpoint shift** (~`5.0s`) into the peak pose/expression, then drop back into the defeated pose for the final beat.

### Opening & Ending Timing
- **Instant hook at `0.00s`:** Frame 1 shows the full scene + static top caption pill immediately (no intro card, logo sting, or fade-in).
- **Audio onset:** Lead-in pause stays under **0.0–0.7s** (`ref4`: 0s, `ref3`: 0.18s, `ref2`: 0.23s, `ref1`: 0.67s).
- **Ending tail / beat:** Hold the final reaction or silence for **0.45s – 1.4s** after the last vocal hit (or up to **~2.7s** for a silent loop-back gag like `ref3`). Never cut mid-syllable.

---

## 3. Transitions

- **Hard cuts ONLY** between shots and camera angles (`ref1`, `ref2`, `ref3`).
- **NO** cross-dissolves, fades to black, glitch transitions, whip-zoom templates, spin wipes, or flash overlays.
- **No transition SFX** between cuts (let the audio joke/dialogue continue naturally or swap cleanly with the environment).
- **One exception for physical chases/escapes:** A brief, linear **horizontal camera pan** tracking the character/object across the same background (`ref1`, `11.0–11.9s`). Keep it clean and motivated by movement.

---

## 4. Animation & Visual Style

### Art Direction
- **Flat-vector 2D stick-figure / cartoon rig** aesthetic:
  - Crisp, uniform **black outlines** on characters and props.
  - Round/oval expressive heads with solid skin fill and simple hair/hat/bow accents.
  - Thin solid black **stick limbs** (arms/legs), simple flat-color shirt/dress/shorts shapes (no complex shading or textures).
  - Soft dark **contact shadow** underneath grounded characters/objects (`ref1`).
- **Illustrated pastel/warm backgrounds** (bedroom, kitchen, living room) with lower contrast/saturation than the character so the main subject reads instantly on a phone screen.
- **Locked-off tripod camera** by default. Only punch in to a tighter **static close-up** via hard cut for deadpan reactions (`ref1`).

### Motion Rules
- **Pose-to-pose limited animation** — hold readable silhouettes, then snap/tween cleanly to the next key pose synced to the audio beat:
  - Hold comedic stillness rather than adding constant idle jitter or drifting zoom.
  - Use **exaggerated pose extremes**: rigid outstretched arm, crumpled on the floor, bolt-upright panic, hands slamming onto pillow.
  - **Expressive face swaps**: big oval eyes, snapped eyebrows, wide open screaming/wailing mouths, simple bright blue vertical tear streams.
- **Micro-loops tied to SFX:** Only animate continuous small loops when driven by an on-screen sound (e.g., thumb tapping a phone screen synced to send SFX in `ref3`, wing buzz during flight in `ref1`).
- **Mouth/lip sync:** Swap open/closed/gritted mouth shapes strictly on spoken syllables or eating/crying beats (`ref2`, `ref4`).

---

## 5. Captions & On-Screen Text

- **Format:** A **single static white POV / premise caption pill** near the top of the frame.
- **Persistence:** Visible from **`0.00s` to the very last frame** — never animates in/out, bounces, types on, or changes mid-video.
- **No bottom karaoke / word-by-word subtitles** (these reels rely on the top premise caption + clear audio/visual acting). Only add dialogue subtitles if explicitly requested for a specific reel.

### Visual Styling Spec (HyperFrames CSS defaults)
| Property | Rule |
|---|---|
| Position | Horizontally centered, top **~9%–13%** from top edge (safely below platform UI chrome) |
| Background | Solid white (`#FFFFFF`) or near-white (`rgba(255,255,255,0.96)`) pill/card |
| Corner radius | Soft rounded corners (~**12–16px** at `1080×1920`, ~8–12px at `720×1280`) |
| Padding | Balanced tight padding (approx. `12px 20px` at 720p; `18px 30px` at 1080p) |
| Typography | Clean heavy **sans-serif** (`Inter`, `Poppins`, `Arial Rounded` / bold geometric sans), weight **700–800**, color **solid black (`#111111`)**, centered alignment |
| Length | **1–3 short lines** max (4–14 words). Wrap naturally for balanced line widths |
| Emoji | **0–1 expressive emoji** inline at the end of the caption (`😂`, `😆`). Omit when a dry punchline reads better with `:` (`ref4`). |
| Voice / Framing | Short relatable POV hook: `"Pov: ..."`, `"When your..."`, `"That friend that..."`, `"Me at 3 am..."` |

---

## 6. Sound Design & Audio

- **Dry, foreground comedy audio — NO background music bed by default.** Use silence as a comedic tool rather than filling every second with BGM.
- **Audio layers (pick only what serves the gag):**
  - **Voice / Acting:** Expressive crying, screaming, deadpan dialogue, or mumbling (`ref1`, `ref2`, `ref4`). Edge TTS can drive dry/deadpan lines; add comedic pauses intentionally.
  - **Foley / Diegetic SFX:** Phone ring, loud chip-crunching (`ref2`), buzzing wings (`ref1`), rapid-fire UI pops (`ref3`).
  - **Rhythmic SFX gag:** For spam/repetition jokes, repeat a crisp pop/tap on a tight steady grid (in `ref3`, **~4.3 pops/second**: `~70ms` hit + `~166ms` gap).
  - **Brief dramatic sting (optional):** Low subtle tension bed only under a build-up gag (`ref1` opening), dropping away for the climax scream.
- **Dynamic contrast:** Keep vocal peaks punchy and let reaction holds drop quiet (especially the deadpan silence button at the end of `ref3` or deflated slump in `ref4`).
- **FFmpeg normalization target (every final export):**
  ```powershell
  ffmpeg -i input.mp4 -af "loudnorm=I=-14:TP=-1.0:LRA=11" -ar 44100 -ac 2 output.mp4
  ```

---

## 7. Pre-Render Checklist (Apply to Every Reel)

- [ ] **9:16 vertical** canvas, **30 fps**, total length **10–12 seconds** (tightened to remove dead air).
- [ ] **Frame 1** starts directly in the scene with the **static top white caption pill** (1–3 lines, bold black sans-serif, centered, optional 1 trailing emoji).
- [ ] **No unrequested bottom karaoke captions**, intro cards, watermarks, or fades.
- [ ] **Hard cuts only** matching one of the 3 pacing templates (ping-pong reaction / 3-beat setup-hold-punchline / 0-cut continuous performance).
- [ ] **Pose-to-pose cartoon/stick-figure visuals** with crisp black outlines, contact shadows, muted flat-vector background, and locked camera (except motivated chase pan or hard-cut close-up).
- [ ] **Audio-driven comedy:** no filler BGM, crisp diegetic SFX/voice synced to pose swaps, **-14.0 LUFS** (`≤ -1.0 dBTP`), `44.1 kHz` stereo AAC.
- [ ] **Clean ending beat:** `0.45s–1.4s` cooldown (or quiet loop-back button), never cutting mid-word.

---

## 8. Reference Reel Measurements

| File | Res / FPS | Duration (V / A) | Cuts (s) | Shots / Avg Hold | Loudness (LUFS / TP / LRA) | Caption Text | Sound Signature |
|---|---|---|---|---|---|---|---|
| `ref1.mp4` | 720×1280 / 30 | 11.90s / 12.03s | `2.23, 3.20, 4.80, 5.57, 6.87, 8.27, 8.87, 10.17` | 9 shots / 1.32s | `-14.0 / -4.6 / 2.5` | `Pov: Girls be like 😂` (1 line) | Tense sting → escalating crying/sobbing → shriek + wing buzz; `0.67s` lead-in, `0.45s` tail |
| `ref2.mp4` | 720×1280 / 24 | 12.00s / 12.12s | `2.21, 8.96` | 3 shots / 4.00s | `-13.6 / -0.7 / 5.1` | `When your sibling calls you / with no purpose 😆` (2 lines) | Phone tap/ring → dry "Hello?" → loud chip crunching hold → deadpan dialogue punchline; `0.48s` tail |
| `ref3.mp4` | 720×1280 / 30 | 10.00s / 10.12s | `2.67, 7.23` | 3 shots / 3.33s | `-14.3 / -1.4 / 13.4` | `That friend that sends every / reel they see 😂` (2 lines) | Rapid send snaps → barrage of pops (~4.3/s) → `2.75s` silent visual loop-back |
| `ref4.mp4` | 720×1280 / 30 | 10.43s / 10.54s | *(none)* | 1 shot / 10.43s | `-14.3 / -5.1 / 5.0` | `Me at 3 am imagining / funerals of people who are / still alive instead of sleeping:` (3 lines) | Continuous crying → loud wailing peak (`5–9s`) → `1.36s` quiet slump tail |
