# doppio module configuration

For module version 0.1.68. Serves CCP-EM Doppio's own web interface inside MFF. Doppio does not run through SLURM. Moorhen (Doppio's 3D viewer) is left out of this work.

**Not yet run on a real MFF core.** Tested on 30/11/2026 with Doppio 1.6.0b1, the module's real backend and database tables, and a stand-in for core with two web addresses on one machine.

## Configuration

One `coreApi.getModuleConfig()` call in `register(coreApi)` gives the database credentials (`backend/config/database.js`), which core's provisioner writes on Install. The module has no other server configuration: the manifest's `config` list is empty, and `MODULE_DOPPIO_LOAD_CMD` and `MODULE_DOPPIO_BIN` are no longer read. Everything else is set in the app. The module never reads a config file of its own.

The manifest has `"requires": ["science"]`, `"actsAsUsers": true` and `"identifiedRoutes": [{ "path": "/sessions/:id/proxy", "origin": "apps" }]`. `slurm` is no longer required.

## What core must provide

A separate web address for Doppio's pages: `coreApi.appsOrigin` and manifest `"origin": "apps"`, core 0.1.255 or later (see MFF-Core_module-core-api.md, "A second address for proxied applications"). Without it nothing can be started or opened, and the Doppio tab says so.

## The Doppio window

One Dashboard tab, "Doppio", with its own tabs "Doppio" and "Doppio setup" (the chosen one is saved per user, `doppio.view`). Doppio setup is not an entry in core's menu.

- **Doppio:** the state of your own Doppio, **Start Doppio** or **Stop Doppio**, and, once running, Doppio's interface in a frame, with **Reload Doppio** and **Open Doppio in a new tab**.
- **Doppio setup:** how Doppio is started, then page access. Anyone who can open the module sees whether starting is switched on. Only developers see the details and change them. Unsaved edits are kept per user (`doppio.settings.draft`).

In Doppio's job results, an HTML report that loads further files from the project may show without them. Reports made by real job programs have not been tried.

| Setting | Default | Meaning |
|---|---|---|
| Starting Doppio | Switched off | "Switched off", or on, on this server (see the internal notes) |
| Doppio folder | empty | Full path of the Doppio installation, the folder holding `app/doppio-web`. It is checked before use; for the requirements, see the internal notes |
| Stop an unused Doppio | after 12 hours | Never, or after 1, 4, 12, 24 or 72 hours without use. It is not stopped while a process Doppio started on this server is still running |

The settings are kept in table `doppio_settings`. Job settings saved by earlier versions are ignored.

## One Doppio per user

`doppio-web` runs on the MFF server. Only a user who has the developer role and also meets a further condition can start it, so today at most one person per installation can use it. For that condition, and the account it runs as, see the internal notes. It is never started by a backend running as root. Linux only.

- It is started with `--no-browser --host 127.0.0.1 --port 0` from a login shell, so Doppio and its jobs get the programs the account's login profile provides.
- Its files are in `<workspace>/doppio-server/`: `config/` (its own settings home), `project/` (the Doppio project it starts on), `runtime/`, and `doppio-web.log` (this run's output). On the first start the account's own Doppio settings are copied, apart from the project entries; the rest of the account's config home is linked in. After that the settings file is Doppio's own, so projects added in Doppio are still listed next time. The account's own Doppio settings are not changed. Doppio itself can open other projects from its interface.
- Updating or restarting MFF can end Doppio and the jobs it is running on the MFF server itself (under systemd's default KillMode it does). Jobs sent to a cluster queue are not affected. Keeping Doppio and such jobs running through a restart is not built.
- **Stop Doppio**, the unused-time limit, switching starting off, or losing the right to start it end the server. Jobs Doppio has already started run apart from it and carry on. Stopping while a real Doppio job runs has not been tried.

Doppio is not tied to MFF (Science) projects: there is one Doppio per user, with Doppio's own projects. Whether MFF projects should be used is not decided.

## Earlier SLURM sessions

Launching through SLURM, the job settings and the per-project session list are removed. The table `doppio_sessions` stays as the record behind existing Science project items. Sessions without a project are still moved into Science's "Project template" by the background job (first run 15 s after start, delay doubling up to 1 h), acting as each session's owner.

## Database

New table `doppio_servers` (one row for each start), added by Update's schema step.

## Routes

| Route | What it does |
|---|---|
| `GET /server` | `{ server, liveView: { available, reason }, startBlockedReason }`. `server` is the caller's newest (`id`, `state` `starting`/`running`/`stopped`/`failed`, `message`, `startedAt`, `endedAt`) or `null` |
| `POST /server/start` | Starts the caller's Doppio, or returns the one already up. `201 { server }`; `403` not allowed or switched off; `409` the Doppio folder is not usable; `400` no workspace |
| `POST /server/stop` | Stops the caller's Doppio |
| `POST /sessions/:id/proxy-ticket` | `:id` is the server's number. Owner only, server running. `{ ticket, expiresAt, url }`; `url` is on the separate address |
| `ALL /sessions/:id/proxy/*` | Doppio's interface and API, on the separate address only. Signed in by the module's ticket through core's identified route; `409` if Doppio is not running. Further rules: see the internal notes |
| `GET`/`PUT /settings` | `GET`: `{ settings, canEdit }`, plus `account` and `installProblem` for developers (others get only whether starting is on). `PUT { settings }` (developer) returns `{ settings }`; `400` for a value or folder that is not usable |
| `GET`/`PUT /page-access` | Unchanged |

`POST /server/start`, `POST /server/stop` and `POST /sessions/:id/proxy-ticket` are refused while viewing as another user. Routes removed: `GET /live-view`, `POST /sessions`, `GET /sessions`, `GET /sessions/:id`.

How the proxy and the sign-in to Doppio protect users: see the internal notes.

## Dates

Every date shown is day month year. Doppio's own interface is changed only in what the proxy sends to the browser (`backend/services/doppioDates.js`); the installed Doppio and project files are not edited. Checked against Doppio 1.6.0b1:
- the UI page gets a script, ahead of Doppio's own, that makes `Date`'s `toLocaleDateString`, `toLocaleString` and `toLocaleTimeString` answer day month year;
- `project-info` replies have `created` and `modified` reformatted from Pipeliner's year-first text (the file on disk keeps its format);
- Moorhen's backup names have their time reformatted by one replacement in Doppio's main script. In a Doppio version where that code differs, nothing is replaced and only the date part is day month year.

The proxy also rewrites dates in log text (`logs`, `get-package-logs`, `project-cleanup`) and in printed result text and table cells (`get-job-results`, `get-node-display`, `get-node-summary`): `2026-11-30` becomes `30/11/2026` (times unchanged) and `Mon Nov 30 16:29:26 2026` becomes `Mon 30 Nov 2026 16:29:26` (the first form of each pair is the original text, before the rewrite). Each replacement keeps the text's length, because the interface fetches new log lines by length. Dates inside paths and file names are left alone. Not changed: downloaded files (as on disk), generated file names with compact timestamps, and HTML reports made by job programs. The module's own dates use `frontend/formatDate.js`. Check these points again when Doppio is upgraded.

## What was tested, and what was not

Tested (30/11/2026): start of the real `doppio-web` (ready in 3 to 13 s), its interface loading in a frame on the second address and as a full page, API reads and one saved change, a reload of the page, stop, the unused-time limit, and the refusals above.

Not tested: a real MFF core, HTTPS and a second computer, two real users, running a Doppio job, stopping while a job runs, uploads and downloads, job reports, a production Doppio installation.

Moorhen does not start inside the frame (it needs a cross-origin isolated page) and writes errors to the browser console there.
