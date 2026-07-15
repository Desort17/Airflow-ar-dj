# AIRFLOW

**A hand-controlled, audio-reactive DJ instrument made of liquid light.**

No controllers. No MIDI deck. No mouse. Just your webcam, your hands, and two tracks — mixed, filtered, scratched, looped, and thrown into echo entirely through gesture, with a living water surface that responds to every move in real time.

This isn't a filter layered over a video. It's a real instrument: a WebGL liquid surface driven by true 3D geometry and shader math, wired directly into a live Web Audio mixing engine that your hands operate like a physical DJ booth.

---

## What it does

- **Two-deck mixing** — load any two tracks and crossfade between them just by moving your hands apart or together
- **Live filter & volume** — pinch to sweep a filter across the mix, spread your fingers to bring the volume up
- **Real DJ effects, gesture-triggered:**
  - **Scratch + pitch bend** — left fist chops the beat; raise or lower that hand while holding it to bend the pitch, just like riding a jog wheel
  - **Loop / beat-repeat** — right fist catches whatever's playing and repeats a tight slice until you let go
  - **Echo / delay throw** — close both fists together for a wash of delay that decays out naturally when you release, like a real drop
  - **3-band EQ kill** — hold up 1, 2, or 3 fingers on your left hand to cut low, mid, or high frequencies
  - **Hot cues** — hold up 1, 2, or 3 fingers on your right hand for half a second to drop a cue point; a quick tap later jumps straight back to it
  - **Spinback** — a fast downward hand swipe triggers a dramatic brake-stop, winding the track down before snapping back to speed
  - **Beat-synced flash** — the screen pulses in sync with bass hits automatically
- **Touch-reactive water** — the liquid isn't just decoration. Each hand pushes real ripples into the surface exactly where it is, and the way you move drives a current across the whole thing. Bass makes it pulse; treble makes it shimmer.
- **Fully see-through** — runs like a true AR filter. You stay clearly visible underneath the water the whole time.

---

## How to run it

1. Download the HTML file.
2. Open it in **Chrome** (recommended — best WebGL + camera support).
3. Click **Enter** and allow camera and microphone/audio permissions when prompted.
4. Load a track into **Deck A** and **Deck B** using the upload buttons at the bottom.
5. Hit the center play button, and start moving.

No install, no build step, no server — it's a single self-contained file.

---

## Gesture reference

| Gesture | Effect |
|---|---|
| Bring both hands together / apart | Crossfade Deck A ↔ Deck B |
| Pinch thumb + index | Filter sweep |
| Spread fingers wide | Volume up |
| **Left fist**, held | Scratch (chops beat); move hand up/down while held to pitch-bend |
| **Right fist**, held | Loop / beat-repeat |
| **Both fists**, held | Echo / delay throw |
| Left hand, 1 / 2 / 3 fingers | Toggle-kill Low / Mid / High EQ |
| Right hand, 1 / 2 / 3 fingers, held ~0.6s | Set hot cue 1 / 2 / 3 |
| Right hand, 1 / 2 / 3 fingers, quick tap | Jump to hot cue 1 / 2 / 3 |
| Fast downward hand swipe | Spinback / brake stop |

---

## Under the hood

- **Hand tracking:** MediaPipe Hands (21-point landmark tracking, live from your laptop camera)
- **Audio engine:** Web Audio API — biquad filters, a 3-band EQ, a feedback delay network for echo, and real-time playback-rate manipulation for scratch/spinback, all mixed live
- **Visuals:** Three.js + a custom GLSL shader — a displaced icosphere (layered simplex noise for flow, with localized ripple falloff driven by live hand position), fresnel-based water/foam shading, and a separate rising-bubble particle field
- **Everything runs client-side**, in-browser, with zero backend

---

## Honest limitations

- No BPM detection — the crossfade and loop work on gesture and time, not beatmatching, so lining up tempos between tracks is still on you
- "Scratch" is a stylized chop-and-bend, not sample-accurate turntable physics — true scratch emulation needs raw audio buffer manipulation, which is a much bigger build
- Beat-flash reacts to bass onsets (real hits in the low end), not full song-structure "drop" detection
- Finger-count gestures (EQ kill, hot cues) work best with your hand facing the camera, fingers clearly separated, and given a beat to register — fast, blurry motion can misread
- Performance is tuned for laptop integrated graphics; on much older hardware you may still want to lower mesh detail further

---

## Credits

Built collaboratively, iteration by iteration, entirely through conversation with Claude.
