# doppio module configuration

For module version 0.1.77. Serves CCP-EM Doppio's own web interface inside MFF. Doppio does not run through SLURM. Moorhen (Doppio's 3D viewer) is left out of this work.

**Not yet run on a real MFF core.** Tested on 01/12/2026 with Doppio 1.6.0b1, the module's real backend and database tables, and a stand-in for core with two web addresses on one machine.

## Configuration

One `coreApi.getModuleConfig()` call in `register(coreApi)` gives the database credentials (`backend/config/database.js`), which core's provisioner writes on Install. The one other setting is `MODULE_DOPPIO_PATH` in core's `.env`: the full path of the Doppio installation (the folder holding `app/doppio-web`), for example `MODULE_DOPPIO_PATH=/path/to/doppio_1.6.0b1` (for the real path, see the internal notes). The manifest's `config` list names it as `PATH`. Restart the backend after changing it. Without it Doppio cannot be started. `MODULE_DOPPIO_LOAD_CMD` and `MODULE_DOPPIO_BIN` are no longer read. The server also needs a one-time set-up by an administrator: see the internal notes. The module never reads a config file of its own.

The manifest has `"requires": ["science"]`, `"actsAsUsers": true` and `"identifiedRoutes": [{ "path": "/sessions/:id/proxy", "origin": "apps" }]`. `slurm` is no longer required.

## What core must provide

A separate web address for Doppio's pages: `coreApi.appsOrigin` and manifest `"origin": "apps"`, core 0.1.255 or later (see MFF-Core_module-core-api.md, "A second address for proxied applications"). Without it nothing can be started or opened, and the Doppio tab says so.

## The Doppio window

One Dashboard tab, "Doppio", with its own tabs "Doppio" and "Doppio setup" (the chosen one is saved per user, `doppio.view`). Doppio setup is not an entry in core's menu.

- **Doppio:** the state of your own Doppio, **Start Doppio** or **Stop Doppio**, and, once running, Doppio's interface in a frame, with **Reload Doppio** and **Open Doppio in a new tab**.
- **Doppio setup:** how Doppio is run, the one setting (when an unused one stops), then page ticks. Only developers see and change the setting. If the server is not set up for Doppio, the Doppio tab says why. Unsaved edits are kept per user (`doppio.settings.draft`). The page ticks do not limit who can use Doppio; that is core's module access (Setup → Preferences → Modules → Access).

While Doppio is shown in the frame, the module holds off core's automatic page reload after an update (`coreApi.useHoldReload`, core 0.1.266), because MFF cannot see whether Doppio holds unsaved work; core's notice and its Reload now button still work. The hold ends when the frame is no longer shown, for example on the Doppio setup tab or once Doppio has stopped. On an older core nothing changes. Doppio opened in a new tab is not an MFF page, so this does not apply to it.

