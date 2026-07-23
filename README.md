<p align="center">
  <img src="assets/banner.png" alt="Puzzle Race Banner" width="100%"/>
</p>

<h1 align="center">🧩 Puzzle Race</h1>

<p align="center">
  <strong>A real-time multiplayer sliding puzzle game — race your friends to solve puzzles first!</strong><br/>
  Daily challenges, custom image uploads, seeded puzzles, and live leaderboards — all in a single HTML file.
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-gameplay">Gameplay</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-project-structure">Project Structure</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-daily-challenge">Daily Challenge</a> •
  <a href="#-puzzle-engine">Puzzle Engine</a>
</p>

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏁 **Multiplayer Race** | 2–6 players compete in real-time to solve puzzles fastest |
| 📅 **Daily Challenge** | Same puzzle for everyone each day, with a global leaderboard |
| 🎲 **Random Matchmaking** | Get matched with a stranger for Daily Multi mode |
| 🖼️ **Custom Image Upload** | Host uploads an image that becomes the puzzle for all players |
| 🎨 **Seeded Gradient Puzzles** | Auto-generated vivid 4-corner gradient when no photo is uploaded |
| 🔢 **Difficulty Levels** | Easy (tile numbers visible) vs Hard (no numbers) |
| 📊 **Live Race Progress Bars** | Watch all opponents' progress update in real-time |
| 🔗 **Shareable Room Links** | Invite friends with a direct URL — auto-join modal on arrival |
| 📱 **Mobile-First & Responsive** | Fully responsive; rotate-to-portrait prompt on small landscape screens |
| 🧹 **Stale Room Cleanup** | Automatic cleanup of abandoned Firebase rooms on page load |
| 🔥 **Daily Streak Tracker** | Tracks consecutive days played, stored in `localStorage` |
| 📤 **Wordle-Style Share Card** | Emoji grid of your daily run, shareable via clipboard or Web Share API |

---

## 🎮 Gameplay

### How to Play

1. **Open the game** in your browser.
2. **Choose a mode** from the lobby:
   - **Daily Challenge** — solve today's shared puzzle solo or race a random opponent.
   - **Host a Room** — create a private room and share the code with friends.
   - **Join a Room** — enter a 6-character room code to jump in.
3. **Wait in the lobby** — the host can optionally upload a custom image.
4. **3… 2… 1… GO!** — everyone starts simultaneously after a synchronized countdown.
5. **Solve the sliding puzzles** — click any tile adjacent to the blank space to move it.
6. **Progress through 5 levels**: 3×3 → 4×4 → 5×5 → 6×6 → 7×7.
7. **First to complete all 5 levels wins** — the game ends for everyone the moment any player finishes.

### Controls

| Action | How |
|---|---|
| Move a tile | Click or tap any tile adjacent to the empty space |
| Copy invite link | Click the link box in the waiting room |
| Leave a room | Click "Leave Room" |

### Scoring & Ranking

- **Winner** — First player to complete all 5 puzzle levels.
- **Others** — Ranked by highest level reached, then fewest total moves as a tiebreaker.
- **Daily Leaderboard** — Sorted by total time; separate boards for Easy and Hard difficulty.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (ES5-compatible) |
| **Fonts** | Google Fonts — *Bebas Neue* (display) + *DM Mono* (body) |
| **Backend / Database** | Firebase Realtime Database (v9 compat SDK, lazily loaded) |
| **State Persistence** | `localStorage` — daily results & streak counter |
| **Image Processing** | HTML5 Canvas API — image resize & gradient generation |
| **Build Tool** | None — zero-dependency, single-file application |

> **Zero dependencies to install.** The entire game is a single `.html` file — open it in a browser and play.

---

## 🏗 Architecture

<p align="center">
  <img src="assets/architecture.png" alt="Architecture Diagram" width="80%"/>
</p>

### How Real-Time Sync Works

Puzzle Race uses **Firebase Realtime Database** as its backend. All game state lives in the cloud; every client listens for changes and updates the UI reactively — no custom server required.

