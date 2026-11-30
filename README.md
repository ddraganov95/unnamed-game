# Terminal Dungeon

A real-time, multiplayer dungeon crawler that runs entirely on the server and plays in the browser as a terminal.

The Go server owns all game state. It simulates each game in its own goroutines, renders every frame to text, and streams the frames over WebSockets to an [xterm.js](https://xtermjs.org/) terminal in the browser. The browser sends back raw keystrokes. Player profiles, stats, achievements, leaderboards and chat are stored in PostgreSQL.

![Gameplay](docs/game-demo.gif)

▶ [Watch the 1-minute demo (MP4)](docs/game-demo.mp4)

## Status

Work in progress. What exists today:

- The game server, the game itself and the browser client (login, lobby, game screen).
- Persistence in PostgreSQL, with the schema applied automatically at startup.
- Unit, database and end-to-end integration tests.

Not done yet:

- **Authentication.** "Logging in" currently means picking a player name. The server sets a cookie holding the user ID and player name, and the cookie is not signed. Real authentication is planned with Amazon Cognito.
- **Containerisation.** There is no Dockerfile yet.
- **Deployment.** The server has not been deployed. It is written with AWS in mind: logs are JSON lines for CloudWatch, and the graceful-shutdown budget (25 s) fits within ECS's 30 s stop timeout.

## Gameplay

- **Co-op.** Up to 2 players per game. Players create a game from the lobby and share its ID; the other player joins with that ID.
- **Procedural levels.** Each level is a 100×50 map with randomly placed wall zones. Spawn points are chosen only from cells that have a clear path out, so players are never boxed in.
- **Enemies.** Each enemy type has its own stats and attack, and the enemy mix scales with the players' average level:
  - Goblin: melee.
  - Archer: ranged arrows, appears from player level 4.
  - Imp: spell projectiles, appears from player level 8.

  Enemies chase players within their aggro range, using 8-directional BFS pathfinding around walls.
- **Progression.** Killing enemies gives XP. Players level up (to a maximum of 100) and unlock new attacks:

  | Attack | Unlocks at | Behaviour |
  |---|---|---|
  | Basic | level 1 | Melee hit on the adjacent tile |
  | Arrow | level 3 | Ranged projectile |
  | Spell | level 15 | Ranged projectile |
  | Orb | level 35 | A slow projectile that fires arrows sideways as it travels and bursts in all 8 directions when it ends |

- **Levels and score.** Clearing every enemy ends the level and starts an intermission; any player still alive can start the next level. Each cleared level raises the score multiplier by 10%. The game is over when every player is dead.
- **In-game chat.** Players can talk to their own game or to the global channel without leaving the game.
- **Idle handling.** Players who are AFK for 2 minutes are disconnected. A game with no active players is closed after 3 minutes.

### Screens

<p align="center">
  <img src="docs/game_thumbnail.png" alt="A level in progress" width="600">
</p>

The bar along the top shows ❤ health, ⚔ equipped attack, ✦ XP towards the next level, ᛟ player level, ⚑ dungeon level and ★ score. On the map, `⊗` is a player, `¶` a goblin, `★` an archer, `i` an imp and `#` a wall.

<p align="center">
  <img src="docs/intermission.png" alt="Level complete summary">
</p>

Clearing a level shows a summary of the run so far, and any player still alive can press Space to continue.

| Achievements | Leaderboard |
|---|---|
| ![Achievements tab](docs/achievements.png) | ![Leaderboard tab](docs/leaderboard.png) |

### Controls

| Key | Action | Rebindable |
|---|---|---|
| `W` `A` `S` `D` | Move | yes |
| `F` | Attack | yes |
| `E` | Switch attack | yes |
| `Q` | Quit game | yes |
| `Space` | Start the next level (during intermission) | no |
| `C` | Copy the game ID to the clipboard | no |
| `Enter` | Open chat / send message. Start a message with `/1` for game chat or `/2` for global chat | no |

Each player's keybinds are saved to their profile from the lobby's configuration tab. The server rejects keys that are reserved, bound twice, or longer than one character.

### Lobby

- **Profile:** lifetime totals (kills, XP, damage dealt and taken, deaths, levels completed, play time, highest level and score).
- **Achievements:** progress and unlocked achievements.
- **Leaderboard:** ranked by highest score, with paging. It opens on the page that contains the current player.
- **Global chat:** shared by every lobby and every game on every server instance. Unlocking some achievements announces it here.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        L[Lobby<br/>HTML + JS]
        T[Game screen<br/>xterm.js]
    end

    subgraph Server["Go server (one or more instances)"]
        H[HTTP API<br/>+ request logging]
        WS[WebSocket handlers]
        subgraph Game["Per game"]
            GL[Game loop<br/>30 ms tick]
            IC[Idle checker]
            AE[Achievement engine]
        end
        Q[DB write queue]
        LS[LISTEN/NOTIFY<br/>listener]
    end

    PG[(PostgreSQL)]

    L -- REST --> H
    L -- global chat WS --> WS
    T -- keystrokes --> WS
    WS -- rendered frames --> T
    WS <--> GL
    GL --> AE
    H --> PG
    Q --> PG
    PG -- NOTIFY --> LS
    LS --> WS
```

### Game loop

- **Goroutines.** Each game runs three goroutines: the game loop, an idle checker and an achievement processor. The server runs a fourth that handles events coming out of the game, such as saving a player who disconnected or broadcasting chat.
- **The tick.** Each 30 ms tick runs under the game's mutex. In order, it processes queued input events, updates players, projectiles, enemies and effects, checks for a win or loss, and renders one frame for each player.
- **Input and output.** Input reaches the loop through a bounded channel. Frames leave through a per-player channel with a non-blocking send, so a slow client can't stall the game.
- **Request/reply events.** Connecting a player is sent to the loop as an event with a reply channel. The loop then makes the authoritative capacity check, which avoids races between two players joining at the same moment.
- **Reconnects.** Each WebSocket gets a connection ID. After a page refresh, the old socket closing can't disconnect the new session.

### Achievement engine

- Achievements are data, not code. Each one is a row whose JSONB requirements look like `{"group_id": 1, "req_type": "kill:goblin", "target_value": 10}`.
- At startup the server loads the catalog and builds an inverted index from event key (`kill:goblin`, `TIME:level_speedrun`, …) to the requirements that event can advance.
- Requirements in the same group must all be met (AND); meeting any one group unlocks the achievement (OR). For example, *Beginner Slayer* is "kill 10 goblins OR 1 archer", and *Speedy Goblin Slayer* is "clear a level in under 60 seconds AND kill 3 goblins". Progress within a group is a bitmask, so "is this group complete?" is a single integer comparison.
- Events no loaded player is tracking are dropped before they reach the engine's queue.

### Persistence

- **Schema.** The SQL files are embedded in the binary with `go:embed` and applied in one transaction at startup. They are written to be idempotent (`CREATE ... IF NOT EXISTS`, `CREATE OR REPLACE`, `ON CONFLICT DO NOTHING` seeds).
- **Triggers.** Database triggers create default stat rows, add achievement points, and publish unlock notifications.
- **Saving a session.** Each disconnect saves only what changed since the last save. Stats and achievement progress go to the database in a single transaction, sent as one pgx batch, so a player who quits and rejoins is not counted twice.
- **Game events.** The game's event log is bulk-inserted with `COPY`. When a game ends, finalising its row, its stats and its remaining events happens in one transaction.
- **Background writes.** Writes that don't need to block a request, such as chat messages, go through a bounded queue with a single worker. If the queue is full, the write is dropped and logged rather than blocking the caller.

### Running more than one instance

- Each game's row records the host that runs it. Joining a game that lives on another instance returns a redirect URL to that instance.
- Global chat and achievement announcements go through PostgreSQL `LISTEN/NOTIFY`, so they reach players on every instance.
- If the listener connection drops, it reconnects with exponential backoff (1 s to 30 s).

### Resilience

- **Panics.** Every goroutine runs under panic recovery. A panic inside a game ends only that game, through the normal destroy path: players are disconnected, their sessions are saved and the game's row is finalised. The server and other games keep running.
- **Graceful shutdown.** On `SIGINT`/`SIGTERM` the server shuts down in stages under one 25 s deadline:
  1. Stop accepting HTTP.
  2. Close lobby sockets.
  3. End all games in parallel, saving their players.
  4. Wait for in-flight saves.
  5. Drain the DB write queue.

  A second signal kills the process immediately.
- **Logging.** Structured JSON logs via `log/slog`. Every request gets one log line with a request ID (taken from `X-Request-ID` when the client sends a safe one), route, status, duration and client IP. A WebSocket is logged once, at upgrade.

## Tech stack

- **Backend:** Go 1.27, standard library `net/http` routing, [gorilla/websocket](https://github.com/gorilla/websocket), [pgx v5](https://github.com/jackc/pgx)
- **Database:** PostgreSQL (PL/pgSQL functions, triggers, JSONB, window functions, `LISTEN/NOTIFY`)
- **Frontend:** plain HTML, CSS and JavaScript, [xterm.js](https://xtermjs.org/)
- **Testing:** Go `testing`, `-race`, [goleak](https://github.com/uber-go/goleak)

## Project layout

```
cmd/server/          entry point: env, logging, signal handling
internal/server/     HTTP API, WebSockets, chat, DB write queue, shutdown, request logging
internal/game/       game loop, levels, entities, combat, enemies/AI, achievement engine
internal/db/         PostgreSQL access layer
internal/db/schema/  SQL tables, functions, triggers, seeds, indexes (embedded, applied at startup)
internal/safe/       panic-recovering goroutine helpers
internal/logging/    JSON slog setup
internal/testutil/   test database helper, known-bug marker
test/integration/    end-to-end tests against real servers and Postgres
web/                 browser client (login, lobby, game screen)
```

## Running locally

**Requirements:** Go 1.27+ and a running PostgreSQL server.

1. Create an empty database.
2. Configure the server through environment variables or a `.env` file in the repo root:

   | Variable | Default | Purpose |
   |---|---|---|
   | `DB_HOST` | `localhost` | |
   | `DB_PORT` | `5432` | |
   | `DB_USER` | `dungeon_admin` | |
   | `DB_PASSWORD` | `secretpassword123` | |
   | `DB_NAME` | `terminal_dungeon` | |
   | `DB_SSLMODE` | `disable` | |
   | `HOST` | `localhost` | Host this instance advertises for its games (used for cross-instance redirects) |
   | `PORT` | `8080` | HTTP port |
   | `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error` |

3. Start the server from the repo root (static files are served from `./web`):

   ```sh
   go run ./cmd/server
   ```

4. Open http://localhost:8080, pick a name and start a game. The schema and the seed achievements are created on first start.

## Tests

```sh
# Unit tests. Tests that need Postgres are skipped.
go test ./...

# Include the database-backed tests. TEST_DB_NAME must differ from DB_NAME:
# tests truncate tables. The test database is created if missing.
TEST_DB_NAME=terminal_dungeon_test go test -race ./...

# End-to-end: real servers, real Postgres, driven over HTTP and WebSockets.
# Covers full sessions, two-player chat, achievement announcements,
# routing between two instances, and graceful shutdown.
TEST_DB_NAME=terminal_dungeon_test go test -tags integration ./test/integration/

# Crash a live game on purpose and check that only that game ends.
TEST_DB_NAME=terminal_dungeon_test go test -tags "integration faultinject" -run GamePanic ./test/integration/

# Soak test: many users in many games doing random things concurrently.
SOAK_SECONDS=30 TEST_DB_NAME=terminal_dungeon_test go test -tags integration -run Soak ./test/integration/
```

Other notes:

- Test packages that share the test database take turns through a Postgres advisory lock, so `go test ./...` can run them in parallel safely.
- Tests that reproduce a known, unfixed bug are skipped unless `RUN_KNOWN_BUGS=1`.
- Set `GAME_TEST_LOGS=1` to see server logs during integration tests.
- The `faultinject` build tag adds a chat command that panics the game loop. It is never compiled into a normal build.

## HTTP API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/users` | Create or log in a player by name; sets the session cookie |
| `GET` | `/api/users/me` | Profile and lifetime stats |
| `GET` | `/api/users/me/achievements` | Achievement progress |
| `GET` | `/api/users/me/leaderboard` | Leaderboard page containing the current player |
| `GET` / `PUT` | `/api/users/me/config` | Keybinds and settings |
| `GET` | `/api/leaderboard?page=N` | Leaderboard page |
| `POST` | `/api/games` | Create a game |
| `POST` | `/api/games/{id}/join` | Join a game. If it runs on another instance, returns a redirect to it |
| `GET` | `/ws` | Game WebSocket (frames out, keystrokes in) |
| `GET` | `/ws/global-chat` | Lobby chat WebSocket |

## Roadmap

- Authentication with Amazon Cognito, replacing the name-only login and unsigned session cookie
- Docker image
- Deployment to AWS
