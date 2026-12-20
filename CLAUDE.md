# Terminal Dungeon

Multiplayer dungeon crawler. The Go server owns all game state, renders each frame to text and streams it over WebSockets to an xterm.js terminal in the browser. PostgreSQL stores players, stats, achievements and chat. See README.md for gameplay, architecture and the HTTP API.

## Commands

Run from the repo root. Config comes from environment variables or `.env` (see README "Running locally").

```sh
go run ./cmd/server                 # serves ./web by a relative path, so run from the root
go build ./... && go vet ./...
go vet -tags "integration faultinject" ./...   # also checks the tagged files

go test ./...                                  # unit tests; DB tests skip without TEST_DB_NAME
TEST_DB_NAME=terminal_dungeon_test go test -race ./...
TEST_DB_NAME=terminal_dungeon_test go test -tags integration ./test/integration/
TEST_DB_NAME=terminal_dungeon_test go test -tags "integration faultinject" -run GamePanic ./test/integration/
```

`TEST_DB_NAME` must differ from `DB_NAME`: tests truncate every table.

## Layout

- `cmd/server` entry point (env, logging, signals)
- `internal/server` HTTP API, WebSockets, chat, DB write queue, shutdown
- `internal/game` game loop, levels, entities, combat, enemy AI, achievement engine. Does not import `internal/db`.
- `internal/db` pgx access layer; `internal/db/schema` SQL applied at startup (has its own CLAUDE.md)
- `internal/safe` panic-recovering goroutine helpers
- `internal/testutil` test DB helper (`pgtest`), `KnownBug` marker
- `test/integration` end-to-end tests (build tag `integration`)
- `web/` plain HTML/CSS/JS client, no build step

## Conventions

- Go 1.27. Module name is `unnamed-game`. UUIDs use the standard library `uuid` package.
- Goroutines that run game or request work start with `safe.Go`, and long-running loops wrap each item in `safe.Call`, so a panic ends only that game or event. A bare `go` is fine only for small plumbing (waiting on a WaitGroup or a context).
- One game = one game-loop goroutine. Each player connection has a reader goroutine (`readPlayerInputs`) and a frame-writer goroutine; they send input to the loop with `Game.SendEvent` (never write to `EventChan` directly; add a reply channel when an answer is needed), and the loop processes them in order for every player on its tick. Don't change game state from other goroutines. The few existing exceptions (`IdleTick`, `Destroy`, `Validate`, frame-stream setup) take `Game.Mu`; the loop holds it for the whole tick.
- Sends to players must not block the loop: frames go out with a non-blocking send.
- Logging is `log/slog` (JSON). Wrap errors with `fmt.Errorf("...: %w", err)`.
- SQL lives in `internal/db`. Multi-step writes use PL/pgSQL functions (`schema/02_functions`, called with `QueryOne` / `CallFunction`), pgx batches or `COPY`, inside one transaction.
- Tests that start game or server goroutines check for leaks with `goleak.VerifyNone`. A test that reproduces an unfixed bug calls `testutil.KnownBug` instead of being deleted or disabled.

## Gotchas

- **The schema is applied on every server start** (`db.InitSchema`, one transaction). There is no migration tool yet, so two instances starting at once can race on the same DDL. Planned: Goose migrations.
- The achievement catalog is loaded once at startup. New or changed achievement rows need a restart.
- Line endings are mixed (most files CRLF, some LF) and many files are not gofmt-clean. Keep each file's existing line endings and don't reformat files you aren't changing, so diffs stay readable.
- `faultinject` adds a chat command that panics the game loop. Never add that tag to a normal build.
- Authentication is name-only and the session cookie is unsigned. Don't build on it as if it were secure.
