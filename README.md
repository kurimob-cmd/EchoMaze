# ECHO MAZE — Find Your Way by Sound

A pitch-black maze in a single HTML file. You are a tiny point of light.
Ping, and the echo briefly reveals the walls. Reach the gold light.

🎧 Best experienced with headphones.

**Play:** https://kurimob-cmd.github.io/EchoMaze/

## How to play

- **Move:** WASD / arrow keys, or drag (left side = virtual joystick on touch)
- **Ping:** tap / click / Space — a quiet whisper pulse
- **Big ping:** hold, then release — lights up the whole maze, but the hunter hears you
- From stage 3, an **Echo Hunter** patrols the dark. Your sonar gives you away.
- Pale blue walls are glass: sound passes through, you don't.
- **DAILY** mode: everyone gets the same maze today. Compare TIME and PINGS.
- Clearing a maze reveals your ghost trace — save it as PNG or share it.

## Tech

- Single `index.html`, zero dependencies, zero assets
- Procedural maze (recursive backtracker), date-seeded daily challenge
- 360° raycast sonar with one reflection and fading echo points
- Web Audio synthesis only: distance-shaped echoes, heartbeat, goal chime
- Share URL encodes the maze seed, so a link recreates the same darkness

Made by [kurimob-cmd](https://github.com/kurimob-cmd).
