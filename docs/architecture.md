# Hunter architecture

This document goes one level deeper than the README. It describes the components, the data flow, the local API, the update protocol and the licensing flow. No secret values, endpoint URLs or identifiers are included.

## Components

| Component | Language | Role |
|---|---|---|
| Boot loader | JavaScript | Electron entry point. Picks the newest fully staged and verified payload, falls back to the version shipped with the installer if loading it throws. |
| Electron main process | JavaScript | Main window, overlay window, tray, IPC, engine supervision (spawn, health checks, watchdog), process priorities, auto-updater. |
| Renderer | JavaScript, HTML, CSS | Dashboard, live match view, history, sessions, squad, reports, collections, settings, licence page. FR/EN string tables. |
| Engine | Python | Headless core: log phase, replay import, stats and odds, squad sync, reports, licence, local HTTP API. |
| Replay parser | C# / .NET | Patched build of LED-N's ChestCounter, run in one-shot mode after each match. |
| Backend | Cloudflare Worker + KV | Licences, presence, squad totals exchange, event catalogue, release manifests and blobs, admin panel. |
| Build tooling | Python | Payload listing, release signing and upload, NSIS installer build with embedded runtime. |

## Data sources

Hunter only reads files that Fortnite writes on its own:

- **Replay files** (`%LOCALAPPDATA%\FortniteGame\Saved\Demos`). Fortnite writes the decryption key only when the match ends, so replays are parsed a few seconds after each match. The parser extracts, per container, who searched it (`SearchingPawn`), when and where; player and vehicle positions; collectible grants.
- **Text logs** (`%LOCALAPPDATA%\FortniteGame\Saved\Logs`). The live log gives map loads, ready state, game phase transitions, bus enter/exit, glider, death, end-of-match and reboot events, each with a millisecond UTC timestamp.

No process memory is read, nothing is injected, no input is sent to the game and no game file is modified.

### Match phase state machine

```mermaid
stateDiagram-v2
    [*] --> LOBBY
    LOBBY --> QUEUE: ready
    QUEUE --> LOBBY: not ready
    QUEUE --> WARMUP: map load
    WARMUP --> BUS: enter aircraft
    BUS --> LANDING: exit aircraft
    LANDING --> FARM: glider closed
    FARM --> SPECTATE: death
    SPECTATE --> RESULTS: game over
    FARM --> RESULTS: game over
    RESULTS --> LANDING: rebooted by squad
    RESULTS --> LOBBY: back to menu
```

The log reader pre-filters each block with fixed byte needles before running a single compiled regular expression, and scans multi-hundred-MB logs incrementally in 4 MB blocks, so it never holds the API.

## Engine internals

