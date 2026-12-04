# Service tokens: another program calling a module

For a program that is not a person (first use: Nucleo calling the `ai` module). Core v0.1.238.

## For the module

1. Manifest: `"serviceRoutes": [{ "path": "/internal", "service": "nucleo", "maxBodyMb": 40 }]`. `path` is relative to `mountPath`, fixed segments only (no `:name`, no `*`), and covers everything under it, all methods. `service` is lower-case letters, digits, `-` or `_`. `maxBodyMb` is a whole number from 1 to 100, default 1. A bad entry is dropped and logged. There is nothing to register.
2. On those paths only a service token for that service and module is accepted, as `Authorization: Bearer <token>`. A user's token is refused, also an administrator's. A service path wins over `publicRoutes` and `identifiedRoutes`. A token opens no other route. There is no user, so module grants and `registerAccessRestriction` are not applied to the call.
3. The handler gets `req.service = { name, tokenId }`; `req.user` is not set. It must check `coreApi.serviceTokens === true` and `req.service?.name`: an older core ignores `serviceRoutes` and lets a signed-in user through to the route, without `req.service`.
4. `await coreApi.findServiceUser(req, { username })` or `{ id }` returns `{ id, username, email, group_id, roles }` only if the account exists, may sign in and may use this module (the same rule as for that user's own requests: with no grants, developers and administrators only). Otherwise `null`. It throws outside one of the module's service requests. `username` is the MFF username (any capitals). Core has no separate field for a Unix or domain name. The name is the calling program's claim, so do not use `callModuleAsUser` on that claim alone. With `{ moduleAccess: false }` as a third argument (core v0.1.301) the account is returned if it may sign in, even without a grant to the module; the module then decides what that person may see.
5. Body: core checks the token before reading the body. The 1 MB JSON limit does not apply; core parses JSON up to `maxBodyMb` into `req.body`. A body of another content type is left unread, and the module must read and limit it itself. Parsing a very large JSON body holds up the whole backend while it runs.
6. Core's own answers on these paths are `{ "error": { "code", "message", "details" } }`: 401 `unauthorized`, 400 `bad_request`, 413 `too_large` (`details.limit` in bytes), 503 `unavailable`.

A module's own tests stand in `req.service` and `findServiceUser` with stubs. Core has no helper that makes a test token without a core database.

## For whoever runs the server

Run from the repository root, after core has been updated:

    node App_backend/install/service-token.js issue --service nucleo --module ai --out FILE [--days 365] [--from local]
    node App_backend/install/service-token.js list
    node App_backend/install/service-token.js revoke --id N

- The token is written only to a new file that its owner alone can read. It is never printed. Install it where the program reads it, readable by that program's account only, and delete the first copy. The file holds the token and a line break.
- The database keeps only the SHA-256 hash (table `core_service_tokens`, created at backend startup).
- Expiry: 365 days by default; `--days 0` never. Nothing warns before a token expires; `list` shows the date.
- Replacing: issue a new token, give it to the program, then revoke the old one. Both work in between. Revoking takes effect on the next request.
- `--from local` (default): only a connection from the server itself straight to the backend port (`http://127.0.0.1:<BACKEND_PORT><API_BASE_PATH>/...`). A request through a web server proxy is refused. With a proxy other than Apache, extra configuration is needed: see the internal notes.
- `--from` also takes IP addresses separated by commas, or `any`. The program must then use HTTPS. Behind a proxy, the address checked is the one the proxy on the server added.
- The backend port should not be reachable from other machines.
- Long answers: a direct connection has no response time limit from core (checked with an answer after 310 s). A web server proxy in between has its own timeout. Restarting the backend cuts calls in progress.