```
puzzle_race2/                       ← multiplayer rooms
  {ROOM_CODE}/
    host: "playerId"
    status: "waiting" | "started"
    seed: 1234567890                ← shared PRNG seed (same for all players)
    imgData: "data:image/jpeg..."   ← base64 puzzle image (optional)
    difficulty: "easy" | "hard"
    gameOver: true | null
    winnerId: "playerId"
    players/
      {playerId}/
        name: "Alice"
        level: 2                    ← levels completed so far
        moves: 47
        finished: false
        finishTime: 94200           ← ms since game start

puzzle_race2_daily/                 ← daily challenge data
  {YYYY-MM-DD}/
    queue/                          ← matchmaking queue
      {playerId}/
        name: "Bob"
        status: "waiting" | "matched"
        roomCode: "DAILY_..."
    scores_easy/                    ← easy mode leaderboard
      {playerId}: { name, moves, time, ts }
    scores_hard/                    ← hard mode leaderboard
      {playerId}: { name, moves, time, ts }
```

### Key Design Decisions

**Seeded PRNG (`mkRng`)** — A custom Mulberry32-inspired pseudo-random number generator ensures every player gets an *identical* puzzle shuffle from the same seed. No server-side game logic needed.

**`gameOver` sentinel** — Instead of polling, the first player to finish pushes `gameOver: true` to Firebase. All other clients' listeners fire immediately and show results.

**Lazy Firebase loading** — Firebase SDK scripts are only injected when a player first interacts with a multiplayer or daily feature, keeping the initial page load fast.

**`onDisconnect().remove()`** — Every player reference (and the whole room when the host leaves) is registered to auto-delete on disconnect, preventing ghost rooms.

**Image as base64 in Firebase** — Uploaded photos are resized to max 480×480 JPEG via Canvas and stored directly in the room node. All players receive it automatically via the `value` listener — no CDN or file hosting required.

---

## 📁 Project Structure

```
puzzle-race/
├── index (1).html       ← Entire game: HTML + CSS + JavaScript (~1,850 lines)
├── assets/
│   ├── banner.png       ← Repository banner
│   └── architecture.png ← Architecture diagram
└── README.md            ← This file
```

> All game logic, styles, and markup live in one self-contained file (~81 KB). Deployment is as simple as uploading a single file to any static host.

---

## 🚀 Getting Started

### Play Instantly (No Install)

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/adityarajput0460-glitch/puzzle-race.git
   ```
2. **Open** `index (1).html` directly in any modern browser.
3. Done — the game works offline for solo/daily mode. Multiplayer requires an internet connection (Firebase).

### Host on a Local Server

```bash
# Python 3
python -m http.server 8080
# Then open http://localhost:8080
```

Or deploy to any static host:

- **itch.io** — upload as an HTML game
- **GitHub Pages** — enable Pages on this repo
- **Netlify / Vercel** — drag-and-drop the folder

### Use Your Own Firebase Project

The game ships pre-configured with a Firebase project. To use your own:

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com/) and enable **Realtime Database**.
2. In `index (1).html`, update these two constants at the top of the `<script>` block:
   ```javascript
   var FB_URL = 'https://YOUR-PROJECT-default-rtdb.firebaseio.com';
   var DB_PATH = 'puzzle_race2'; // root path for all game data
   ```
3. Set Realtime Database rules to allow read/write as appropriate.

---

## 📅 Daily Challenge

The Daily Challenge is the game's signature competitive mode — the same puzzle for every player in the world on a given day.

### How It Works

- **Same puzzle daily** — A date string (`"2026-07-24"`) is hashed into a stable integer seed via a polynomial rolling hash. Every player gets the **exact same shuffled tiles** that day.
- **Same gradient image** — The seeded PRNG also generates the puzzle's background gradient, so even the *picture* matches across all players.
- **Separate leaderboards** — Easy and Hard difficulty use different Firebase paths (`scores_easy` / `scores_hard`) so they never compete.
- **Played-today guard** — Results are saved to `localStorage`. If you've already played today, the panel shows your score and "come back tomorrow".
- **Streak tracking** — Consecutive-day streaks are calculated by walking backwards through `localStorage` date keys.

### Daily Multi Mode (Matchmaking)

When you pick **"Race a Random Player"**:

1. Your entry is pushed to a Firebase matchmaking queue for today's date.
2. If someone else is already waiting, the code creates a room instantly, marks them as matched, and starts the countdown.
3. If the queue is empty, the client waits up to **30 seconds** for a match, then falls back to solo mode automatically.

### Share Card

After finishing the daily, a **Wordle-style emoji grid** summarises your run:

```
🟩🟩🟩   ← Level 1 — solved in under 50% of par moves
🟨🟨🟨   ← Level 2 — solved in 50–80% of par moves
🟥🟥🟥   ← Level 3 — solved in over 80% of par moves
🟩🟩🟩   ← Level 4
🟩🟩🟩   ← Level 5

