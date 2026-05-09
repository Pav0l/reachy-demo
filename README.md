# Reachy Mini Demo Apps

A collection of browser-based apps for the [Reachy Mini](https://www.pollen-robotics.com/reachy-mini/) robot. Static HTML/CSS/JS — no build step, no dependencies.

## Apps

**Rock Paper Scissors** — Play RPS against your Reachy. The robot bobs its head for the countdown, reveals its move with a pose, and reacts with a victory dance, sad droop, or shrug.

**Joint Controller** — Move each joint (head orientation, position, antennas) with step buttons. Includes a live API log showing every request/response.

**Audio Explorer** — Control speaker volume and mic gain, browse and play onboard sounds, upload custom audio files, and visualize microphone direction of arrival.

**Sound Tracker** — Reachy tracks the source of sound in real time, turning its head toward whoever is speaking. Configurable trigger (always vs speech-only) and speed.

## Usage

1. Make sure your Reachy Mini is powered on and the daemon is running
2. Open `index.html` in a browser (or serve the directory with any static file server)
3. Enter your robot's IP address and connect

All apps communicate with the robot via its HTTP API on port 8000.

## Requirements

- [Reachy Mini](https://www.pollen-robotics.com/reachy-mini/) with the daemon running
- A browser on the same network as the robot

## Tech

- Static HTML + CSS + JS
- No frameworks, no build tools
- Connects to the [Reachy Mini HTTP API](https://github.com/pollen-robotics/reachy_mini) (`http://<robot-ip>:8000/api/...`)