A tab opened from Doppio (a job's file, a report, a documentation link) does not inherit the frame's sandbox (`allow-popups-to-escape-sandbox`). With the sandbox inherited, the browser refused every page that sends a strict opener policy, which includes everything on core's apps address. A job's file stays sandboxed by the header on its own reply. Tested in headless Chrome with stand-in pages, not with a real mff-core.

In Doppio's job results, an HTML report that loads further files from the project may show without them. Reports made by real job programs have not been tried.

| Setting | Default | Meaning |
|---|---|---|
| Stop an unused Doppio | after 12 hours | Never, or after 1, 4, 12, 24 or 72 hours without use. It is not stopped while a process Doppio started on this server is still running |

The settings are kept in table `doppio_settings`. Job settings saved by earlier versions are ignored.

## One Doppio per user

`doppio-web` runs on the MFF server, under the user's own account on that server (how it is chosen: see the internal notes). Everyone who has been given the Doppio module can start their own; no developer role is needed. It is never started by a backend running as root. Linux only.

Before the first start, each user links their account on the server to their MFF user, once: the Doppio tab shows a command to run in a terminal on the server, then **Check again**. Nothing starts without it. A server set up for an earlier version needs the new server set-up from the internal notes.

- It is started with `--no-browser --host 127.0.0.1 --port 0` from a login shell, so Doppio and its jobs get the programs the account's login profile provides.
- It uses the user's own Doppio settings and projects in their home folder there; on someone's first use Doppio makes its usual new project. The module's files for each run, including the log `doppio-web.log`, are under `.mff-doppio/` in that home folder. No MFF workspace is needed.
- Updating or restarting MFF can end Doppio and the jobs it is running on the MFF server itself (under systemd's default KillMode it does). Jobs sent to a cluster queue are not affected. Keeping Doppio and such jobs running through a restart is not built.
- **Stop Doppio**, the unused-time limit, or losing access to the module end the server. Jobs Doppio has already started run apart from it and carry on. Stopping while a real Doppio job runs has not been tried.

Doppio is not tied to MFF (Science) projects: there is one Doppio per user, with Doppio's own projects. Whether MFF projects should be used is not decided.

## Earlier SLURM sessions

Launching through SLURM, the job settings and the per-project session list are removed. The table `doppio_sessions` stays as the record behind existing Science project items. Sessions without a project are still moved into Science's "Project template" by the background job (first run 15 s after start, delay doubling up to 1 h), acting as each session's owner.

## Database

Table `doppio_servers` (one row for each start); 0.1.69 adds three columns to it. Both are made by Update's schema step. 0.1.75 adds table `doppio_account_links` (one code for each MFF user).

## Routes

| Route | What it does |
|---|---|
| `GET /server` | `{ server, liveView: { available, reason }, startBlockedReason }`. `server` is the caller's newest (`id`, `state` `starting`/`running`/`stopped`/`failed`, `message`, `startedAt`, `endedAt`) or `null`. `link` is `{ username, command }` while the caller's account is not linked yet, else `null` |
| `POST /server/start` | Starts the caller's Doppio, or returns the one already up. `201 { server }` (a launch that fails gives `server.state` `failed` with a message); `403` with the reason when it cannot be started |
| `POST /server/stop` | Stops the caller's Doppio |
| `POST /sessions/:id/proxy-ticket` | `:id` is the server's number. Owner only, server running. `{ ticket, expiresAt, url }`; `url` is on the separate address |
| `ALL /sessions/:id/proxy/*` | Doppio's interface and API, on the separate address only. Signed in by the module's ticket through core's identified route; `409` if Doppio is not running. Further rules: see the internal notes |
| `GET`/`PUT /settings` | `GET`: `{ settings, canEdit }`; users other than developers get empty `settings`. `PUT { settings: { idleStopHours } }` (developer) returns `{ settings }`; `400` for a value that is not offered |
| `GET`/`PUT /page-access` | Unchanged; `PUT` is for developers and administrators |
| `GET /page-access/can-save` | `{ canSave: true }` for those who may `PUT /page-access`; `403` for others. The setup tab shows the ticks read-only to them. Needs a backend restart |

`POST /server/start`, `POST /server/stop` and `POST /sessions/:id/proxy-ticket` work only for the user themselves: not while viewing as another user. Routes removed: `GET /live-view`, `POST /sessions`, `GET /sessions`, `GET /sessions/:id`.

How the proxy and the sign-in to Doppio protect users: see the internal notes.

## Dates

Every date shown is day month year. Doppio's own interface is changed only in what the proxy sends to the browser (`backend/services/doppioDates.js`); the installed Doppio and project files are not edited. Checked against Doppio 1.6.0b1:
- the UI page gets a script, ahead of Doppio's own, that makes `Date`'s `toLocaleDateString`, `toLocaleString` and `toLocaleTimeString` answer day month year;
- `project-info` replies have `created` and `modified` reformatted from Pipeliner's year-first text (the file on disk keeps its format);
- Moorhen's backup names have their time reformatted by one replacement in Doppio's main script. In a Doppio version where that code differs, nothing is replaced and only the date part is day month year.

The proxy also rewrites dates in log text (`logs`, `get-package-logs`, `project-cleanup`) and in printed result text and table cells (`get-job-results`, `get-node-display`, `get-node-summary`): `2026-11-30` becomes `30/11/2026` (times unchanged) and `Mon Nov 30 16:29:26 2026` becomes `Mon 30 Nov 2026 16:29:26` (the first form of each pair is the original text, before the rewrite). Each replacement keeps the text's length, because the interface fetches new log lines by length. Dates inside paths and file names are left alone. Not changed: downloaded files (as on disk), generated file names with compact timestamps, and HTML reports made by job programs. The module's own dates use `frontend/formatDate.js`. Check these points again when Doppio is upgraded.

## What was tested, and what was not

Tested (01/12/2026): start of the real `doppio-web` through the module's launcher (ready in about 3 s), including on an empty home folder, its interface and API on the second address, stop, the unused-time limit, and the refusals above; with a stand-in for core and for the server's account switching, on one account only.

The reload hold was tested in a headless browser with a stand-in for core's hook: held only while the frame is shown, released on the setup tab and after Stop, and the tab works without the hook. Core's real hook has not been tried.

Not tested: a real MFF core, HTTPS and a second computer, the server's real account switching, a second user's account, running a Doppio job, stopping while a job runs, uploads and downloads, job reports, a production Doppio installation.

Moorhen does not start inside the frame (it needs a cross-origin isolated page) and writes errors to the browser console there.
