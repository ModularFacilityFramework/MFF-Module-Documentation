# TemControl module (`temcontrol`)

Module `temcontrol` v0.1.36 and later. It is a child of the cryoEM module: until core supports parent/child modules, its page is listed under cryoEM's entry in the left menu. (Before 03/12/2026 the page was part of cryoEM, v0.1.42 to v0.1.92.) TemControl is the Windows microscope-control program. This is step 1: the
connection from the TemControl page to **Nucleo** (the C++ service that relays to instruments). TemControl
itself is not connected yet, and its own look and controls come later.

Path: TemControl page ⇄ temcontrol backend ⇄ Nucleo ⇄ TemControl. The browser never talks to Nucleo.
Nucleo's API is described in Nucleo's own repository (`docs/instruments.md`).

## The page
Left menu → TemControl, under CryoEM. A viewer page, like Moorhen: no padding, Focus mode on.

- **Connection light.** Green: Nucleo answers and the instrument is online. Amber: Nucleo answers, the instrument
  is offline. Red: no connection to Nucleo, or Nucleo refuses. Grey: still checking, or not set up. A
  "SIMULATED" badge shows when the instrument is the simulator.
- **Send a command.** Pick a command from the list the instrument publishes (a text box when it has published
  none), give its arguments as a JSON object, press Send. The command's description and arguments are shown.
  Nothing is pre-chosen. Send is greyed, with the reason, without a connection or while the instrument is offline.
- **Replies and events.** A live table with time, entry number, type, command and details. "Show" opens the whole
  entry. Filter by type (state snapshots are hidden by default), search, and core's two-way column sorting. Newest
  first until a column is sorted. The page opens with recent history and keeps up to 500 entries plus the 20
  latest state snapshots. It says so if Nucleo started a new stream or if entries were lost.
- Per user, kept across leaving and reloading: the chosen command, the arguments typed for each command, the type
  filter, the search text, the sort order and the opened entries. Users' saved choices from the old cryoEM page do not carry over: the page starts from defaults once.
- The page does not belong to a project; the project tabs do not change it.

## Control: the local operator comes first
Remote control of an instrument is a **lease** from Nucleo. The operator at the instrument can take control back at
any time. Nucleo's lease API is in its `docs/instruments.md` §4.1.
- **Control panel.** It shows who has control: "You have control" (with the end time), "<name> has control",
  "**Local operator has control**", or "Nobody has remote control". Buttons: Take control, Release control.
