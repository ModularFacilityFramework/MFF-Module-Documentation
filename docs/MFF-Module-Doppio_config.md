# doppio module configuration

Server configuration has one mechanism (`docs/MFF-Core_env-policy.md` is the authoritative statement of this rule). One `coreApi.getModuleConfig()` call, made in `register(coreApi)` in `backend/index.js`, is passed to `backend/config/database.js` (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, optional `DB_CONNECTION_LIMIT`) and to `backend/config/doppioConfig.js` (the optional `LOAD_CMD` and `BIN`; its other values are fixed in code). The module never reads a config file of its own and never calls `dotenv.config()` or `dotenv.parse()` on one. There is exactly one `.env`, `App_backend/.env`, owned by core. The job settings are not server configuration: they are set in the app and stored in the table `doppio_settings` (see "Job settings").

Database credentials need no declaration: core's provisioner writes them on Install. No other config value is required. The job settings are set in the app (Doppio setup, see "Job settings"). Only `MODULE_DOPPIO_LOAD_CMD` and `MODULE_DOPPIO_BIN` remain as optional `App_backend/.env` values (restart needed after a change).

## What this module does

Runs CCP-EM's `doppio-web` as a SLURM job (submitted the same way ABCFold
submits its own jobs: `coreApi.callModule(token, 'slurm', 'POST',
'/external/jobs', { body: { workDir, jobName } })`, `workDir` from
`coreApi.getUserWorkspacePath(req.user)` — see
`docs/MFF-Module-SLURM_slurm-config.md`), then reverse-proxies the user's
browser to that job's live `doppio-web` process for the session's lifetime.

Versions up to 0.1.58 passed the job as `opts` itself, so nothing was sent and every launch failed. Fixed in v0.1.59. Tested with a stand-in that sends only `opts.body`; not yet tried with a real core and SLURM module.

SLURM's own external API never creates, reads, or serves `workDir`'s
contents — this module owns that entirely. `backend/services/doppioSlurm.js`
writes a `submit.sh` into `workDir` that launches `doppio-web` on a free
port, on a free port, waits for its own log to confirm `"Doppio is now
running."`, and writes `host`/`port` to `workDir/doppio-status.json` (or a
`.error` sibling on failure) once ready. `backend/routes/sessionRoutes.js`
polls for that file to learn when a session is actually reachable.

## The installed Doppio and each session's settings (v0.1.54)

Doppio is installed on this machine as `<doppio folder>/app/doppio-web` (1.6.0b1). The module runs that install; set `MODULE_DOPPIO_BIN` to the full path if the job's `PATH` does not include it, and any compute node must see it.

Doppio reads its settings only from `$XDG_CONFIG_HOME/ccpem/doppio/doppio-config/app-settings.json` (`~/.config` when unset). `submit.sh` therefore gives each session its own config home, `<work_dir>/config`:
- every entry of the job user's config home is linked into it, including `ccpem/pipeliner` (Pipeliner's settings come from the same place), except `ccpem/doppio`;
- the user's `doppio-config` folder (settings, themes, images), if any, is copied, and in the copy `projectDirectory` and `knownProjects` are set to `<work_dir>/project`; other settings the user has are kept.

The user's own Doppio settings and `~/ccpem-project` are not used or changed. `DOPPIO_RUNTIME_DIR` is `<work_dir>/runtime`. If the settings cannot be prepared, the job stops with an error status and Doppio is not started. Each new session starts with an empty Doppio project. `XDG_CONFIG_HOME` is inherited by what Doppio starts.

Tested on 28/11/2026 against this install: the module's `submit.sh`, run directly with bash (not through SLURM) with a throwaway home, and the module's proxy routes with stand-ins for core's login gate, database and projects. Sign-in, the redirect to `ui/`, UI files, API reads and a save from the UI (`PATCH`) worked, also inside an iframe in a browser. Not tested: a real core, a real SLURM job, a separate compute node, running a Doppio job, loading a structure in the 3D viewer.

Doppio's 3D viewer (Moorhen) needs `SharedArrayBuffer`, which requires a cross-origin isolated page. Doppio sends the headers for that, but inside the iframe on core's page they have no effect, so the viewer does not start there. The Doppio tab has an "Open Doppio in a new tab" link (same ticketed URL); opened that way the page is cross-origin isolated. Browsers allow this only over HTTPS or on localhost.

