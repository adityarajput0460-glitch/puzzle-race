<![CDATA[<p align="center">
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
  <a href="#-project-structure">Structure</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-daily-challenge">Daily Challenge</a> •
  <a href="#-firebase-schema">Firebase Schema</a>
</p>

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏁 **Multiplayer Race** | 2–6 players compete in real-time to solve puzzles fastest |
| 📅 **Daily Challenge** | Same puzzle for everyone each day, with a global leaderboard |
| 🎲 **Random Opponent Matchmaking** | Queued matchmaking — get matched with a stranger for Daily Multi mode |
| 🖼️ **Custom Image Upload** | Host uploads an image that becomes the puzzle for all players |
| 🎨 **Seeded Gradient Puzzles** | Auto-generated vivid 4-corner gradient images when no photo is uploaded |
| 🔢 **Difficulty Levels** | Easy (tile numbers visible) vs Hard (no numbers) |
| 📊 **Live Race Progress Bars** | Watch all opponents' progress update in real-time |
| 🔗 **Shareable Room Links** | Invite friends with a direct URL — auto-join modal on arrival |
| 📱 **Mobile-First & Responsive** | Fully responsive; rotate-to-portrait prompt on small landscape screens |
| 🧹 **Stale Room Cleanup** | Automatic cleanup of abandoned or old Firebase rooms on page load |
| 🔥 **Daily Streak Tracker** | Tracks consecutive days played, stored in `localStorage` |
| 📤 **Wordle-Style Share Card** | Emoji grid summarising your daily performance, shareable via clipboard or Web Share API |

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
7. **First to complete all 5 levels wins** — the game ends for everyone when any player finishes.

### Controls

| Action | Control |
|---|---|
| Move a tile | Click or tap any tile adjacent to the empty space |
| Copy room link | Click the link box in the waiting room |
| Leave a room | Click "Leave Room" |

### Scoring & Ranking

- **Winner**: First player to complete all 5 puzzle levels.
- **Others**: Ranked by highest level reached, then fewest total moves as a tiebreaker.
- **Daily Leaderboard**: Sorted by total time to complete all levels; separate boards for Easy and Hard difficulty.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (ES5-compatible) |
| **Fonts** | Google Fonts — *Bebas Neue* (display) + *DM Mono* (body) |
| **Backend / Database** | Firebase Realtime Database (v9 compat SDK, loaded lazily) |
| **State Persistence** | `localStorage` (daily results, streak counter) |
| **Image Processing** | HTML5 Canvas API (image resize, gradient generation) |
| **Build Tool** | None — zero-dependency, single-file application |

> **Zero dependencies to install.** The game runs as a single `.html` file — open it in a browser and go.

---

## 🏗 Architecture

<p align="center">
  <img src="assets/architecture.png" alt="Architecture Diagram" width="80%"/>
</p>

### How Real-Time Sync Works

Puzzle Race uses **Firebase Realtime Database** as its backend. All game state lives in the cloud; clients listen for changes and update the UI reactively.

```
puzzle_race2/                     ← multiplayer rooms
  {ROOM_CODE}/
    host: "playerId"
    status: "waiting" | "started"
    seed: 1234567890              ← shared PRNG seed
    imgData: "data:image/jpeg..." ← base64 image (optional)
    difficulty: "easy" | "hard"
    gameOver: true | null
    winnerId: "playerId"
    players/
      {playerId}/
        name: "Alice"
        level: 2                  ← levels completed
        moves: 47
        finished: false
        finishTime: 94200

puzzle_race2_daily/               ← daily challenge data
  {YYYY-MM-DD}/
    queue/                        ← matchmaking queue
      {playerId}/
        name: "Bob"
        status: "waiting" | "matched"
        roomCode: "DAILY_..."
    scores_easy/                  ← easy mode leaderboard
      {playerId}: { name, moves, time, ts }
    scores_hard/                  ← hard mode leaderboard
      {playerId}: { name, moves, time, ts }
```

### Key Design Decisions

**Seeded PRNG (`mkRng`)**: A custom Mulberry32-inspired pseudo-random number generator ensures every player gets an *identical* puzzle layout from the same seed — no server-side game logic needed.

**`gameOver` sentinel**: Instead of every client polling to detect when someone wins, the first player to finish pushes `gameOver: true` to Firebase. All other clients' listeners immediately trigger `showResults()`.

**Lazy Firebase loading**: The Firebase SDK scripts are only injected into the page when a player first interacts with a multiplayer or daily feature — keeping the initial page load fast.

**`onDisconnect().remove()`**: Every player reference and room (when host) is registered to auto-delete if the browser tab closes or the connection drops, preventing ghost rooms.

**Image as base64 in Firebase**: When a host uploads a photo, it's resized to a max of 480×480 JPEG (quality 0.82) via Canvas and stored in the room node. All players' `value` listeners automatically receive it, so no separate CDN or file hosting is needed.

---

## 📁 Project Structure

```
puzzle-race/
├── index (1).html      ← Entire game: HTML + CSS + JavaScript
├── assets/
│   ├── banner.png      ← Repository banner image
│   └── architecture.png ← Architecture diagram
└── README.md           ← This file
```

> All game logic, styles, and markup live in one self-contained HTML file (~1,850 lines / ~81 KB). This makes deployment trivially simple — upload to any static host or itch.io.

---

## 🚀 Getting Started

### Play Instantly

> No installation required. Just open the file.

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/your-username/puzzle-race.git
   ```
2. **Open** `index (1).html` in any modern browser (Chrome, Firefox, Safari, Edge).
3. That's it — the game is fully functional offline for solo mode. Multiplayer features require an internet connection (Firebase).

### Host on a Static Server (Recommended for Sharing)

```bash
# Using Python's built-in server
python -m http.server 8080
# Then open http://localhost:8080
```

Or upload the file directly to:
- **itch.io** (as an HTML game)
- **GitHub Pages**
- **Netlify / Vercel** (drag-and-drop deploy)

### Firebase Configuration

The project uses a pre-configured Firebase project (`builders-workshop`). If you want to self-host with your own Firebase project:

1. Create a [Firebase project](https://console.firebase.google.com/) and enable **Realtime Database**.
2. In `index (1).html`, update the `FB_URL` constant at the top of the `<script>` block:
   ```javascript
   var FB_URL = 'https://YOUR-PROJECT-default-rtdb.firebaseio.com';
   var DB_PATH = 'puzzle_race2'; // root path for all game data
   ```
3. Set your Firebase Realtime Database rules to allow read/write (or configure auth as needed).

---

## 📅 Daily Challenge

The Daily Challenge is the game's signature solo/competitive mode.

### How It Works

- **Same puzzle daily**: A date string (e.g. `"2026-07-24"`) is hashed into a stable integer seed using a polynomial rolling hash. Every player in the world gets the **exact same shuffled puzzle** for that day.
- **Same gradient**: The seeded PRNG also generates the background gradient image, so even the puzzle *picture* matches for all players.
- **Difficulty split**: Easy and Hard use separate Firebase leaderboard paths (`scores_easy` / `scores_hard`), so they never compete.
- **Played-today guard**: Results are saved to `localStorage` with the date as the key. If you've already played today, the panel shows your score and a "come back tomorrow" message.
- **Streak tracking**: Every day you complete the challenge, a streak counter increments. The streak is calculated by walking backwards through `localStorage` keys.

### Daily Multi Mode

When you choose "Race a Random Player" in the Daily panel:

1. Your player entry is pushed to a **matchmaking queue** in Firebase (`puzzle_race2_daily/{date}/queue`).
2. The client reads the queue. If someone is already waiting, it creates a room, marks them as matched, and starts the countdown.
3. If the queue is empty, it waits up to **30 seconds** listening for a match. After 30s with no match, it falls back to solo mode.

### Share Card

After completing the daily challenge, a **Wordle-style emoji grid** is generated:

```
🟩🟩🟩   ← Level 1 (solved efficiently — under 50% of par moves)
🟨🟨🟨   ← Level 2 (solved — 50–80% of par)
🟥🟥🟥   ← Level 3 (solved — over 80% of par)
🟩🟩🟩   ← Level 4
🟩🟩🟩   ← Level 5

47 moves | 3:22
```

You can share this via the **Web Share API** (mobile) or copy it to clipboard (desktop).

---

## 🧩 Puzzle Engine

### Shuffling Algorithm

Tiles are shuffled using a **random-walk shuffle** (guaranteed solvable):

1. Start with the empty tile at position `n²-1` (bottom-right).
2. Repeat `n² × 60` times: pick a random valid neighbour of the empty tile and swap.
3. Since every step is a legal move, the resulting state is always reachable from the solved state — and therefore always solvable.

The PRNG seed for each level is `sharedSeed + (levelIndex × 999983)`, ensuring each level within a session has a distinct but reproducible shuffle.

### Tile Rendering

Each tile is a `<div>` with:
- `background-image` pointing to the puzzle image (base64 data URL)
- `background-size` set to the full grid pixel size
- `background-position` offset to show only the tile's portion of the image

Number overlays are rendered as absolutely-positioned `<span>` elements inside each tile, with a drop shadow for readability against any image. They are only shown in **Easy** difficulty mode, and **never** on uploaded photos.

### Responsive Tile Sizing

```
TILE = max(floor((window.innerWidth - padding) / gridSize), 40)
```

- On mobile (`< 500px`): padding budget is `52px` (body + card + border + shadow).
- On desktop: padding budget is `64px`, max grid width `480px`.
- Minimum tile size of `40px` ensures a 7×7 grid fits on phones as small as ~320px wide.

---

## 🔒 Security & Data Model Notes

- **No authentication** — players are identified by randomly generated session IDs (`genId()`), not accounts. This is by design for a casual game.
- **XSS prevention** — all player-provided strings (names) are sanitized through an `esc()` function before being injected into the DOM.
- **Stale room cleanup** — on every page load, the client scans all rooms and removes any that are: older than 2 hours, empty and stuck in `"waiting"`, or in a `"started"` state that is also old. This runs 2 seconds after Firebase loads to avoid competing with the initial render.

---

## 🎨 Design System

The UI uses a **vintage newspaper / letterpress** aesthetic:

| Token | Value | Usage |
|---|---|---|
| `--ink` | `#0d0d0d` | Primary text, borders, backgrounds |
| `--paper` | `#f5f0e8` | Page background (warm cream) |
| `--cream` | `#ede8dc` | Card backgrounds |
| `--fold` | `#d4cfc2` | Subtle borders, dividers |
| `--stamp` | `#c8392b` | Red accent — CTA buttons, active states |
| `--stamp2` | `#2563a8` | Blue accent — join buttons |
| `--stamp3` | `#1a7a4a` | Green accent — success, "finished" states |

Interactive components use a **hard shadow** (`box-shadow: 3px 3px 0 var(--ink)`) that shifts on hover/active to simulate physical press. All animations are subtle and prefer `opacity` / `transform` for GPU compositing.

---

## 📋 Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge (Chromium) | ✅ Full |
| Firefox | ✅ Full |
| Safari (iOS & macOS) | ✅ Full |
| Mobile Chrome / Safari | ✅ Full (touch events handled) |

The game uses `Math.imul` for the PRNG (polyfillable), `URLSearchParams`, `navigator.clipboard`, and `navigator.share` — all widely supported. Clipboard fallback uses `document.execCommand('copy')` for older environments.

---

## 🤝 Contributing

Contributions are welcome! Here are some ideas:

- 🌐 Spectator mode — watch a live game without playing
- 🔄 Rematch without leaving the room
- 🎵 Sound effects and completion animations
- 🏆 All-time leaderboard (vs. just today for daily)
- 📷 Gallery of previous daily puzzle images

Feel free to open an issue or pull request!

---

## 📄 License

This project is open source. See the repository for license details.

---

<p align="center">
  Built with ❤️ as a portfolio project · Playable on <a href="https://pixelforge0460.itch.io/puzzle-race">itch.io</a>
</p>
]]>