- Commands that change the instrument need control. Commands the instrument publishes with `"control": false`
  (reads, such as the simulator's `get_state`) do not. Send is greyed, with the reason, when control is needed.
- Control is only taken by pressing Take control, never by opening the page.
- A lease lasts **120 s**. The page renews it every 30 s **while it is in use**: mouse, keyboard or touch within
  the last **10 minutes**. After that the page warns and stops renewing; using it again in time renews at once.
- **Leaving** the TemControl page releases it. Signing out of MFF releases it too (core's `onUserSignOut`, core
  v0.1.235; on an older core it runs out by itself).
- A **reload** keeps it: the page finds its own lease and carries on. A closed browser or lost connection cannot
  release it: it runs out within 120 s.
- When control is lost, the page says whether the local operator took it or it ended. Nucleo cancels the control
  commands still waiting in its queue when a lease ends.
- **Users are kept apart.** A lease's holder includes `on_behalf_of` = the MFF user name followed by ` (user <id>)`. The server makes it from the sign-in, looks
  the lease id up itself, and never sends `force`. Another user cannot renew, release or command with a lease.
- The same user in two tabs or browsers shares one lease: releasing or leaving in one ends it for both.
- With a Nucleo that has no leases, the panel says so and commands are sent as before.

## Who may use it
- Core's page access: the manifest of module `temcontrol` declares the page `temcontrol` ("TemControl"). With no grant it is for
  developers and administrators only. Grant it at Setup → Preferences → 🔐 Access. Grants made for cryoEM's page `temcontrol` do not carry over: an administrator grants the new module's page again.
- The server checks it on every TemControl route (`requirePage('temcontrol')`). Calls made by another module on
  a user's behalf, and background calls, are refused. A developer's "view as" is read-only (core).
- Anyone with the page can read, and can take control when it is free. Only one MFF user has control at a time.

## Safety rules of the relay
- Each press of Send sends one command once. Nothing is retried automatically.
- Nothing is queued for an offline instrument (`queue_if_offline: false`).
- If there is no clear answer, the page says that it is not known whether the command reached the instrument, and
  asks the user to check the list before sending again.
- The MFF user goes to Nucleo as `on_behalf_of`: the name made printable ASCII plus ` (user <id>)`, at most 128
  characters. The temcontrol backend logs each send, and each time control is taken or released (log lines start with `[temcontrol]`).
- If the lease cannot be read before a send, the command is not sent.
- Checking of commands and their arguments: see the internal notes.

## Setup (core's `App_backend/.env`, then restart the backend)
| Key | Meaning |
|---|---|
| `MODULE_TEMCONTROL_NUCLEO_URL` | Nucleo's address. No default: without it the page says "Not set up". Dev service address: see the internal notes |
| `MODULE_TEMCONTROL_NUCLEO_INSTRUMENT` | The instrument's name in Nucleo. Default `temcontrol-sim` (the simulator), so nothing reaches a real microscope unless this is set. The real one is `temcontrol` |

- Move the values from the old `MODULE_CRYOEM_NUCLEO_*` keys when installing the module (meanings and defaults are unchanged).
- Authentication to Nucleo is MUNGE: the backend runs `munge -n` for every request. The Unix user the MFF backend
  runs as must be in that instrument's `controllers` list in Nucleo (or be a Nucleo administrator).
- **Before the real microscope is connected:** see the internal notes.
- Needs `munge` on the MFF server and Node 20.3 or later. No tables.
- The dev service runs from the `nucleo` session.

## Module API (under `/api/temcontrol`, login and page `temcontrol` needed)
| Route | Answer |
|---|---|
| `GET /status` | Always 200 for an allowed user: `{ link, instrument, status, lease, leaseError?, message? }`. `link`: `ok`, `not_configured`, `munge_failed`, `unreachable`, `no_answer`, `refused`, `rejected`, `server_error`, `bad_answer`. `status` is Nucleo's instrument status (without its lease). `lease` is `{ local: { taken, by, since }, remote: null or { holder, granted, expires, mine } }`, or null |
| `GET /stream?after=&wait=` | Nucleo's stream answer plus `instrument` and `after`. Without `after`: the latest entries, at once. `wait` is at most 20 s |
| `POST /commands` `{ command, args? }` | 202 `{ command, request_id }`. Request ids start with `temcontrol-` (were `cryoem-`). Errors `{ error, code }`: 400, 404, 409 `instrument_offline`, 422 `unknown_command`, 409 `lease_required`, 409 `local_control`, 502 (`unreachable`, `refused` or Nucleo's code, `outcome_unknown`), 503 `not_configured` |
| `POST /lease` (no body) | Take control, or renew it if already held. `{ lease }`. 409 `local_control` or `lease_held` |
| `POST /lease/renew` | Renew. Never takes a new lease. `{ lease }`. 409 `local_control`, `lease_held` or `lease_ended` |
| `POST /lease/release` | Release the user's own lease. `{ released, lease }`; nothing to release is not an error |

The lease routes answer 404 `no_leases` with a Nucleo that has none.

Nucleo's 401 and 403 are never passed on to the browser (to the app, 401 means the user's sign-in expired); they
become 502.

## For whoever connects TemControl (from `nucleo`)
After a Nucleo restart, a command that was delivered but not yet acknowledged is delivered again with the same id.
The agent must ignore an id it has already received, so that nothing is executed twice.

## Later
The real TemControl screens will be generated from TemControl's Qt `.ui` files by Nucleo's converter (`ui-screens.md`), including live video.