## Projects (v0.1.51)

Every Doppio session runs in a Science project (`docs/MFF-Module-Science_projects.md`). The manifest has `"requires": ["slurm", "science"]` and `"actsAsUsers": true`. Needs core 0.1.227 or later (`coreApi.projects`, `coreApi.ui.ProjectTabs`/`ProjectTask`), and Science with its `/external/template` routes. Not yet tested in a browser against a real core.

- The Doppio page has core's ProjectTabs at the top (page-state key `doppio.sessions`). Each project tab lists the caller's own sessions in that project in a sortable table (`doppio.sessions.table`), with the chosen one shown below (kept per project, `doppio.sessions.selected:<projectId>`). The Launch button sits in ProjectTask; it is hidden while the caller has an active session in that project, and in "Project template". Other members' sessions are not shown.
- Core's browser lock (a person with no writable project) is a screen aid; the server checks every launch itself.
- Launching is refused without a project, with read-only or no access, for an archived project, and for "Project template".
- Each session is a project item: `item_type` `doppio_session`, `item_id` the session id, status the session state, link `/dashboard?tab=doppio`. It is sent again when a request sees a changed state; a `403` or `409` is final for that state, other failures are retried on a later request and shown as a warning. A state change nobody views is not sent.
- A proxy ticket needs write access to the session's project (adopted template sessions excepted). A ticket already in use stops working within about 30 s of its owner losing write access to the project.
- Sessions created before this change are moved into Science's "Project template" by a background job (first run 15 s after start, delay doubling up to 1 h, until none are left), acting as each session's owner; owners core refuses (e.g. inactive or without Doppio access) stay unadopted and are logged. Moved sessions are listed, to their owner only, under the "Project template" tab.
- New columns on `doppio_sessions`: `project_id`, `project_item_state`, `project_is_template` (added by core's schema diffing).

## Doppio setup (v0.1.55)

The module registers one Dashboard tab, "Doppio". "Doppio setup" is no longer a separate Dashboard tab: the Doppio window has its own tabs, "Sessions" and "Doppio setup", and the chosen one is saved per user (page-state key `doppio.view`). Anyone who can open the module sees both, as before. In Doppio setup, the screen lets users with `canManageUsers` edit and others only read; the server accepts a save (`PUT /page-access`) from developers and administrators only. An old `?tab=doppio-setup` link no longer names a tab. Not yet seen on a real core.

## Dates (v0.1.57)

Every date shown is day month year (dd/MM/yyyy HH:mm). The module's own "Created" column uses a local helper (`frontend/formatDate.js`) until core's shared formatter is announced.

Doppio's own interface is changed only in what the proxy sends to the browser (`backend/services/doppioDates.js`); the installed Doppio and project files are not edited. Checked against Doppio 1.6.0b1:
- the UI page gets a script, ahead of Doppio's own, that makes `Date`'s `toLocaleDateString`, `toLocaleString` and `toLocaleTimeString` answer day month year;
- `project-info` replies have `created` and `modified` reformatted from Pipeliner's year-first text (the file on disk keeps its format);
- Moorhen's backup names have their time reformatted by one replacement in Doppio's main script. In a Doppio version where that code differs, nothing is replaced and only the date part is day month year.

From v0.1.58 the proxy also rewrites dates in log text (`logs`, `get-package-logs`, `project-cleanup`) and in printed result text and table cells (`get-job-results`, `get-node-display`, `get-node-summary`): `2026-11-30` becomes `30/11/2026` (times unchanged) and `Mon Nov 30 16:29:26 2026` becomes `Mon 30 Nov 2026 16:29:26` (the first form of each pair is the original text, before the rewrite). Each replacement keeps the text's length, because the interface fetches new log lines by length. Dates inside paths and file names are left alone. Not changed: downloaded files (as on disk), generated file names with compact timestamps, and HTML reports made by job programs. Check these points again when Doppio is upgraded.

## Doppio switched off without a separate web address (v0.1.60, launch from v0.1.61)

Opening Doppio through MFF is refused unless core provides a web address for proxied applications that is not MFF's own (`coreApi.appsOrigin`, `http(s)://host[:port]`). No released core provides it yet, so the live view is currently off. Reason: see the internal notes. While off, no proxy ticket is issued, tickets and cookies issued earlier are refused, nothing is forwarded to Doppio, and the Doppio tab says why. From v0.1.61 launching is refused too, before any workspace, database or SLURM step, and the Launch button is off.

When an address is provided, further rules apply to the live view: see the internal notes. The sections about the live view below and above apply only then. Tested with a stand-in core, not with a real core or in a browser. The core side is a design that is not built.

## Job settings (v0.1.58)

Doppio setup has a "Job settings" form, stored in table `doppio_settings` (added by Update's schema step), used by sessions launched after saving. Anyone who can open the module reads it; only developers and administrators save (not while viewing as another user).

- **Partition:** a picker of the partitions from SLURM's `GET /external/cluster-state`. Default "Cluster default": no `--partition` line, so sbatch uses the cluster's default; its name is shown with SLURM module 0.1.51 or later (`isDefault`). A newly chosen partition must be one SLURM reports.
- **CPUs** (default 4), **Memory** (`16G`), **Time limit** (`04:00:00`; unlimited is refused, because the time limit is the only thing that ends a session), **GPUs/generic resources** (empty).

Each value is checked against a strict pattern when saved and when read. Unsaved edits are kept per user (`doppio.settings.draft`).

## Optional server config

| Variable | Default | Purpose |
|---|---|---|
| `MODULE_DOPPIO_LOAD_CMD` | none | shell line written into `submit.sh` before `doppio-web` |
| `MODULE_DOPPIO_BIN` | `doppio-web` | name or full path of `doppio-web` |

These two are deliberately not editable in the app: they are set by the administrator. Fixed in code (no longer config): work folder subfolder `doppio-sessions`, startup timeout 120 s, status poll interval 3 s, status give-up 180 s. The former `MODULE_DOPPIO_SLURM_*`, `WORKDIR_SUBDIR`, `STARTUP_TIMEOUT_S` and `STATUS_POLL_*` values are ignored.

## What this module does NOT do yet

- **Cancel a running session.** The SLURM module has no cancel route to
  call (`docs/MFF-Module-SLURM_slurm-config.md` documents `POST
  /external/jobs` and `GET /external/jobs/:jobId` only) — the time limit set
  in Doppio setup is a session's only lifecycle bound.
  The frontend (`DoppioTab.js`) deliberately has no cancel/stop button.
- **Choose settings per session.** One set of job settings applies to every
  new session.
- **Offer a disposable/"virtual account" mode.** Sessions use the user's own
  workspace; for the SLURM job see the internal notes.

## Security model

- How the proxy reaches Doppio on the compute node: see the internal notes.
- The browser instead authenticates to *this module's own* proxy route via
  a short-lived ticket: `POST /sessions/:id/proxy-ticket` (a normal
  authenticated call) mints one, the iframe's initial `src` carries it as
  `?ticket=`, and the proxy route hands back a scoped `httpOnly` cookie on
  first valid use so later sub-resource/AJAX requests from *within*
  doppio-web's own UI (which won't carry that query param) keep working.
  Every validated hit slides the ticket's expiry forward
  (`TICKET_IDLE_TTL_MS`, 20 minutes) — a session idle longer than that
  needs the parent tab to mint a fresh ticket and reload the iframe.

From v0.1.52 the proxy paths are signed in through core's identified routes (core 0.1.233 or later): the manifest lists `"identifiedRoutes": [{ "path": "/sessions/:id/proxy" }]` and the module calls `coreApi.registerIdentifiedRoute`. For every request (all methods) core calls the module's `identify`, which requires the unexpired ticket (`?ticket=` or the HttpOnly, SameSite=Lax, per-session-path cookie) of that session and that its owner still has write on the session's project (adopted template sessions excepted; the answer is cached 30 s, so losing access takes effect within about 30 s); core then checks the account and module access and refuses cross-site requests. No ticket is issued while viewing as another user. The proxy re-sends JSON bodies that core has already parsed, and drops doppio-web's `Set-Cookie` and any `Referrer-Policy: no-referrer`. On an older core the live view does not work.

From v0.1.53, when core reports that a user's sign-in has ended (`coreApi.onUserSignOut`, core 0.1.235 or later: logout, expiry, deactivation, password change, deletion), all of that user's proxy tickets are cleared, on every device; opening the Doppio page after signing in again issues a new one. A response already being streamed is not cut off. On an older core, and for endings core does not report, the 20-minute idle expiry is the limit (it slides while the ticket is in use).

## Routes

### `GET /live-view`

`{ available, reason }`: whether a session can be opened through MFF, and if not, why.

### `POST /sessions`

Any authenticated user with an active workspace (`coreApi.getUserWorkspacePath`).
Body: `{ projectId, jobName? }`. Creates the session's `work_dir`, writes `submit.sh`,
submits it via `coreApi.callModule(..., 'slurm', 'POST', '/external/jobs',
...)`. Returns the new session (never `token`). Refused with `400` (no
project), `403` (read-only), `404` (unreadable) or `409` (archived, or the
template). The response may carry `projectWarning`. `403` while Doppio is switched off for lack of a separate web address (v0.1.61).

### `GET /sessions`

The caller's own sessions, newest first. Optional `?projectId=` (needs read
access on that project, else `404`).

