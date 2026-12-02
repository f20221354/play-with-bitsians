# Play with BITSians

**A 12-player multiplayer paintball game played on the BITS Pilani campus, right in your browser.**

[**▶ Play it live**](https://play-with-bitsians.vercel.app) · [**Watch the trailer**](https://drive.google.com/file/d/1vNMKA3P5Ez7yj-dXmoqhr6oNy0DlR8Be/view?usp=sharing)

No download and no sign-up. Open the link, create a room, share the 5-character code with friends, and play. If nobody is around, play against computer-controlled bots.

---

## What you can do

- **Play with up to 12 people** in one room: free-for-all, 6v6, 4v4, 3v3v3v3 or 2v2v2v2v2.
- **Two arenas.** *Med-C Ground* is a 70 × 40 m bunker field for quick timed matches. *Campus Royale* covers the whole BITS Pilani campus, built at real scale from OpenStreetMap: you drop in, open supply crates, and survive a shrinking paint zone until one squad is left.
- **Six paintball blasters**, each with its own range, fire rate, spread and paint drop: Standard, Rapid, Burst, Spread, Precision (with zoom) and the Splash Launcher.
- **Talk to your team** with built-in voice chat. Hold T to talk.
- **Play vs bots** on Easy, Medium or Hard. Bots find their way around campus and follow the same rules as human players.
- **Phone or laptop.** Touch controls switch on automatically on a phone.

## How it works

```
   Browser (Vercel)                          Game server (Render)
 ┌───────────────────────┐   WebSocket     ┌──────────────────────────────┐
 │ Three.js 3D world     │  inputs 30 Hz   │ Colyseus on Node.js          │
 │ prediction + smoothing│ ──────────────▶ │ moves players, flies paint,  │
 │ crosshair, HUD, menus │ ◀────────────── │ decides hits, runs the clock │
 └──────────┬────────────┘  state 20 Hz    │ bots: A* over a 23K-node mesh│
            │                              └──────────────────────────────┘
            │ WebRTC (peer to peer audio; the server only relays the connection setup)
            ▼
     Teammates' browsers
```

- **The server has the final say.** Browsers send only inputs (move, aim, fire). The server simulates every paintball and decides every hit at 20 ticks per second, so nobody can cheat by editing their browser.
- **It still feels instant.** The browser predicts your own movement and shots, then quietly corrects itself to match the server.
- **Aim is honest.** The paintball lands where the crosshair points, including paint drop over distance, and the server only accepts an aim close to where you are actually looking.
- **Bots play fair.** They send the same inputs a browser does. They only see opponents in their view cone with a clear line of sight, and they plan routes with A* over a 23,171-node navigation mesh of the campus.
- **Nothing is stored.** There are no accounts, no database and no match history. Voice goes directly between players, and the server never hears it.

## Tech stack

| Part | Built with |
|---|---|
| Frontend | Three.js, plain JavaScript (no build step) |
| Backend | Colyseus 0.18 on Node.js 20, server-authoritative at 20 Hz |
| Voice | WebRTC |
| Testing | Playwright browser suites, Node unit tests, multiplayer server tests |
| Hosting | Vercel for the site, Render for the always-on WebSocket server |

**Why two hosts?** Vercel is built for websites and short requests, and it can't keep a game connection open for a whole match. The game server has to stay on and hold every player's connection, so it runs on Render.

## Controls

| Laptop | |
|---|---|
| WASD · Shift · Space | Move · run · jump |
| Mouse · click · right-click | Aim · fire · zoom |
| R · Q / wheel / 1–6 | Reload · switch blaster |
| V · Tab · hold T | Camera view · scores · talk |
| **Campus Royale:** E · G · B · H · C · Z · M | Open crate / pick up · paint bomb · colour smoke · clean · paint shield · paint scan · map |

On a phone: a joystick on the left, drag on the right to aim, and on-screen buttons.

## Run it locally

Needs Node.js 20 or newer.

```bash
npm install
npm run server     # game server on ws://localhost:2567
npm start          # in a second terminal: the site on http://localhost:8080
```

The page finds the local server by itself.

## Tests

```bash
npm test                         # unit tests: rules, aiming, scoring, bots
npm run test:mp                  # multiplayer: real server, simulated players and bots
npm run test:paintball-browser   # Playwright: plays a match in real Chrome
```

Run all three before pushing to `main`.

## Project layout

```
js/paintball/        shared rules, blasters, arenas, movement (used by both browser and server)
js/paintball/client/ the browser game: rendering, aiming, HUD, menus, voice chat
server/              Colyseus room, match and Campus Royale logic, bots
tests/               unit, multiplayer and Playwright browser tests
render.yaml          Render setup for the game server
```

More detail on the server is in [server/README.md](server/README.md).

## Credits

Campus map data © OpenStreetMap contributors (ODbL), https://www.openstreetmap.org/copyright. Third-party files and their licences are listed in [ASSETS.md](ASSETS.md).

Built by [Mirnal Gupta](https://github.com/f20221354).
