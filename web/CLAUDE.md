# Web client

Plain HTML, CSS and JavaScript, served as static files from `./web` by the Go server. There is no build step, no npm and no framework: a file you edit is the file the browser loads.

- The server is the source of truth for game state. `game.js` only sends raw keystrokes over the WebSocket and writes the frames it receives into xterm.js. Don't add game logic or state to the client.
- xterm.js is loaded from a pinned CDN URL in `game.html`. Keep the version pinned.
- `game.js` is wrapped in an IIFE; `lobby.js` and `username.js` use top-level functions. Follow the style of the file you are in. Use `const` / `let`, never `var`.
- The lobby loads its tabs (`profile.html`, `achievements.html`, `configuration.html`) as HTML fragments with `fetch` and fills them from the `/api/...` endpoints.
- The `player_session` cookie is HttpOnly, so JavaScript can't read it. Ask the server instead (`GET /api/users/me`), and send the user back to `/` on 401/403.
- Routes are registered in `internal/server/server.go` and handled in `internal/server/handlers.go` (summarized in the README). Check that a route exists there before calling it. When you change a response shape, update both sides in the same change.
- There are no frontend tests. Check a change by running `go run ./cmd/server` from the repo root and using the page in a browser; say so if you couldn't.