### `GET /sessions/:id`

Owner-only. Rate-limit-polls SLURM job state and the `workDir` status file,
advancing `appState` through `submitting → queued → starting → running →
ended`/`failed`. Never returns `token`, the proxy ticket, or the raw
`host`/`port`. It also updates the project item; the response has
`projectId`, `inTemplate` and `projectWarning`.

### `POST /sessions/:id/proxy-ticket`

Owner-only, session must be `running`. Returns `{ ticket, expiresAt, url }`. `403` while the live view is off. Needs
write access on the session's project (`403`), except for adopted template
sessions. `403` while viewing as another user.

### `ALL /sessions/:id/proxy/*`

Signed in by core's identified route (see "Security model" above): it is not
publicly open, and not behind a core login header (an `<iframe src>` can't
send an `Authorization` header). `401` for a missing, invalid or expired
ticket, or lost write access to the project; `409` if the session is not
running. Reverse-proxies to the session's `doppio-web` process. `403` while the live view is off (one further refusal: see the internal notes).

### `GET`/`PUT /page-access`

Unchanged, generic role-gated tab-visibility admin (`doppio_page_access`).

### `GET`/`PUT /settings`

`GET` returns `{settings, partitions, partitionsError, canEdit}`; `PUT {settings}` (developer/administrator) returns `{settings}`. `400` for an invalid value or unknown partition, `503` if a new partition cannot be checked with SLURM.

