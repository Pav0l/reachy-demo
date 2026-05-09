# Rock Paper Scissors — Reachy Mini App

## Concept
Play Rock Paper Scissors against your Reachy Mini. Mobile-first JS app deployed as a static HF Space.

## Game Flow
1. Connect to robot (HF OAuth → signaling → WebRTC session)
2. Tap "Play" → countdown begins
3. Reachy bobs head 3 times ("3… 2… 1…") with countdown on screen
4. On "Shoot!" — player taps Rock, Paper, or Scissors
5. Reachy reveals its (pre-chosen random) move with a pose:
   - **Rock**: head pitched down (huddled), antennas down (-140°)
   - **Paper**: head pitched up (tall), antennas straight up (+140°)
   - **Scissors**: head neutral, antennas crossed (right +100°, left -100°)
6. Result displayed (Win / Lose / Draw), score updated
7. After ~2s, Reachy returns to neutral, player can go again

## Reachy Poses (degrees)
| Move     | Head Pitch | Head Roll | Antennas (R / L)  |
|----------|-----------|-----------|-------------------|
| Neutral  | 0         | 0         | 0 / 0             |
| Rock     | -25       | 0         | -140 / -140       |
| Paper    | +25       | 0         | +140 / +140       |
| Scissors | 0         | 0         | +100 / -100       |
| Bob      | -15       | 0         | 0 / 0 (quick bounce) |

## UI Layout (mobile-first)
- Top: video stream from robot camera (16:9, compact)
- Middle: game status area (countdown, result, score)
- Bottom: three big tap buttons — 🪨 Rock, 📄 Paper, ✂️ Scissors
- Connection controls in header (minimal — connect, robot picker)

## Tech
- Static HF Space (HTML + CSS + JS)
- SDK pinned to v1.7.1 from jsDelivr
- Based on webrtc_example patterns (auth, connect, session, event wiring)
- No build step

## Reactions
- **Reachy wins**: celebratory dance — quick antenna wiggles, head bobs side to side, plays a victory sound
- **Reachy loses**: sad pose — head droops down slowly, antennas droop, plays a sad sound
- **Draw**: neutral shrug — small head tilt, antennas spread

## Score
- Tracked per session in memory (wins / losses / draws)
- Displayed between video and buttons