47 moves | 3:22
```

Share via the **Web Share API** on mobile, or copy to clipboard on desktop.

---

## 🧩 Puzzle Engine

### Shuffling Algorithm

Tiles are shuffled with a **random-walk shuffle** — guaranteed to always produce a solvable puzzle:

1. Begin with the blank tile at position `n² - 1` (bottom-right corner).
2. Repeat `n² × 60` times: randomly pick a valid neighbour of the blank and swap.
3. Because every step is a legal sliding move, the result is always reachable from the solved state.

Each level uses a deterministic seed of `sharedSeed + (levelIndex × 999983)` so levels are distinct but reproducible.

### Tile Rendering

Each tile is a `<div>` styled with:

- `background-image` — the puzzle image (base64 data URL)
- `background-size` — the full grid pixel dimensions
- `background-position` — offset to reveal only that tile's slice of the image

Number overlays (Easy mode) are absolutely-positioned `<span>` elements with a drop shadow. They are **never** shown on uploaded photos, only on auto-generated gradients.

### Responsive Tile Sizing

```
TILE = max( floor( (window.innerWidth - padding) / gridSize ), 40 )
```

| Viewport | Padding Budget | Behaviour |
|---|---|---|
| Mobile `< 500px` | 52 px | Near-full-width grid |
| Desktop | 64 px | Capped at 480 px grid width |
| Minimum | — | 40 px/tile — fits 7×7 on ~320 px screens |

---

## 🔒 Security & Data Notes

- **No authentication** — players use randomly generated session IDs (`genId()`), not accounts. Intentional for a casual party game.
- **XSS prevention** — all player-supplied strings are run through `esc()` before DOM insertion.
- **Stale room cleanup** — on every page load (2 s after Firebase initialises), the client scans all rooms and removes any that are: older than 2 hours, empty and stuck in `"waiting"`, or abandoned in `"started"` state.

---

## 🎨 Design System

The UI uses a **vintage newspaper / letterpress** aesthetic with a warm cream palette and ink-black typography.

| CSS Token | Value | Role |
|---|---|---|
| `--ink` | `#0d0d0d` | Primary text, borders, backgrounds |
| `--paper` | `#f5f0e8` | Page background (warm cream) |
| `--cream` | `#ede8dc` | Card surfaces |
| `--fold` | `#d4cfc2` | Subtle borders, dividers |
| `--stamp` | `#c8392b` | Red accent — CTAs, active states |
| `--stamp2` | `#2563a8` | Blue accent — join buttons |
| `--stamp3` | `#1a7a4a` | Green accent — success, finished states |

Buttons use a **hard offset shadow** (`3px 3px 0`) that shifts on hover/active to mimic a physical press. All transitions prefer `opacity` and `transform` for GPU compositing.

---

## 📋 Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge (Chromium) | ✅ Full |
| Firefox | ✅ Full |
| Safari (iOS & macOS) | ✅ Full |
| Mobile Chrome / Safari | ✅ Full — touch events handled |

Uses `Math.imul`, `URLSearchParams`, `navigator.clipboard`, and `navigator.share` — all widely supported. Clipboard falls back to `document.execCommand('copy')` for older environments.

---

## 🤝 Contributing

Contributions are welcome! Some ideas for future features:

- 🌐 Spectator mode — watch a live game without playing
- 🔄 Rematch button — play again without leaving the room
- 🎵 Sound effects and tile-snap animations
- 🏆 All-time leaderboard (beyond today's daily)
- 📷 Gallery of past daily puzzle images

Feel free to open an issue or pull request.

---

## 📄 License

This project is open source. See the repository for license details.

---

<p align="center">
  Built with ❤️ as a portfolio project &nbsp;·&nbsp; Playable on <a href="https://pixelforge0460.itch.io/puzzle-race">itch.io</a>
</p>