## Open items — verify against a real cluster + real `doppio-web` install

Not guessed as fact anywhere in this module's code — flagged for whoever
next has access to a real deployment:

1. WebSockets: none seen with 1.6.0b1 (no `WebSocket`/`EventSource` in its UI files from a text search, and none needed in the pages tried). Job running was not tried.
2. The ready line `Doppio is now running.` is confirmed for 1.6.0b1 (ready in about 5 s on this machine); other versions unchecked, and so is start-up time on a real compute node.
3. Whether a real compute node can be reached from the app server.
4. Whether the shared workspace path is mounted read/writable from the app
   server process itself (`pollStatusFile()` reads it directly), not just
   from compute nodes — ABCFold's own result-reading already assumes this,
   but worth confirming per-deployment.
5. Doppio sends no `X-Frame-Options` or CSP, and its UI loads in a same-origin iframe; whether core's own pages add a policy that blocks it is not yet checked.

## `coreApi` gaps flagged, not routed around

Per this repo's own `CLAUDE.md`: a capability this module needs that isn't
in `coreApi` is a gap to flag, never a reason to reach into `mff-core`
directly. Recorded here for anyone considering a future `coreApi` change
(item 2 is no longer a gap):

1. **No generic reverse-proxy/streaming primitive.** `callModule` is
   single-shot request/response by design. This module doesn't need one —
   the live-proxy hop is built entirely inside its own Express router,
   never through `callModule` — but a first-class "proxy a live sub-service
   for a session's duration" primitive would spare future modules from
   hand-rolling the ticket/cookie/token-injection scheme above.
2. **WebSocket forwarding is not implemented here.** Core now provides
   `coreApi.registerUpgradeHandler` (`docs/MFF-Core_module-core-api.md`,
   "WebSocket"), so this is no longer a core gap. If `doppio-web` turns out
   to need WebSockets (none seen so far), this module must add `"websocket": true` to
   its manifest and register an upgrade handler that authenticates with its own
   proxy ticket (`identify`) and forwards to the session; nothing of that is
   built or tested.