- **Parsed match store.** The parser appends to a `data.json` that grew past 40 MB over a season. It is loaded once into a process-wide cache keyed by `(mtime_ns, size)`, shared read-only, and reloaded only when the file changes. Derived views (counted matches, per-account view including matches played on this account from a friend's PC) are cached on the same key.
- **State producer.** One thread computes the UI state: immediately when a cheap "live signature" changes (phase, timers, new chest...), otherwise every 0.5 s. Consumers always get the latest finished snapshot and never wait on a computation. An opt-in profiling flag dumps a `cProfile` report of the state computation for performance work.
- **Watchdog loop.** Inside the engine, a watchdog records history, restarts crashed worker loops and logs recoveries.
- **Squad sync.** After each match, each Hunter publishes its own exact totals keyed by the match session and the player's account. Other Hunters in the same squad fetch them with fast retries during the first seconds after a match, then periodically. Every few hours, the last 45 days are reviewed so late-arriving exact totals replace estimates.
- **Teammate estimation.** A replay only contains a squadmate's chest openings within roughly 250 m of the recording player. For squadmates without Hunter, out-of-range chests are estimated from their pace and from known chest locations along their path, with rates shrunk towards the population mean when little history exists. The model was fitted against 200+ matches where the exact count was known.

## Local API

The engine listens on `127.0.0.1` only, with an exclusive port bind (so a second engine cannot silently share the port).

| Route | Auth | Purpose |
|---|---|---|
| `GET /health` | none | liveness, version and PID |
| `GET /asset/<name>` | none | cached images for the UI |
| `GET /api/state` | token | latest state snapshot (JSON) |
| `GET /api/stream` | token | state stream, one JSON document per line (`application/x-ndjson`), pushed on change and at least every second |
| `POST /api/action` | token | `{ "method": ..., "args": [...] }` call to an allow-listed bridge method |

- The token is random per engine session and compared in constant time. The Electron app passes it in an `x-hunter-token` header; a web page in the user's browser cannot drive the engine.
- Methods starting with `_` are never exposed. Without a valid licence, only a small allow-list (state, bootstrap, key submission, update check) works. Each feature method maps to a licence capability, enforced in the engine, so a key without a capability is refused server-side of the API, not just hidden in the UI.
- If a stale engine holds the port, the new engine reads the previous PID, checks through the Win32 API that the process image lives in Hunter's runtime directory, terminates it and takes over the port.

## Process supervision and priorities

```mermaid
sequenceDiagram
    participant E as Electron main
    participant P as Python engine
    E->>P: GET /health
    alt healthy and same version
        E->>E: reuse running engine
    else missing, other version, or unresponsive
        E->>P: stop (own PID or PID reported by /health)
        E->>P: spawn embedded python main.py
    end
    loop every few seconds
        E->>P: GET /health
        Note over E: silent for 30 s -> restart (max 3 per 10 min)
    end
```

- The engine runs at normal priority. Running it at low priority let the game starve it, and overlay data arrived seconds late.
- During a match, the main window drops to low priority and 1 fps while unfocused; the overlay, the main process and the GPU process stay at normal priority, with the overlay capped at 20 fps since its numbers change at most once per second.
- The overlay is click-through without the `forward` option, which would install a low-level mouse hook and cause stutter.

## Update protocol

### Publishing

1. The release tool lists the payload files (engine, UI, parser) and computes a SHA-256 for each.
2. It asks the Worker which blobs it already has, and uploads only the new ones, chunked.
3. It builds a manifest `{version, runtime, notes, files: [{path, size, sha256, chunks}]}` and signs `"HUNTER-RELEASE\n" + manifest` with an Ed25519 private key that never leaves the publisher's machine.
4. It commits the release on the Worker. Each published version is tagged in git; rolling back means republishing old code under a higher version number, since clients refuse downgrades.

### Client side

```mermaid
sequenceDiagram
    participant A as Hunter (Electron updater)
    participant W as Worker
    A->>W: GET release manifest
    W-->>A: { raw manifest, signature }
    A->>A: verify Ed25519 signature against embedded public keys
    alt not newer than running version
        A->>A: up to date
    else needs a newer runtime
        A->>A: show "reinstall Hunter"
    else update available
        loop each file in manifest
            alt local file has same size and SHA-256
                A->>A: copy local file
            else
                A->>W: GET blob chunks (licence key + hardware ID)
                W-->>A: bytes (valid bound licences only)
                A->>A: verify SHA-256
            end
        end
        A->>A: write .complete, rename staging dir to version dir
        A->>A: atomically rewrite current.json, prune old versions
    end
```

- Paths in the manifest are sanitised (no absolute paths, no `..`, no drive letters) before any write.
- The updater runs in the Electron process, independently of the engine, so a broken engine version can never block the next update.
- The boot loader only loads a payload whose directory has a `.complete` marker and is newer than the shipped base; if loading throws, it falls back to the base.
- Hot update: every few minutes, a staged version is applied without closing Hunter when it is safe (no match in progress, overlay not in edit mode). Window and overlay reload from the new files and the engine restarts. A change to the Electron core files triggers a full restart instead, and a loop guard stops repeated restarts if a version cannot be loaded.
- The trusted public keys are embedded in both the Python engine and the Electron updater, which allows key rotation by shipping a new key list.

## Licensing flow

```mermaid
sequenceDiagram
    participant U as User
    participant H as Hunter engine
    participant W as Worker
    participant KV as Workers KV

    U->>H: enter licence key (first launch)
    H->>H: compute hardware fingerprint, random nonce
    H->>W: POST check {key, hwid, version, nonce, activate: true}
    W->>KV: read licence record
    alt unknown / revoked / expired / global kill / version too old
        W-->>H: signed {status: error reason}
    else not yet bound
        W->>KV: bind hwid, record activation time and client version
        W-->>H: signed {status: ok, perms, name, ttl, nonce, hwid}
    else bound to another hwid
        W-->>H: signed {status: wrong_hwid}
    else bound to this hwid
        W-->>H: signed {status: ok, perms, ...}
    end
    H->>H: verify Ed25519 signature, nonce and hwid
    H->>H: cache perms with timestamp
    loop periodically
        H->>W: check + presence ping
    end
    Note over H: network down -> cached perms within grace period, else locked
```

- A key binds to a PC only when `activate` is explicitly set, so a plain status check from another machine cannot steal a free key.
- The response payload is signed with the Worker's Ed25519 key; the client verifies it with an embedded public key and checks that the nonce and hardware ID match the request, which defeats replayed or forged responses.
- Each key carries a list of capabilities (feature groups). The engine enforces them per API method.
- The owner's machine is recognised by an Ed25519 signature over its own hardware ID, produced offline with the private key, so it cannot be forged or transferred.
- Users can sign out, which unbinds the key on the server so it can be activated elsewhere.
- An admin panel served by the same Worker (bearer-token protected) creates, edits, revokes and resets keys, manages releases and overrides the event catalogue.

## Installer

A Python build script produces a single NSIS installer through electron-builder:

- `resources/runtime/python`: embedded Python with native dependencies (`cryptography`, `numpy`, OCR and capture libraries for an optional screen-reading fallback);
- `resources/runtime/tesseract`: OCR engine for that fallback;
- `resources/base`: Hunter's own payload (engine, UI, compiled replay parser).

A `RUNTIME_VERSION` number ties payloads to the runtime: a release that needs a newer runtime asks users to reinstall instead of shipping an update that would fail.
