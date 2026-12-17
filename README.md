<div align="center">

<img src="docs/logo.png" alt="Hunter logo" width="120">

# Hunter

**A desktop companion for Fortnite players that turns replay files and game logs into live match insight, per-match reports and squad stats, without touching the game.**

Electron · Python · C# replay parser · Cloudflare Workers · Ed25519

*Source code is private. Demo on request.*

</div>

---

## Pitch

During the Treasure Hunters season, every chest a player opens is a roll for rare rewards. Players wanted to know exactly how many chests they and their squad had opened, what their odds were, and when to play. The in-game UI tells you none of that.

Hunter answers those questions using only files Fortnite already writes to disk: **replay files** (recorded after each match) and **text logs** (written live). There is no memory reading, no injection, no input automation and no modification of game files, so nothing interacts with the anti-cheat.

Hunter shipped as a private, licensed app to a small group of players, with 20+ versions released over the season through its own signed auto-update channel. It was co-developed by two people.

![What's new dialog over the dashboard](docs/screenshots/whats-new-dialog.png)

## Feature tour

| Area | What it does |
|---|---|
| **Live match phase** | Follows the match from the Fortnite text log at millisecond precision: lobby, queue, warm-up, bus, landing, farming, spectating, results, and reboot cycles. |
| **Exact chest counts** | After each match, the replay is parsed to count every chest and container opened by the player and each squadmate, with the time of each search. |
| **Odds tracking** | Cumulative probability of rare drops, with time-windowed boosts (event hours, final week) applied at the exact minute each chest was opened. |
| **Overlay widgets** | Transparent, click-through overlay on top of the game, with drag-and-drop layout editing and saved presets. |
| **Per-match reports** | Squad paths, who opened which chest and where, eliminations, storm circles and the effect of the match on the odds. |
| **Landing spot ranking** | Named locations ranked by the player's own results per hour of play, smoothed towards the mean until enough data exists. |
| **Squad sync** | Each Hunter publishes its own exact totals; squadmates' Hunters pick them up, so the squad view is exact for everyone who runs Hunter and estimated for the others. |
| **Teammate estimation** | For squadmates without Hunter, a model fitted on 200+ matches estimates chests opened out of replay range from pace and path. |
| **Collections and goals** | Seasonal collectibles detected from replays, goal tracking, mastery planning between partners. |
| **Sessions, history, audit log** | Session summaries, full match history, and a readable log of every change to the player's stats. |
| **FR / EN** | Full French and English UI. |

## How it works

```mermaid
flowchart LR
    subgraph Game["Fortnite (untouched)"]
        R[".replay files<br/>(written after each match)"]
        L["FortniteGame.log<br/>(written live)"]
    end

    subgraph Engine["Python engine (headless)"]
        P["Replay parser<br/>(patched C# ChestCounter, --once)"]
        J[("data.json<br/>parsed matches")]
        LP["Log phase reader"]
        C["Core: stats, odds, squad,<br/>sessions, reports"]
        S["State producer thread"]
        API["Local HTTP API<br/>127.0.0.1 + token"]
    end

    subgraph UI["Electron app"]
        W["Main window"]
        O["Overlay<br/>(transparent, click-through)"]
        U["Updater"]
    end

    CF["Cloudflare Worker + KV<br/>licences, squad sync,<br/>catalogue, releases"]

    R --> P --> J --> C
    L --> LP --> C
    C --> S --> API
    API -- "NDJSON state stream" --> W
    API -- "NDJSON state stream" --> O
    W -- "actions (POST)" --> API
    C <--> CF
    U <--> CF
```

1. **Replay to parser.** When a match ends, Fortnite finalises the replay. The engine runs a patched build of the open-source ChestCounter parser in one-shot mode, which decodes the replay and appends the match to a local `data.json`.
2. **Parser to engine.** The Python engine reads the parsed matches (who searched which container, when, where; squad positions; collectibles), merges them with live log events and computes stats, odds and reports.
3. **Engine to UI.** A dedicated thread keeps a ready-made state snapshot. The Electron window and overlay subscribe to it over a token-protected local API as a newline-delimited JSON stream, and send user actions back as POST requests.
4. **Engine and app to cloud.** A Cloudflare Worker handles licence checks, squad total exchange, the event catalogue and signed release distribution.

More detail in [docs/architecture.md](docs/architecture.md).

## Engineering highlights

- **Signed incremental auto-updates.** Releases are described by a manifest (version, file list, SHA-256 per file) signed offline with Ed25519. Clients verify the signature against embedded public keys, download only files whose hash changed, verify every file, stage into a versioned folder and switch atomically. A boot loader falls back to the shipped version if the new one fails to load. Updates apply hot when safe (never during a match or while editing the overlay) and runtime changes trigger a "reinstall" prompt instead of a broken update.
- **Licensing.** Per-user keys bound to a hardware fingerprint on first activation, checked against a Cloudflare Worker backed by KV. Responses are Ed25519-signed and carry the client's nonce and hardware ID, so they cannot be replayed or forged. Keys carry capability lists enforced in the engine itself, not only hidden in the UI. An offline grace period keeps the app usable when the network drops.
- **Performance: caching a 40+ MB data file.** The parsed match database grew past 40 MB and was being re-read by several modules on every state computation. It is now loaded once, shared read-only across the engine and reloaded only when its mtime or size changes, with derived views cached on the same key.
- **Never-blocking state.** State is produced continuously by one thread, immediately on change and at least every 0.5 s. The stream and the state endpoint always serve the last ready snapshot, so a slow computation can no longer freeze the UI or show "engine offline".
- **Priority starvation fix.** The engine originally ran at low priority to stay out of the game's way. Under load, the game starved it of CPU and overlay data arrived seconds late. The engine (about 13% of one core) now runs at normal priority; only the main window, useless during a match, drops to low priority, while the overlay renderer stays normal.
- **Watchdog.** The Electron side restarts an engine that has been silent for 30 s (capped at 3 restarts per 10 minutes). The engine claims its port exclusively and, if a stale engine holds it, terminates it only after verifying the process image path belongs to Hunter.
- **Overlay that does not cost frames.** Click-through without a low-level mouse hook (which caused stutter), excluded from screen capture, frame-rate capped while a match is running.
- **Large log scanning.** Multi-hundred-MB Fortnite logs are scanned incrementally in 4 MB blocks with byte-needle pre-filtering, so log parsing never blocks the API.
- **Local API hardening.** Bound to `127.0.0.1`, random per-session token compared in constant time, method allow-list, licence capability checks per action.
- **Self-contained installer.** NSIS installer built by a Python script, embedding a Python runtime with its native dependencies and the compiled parser: users install nothing else.

## Tech stack

| Layer | Technologies |
|---|---|
| Desktop UI | Electron, vanilla JavaScript, HTML/CSS, i18n (FR/EN) |
| Engine | Python 3 (embedded), threading, `http.server`, `cryptography` (Ed25519), ctypes (Win32) |
| Replay parsing | C# / .NET: patched fork of [LED-N/Fortnite-ChestCounter](https://github.com/LED-N/Fortnite-ChestCounter), built on [Shiqan/FortniteReplayDecompressor](https://github.com/Shiqan/FortniteReplayDecompressor) |
| Backend | Cloudflare Workers, Workers KV, Web Crypto (Ed25519) |
| Distribution | electron-builder + NSIS, custom signed update channel |

## Credits

- **Fortnite-ChestCounter** by LED-N, MIT licence: the replay analyser Hunter builds on and patches.
- **FortniteReplayDecompressor** by Shiqan, MIT licence: the underlying Unreal replay parser.

## Status

Built for the Fortnite Treasure Hunters season (late 2026). The source code is private; a live demo or code walkthrough is available on request.

## Legal

Fortnite is a trademark of Epic Games, Inc. Hunter is an independent project, not affiliated with, endorsed by or sponsored by Epic Games. No game assets are included in this repository.

© 2026 Mehdi Sraïeb. All rights reserved. See [LICENSE](LICENSE).
