# What core actually gives a module (coreApi)

This is the exhaustive, current `coreApi` object a module receives — not a summary, the literal shape as it exists in code right now, on both the backend and the frontend. A module never imports core's own files directly; everything it can reach goes through this one object, handed to it once when its entry file registers itself.

## Backend — `App_backend/src/core/index.js`, passed to your `backendEntry`'s `register(coreApi)`

```js
{
    authenticateToken,                    // middleware - requires a valid access token
    authenticateTokenFromHeaderOrQuery,   // same, but also accepts ?token= (for <img>/<a> src, which can't send headers); on a module route, also list the route in the manifest's queryTokenRoutes, or core's access gate refuses a query-only token
    checkRole,                            // checkRole(['administrator', ...]) - middleware factory
    requirePage,                          // requirePage('run') - middleware factory, see "Per-page access" below
    pool,                                 // core's own MariaDB connection pool (see caveat below)
    listRoles,                            // () => Promise<string[]> - every role name that exists in this installation
    getUserRoles,                         // (req.user) => Promise<string[]> - the role names THIS user holds (see "The current user's roles")
    listUsers,                            // () => Promise<Array<{id, username, email, first_name, last_name, status, account_type, registration_pending, group_id, job_position, is_pi, roles: string[]}>>
    listGroups,                           // () => Promise<Array<{id, group_name, archived_at}>> - see "`listGroups()`"
    listJobPositions,                     // () => Promise<Array<{id, name}>> - core's job positions, see "`listJobPositions()`"
    getModulesForUser,                    // (user) => Promise<Array<{id, label, version}>> - the modules this user may use right now, see "`getModulesForUser(user)`"
    getGroupPis, listGroupPis,            // see "`getGroupPis(groupId)` / `listGroupPis()`"
    getUserWorkspacePath,                 // (user) => Promise<{active, path, reason}> - see below
    callModule,                           // (token, moduleId, method, path, opts) => Promise<{ok, status, data, error}> - see below
    callModuleAsUser,                     // (userId, targetModuleId, method, path, opts) => Promise<{ok, status, data, error, ...}> - background identity, see below
    getUserWorkspacePathForUserId,        // (userId) => Promise<{active, path, reason}> - background identity, see below
    registerUpgradeHandler,               // (path, handler, { page?, identify? }) - WebSocket upgrade, see "WebSocket: `registerUpgradeHandler`"
    registerIdentifiedRoute,              // (path, { identify, page? }) - the module's own sign-in for a proxied application, see "Module's own sign-in"
    registerAccessRestriction,            // (allows, { page }?) - limit this module, or one page, to the users your rule accepts, see "Limiting a module or page to named accounts"
    onUserSignOut,                        // (handler) - be told when a user's sign-in ends, see "When a user's sign-in ends: `onUserSignOut(handler)`"
    serviceTokens, findServiceUser,       // serviceTokens (true) and findServiceUser(req, { username } | { id }): another program's calls to a module's internal routes (core v0.1.238). See MFF-Core_service-tokens.md
                                          // findServiceUser(req, who, { moduleAccess: false }) (core v0.1.301): returns the account if it may sign in, even without a grant to the module; the module then decides what that person may see. Without the option nothing changes.
    registerProjectsProvider,             // (provider) => void - owner module only, see "Projects"
    projects: { available, access, get, list, status, hasWritableProject, mayCreate },  // every module - see "Projects"
    notify,                               // (userIdOrIds, { title, message, link, cc, extraTo }) - tell people something happened, see "Projects"
    hasPage, listPageUsers,               // the module's own declared pages: who may open them, see "Projects"
    getModuleConfig,                      // () => Record<string, string> - see below
    docs,                                 // { available, list, read } - read-only shared documentation, see "Documentation"
    dates,                                // day-month-year date formatting - see "Dates" (core v0.1.247)
    serverFolders: { route, list, check }, // pick a folder on the server, under /home - see "Server folders under /home" (core v0.1.244)
    toChartSlices, chartResponse,         // build the data a DrillDownPie loads - see "Charts: the shared drill-down pie"
    apiBasePath,                          // e.g. "/mff-api" - the prefix your own routes are mounted under
    appsOrigin,                           // "http(s)://host[:port]" or null - see "A second address for proxied applications" (core v0.1.255)
    config: {
        apiBasePath, appName, bannerTitle, superuserRole, nodeEnv
    }
}
```

### Current user (backend)

There is no `getCurrentUser()` — you don't need one. Once a request has passed through `authenticateToken` (yours or core's, same middleware), Express already has it: `req.user = { id, username, email, group_id, roles }` (`roles` is `string[]` — see "The current user's roles" below for its exact contract). That *is* the current user, for that request — no extra lookup needed for any of those four fields. `listRoles`/`listUsers` below are for a different question — "what exists system-wide" — not "who is making this request."

### Who may use your module

Core decides this, not you: an admin grants each module to roles, groups and/or users (Setup → Preferences → Modules → Access), and core hides the module from everyone else and answers `404` to its API before your router runs. You need no code for it and should not build a "no access" page — see `docs/MFF-Core_module-access.md`. `req.user` additionally carries `group_id` (the user's single group, or `null`).

### Per-page access: `requirePage(pageKey)`

```js
router.get('/run', coreApi.authenticateToken, coreApi.requirePage('run'), (req, res) => { ... });

// A route genuinely shared by two of your own pages: an array is "any of these" -
// a user granted either page can use it, not just one granted both.
router.get('/settings', coreApi.authenticateToken, coreApi.requirePage(['setup', 'run']), (req, res) => { ... });
```

For a page you declared in `module.manifest.json`'s `"pages"` (`docs/MFF-Core_module-manifest.md`), this is the same idea as `checkRole`, but for "can this user use this *specific page* of my module" rather than a role check — an admin grants/restricts it per page at Setup → Preferences → 🔐 Access, same user/group/role model as whole-module access. Already bound to your own module's id — you only ever pass a page key (or an array of them), never a moduleId, so you structurally cannot gate a page in a module that isn't yours. Answers `403`, not `404` (unlike the module-level gate, the caller already knows this route exists — they're already past it). A page with no grants at all is for developers and administrators only (plus the `SUPERUSER_ROLE`, if set), unless its manifest entry says `"openByDefault": true`, which opens it to everyone who already has module-level access (`docs/MFF-Core_module-access.md`).

**It does not authenticate on its own, like `checkRole`.** On your module's routes core's module gate has already required a login and set `req.user` for every request except those listed in your manifest's `publicRoutes`; keep mounting `coreApi.authenticateToken` before it anyway. On a public route there is no `req.user` unless you authenticate, so `requirePage` answers `403` to everyone. A call another module makes on the user's behalf (a declared `requires` call the gate accepted) passes `requirePage` without a page grant.

See `docs/MFF-Core_module-access.md` for the full contract, including the frontend half (`pages` on `GET /api/modules`).

### Limiting a module or page to named accounts: `registerAccessRestriction(allows, { page }?)`

Core's grants always let developers, administrators and `SUPERUSER_ROLE` in. A restriction is for a module, or one of its pages, that must be limited further, for example to named accounts. It lets in only users for whom `allows(user)` returns `true`, with **no role bypass**. It only narrows: the user still needs the normal grant (so an allowed account must also be granted the module, unless it is a developer or administrator).

Call it inside `register(coreApi)`; it is bound to your own module:

```js
coreApi.registerAccessRestriction((user) => allowed.includes(user.username));                  // the whole module
coreApi.registerAccessRestriction((user) => keyHolders.includes(user.username), { page: 'keys' });   // one page declared in the manifest
```

- `user` is a copy of `{ id, username, email, group_id, roles }`, plus `viewAs` / `backgroundBy` when set. `allows` may be async. It runs on every check, so keep it quick. It must not call core access checks for its own module (`hasPage`, `getModulesForUser`).
- Several calls must all pass.
- **Fails closed:** anything but `true`, a throw, no answer within 5 s, or no user means refused. A call core cannot understand (not a function, an option other than `page`, a page the manifest does not declare) closes the whole module and throws.
- A refused user does not get the module (or page) in `GET /api/modules`, so there is no sidebar entry, tab or route. The module API answers `404`, including `registerIdentifiedRoute` paths, signed module-to-module calls and background calls on that user's behalf; WebSocket upgrades are refused. `getModulesForUser`, `hasPage`, `listPageUsers`, project module access and `requirePage` (`403`, also on delegated calls) follow it. The signed-out module list leaves out every restricted module and page.
- Under "view as", the viewed identity **and** the developer's own identity must both pass, so viewing as an allowed account opens nothing.
- For what this does not cover, see the internal notes. Your frontend code is still part of the one build: the restriction hides the UI, not the code.
- On a core older than v0.1.234 the function does not exist: check `typeof coreApi.registerAccessRestriction === 'function'` and keep your own server-side check.
- **What it does not protect against:** whoever runs the deployment. Setup → Preferences → Modules and Access still list every installed module to developers and administrators, so they can update or remove it.

### When a user's sign-in ends: `onUserSignOut(handler)`

Core v0.1.235. For a module that keeps something of its own alive for a signed-in user (its own session cookie, an open tunnel) and must end it too. Backend only; call it inside `register(coreApi)`. The browser needs nothing.

```js
if (coreApi.onUserSignOut) coreApi.onUserSignOut(async ({ userId, reason }) => {
    await endMySessionsFor(userId);
});
```

`userId` is a number: the account whose sign-in ended. Ending a "view as" fires nothing. `reason` is one of:

| `reason` | When |
|---|---|
| `logout` | The user signed out. Works when the access token has already expired (core takes the user from the stored refresh token). |
| `expired` | The browser asked to renew a sign-in that had run out. |
| `deactivated` | The account was deactivated or made no-login, tester logins were closed, or a renewal was refused because the account may no longer sign in. |
| `password_changed` | The password was reset, or tester passwords were regenerated. |
| `deleted` | The account was deleted. |

- Core never waits for the handler. A handler that throws is logged, and one still running after 10 s is logged; neither delays or fails the request.
- The same user may still be signed in on another device, and an event can arrive more than once, so the handler must be safe to repeat.
- Not every end of a sign-in is reported. Keep your own time limit on your sessions.
- Core has no "sign out everywhere" button and no change-password screen for a signed-in user, so there is no event for those.

### `listRoles()`

```js
const roles = await coreApi.listRoles(); // ['administrator', 'developer', 'facility_manager', 'facility_staff', 'facility_superuser', 'facility_user']
```
Reads `setup_roles` directly — the same table `checkRole` itself is ultimately backed by. This is the full, authoritative list, not derived from traffic or guessed.

### `listUsers()`

```js
const users = await coreApi.listUsers();
// [{ id, username, email, first_name, last_name, status, account_type, registration_pending, group_id, job_position, is_pi, roles: ['administrator'] }, ...]
```
`account_type` is `standard` or `no_login` (a no-login account is a contact/record that never logs in, but is still listed and can be a group member or PI); `registration_pending` is 1 for a self-registration an admin has not approved or rejected yet.
Sorted by first name, then last name, then username (case-insensitive); it used to be sorted by id (v0.1.199). `job_position` is the job position's name, or null. `is_pi` is a boolean: true when the job position is named "PI". Core has no separate `is_pi` column; the job position named "PI" is the marker.

**UI rule for modules:** the rule applies to every list of people a module shows (tables, pickers, exports), not only drop-downs: sort by first name, then last name, case-insensitive, and label a user "First Last (username)" wherever a username is shown (core's own lists do). A PI or supervisor picker lists only users with `is_pi`. A group PI that is already linked stays displayed even if their position is not PI.

**What counts as a real person.** Core v0.1.213:
- There is no deleted marker: deleting a user is a hard `DELETE`, so a user in the list exists.
- A row with `registration_pending = 1` (a self-registration nobody has approved) is skipped.
- A pending registration that matches a no-login record is returned with placeholder values (`~reg-...`) for the username and/or email, always with `registration_pending = 1`, so the rule above covers it (core v0.1.222; no function changed). When it is merged, the no-login record keeps its id, so ids that modules have stored stay valid.
- `status = 'inactive'` means disabled by an admin. This applies to no-login contacts too, which are created active by default.
- `account_type` `standard` can log in; `no_login` is a contact that never logs in.
- A user has one group (`group_id`) and one job position (`job_position_id`), each nullable. The PIs of other groups are in `setup_group_pis` (see `getGroupPis(groupId)` / `listGroupPis()`).

Deliberately simple — full list, no pagination or search, and a fixed sort (that complexity lives only in `GET /users`, the admin UI's own endpoint, and isn't duplicated here). If a real need for paginated backend-side access ever comes up, this is the function to extend, not a new one to add.

### `listGroups()`

```js
const groups = await coreApi.listGroups();
// [{ id: number, group_name: string, archived_at: Date | null }, ...]
```
Every group in `setup_groups`, archived ones included and marked (`archived_at` non-null = archived, null = active), ordered by `group_name` then `id`. Read-only. `id` is a plain number. Use it instead of raw SQL on `setup_groups`. Example: map a group id from `listUsers()` (`group_id`) to the group's current name.

Available from core v0.1.197. A module that must also run on an older core can feature-detect with `typeof coreApi.listGroups === 'function'`.

### `listJobPositions()`

```js
const positions = await coreApi.listJobPositions();
// [{ id, name }, ...]
```
Core's job positions, read-only. Available from core v0.1.213.

### `getModulesForUser(user)`

```js
const modules = await coreApi.getModulesForUser(req.user);
// [{ id, label, version }, ...]
```
The modules that user may use right now, with module access applied (`docs/MFF-Core_module-access.md`). Available from core v0.1.211.

### `getGroupPis(groupId)` / `listGroupPis()`

```js
const pis = await coreApi.getGroupPis(groupId);
// [{ user_id, is_primary, username, first_name, last_name, name, email }, ...]  - primary first, then by first and last name
const byGroup = await coreApi.listGroupPis();
// { [groupId]: [ ...same shape... ] }
```
A group can have several PIs, exactly one primary. See `docs/MFF-Core_db-schema.md` (`setup_group_pis`).

### `getUserWorkspacePath(user)`

```js
const workspace = await coreApi.getUserWorkspacePath(req.user);
// workspace = { active: boolean, path: string | null, reason: string | null }
```

Provisions (if needed) and returns one absolute, on-disk directory belonging to `user` — the calling module's own responsibility for what goes inside it (its own subfolders, file formats, retention). Core never looks inside this directory and never assumes anything about its contents — "core must stay generic" applies here exactly as everywhere else. The directory is created (`mkdir -p`, idempotent) on first request for that user, keyed by their numeric `id` (stable — never username, which can change).

`user` must be the calling request's own `req.user` (as populated by `authenticateToken`/`authenticateTokenFromHeaderOrQuery`) — core has no notion of "the current user" outside of a request context, the same reason `callModule` requires its caller to pass its own token explicitly rather than inferring one.

Behavior worth knowing:
- **Never throws.** Feature not configured, this user not permitted, or a real filesystem error (permission denied, missing mount, disk full) all come back as `{ active: false, path: null, reason: '...' }` instead of an exception — always safe to call with no `try/catch` of your own.
- **`active: false` is the only thing your own logic needs to branch on.** `reason` exists for logging/debugging on your side, not for different handling per value — treat every `active: false` the same way (a clean error to your own caller, e.g. a 503).
- `reason` values: `'not_configured'` (this deployment's `.env` has no `WORKSPACE_BASE_DIR` set — a sysadmin-level setting, not something an admin UI toggles), `'forbidden'` (this specific user's workspace storage access is off, or the user doesn't exist, or a filesystem error occurred).
- **Access is per-individual-user, not role-based.** An administrator ticks a checkbox for each user directly in Users & Groups management (`setup_users.workspace_storage_enabled`) — the same table/UI that already manages a user's status. There is no group/role gate and no separate admin screen for this feature.
- The base directory itself (`WORKSPACE_BASE_DIR`) is deliberately **not** exposed anywhere in `coreApi` — only the already-resolved, already-created per-user path is. A module never learns the shared base path, only its own caller's slice of it.

### `callModule(token, moduleId, method, path, opts)` — the "reach another module" primitive

```js
const result = await coreApi.callModule(
    req.headers.authorization,      // the CALLING user's own token - never a service/admin identity
    'slurm',                        // moduleId, exactly as it appears in getModules() / the module's own manifest "id"
    'GET',
    '/external/resource-profile',   // relative to that module's own mountPath
    { params: { gpuCount: 2 } }     // optional: { params, body, timeoutMs }
);
// result = { ok: boolean, status: number, data: any, error: string | null }
```

This is what "Modules never import directly from each other — all cross-module communication goes through core" actually means in code. Core resolves `moduleId`'s real `mountPath` from its own registry and makes a real HTTP request to it — the same request any other authenticated client would make — over a loopback connection. It **never** hardcodes which modules exist or what their APIs look like; there is no `coreApi.slurm`, `coreApi.abcfold`, or any other module-named function anywhere in core, on principle (see `CLAUDE.md`'s "MFF architecture rules" — core must stay generic, domain-specific code is a module's job, not core's).

Behavior worth knowing:
- **The 5th argument takes only `{ params, body, timeoutMs }`.** Data goes INSIDE `body`, as an object or list (core turns it into JSON; do not stringify it yourself): `callModule(token, 'slurm', 'POST', '/external/jobs', { body: { workDir, jobName } })`.
- **From v0.1.249** a `POST`, `PUT` or `PATCH` with any other key and no `body` is not sent: `{ ok: false, status: 0, error }`, where `error` names the keys and says to use `body`. Other unknown keys are ignored with a log warning. `callModuleAsUser` behaves the same. Earlier core silently sent no body.
- **Never throws.** Module-not-installed, network errors, timeouts (default 15s, override via `timeoutMs`), and non-2xx responses all come back as `{ ok: false, ... }` instead of an exception — always safe to call with no `try/catch` of your own.
- **Target not installed or not active** (core v0.1.316): `{ ok: false, status: 0, data: null, error, notInstalled: true }`. No log warning for a target listed in `optionalCalls`.
- **Response body is content-type aware, not forced to text.** `application/json` is parsed for you (`data` is the parsed object), `text/*` comes back as a string, anything else (a raw file download, for example) comes back as a plain `Buffer` — untouched, not corrupted by an unconditional `.text()`.
- **Non-2xx answers keep their body.** `{ ok: false, status, data, error }`: `data` is the target's body, read the same way as on success (JSON parsed), and `error` is `data.message`, else `data.error`, else `HTTP <status>`. So the target's `message` arrives in `error` with its line breaks, and any other field (for example `reason`) is read from `data`. An unreadable JSON body gives `data: null`; a `text/*` body gives the string in `data` and `error: 'HTTP <status>'`. `status: 0` with `data: null` means no answer (not installed, timeout, network) or nothing sent. Since v0.1.69; `callModuleAsUser` the same since v0.1.193, except that a refusal by core itself is `{ ok: false, status: 0, data: null, error, refused: true, reason }`.
- **`token` is yours to extract and pass through** — typically just `req.headers.authorization` from the request your own route handler is already inside. The target module's own `authenticateToken`/`checkRole` and any per-user ownership logic apply exactly as if that user had called it directly — `callModule` grants no elevated *role*. What it can bypass is the target's module and page grants, and only for a declared dependency, or a module listed in `optionalCalls` (see "Calling a module you depend on" below).
- **`coreApi.callModule` is bound to the calling module** — core knows which module is calling.
- **Calling a module you depend on:** if the caller lists the target module's `id` in its manifest `"requires"` (`docs/MFF-Core_module-manifest.md`), core signs the loopback request: an HMAC bound to the caller, the target, the user's bearer token (by hash), valid for 60 seconds. The target's access gate accepts such a request for a user who may use the **caller**, even if that user has no grant on the target. The target's `requirePage` is skipped for that call (`req.delegatedFrom` = the caller's module id). `authenticateToken`, `checkRole` and any ownership logic still apply. The user still cannot open the target module directly (they get `404`).
- **Optional targets (`optionalCalls`, core v0.1.316):** a target listed in the caller's manifest `"optionalCalls"` gets the same signed delegation as one in `requires`, without having to be installed. `req.delegatedFrom` is set the same way; the target's `requirePage` stands aside, and `checkRole`, ownership logic and `registerAccessRestriction` still apply. An entry with a `page` is delegated only for users who hold that page of the **calling** module; without it, for every user of the calling module. The target's own requirements serve the same user down the chain, under the same page condition.
- **Delegation is per module, not per route:** the calling module guards its own routes with `requirePage`, and a target should limit what it accepts by `req.delegatedFrom`.
- **A module that calls another module listed in neither `requires` nor `optionalCalls`** gets plain user-level access (the user's own grants decide), and a warning in the backend log. Every module the module calls must therefore be in one of the two lists.
- **Chains are delegated, one-way:** the gate accepts a delegated call when the user may use the calling module directly, **or** through a module that (transitively) lists the caller in `requires`. Example: a user of `alphapulldown` alone is served by `abcfold`, and through `abcfold` by `slurm`, because `alphapulldown` requires `abcfold` and `abcfold` requires `slurm`. It is one-way: a user of `abcfold` alone is not served for `alphapulldown`. Every module must list every module it calls, in `requires` or `optionalCalls`.
- **A named, convenient wrapper around a specific module's API (e.g. `slurm.getResourceProfile()`) is not something core provides** — that naming and interpretation of that module's specific status codes/error messages belongs to whichever module wants to call it, built in that module's own repo on top of this primitive. See `docs/MFF-Core_module-core-api.md`'s companion handoff spec (given separately) for a worked example.

### Background identity: `callModuleAsUser` and `getUserWorkspacePathForUserId`

`callModule` and `getUserWorkspacePath` need a live request: they take the caller's own token or `req.user`. A module that works with no request in flight (typically a timer inside the module, for example `abcfold` advancing a user's queue) uses these two instead. Core has no scheduler of its own; the timer is the module's.

A module must declare `"actsAsUsers": true` in its manifest first (`docs/MFF-Core_module-manifest.md`).

```js
const result = await coreApi.callModuleAsUser(
    userId,                        // the user the call acts as
    'slurm',                       // target module id; must be in this module's manifest "requires" or "optionalCalls"
    'GET',
    '/external/resource-profile',  // relative to the target's mountPath
    { params: { gpuCount: 2 }, timeoutMs: 15000 }   // optional
);
// result = { ok, status, data, error }
// or, when core refuses:
// { ok: false, status: 0, data: null, error, refused: true, reason }

const ws = await coreApi.getUserWorkspacePathForUserId(userId);
// ws = { active, path, reason }
```

- **`opts`** is the same as for `callModule` and nothing else: `params` (an object, sent as the query string), `body` (an object or list, which core turns into JSON; do not stringify it yourself) and `timeoutMs` (default 15000).
- **Never throws.** Same convention as `callModule`.
- **`reason` on a refusal** (`refused: true`) is one of:
  - `not_declared`: the calling module's manifest lacks `actsAsUsers`.
  - `not_required`: the target is in neither `"requires"` nor `"optionalCalls"` of the calling module's manifest.
  - `user_unavailable`: the user is missing, inactive, a no-login account, or pending registration.
  - `no_access`: the user may not use the calling module. This is the same rule as live delegation (see "Calling a module you depend on"), including through a module that requires it. Also given when the user lacks the page named by the target's `optionalCalls` entry (core v0.1.316).
- **`getUserWorkspacePathForUserId`** follows the same user rules. It answers `{ active: false, path: null, reason: 'forbidden' }` when refused; other reasons are those of `getUserWorkspacePath`.
- **Mechanism.** Core mints an access token for the user, valid 60 seconds, with a claim `bg: { by, target }`, and uses it only on a loopback call to the target module. The token is valid only on that module's mount path (anywhere else, for example a core route, answers `401`). The calling module never sees the token. The target sees the user as `req.user`, with `req.user.backgroundBy` set to the calling module's id. The delegation header is the same as for `callModule`, so the user needs no grant on the target. The target's `authenticateToken`, `checkRole` and ownership logic still apply to that user.
- **Audit.** Every call, allowed or refused, writes a log line (`audit: module_background`) and a row in `core_module_background_audit` (`docs/MFF-Core_db-schema.md`).

### How a module sees a delegated or background call

- `req.delegatedFrom` is set on a delegated call, that is a valid signed delegation header. The caller must list the target in its manifest `"requires"` or `"optionalCalls"`.
- `req.user.backgroundBy` is set on a background call (`callModuleAsUser`): a 60 s token, valid only on the target module's mount path, never combined with a developer's "view as".

### Module's own sign-in: `registerIdentifiedRoute`
For an application a module shows through its proxy: it loads its own files and calls its own API, any method, without core's access token.
```js
if (coreApi.registerIdentifiedRoute) coreApi.registerIdentifiedRoute('/sessions/:id/proxy', {
    identify: async (req, { params }) => userId,   // number, digit string, { userId }, or null
    page: 'run'                                    // optional
});
```
The path must also be in the manifest's `identifiedRoutes`. On it, every method, `identify` is the only sign-in: core ignores `Authorization` and leaves the query and cookies as sent. On every request core, in this order: refuses an unsafe path (`400`, see "Unsafe paths" below); refuses a cross-site request (`403`, before `identify`, so a one-time ticket is not used up); calls `identify` (`null` or a throw `401`, no answer in 10 s `503`); loads the user and refuses an account that can no longer sign in, i.e. deactivated, no-login or pending (`401`, database error `503`); runs the module access check (`404`) and, with `page`, the page check (`403`). `req.user` has `identifiedBy: <module id>`. `identify` may set its own property on `req` for the route handler (for example to set a cookie on the first, ticket-signed request). `callModule` cannot call these paths.

**Unsafe paths** (core v0.1.253): an unsafe path is one with a `.` or `..` segment (encoded or not, with or without `;parameters`, or with a NUL), or with a raw `#`. Identified routes, service-token routes and WebSocket upgrades answer `400`. A `publicRoutes` or `queryTokenRoutes` entry does not match it, so it needs core's token in the `Authorization` header (`401` without). A module that forwards or opens a path taken from the request must check it itself. For what core's check does not cover, see the internal notes.

**Cross-site check** (for the apps port, see below)**:** with `Sec-Fetch-Site`, it must be `same-origin` (`none` for GET/HEAD/OPTIONS only), or the `Origin` must be the app's own. Without it, an `Origin` must be the app's own, and any method other than GET/HEAD/OPTIONS must send one. The app's own = the request's `Host`, `FRONTEND_URL` or a `CORS_ORIGINS` entry (`X-Forwarded-Host` is not read). GETs on these paths must not change anything. Core sets `Referrer-Policy: same-origin` on these responses so the application's own form posts send a real `Origin`; do not pass on a proxied `Referrer-Policy: no-referrer`.

**The module's part:** HttpOnly, SameSite, short-lived cookie (to end it when the user's sign-in ends, see "When a user's sign-in ends"; keep your own time limit too) whose Path reaches every route that needs it, including a WebSocket path; check that the ticket/cookie belongs to the resource in `params`; never create a ticket or cookie while `req.user.viewAs` is set (it would bypass read-only "view as"); do not mount `coreApi.authenticateToken` on these routes (header only); core's global `express.json` has already read JSON bodies, so a proxy must send `req.body` on (not on the apps port, see below); `identify` runs on every asset request, so keep it fast. Core's request log shows `?token=` and `?ticket=` as `[redacted]`. Sources: `App_backend/src/core/services/moduleIdentify.js`, `crossSite.js`, `tests/moduleIdentify.test.js`.

### A second address for proxied applications: `coreApi.appsOrigin` (core v0.1.255)
An optional second address (the "apps origin"), with its own backend port (the "apps port"), for applications a module shows through its proxy. An administrator sets it up: `APPS_ORIGIN` and `APPS_BACKEND_PORT` in `MFF-Core_configuration.md`, and "A second address for proxied applications" in `MFF-Core_dev-setup.md`.

`coreApi.appsOrigin` is `"http(s)://host[:port]"` or `null`. On an older core it is `undefined`, so a module keeps a feature that needs it off unless the value is a string.

**Flagged paths:** an `identifiedRoutes` entry may carry `"origin": "apps"` (optional). Any other value drops the entry; the registration then throws and the module is not loaded.

**On MFF's own port** a flagged path answers `404`, for HTTP and WebSocket, in any letter case. `publicRoutes`, `queryTokenRoutes`, service routes and core's token do not change that.

**On the apps port:**
- only flagged paths exist;
- `identify` is the only sign-in, and the normal module and page access checks apply;
- request bodies are **not** parsed (`req.body` is `undefined`);
- there are no CORS headers and no `X-Frame-Options`; core adds `Content-Security-Policy: frame-ancestors <app origins> 'self'` beside the module's own policy;
- for the cross-site check, only the apps origin counts as own. A `GET` that the browser marks as a same-site navigation of a window or iframe is also let in, so such a `GET` must never change anything.

**WebSocket:** use `registerUpgradeHandler` with `{ identify }` on a flagged path. The handler's path takes no `:id`.

**Pages on the apps origin:** a module must not rely on this address to keep its pages apart from other pages on it. It should send pages it does not trust (job output, reports, uploads) with `Content-Security-Policy: sandbox`, without `allow-same-origin`. The header does not cover HTML that a page puts into a frame it builds (an `iframe srcdoc` or a `blob:` URL takes the page's origin). Such a frame needs its own `sandbox` attribute without `allow-same-origin`, and untrusted HTML must never be inserted into the page itself (core v0.1.257, documentation only; behaviour unchanged). For the limits of this address's separation, see the internal notes.

### WebSocket: `registerUpgradeHandler`

```js
coreApi.registerUpgradeHandler('/stream', (req, socket, head) => {
    // hand the socket to your own `ws` server
}, { page: 'run' });   // { page } is optional
```
`coreApi.registerUpgradeHandler(path, handler, { page?, identify? })` lets a module accept WebSocket connections. The handler is `(req, socket, head)`. `path` is relative to the module's `mountPath`: the handler serves that exact path and any sub-path below it.

**Manifest flag:** the module must declare `"websocket": true` (`docs/MFF-Core_module-manifest.md`). Without it, `registerUpgradeHandler` throws and the module is skipped.

**Client URL:** `wss://<host><apiBasePath><mountPath><path>?token=<access token>`.

**What core checks before the handler runs:**
- An unsafe path answers `400` (core v0.1.253, see "Unsafe paths" above).
- The URL must be under a module mount path that has a registered handler; otherwise `404` and the socket is closed. A module with no handler is always refused.
- A login is required: `Authorization: Bearer` or `?token=`. The token is removed from `req.url` and `req.query` before the module sees it.
- The module access check (`404` if the user has no access, the same as the HTTP gate), and the page check if `{ page }` is given (the same as `requirePage`).
- A developer's "view as" identity is refused (`403`).
- A request that is not a WebSocket upgrade answers `400`.

**What the handler gets:** `req.user`, `req.query`, `req.moduleId` and `req.upgradePath`. The `socket` is the raw `net.Socket`. Core adds no `ws` dependency: the module brings its own `ws`.

**`identify` (optional):** `identify: async (req) => userId | { userId } | null`, for a WebSocket client that cannot send the app access token (for example a third-party client that owns the `token` URL parameter). The module proves who is connecting with its own credential (an HttpOnly cookie, a one-time ticket). Then core leaves `req.url` untouched (no token stripping, and the app JWT is not read), loads that user's real identity from the database, and still runs the module access check, and the `page` check, at every connect, so a revoked user is refused at reconnect. `null`, a throw, an unknown user or an account that cannot sign in answers `401`. The module must return only ids for credentials it minted and can verify (the same trust model as manifest `publicRoutes`). From core v0.1.233 a handler with `identify` also gets the cross-site check: an upgrade whose `Origin` is not the app's own is refused (`403`) before `identify` runs (no `Origin`, i.e. not a browser, is let in), and an account that can no longer sign in is refused (`401`). Browsers send no `Sec-Fetch-Site` on a WebSocket, also over HTTPS, and Apache without `ProxyPreserveHost` sends the backend's own `Host`, so the address people use must be in `FRONTEND_URL` or `CORS_ORIGINS` (the installer sets both). Handlers signed in with core's token are unchanged.

**Access token lifetime:** the app access token lives `JWT_ACCESS_EXPIRES_IN` (default 15 m) and is refreshed by the app's axios client, not by a tab opened with `window.open`.

The production web server must pass upgrades through: see "WebSockets through the web server" in `docs/MFF-Core_dev-setup.md`. Sources: `App_backend/src/core/services/moduleUpgrade.js`, `tests/moduleUpgrade.test.js`.

### `getModuleConfig()` — your own non-database config, from core's one `.env`

```js
const cfg = coreApi.getModuleConfig();
// e.g. for module id "pandda2inspect", reads MODULE_PANDDA2INSPECT_* from
// App_backend/.env and hands back { APP_URL: '...', APP_DIR: '...', ... }
// with the MODULE_PANDDA2INSPECT_ prefix already stripped
```

This is how a module gets any config value it needs, database credentials included — see `docs/MFF-Core_env-policy.md` for the full policy (the one-`.env` rule, what a module/admin must each do, why). Short version: an admin adds a value directly to `App_backend/.env`, namespaced `MODULE_<ID>_<KEY>` (module id upper-cased, e.g. `MODULE_PANDDA2INSPECT_APP_URL=https://...`), and restarts core's own backend — the same restart an Install/Update already tells the admin to run, not a separate step.

Behavior worth knowing:
- **Takes no arguments.** `moduleLoader.js` binds this to your own module's `id` (from its `module.manifest.json`, validated against your folder name before your `register()` ever runs) before handing you `coreApi` — you cannot pass a different module's id and read its values; there is no argument to do that with.
- **Only your own namespace, never raw `process.env`.** You get back exactly the `MODULE_<YOUR_ID>_*` keys that exist, prefix stripped, as a plain object — never core's own secrets (JWT keys, `DB_PASSWORD`, another module's values), matching the same "deliberately curated subset" principle every other `coreApi` entry follows.
- **Returns `{}` if nothing is set**, never `null`/`undefined`/an exception — check for the specific keys you need (`cfg.APP_URL === undefined` means unset), same "never throws" convention as `callModule`/`getUserWorkspacePath`.
- **Read at the moment you call it, not cached at module load** — but since it reads `process.env`, which is only populated once at process startup (`dotenv.config()`), a value added to `App_backend/.env` still needs a backend restart before a call to `getModuleConfig()` sees it. This removes the "wrong file" class of error, not the "needs a restart" one.

### Nucleo jobs: `coreApi.nucleo` (backend, core v0.1.242; changed in v0.1.245; quick requests added in v0.1.246; training records added in v0.1.261; `result` added in v0.1.269)
A module asks Nucleo (the facility's job service, 0.10.0 or later) to run a job, reads its state and cancels it. Only core knows Nucleo's address and token. Feature test: `typeof coreApi.nucleo?.submit === 'function'`.
- Manifest (required): `"nucleoTasks": [{ "app": "guidamx", "task": "rawscan" }]`. Any other app/task is refused. App and task are letters, digits, `_ - .`.
- `await nucleo.submit({ app, task, params, key?, title?, requestedBy })` → `{ ok: true, job, alreadyRunning }`. `params`: an object, at most 256 KB. `key`: free text, 1–128 characters, no space at either end; there is at most one unfinished job per module and key, so asking again returns that job with `alreadyRunning: true`, and after it has finished the same key makes a new job. `title` is cut to 200 characters (default "<module> <task>"). `requestedBy` (required since v0.1.245): `req.user` or a user id. Without it: `invalid_params`.
- Who the job runs as: see the internal notes. The user must be an active account that can sign in, and the name must be one Nucleo accepts for this deployment, otherwise `refused` (show `error`). Core sends the username exactly as stored; a name with a space or a non-ASCII character is refused. Background work needs a real user too. A key is still one unfinished job per module across users: another user asking gets that job (`requestedBy` is who started it). If a submit's answer was lost and Nucleo shows no job for it, the same user's next request replaces it at once; another user gets the unconfirmed job for up to 2 minutes. If an unfinished job cannot be checked because its submitter is no longer accepted, no second job is started for its key (`refused`, naming the submitter).
- `status(jobId or [jobIds])` → `{ ok, jobs, notFound }`, jobs in the order asked, at most 500.
- `latest(key or [keys])` → `{ ok, jobs: { <key>: latest job or null } }`, at most 500 keys.
- `list({ key?, task?, activeOnly?, limit? })` → `{ ok, jobs }`, newest first, limit 1–500 (default 100).
- `cancel(jobId, { requestedBy? })` → `{ ok: true, job, alreadyFinished }`. A running job takes a moment to show as cancelled. To cancel by key: `latest(key)`, then `cancel`. Nucleo is asked in the submitter's name, whoever cancels; `requestedBy` only goes to core's log. The module decides who may cancel.
- `result(jobId)` (core v0.1.269) → `{ ok: true, jobId, state, finished, results }` or `{ ok: false, reason, error }`, with the same reasons as the other calls (`not_configured`, `unreachable`, `refused`, `not_found`, `invalid_params`, `error`). Feature test: `typeof coreApi.nucleo.result === 'function'`. No manifest flag.
  - `results` is the `results` object of the job's `outputs.json` (what a Nucleo task sets with `setResult`). Core reads it through Nucleo's job files route, in the name that submitted the job, like `status()`.
  - `results` is `null` while the job is unfinished (core brings the job up to date first and does not read the file), when the job has no `outputs.json`, or when the file has no `results` object. A failed or cancelled job is read too.
  - Only the module's own jobs: another module's job, or a missing one, is `not_found`. The file limit is 8 MiB; a larger file gives reason `error`.
  - Server setup: Nucleo's clients file must let core's client read job files; otherwise the reason is `refused`.
  - Not tried against a real Nucleo.
- `configured()` → true or false (not async).
- A job: `{ jobId, app, task, key, params, title, state, finished, nucleoState, createdAt, startedAt, finishedAt, error, progress, requestedBy, nucleo: { project, job } }`. `jobId` is core's own number. `state`: `queued` | `running` | `done` | `failed` | `cancelled`. In this API, times are ISO 8601 UTC. `progress` is Nucleo's `{ fraction, message, time }` or null. Result files are not returned. `requestedBy` is the user's id (a number), (null only for a job made before v0.1.245). It is not a user object: look names up with `listUsers()`.
- Nothing throws. Failure: `{ ok: false, reason, error }`, reason `not_configured` | `unreachable` | `refused` | `not_found` | `invalid_params` | `error`. When asking Nucleo fails, `status`, `latest` and `list` also return the last known `jobs` (for `latest`, still by key), with `stale: true` on each unfinished job that could not be asked about, not on the reply itself. If the call itself is refused or core fails internally, the reply has no `jobs`. When a submit's answer is lost the failure has a `jobId`: the job may exist, `status` finds out, and submitting the same key again is safe. Each job is asked about in its submitter's name. A refusal for one user's jobs leaves the others up to date: the reply is `ok: false`, and only the jobs that could not be asked about have `stale: true` (not necessarily every unfinished one).
- A module sees and cancels only its own jobs. Core does not decide which user may start or cancel: the module's route checks that first (e.g. `coreApi.requirePage`). Backend only. There is no push: ask `status` or `latest` while a job is unfinished.
- Quick requests (needs Nucleo 0.15.0 or later), for reading something live. Manifest: `"nucleoQuick": [{ "app": "crystaleye", "request": "formats.list" }]`. Only listed pairs; `"nucleoTasks"` does not cover them.
  - `await nucleo.quick({ app, request, args?, project?, requestedBy })` → `{ ok: true, result }` (`result` = the JSON object the request printed) or `{ ok: false, reason, error }`; never throws; same reasons as the job calls (a failing tools program is `error`, with its text in `error`).
  - `args`: an object, at most 64 KB. `result`: at most 4 MB. Nucleo stops a request after 30 s; core gives up after 35 s. No cache, no retry, nothing stored, no project or job folder.
  - `requestedBy` is required, same user rules as `submit`. The module's route checks the page permission (`requirePage`) first. Quick requests are mainly for reading. A module may also use one for a request that writes, from its own route and only after its own page or role check: core cannot tell whether a request writes.
  - The request must also be allowed on Nucleo's side (server setup, not for users or module admins).
  - `project` (optional, core v0.1.270): a Nucleo project name, as in a job's `nucleo.project`: letters, digits, `_`, `-` and `.`, up to 128 characters, the first a letter, digit or `_`. Core sends it as `POST …/quick/<request>?project=<project>`, in the name of `requestedBy`, which must therefore be the person who submitted that job (Nucleo's projects are each user's own). Anything else gives reason `invalid_params`, and nothing is sent. Without `project` nothing changes. Feature test: `coreApi.nucleo.quickProject === true`; an older core ignores `project`. Used by Nucleo 0.19.0 quick requests that read one job's project (`atlases.list`).
- Training records: `coreApi.nucleo.training` (core v0.1.261). For reading Nucleo's training records, correcting them and reviewing them. MFF creates no records. It needs Nucleo 0.16.0, which is installed for development but not deployed on the facility server. Core's calls passed 40 of 40 checks against it in local mode, in an isolated core through a test module (fixture); core's calls also pass against a real 0.17.0 in local mode. They have not been tried against the facility's Nucleo service, the real `ai` module or a browser. Feature test: `typeof coreApi.nucleo?.training?.request === 'function'`.
  - Manifest (required): `"nucleoTraining": { "read": true, "review": true }`. Without it, calls are refused. Every call needs `read`; `PATCH` and validation also need `review`.
  - `await nucleo.training.request({ method, path, query, body, requestedBy })` → `{ ok: true, status, data }` or `{ ok: false, reason, error, status?, code? }`; never throws.
  - Only these calls are allowed, with `path` under `/api/v1/training`; anything else is refused:

    | Call | What it takes |
    |---|---|
    | `GET /cases` | |
    | `GET /records` | query: `case`, `key`, `status`, `app`, `instrument`, `marked_by`, `complete`, `linked_to`, `rel`, `since`, `until`, `after`, `limit`, `full`, `subject.<name>` |
    | `GET /records/<id>` | |
    | `GET /records/<id>/events` | query: `after`, `limit` |
    | `GET /records/<id>/history` | |
    | `GET /records/<id>/revisions/<n>` | |
    | `PATCH /records/<id>` | body: `revision`, `note`, and at its top level `subject`, `time`, `images`, `marks`, `score`, `score_label`, `class`, `data`, `links`, `complete`. `"review": true` is accepted but not sent on |
    | `POST /records/<id>/validation` | body: `revision`, `status`, `note` |

  - In `query`, booleans are sent as `true` / `false`; `null` and `undefined` values are left out.
  - `await nucleo.training.image(sha256, { max, requestedBy })` → `{ ok: true, type, bytes }`. `bytes` is a Buffer; the image is PNG, JPEG, WebP or TIFF. `max`: 256, 512, 1024 or 2048. Without `max` you get the stored image, up to 64 MiB.
  - `requestedBy` is required: `req.user` or a user id. Pass the `req.user` of the person calling your route; a user name cannot be passed. The user must be active and able to sign in. Core sends Nucleo that user's stored username as the person acting. For what core can and cannot check here, see the internal notes.
  - Who may review is decided by the module's page access: your route checks it first. A review for a `req.user` that is being viewed as ("view as") is refused. Core logs reviews.
  - Limits (core v0.1.263; before that 4 MiB and 32 MiB): request body 64 MiB, answer 96 MiB, 60 s. Core stores nothing. Nucleo's own limit applies first: edits over 256 KiB need Nucleo 0.17.1 or later (0.16.0 takes only 256 KiB on these routes; 0.17.0 stops at 32 MiB). 0.17.1 is installed for development; through core on it, a 59.2 MiB edit was saved and read back.
  - If Nucleo accepted an edit or a validation but its answer cannot be read, the result is `ok: false` with a 2xx `status` and a message that Nucleo took the change. Reload the record then; do not report the edit as failed.
  - Nucleo's side needs its own setup (see MFF-Core_configuration.md).
- Server setup (not for users or module admins): `NUCLEO_URL` and `NUCLEO_TOKEN` in `App_backend/.env`, then restart; see MFF-Core_configuration.md.

### Server folders under /home: `coreApi.serverFolders` (backend, core v0.1.244)
Lets a user pick a folder on the server instead of typing a path (with `coreApi.ui.ServerFolderPicker`). Feature test: `typeof coreApi.serverFolders?.route === 'function'`.
- `router.get('/server-folders', coreApi.serverFolders.route(pageKeys, { exclude }))`: `pageKeys` is one of the module's manifest pages, or a list (any of them); another name throws at registration. The route signs the user in and refuses whenever the permission cannot be confirmed; calls made by another module (for a user or in the background) are refused. Query: `?path=`.
- `await coreApi.serverFolders.list(path?, { exclude })` → `{ ok: true, root: '/home', path, parent, folders: [{ name, path }], truncated }`, for a module's own route with its own access rule.
- `await coreApi.serverFolders.check(path, { exclude })` → `{ ok: true, path }`. A module must call it on the path its "Add folder" route receives, and keep the returned path. An empty path is refused. `/home` itself is accepted: refuse it if your task must not take all of `/home`.
- Failures never throw: `{ ok: false, reason, error }`, reason `invalid` | `not_found` | `denied` | `timeout` | `busy` | `error` (route statuses 400, 404, 403, 500, 429, 500; a user without the page gets 403 `forbidden`).
- Nothing outside `/home`, and no `.`, `..` or hidden folder, decided from the text before any disk call. No link below `/home` is listed, followed or accepted, even one that stays inside `/home`.
- `exclude`: a list of absolute paths, or for `route` a function `(req) => list` (may be async), asked on every request. Nothing at or under an excluded path is listed, looked at or accepted. If the list cannot be had or understood, nothing is shown.
- Folders are read by a short-lived separate process (8 s limit, at most 8 at once), so a dead disk cannot hang the backend. Folder names only (no sizes or dates), at most 5000 per folder. No file is opened.
- From core v0.1.265: a disk mounted in a folder is listed without being looked at, so a disk that does not answer cannot make the folder holding it unopenable; an entry that cannot be looked at is left out and the others are listed. Opening the unanswering disk itself still times out (8 s).
- "The server" is the machine the MFF backend runs on: it lists what the account running the backend can read. A job that scans a chosen folder elsewhere, or as another account, needs the same path to be there and readable. Linux only.

### Shared tags and suppliers: `coreApi.tags`, `coreApi.suppliers` (core v0.1.307)

```
coreApi.tags            (test with !!coreApi.tags)
  list()                      -> [{ id, name }]
  get(ids)                    -> [{ id, name }]        unknown ids are left out
  findOrCreate(name, userId)  -> { id, name }          names are unique, case does not matter

coreApi.suppliers       (read only; test with !!coreApi.suppliers)
  list({ includeInactive = true }) -> [supplier]
  get(id)                          -> supplier | null
  listTags()                       -> [{ id, name, color }]

supplier = { id, name, short_name, website, account_number, country, notes, is_active (boolean), created_at, updated_at,
             tags: [{ id, name, color }], contacts: [{ id, contact_name, role, email, phone, notes, is_primary }] }
```

Contact ids stay the same when a supplier is edited. Core does not filter by user here: the module decides who of its own users sees contacts, account numbers and notes. Keep the id only (databases are separate, no foreign key). The pickers are under "Frontend", "Tag and supplier pickers".

### Documentation: `coreApi.docs`

Read-only access to these shared docs for a module that needs their text (core v0.1.219). All three are async and never throw.
- `available()` returns a boolean: is there a docs folder here.
- `list()` returns `[{ name, size, modified }]` sorted by name; `size` is in bytes, `modified` an ISO 8601 string (an API value). `[]` when not available.
- `read(name)` returns `{ name, size, modified, text }` (UTF-8), or `null` (the name is not in the list, or the docs are not available). `name` is a plain file name from `list()`, never a path.

Only regular `*.md` files up to 2 MB directly in the folder are offered: no sub-folders, no symlinks, no names starting with a dot. The folder is the core repo's `docs` link (`../MFF-docs/docs`), so it exists only where MFF-docs is checked out beside the deployment. Core neither fetches nor updates that checkout, so the text is only as new as the checkout. Core applies **no access rule**: the docs include installation and administration material, so the module decides who may read what. On an older core, check that `coreApi.docs` exists.

### User help in the app (core v0.1.303, not deployed)

Modules need no code for the Help tab: write `docs/help/<module id>/` (send the text to `mff-docs`) and the tab appears. Format: `docs/help/README.md`.

- **Help tab:** last in the Dashboard tab row for the module shown, on a menu page too. The sub-tab row of a hosting page has no Help: Help is the last tab of the Dashboard row and shows the open part's help. The page stays mounted underneath. It opens at the page named after the registered tab key, else `overview`.
- **`coreApi.ui.HelpIcon`:** `<HelpIcon module="lab" page="benches" anchor="booking" label="Booking" />` is a "?" next to a title or section heading. It opens a side panel at that page and anchor. `page` defaults to `overview`; `anchor` and `label` are optional. It draws nothing while there is no such page, so it can be placed before the text is written.
- **`coreApi.ui.HelpTip`:** `<HelpTip module="lab" tab="benches" tipKey="bench_id" anchor="booking">Bench</HelpTip>` is a hover or focus tip from `tips.md` (`## benches`, else `## common`); "More" opens page `<tab>` (at `anchor`). Without children it draws a small "i". Without a tip it draws the children unchanged. In a column header give `SortHeader` a `label`: `<coreApi.ui.SortHeader table={t} column="bench" label="Bench"><HelpTip ...>Bench</HelpTip></coreApi.ui.SortHeader>`.
- **`coreApi.openHelp(module, page, anchor)`:** opens the panel from code.
- Test for the feature: `!!(coreApi.ui && coreApi.ui.HelpIcon)`. An older core has none, so guard the components: `const HelpIcon = coreApi.ui.HelpIcon || (() => null); const HelpTip = coreApi.ui.HelpTip || (({ children }) => children || null);`
- The panel stays open across pages and reloads until closed (per user).

**How core reads the files**
- Every lower-case `<name>.md` in the module's folder is a page, except `tips.md`. Name it after a registered tab key, an inner tab key or a manifest `pages` key. Under 100 KB. No sub-folders, no symlinks.
- Contents order: `overview`, the other pages by title, `faq`, `whats-new`.
- Front matter is optional to the reader (the title is then the first heading). `updated` shows only as `dd/MM/yyyy`. `tips.md` needs none (only `audience: staff` is read there).
- Staff are `developer`, `administrator`, `facility_manager` and `facility_staff` (not `facility_superuser`). Staff pages, staff blocks and `(staff)` tips never leave the server for others. An unclosed staff block hides the rest of the page.
- A page or tips group named after a manifest `pages` key is shown only to people who have that page.
- A module's help needs access to the module. `core` help is for every signed-in user. There is no help on the sign-in pages.
- From core v0.1.304 the module `help` gets no Help tab or Help row from core (`HelpIcon` and `HelpTip` still work).
- Only the allowed Markdown is drawn; anything else (raw HTML) is shown as plain text. Tables get the sort buttons.

**Backend: `coreApi.registerHelpProvider` (core v0.1.305; given to the module `help` only)**

Test with `typeof coreApi.registerHelpProvider === 'function'`.

    coreApi.registerHelpProvider({
        list: async (user) => [{ id, title, text, updated, audience, modules }],
        feedback: async (user, message) => {}        // optional
    });

- `list(user)` is called on every help request; `user` is req.user. One call returns ALL articles: core does the rest
  (there is no per-module call and no page/search of your own). Keep it fast: after 3 s, or on an error, the help is
  shown without articles.
- `id`: lower-case letters, digits, hyphens, at most 64 (a number is fine). `title`: required, cut at 200.
  `text`: Markdown as in help files (same allowed Markdown, anchors `{#...}`, `<!-- staff -->` blocks), at most 100 KB.
  `updated`: an ISO date or date-time (or a Date) as the API input format; core shows it day month year.
  `audience`: 'all' or 'staff'; anything else, or missing, is treated as 'staff'.
  `modules`: module ids; empty or missing = general. At most 500 articles. An unusable article is left out and logged.
- Where it shows: page `article-<id>` in the help of each module named (only for people who have that module and only if
  it is installed); a general article, or one naming `core`, under module `core` (every signed-in user).
  Contents order: overview, tab pages, articles by title, questions, what's new.
  A help file with the same name wins.
- `feedback(user, message)`: user = { id, username, roles }. message = { module, page, useful: true|false } or
  { module, page, problem: "text, at most 2000" }. Called only for a page that user can read; at most 20 per user per
  10 minutes. Throw to tell the reader it could not be sent. With it registered, every help page core draws (tab, panel,
  menu page) ends with "Was this useful?" and "Report a problem".

**Routes** (any signed-in user; a module may call them with `coreApi.api` in the browser)

    GET  /user-help                          { modules: [ids], feedback: bool }
    GET  /user-help/_search?q=               { results: [{ module, page, title, anchor, heading, snippet }] }  (max 50)
    GET  /user-help/:module                  { module, pages: [{ page, title, updated, staff?, anchors: [{ id, title, level }] }], tips, staff }
    GET  /user-help/:module/page/:page       { module, page, title, updated, staff?, markdown }
    GET  /user-help/:module/search?q=        { results: [{ page, title, anchor, heading, snippet }] }
    POST /user-help/:module/page/:page/feedback   { useful } | { problem }      (404 when no provider takes feedback)

The paths are under the API base (`/api`). Not `/api/help`: a module may be mounted there. `updated` is already dd/MM/yyyy or null. `_search` lists an article that names several modules once.

**Browser (core v0.1.305)**

- `coreApi.openHelp(module, page, anchor)` opens any result, articles included (`openHelp('core', 'article-12')`).
- `coreApi.ui.HelpMarkdown({ text })`: preview of an article, drawn as the viewer draws it.
- `coreApi.refreshHelp()`: call after saving, so the change shows at once (otherwise within 5 minutes).
- The module `help` gets no Help tab or Help row from core; HelpIcon, HelpTip and the panel work for it.

**For every module (`HelpIcon` / `HelpTip`)**

HelpTip's trigger is a focusable `span`, so it is safe inside a `<label>` that wraps an input. HelpIcon is a `<button>`:
do not put it inside a wrapping label (the label would then belong to the button).

### `pool` caveat

You get core's raw connection pool because some things (like the two functions above, before they existed) had no other way to be built. Prefer `listRoles()`/`listUsers()`/`checkRole()` over querying `setup_users`/`setup_roles` directly yourself — core's own schema can change; these three functions are the stable contract, raw SQL against core's tables isn't.

## Frontend — `App_frontend/src/core/App.js`, passed to `loadModules(coreApi)`

```js
{
    api, apiGet, apiPost, apiPut, apiDelete,   // the same authenticated axios client core's own pages use
    buildFileUrl, buildPublicAssetUrl,         // URL builders for private/public uploaded files; take a file name or path and ignore any query string
    useAuth,                                   // hook - call it yourself, inside your own component
    useRoles,                                  // (userData) => { roles: string[], hasRole, hasAnyRole, hasAllRoles, canManageUsers } - see "The current user's roles"
    registerDashboardTab, registerMenuPage,    // the two extension points (see main README/CLAUDE.md)
    screens,                                   // generated screens: registerWidget, formats, contract (core v0.1.280; registerAction removed in v0.1.288) - see MFF-Core_screens.md; the component is ui.ScreenHost, and theme.chart(i) gives chart colour i
    menuPageOnSelect,                          // true: registerMenuPage calls onSelect on a menu click (core v0.1.237) - see the UI guide
    menuUnderModule,                           // true: registerMenuPage understands underModule (core v0.1.239) - see the UI guide
    focusMode,                                 // true: registerDashboardTab and registerMenuPage understand focus and viewer (core v0.1.275) - see "Theme and layout"
    theme,                                     // colours, sizes and light/dark mode (core v0.1.275) - see "Theme and layout"
    usePageState, clearPageState,              // remember a page's state per user - see "`usePageState`: page state persistence"
    useHoldReload, holdReload, onBeforeReload, // hold off, or act before, the automatic page reload after an update - see "Automatic reload after an update" (core v0.1.266)
    registerProjectsProvider,                  // (provider) => void - owner module only (Science); fallback when the server has no provider, see "Projects"
    useProjectStatus, notifyProjectsChanged,   // does this person have a project; tell core's project components something changed - see "Projects"
    ui: { ScreenHost, ProjectTabs, ProjectTask, ProjectLockedBanner, ProjectPicker, ShareDialog, UserPicker, GroupPicker, JobPositionPicker, SortHeader, ServerFolderPicker, DateInput, DateTimeInput, dateInputReportsText },  // shared components - see "Projects", "People, group and job position pickers" and "Sortable tables"
    dates,                                     // day-month-year date formatting - see "Dates" (core v0.1.247)
    useSortedRows, sortRows, naturalCompare,   // natural table sorting - see "Sortable tables"
    getAllRoles,                               // () => Promise<string[]>
    getAllUsers,                               // (params) => Promise<{success, items, total, page, pages, limit}>
    DrillDownPie, fetchSlices, normalizeSlices // the shared pie chart - see "Charts: the shared drill-down pie"
}
```

### Current user (frontend)

```js
function MyModuleComponent() {
  const { userData } = coreApi.useAuth();
  // userData.user  = { id, username, email, ... }
  // userData.roles = [{ role: 'facility_user' }, ...]   <- OBJECTS, not strings. Don't compare these
  //                                                         to role names yourself - use useRoles (below).
}
```
`useAuth()` is already in the bundle above — call it inside your own component (hooks can only run in component/hook context, so it can't be pre-resolved for you). No separate `getCurrentUser()` exists on purpose — this already is that.

### The current user's roles — exact contract

One question, answered one documented way per side. **Role names are the strings in `setup_roles.role`, spelled exactly as `coreApi.listRoles()` / `getAllRoles()` returns them** (the seeded ones are lowercase, e.g. `facility_user`; a role an admin adds keeps whatever spelling it was created with). Compare with `===`/`includes` against names from `listRoles()` — no case folding is needed or done.

**Backend**

| What | Type | Contract |
|---|---|---|
| `req.user.roles` | `string[]` | Role names the user holds. Always an array — `[]` for a user with no role, never `undefined`. Order is not meaningful. Read fresh from the database on every authenticated request (not from the JWT), so a role change applies immediately. |
| `await coreApi.getUserRoles(req.user)` | `Promise<string[]>` | The same names. If `req.user.roles` is already there it is returned as-is (a copy, no query); if the object only has an `id`, the roles are read from the database; no user / no id → `[]`. Never `undefined`. A database failure rejects like any query. |

On your module's routes core's access gate, mounted in front of your router, already requires a login for every request: it reads the `Authorization: Bearer` header, sets `req.user`, and answers `401` without a valid token and `404` to a user who may not use the module (`docs/MFF-Core_module-access.md`, "Enforcement"). Keep mounting `coreApi.authenticateToken` on every route that needs the user anyway. The exception is a route listed in your manifest's `publicRoutes` (GET only, `docs/MFF-Core_module-manifest.md`): the gate lets it through with no authentication and no module access check. There `req.user` is `undefined` (and `getUserRoles(undefined)` returns `[]`) unless the route authenticates the request itself, and any access check on it is the module's own job. On a path the module signs in itself (`identifiedRoutes` + `registerIdentifiedRoute`) the gate takes the module's sign-in instead of core's token and applies the same module access check. The gate reads `?token=` only on GET/HEAD routes listed in your manifest's `queryTokenRoutes` (`docs/MFF-Core_module-manifest.md`), where it applies the same login and module access checks as with a header; anywhere else, outside `publicRoutes`, a request that carries its token only in the query gets `401`. `?token=` is for the app's own pages only (see "`?token=` requests" below this paragraph). `authenticateToken` rejects with `401` when there is no valid token. (`GET /api/modules` uses a separate optional-auth middleware: with no Bearer token there is no `req.user`, a valid one sets it, an expired or refused one gets `401`; it is not handed to modules.)

Two-factor sign-in (core v0.1.308, not in predetermined mode): until the user has set it up, module routes and WebSocket upgrades through core answer `403` with `code: 'MFA_SETUP_REQUIRED'`; core's background tokens are exempt, and routes with optional sign-in still answer. Inactive, deleted and no-login accounts are refused on every request. See "Authentication" in `docs/MFF-Core_api.md`.

**`publicRoutes` and a sandboxed page** (core v0.1.254): a page sandboxed without `allow-same-origin` sends `Origin: null` on its own module scripts and fetches. From core v0.1.254 a GET or HEAD with that origin reaches a declared public route even when `CORS_ORIGINS` is set. Core adds no CORS header to it: the module sends its own `Access-Control-Allow-Origin`, and `Cross-Origin-Resource-Policy` if needed (helmet's headers are set before the module's handler, so the module's own replace them). Preflight (`OPTIONS`) from `null` is not covered when `CORS_ORIGINS` is set, so such a page must not send custom request headers. Every other request from an origin not listed is refused as before.

**Frames and new tabs of a sandboxed page** (core v0.1.317 or later, except v0.1.318, which did not have it). When the answer to a `publicRoutes` or `queryTokenRoutes` GET/HEAD carries `Content-Security-Policy` `sandbox` without `allow-same-origin`, core leaves off `X-Frame-Options` and `Cross-Origin-Opener-Policy`, so the page's inner frames load and the tabs it opens are not refused. Every other answer keeps both. Send the `sandbox` header on every file of the page, inner frames and linked pages included. A `sandbox` attribute on your `<iframe>` alone does not count: the header must be on the response. Do not add `frame-ancestors` to such a page: it blocks the inner frames. A web server that adds `X-Frame-Options` or `frame-ancestors` to these answers blocks them again. Not covered: pages on the apps origin.

**`?token=` requests.** `?token=` is for the app's own pages (core v0.1.251; applies to core's file download, `coreApi.authenticateTokenFromHeaderOrQuery` and routes in a manifest's `queryTokenRoutes`):

- Where the browser sends `Sec-Fetch-Site` (HTTPS and localhost), a `?token=` request answers `403` unless it is same-origin or carries an `Origin` named in `FRONTEND_URL` or `CORS_ORIGINS`. Typed, e-mailed and other-site links are refused.
- Where the browser does not send it, see the internal notes.
- A request with an `Authorization` header is unchanged.

**Frontend**

| What | Type | Contract |
|---|---|---|
| `useAuth().userData` | `{ user, roles }` or `null` while logging in / logged out | `user` is the profile object; `roles` is **`[{ role: 'facility_user' }, ...]`** — an array of objects with the name in `.role`. Do not use it for comparisons. |
| `coreApi.useRoles(userData)` | object (below) | A plain function (no React hooks inside — safe to call anywhere, though you will normally call it in a component with `userData` from `useAuth()`). Accepts `null`/`undefined` and returns empty/false values. |
| `coreApi.useRoles(userData).roles` | `string[]` | The user's role names, exact spelling as `listRoles()`, de-duplicated, `[]` when none — never `undefined`. This is the frontend counterpart of `getUserRoles`. |
| `.hasRole(name)` | `(string) => boolean` | The user holds that role (case-insensitive). |
| `.hasAnyRole(names)` / `.hasAllRoles(names)` | `(string[]) => boolean` | Any / all of the given roles held. `false` for a non-array. |
| `.canManageUsers` | `boolean` | `true` when the user holds at least one of `developer`, `administrator`, `facility_manager`, `facility_staff`. This is the flag core's own Users & Groups and Preferences pages use. It is a convenience for core's own pages, not a statement about your module. |

**Developer "view as role / view as user" (sidebar):** while previewing, everything answers as the viewed identity. On the frontend `userData`, and so `useRoles(...)`, report the viewed user's roles; on the backend `req.user` (id, roles, group) is the viewed identity, and module access, page access, `requirePage` and `checkRole` answer as for that user's real login. A module needs no code for it. Viewing as a **role** has no user behind it: `req.user.id` stays the developer's own, with only that role, no group, and the developer's personal grants not counted, so data your module keys on the user id is still the developer's. The preview is **read-only**: anything but GET/HEAD/OPTIONS is refused with `403` (core's API client refuses it in the browser, before sending). Core's own developer tooling (modules management, database management, tester generation) and saved page state keep using the developer's real identity. Reloading the page ends the preview.

**Example — show a tab only if the user holds one of the roles stored for it**

```js
// frontend
function MyModule() {
  const { userData } = coreApi.useAuth();
  const { roles } = coreApi.useRoles(userData);            // ['facility_user']
  const grants = { run: ['facility_user'], results: ['facility_user'], admin: ['facility_manager'] };
  const visibleTabs = Object.keys(grants).filter((tab) => grants[tab].some((r) => roles.includes(r)));
  // -> ['run', 'results']
}

// backend
router.get('/my-tabs', coreApi.authenticateToken, async (req, res) => {
  const roles = await coreApi.getUserRoles(req.user);      // ['facility_user']
  const visibleTabs = Object.keys(grants).filter((tab) => grants[tab].some((r) => roles.includes(r)));
  res.json({ tabs: visibleTabs });
});
```

Who may open the module at all remains core's decision (Modules → Access); this only answers "which of my own tabs does this user get".

### `useModuleAccess(moduleId)` — core's own version of the pattern above

```js
const { loading, visible, pages, unreachable } = coreApi.useModuleAccess('yourmodule');
```

If you'd rather core's admin manage per-page access for you (Setup → Preferences → 🔐 Access) instead of rolling your own role table like the example just above, declare your pages in `module.manifest.json`'s `"pages"` (`docs/MFF-Core_module-manifest.md`) and read the result here:

| Field | Type | Meaning |
|---|---|---|
| `loading` | `boolean` | `true` until `GET /api/modules` has been answered by the backend. Render nothing (or a placeholder) rather than guessing while this is true. It also stays `true` while the backend cannot be reached (see `unreachable`). It becomes `true` again when who is signed in (or viewed) changes, until the new user's answer arrives. |
| `visible` | `boolean` | Whether *you* (this module) are even in the list for this user — mirrors whether your whole module is shown at all. `false` means only that the backend's real list lacks your module (not installed, or no access for this user); it is not an answer while `loading` is `true`. |
| `pages` | `string[] \| null` | `null` = your module declares no pages, so there is nothing to hide. An array = only these declared keys are allowed. `[]` while `loading`. |
| `unreachable` | `boolean` | `true` while `GET /api/modules` cannot be reached (the backend is restarting after an Install/Update, or the request timed out). `loading` is `true` at the same time. |

**Backend unreachable:** core retries by itself (first after 2 s, the wait doubling up to 30 s) and the hook updates when the server is back, so a module needs no code for it: an unreachable backend never shows up as `visible: false`. Core re-fetches the list on login (also after the MFA step), on logout (also when an expired sign-in can no longer be renewed) and when a developer starts or ends "view as". The old answer is dropped at once: the hook goes back to `loading: true` (`visible: false`, `pages: []`) until the new answer arrives, so decide on "no access" only when `loading` is `false`. You don't need to do anything on auth changes yourself. This only decides what to render; the actual enforcement is `coreApi.requirePage(pageKey)` on your own backend routes (`docs/MFF-Core_module-core-api.md`'s backend section) — never rely on this hook alone to protect anything.

**`visible: true` with `pages: []`** (module access granted, but none of your declared pages are) is a real, legitimate state, not an error — there's no core-provided screen for it. This is the same situation as the role-based tab-visibility example further up this doc: core decided you're allowed to open the module at all, and from there *which of your own pages to show* (including "none, so say something") is your module's own UI, the same way an empty `visibleTabs` already was before this hook existed. Render your own message for it.

```js
function MyModule() {
  const { loading, pages } = coreApi.useModuleAccess('yourmodule');
  if (loading) return null;
  const canSeeResults = pages === null || pages.includes('results');
  // ...
}
```

### `getAllRoles()`

```js
const roles = await coreApi.getAllRoles(); // string[]
```
Thin wrapper over `GET /files/available-roles` (the endpoint's own path, kept as-is — not worth an unrelated rename/migration just for this). You could call `coreApi.apiGet('/files/available-roles')` yourself; this just saves you from needing to know that specific URL.

### `getAllUsers(params)`

```js
const { items, total } = await coreApi.getAllUsers({ search: 'smith', sortBy: 'username' });
```
Thin, full pass-through to `GET /users` — same admin-only role gate, same pagination/search/sort query params that endpoint already supports (`page`, `limit`, `sortBy`, `sortDir`, `search`). It is **not** a new capability — a module could already reach this exact endpoint via `coreApi.apiGet('/users', { params })`; this is purely a named, documented shortcut. It inherits whatever the *current* logged-in user is actually allowed to see — a non-administrator calling this gets the same 403 core's own UI would get.

### Projects: `ProjectTabs`, `registerProjectsProvider`, `ProjectPicker`, `ShareDialog`

Core v0.1.211. One module owns projects (Science); the others never import it.

**Why (core v0.1.218).** The picker runs in the browser. A provider that calls the owner module's routes gets `404` for any user without access to that module (a module with no grants is developer/administrator only). So the owner registers a **server** provider, and core serves it to every signed-in user, outside the module access gate. Project membership, decided by the provider, is the control. Routes: `docs/MFF-Core_api.md`, "Projects".

**Core's rules (v0.1.227), the same in every module.** "Having a project" = write access to at least one project that is not archived and is not the Project template. Without one, project tasks are locked and the person requests a project. Administrators and developers may always create projects, plus anyone the provider names with `createsDirectly` (v0.1.271). Anyone else only when they already have one, AND the facility setting "People who already have a project may create more projects" is on (Users & Groups; default on), AND the provider agrees. There is no limit on the number of projects. `POST /api/projects` answers `403` otherwise. When core cannot tell whether someone has a project (provider failure), nothing is locked.

**Every project module (v0.1.227):** put `coreApi.ui.ProjectTabs` at the top of its page, show the content of `selection.projectId`, create new items in that project only when `selection.canCreate` (wrap the forms in `coreApi.ui.ProjectTask`), and keep its own server checks. The lock in the browser is a screen aid only: the module's server must check `coreApi.projects`.

**`<coreApi.ui.ProjectTabs rememberAs moduleId value onChange children />`.** Since core v0.1.275 this is a **picker**, no longer one tab per project. It is a button showing the chosen project (for example "P-0107 Apoferritin ▾"). Its list holds: "Project template" first, then the person's own and shared projects (read-only ones marked), Archived, and for administrators and developers everyone's projects; a search box; and "+ New project" when they may create (the new project is selected). The props, the selection and the page state are unchanged.
- Where it sits: at the right end of the Dashboard tab row, on a menu page too; in Focus mode it is hidden.
- Module tests that looked for a project's `role=tab` must use the button named "Project" instead.
- Older text below that says "tab" for a project means a choice in this list.
- `rememberAs` (required): page-state key `moduleId.page`. The chosen tab is saved per user, only when the person chooses one.
- `moduleId`: shows `item_counts[moduleId]` on each tab.
- `value`: a project id makes it controlled. `null` and `undefined` both mean ProjectTabs chooses and remembers (unlike ProjectPicker).
- `onChange(projectId, selection)`: only when loaded, when the shown project or what may be done with it changes; with `value`, also when another tab is clicked.
- `children`: `(selection) => nodes`, or nodes.
- `selection = { ready, available, error, projectId, project, isTemplate, isArchived, canWrite, canCreate, reason, hasWritableProject, locked, refresh() }`. `ready` is false while loading or when loading failed (`error` set, "Try again" shown): show nothing project-specific. `projectId` null with `ready` true: there is no project, or none is provided (`available` false: the tabs say "Projects are not available here (the module that provides them is not installed)." and the children still render). `canCreate` is true only with write access, not the template, not archived, not locked.
- A remembered project that is gone or unreadable falls back to another tab without an error and is not overwritten; a failed request keeps the choice.
- Archived projects are listed under Archived; opening one shows it as the chosen project, read-only for new items.

**`<coreApi.ui.ProjectTask selection need="selected"|"any">`** greys and disables the form controls inside and shows the reason ("Loading projects...", "You need a project first", "Projects are not available here", "Choose a project", "Project template only holds older work - choose another project", "This project is archived", "Read-only for you: you need write access"). `need="any"`: the task needs a project, not the selected one. Links and clickable non-form elements must check `selection.canCreate` themselves.

**`<coreApi.ui.ProjectLockedBanner />`** (ProjectTabs already includes it) shows only when the person has no project: "You need a project first", any pending request, and "Request a project" / "View your request". The button opens the owner module's page when the person may open that module, else core's own request form; where requests are not possible it says to ask an administrator or a project owner.

**`coreApi.useProjectStatus()`** returns `{ loading, error, available, moduleId, hasWritableProject, locked, canCreateProject, canRequest, pendingRequest, isApprover, requestLink, canOpenOwner, refresh }`. **`coreApi.notifyProjectsChanged()`**: call after anything that changes who sees or writes which project.

**Registration approval.** When an administrator or developer approves a registration (also "Approve & merge"), the same step offers, always optional: a new project for the person (they own it) and/or read or write access to existing projects. The account is approved first; a failed project step can be retried. With "Approve & merge" the project list is asked for the registration's id, because a no-login record cannot have projects, and the choice is applied to the merged account.

**Backend, every module: notifications and page checks.**
- `coreApi.notify(userIdOrIds, { title, message, link, cc, extraTo })` returns `{ ok, notified, emailed, error }`; never throws. E-mail plus a `core_notifications` row, to active accounts that can log in only; `link` is a path inside the app starting with "/". At most 200 people in both lists together.
  - `cc` (core v0.1.267) is an id or a list of ids. Feature test: `coreApi.notifyCc === true`. An older core ignores `cc` and e-mails each person in the first list separately.
  - **Without `cc`:** one e-mail per person, "Hello <first name>," (unchanged).
  - **With `cc`** (any value, `[]` too): ONE e-mail. The first list is in To, the `cc` list in Cc, so everyone sees every address. A person in both lists is in To only. Everyone gets the same text, starting "Hello,". The module never sees an address.
  - Accounts with the same address get the e-mail once; empty or malformed addresses are left out. If no one in To has an address, the Cc people are in To instead. With no address at all, nothing is sent.
  - Every person in either list gets a `core_notifications` row.
  - **Links in the e-mail** (core v0.1.268; both forms, one e-mail each and the shared one with `cc`). A module need not do anything for it. In the HTML part, every `http://` or `https://` address in `message` becomes a link: escaped, the whole address in the `href` (a `*` included), the address as the link text. Sentence punctuation after it (`. , ; : ! ?`) and a closing bracket without an opening one in the address are not part of it. Other kinds of address, and text that is not a valid address, stay plain, escaped text. The e-mail also has a plain-text part: the same text, addresses as written, and the "Open" address. (Core's own mailer, `sendEmail`, got a `text` option for this.)
  - `extraTo` (core v0.1.274) is an optional list (or one string) of up to 20 plain e-mail addresses of people with no account (for example a cryoSPARC user given a project). They are added to To of the same single e-mail, so `extraTo` makes the e-mail a shared one ("Hello,", everyone sees every address) with or without `cc`. Malformed addresses are dropped and counted, never thrown; an address listed twice or also an account's address is sent once; they get no notification row; more than 20 is refused (`ok: false`). With no account to tell but a valid extra address the e-mail is still sent. The answer gains `extraEmailed` (how many extra addresses the mail server accepted; also counted in `emailed`) and `extraDropped` (how many were malformed), only when `extraTo` was given. The addresses are never logged or returned. Feature test: `coreApi.notifyExtraTo === true`.
  - `notified` counts the people stored (To and Cc); `emailed` counts the addresses the mail server accepted. A mail failure gives `emailed: 0` and still `ok: true`.
- `coreApi.hasPage(userOrId, pageKey)` returns a boolean and `coreApi.listPageUsers(pageKey)` returns `[{ id, username, first_name, last_name, email }]`, for the module's own declared pages only; false / [] on anything else.

A `Project` is `{ id, number, title, owner_label, access, can_write, can_manage, archived, is_template, is_personal, item_count, item_counts, updated_at }`. (`item_counts` is `{ "<moduleid>": n }`; `is_personal` is a boolean, `false` unless the provider returns `true`.) A project with `is_personal: true` (a person's own ALL place) is shown by its title only, without its number, in `ProjectTabs` and `ProjectPicker`; `number` stays in the data and is still used for sorting and search.

**Backend, owner module only: `coreApi.registerProjectsProvider(provider)`.**
- `list(user, { scope: 'mine' | 'shared' | 'all', search, includeArchived })` returns `Project[]` — only what this user may read.
- `get(user, id)` returns a `Project`, or `null` when it is absent **or** not readable (a thrown error with status 403 or 404 counts as `null`).
- `create(user, { title, description })`, optional; returns the new `Project` (flat). A `create()` error with a 4xx status keeps its message.
- `canCreate(user)`, optional; returns a boolean (default `true` when `create` exists).
- `createsDirectly(user)`, optional (v0.1.271); returns a boolean (default `false`). When it returns `true`, `coreApi.projects.mayCreate(user)` is `true` for that person with no project yet, no request, and whatever the facility setting "people who already have a project may create more" says; `canCreate` is not asked for them. `GET /api/projects/status`, `GET /api/projects/provider`, `POST /api/projects` and ProjectTabs' "+ New project" follow it. If it throws or returns anything but `true`, core's ordinary rule applies. The provider keeps the list of who this is (roles, job positions); core has none. Calling `coreApi.projects.mayCreate` from inside `createsDirectly` does not loop.
- `status(user)`, optional (v0.1.227); returns `{ has_project?, can_request?, is_approver?, pending_request?: { id, title, created_at }, request_link? }`. Without `has_project` core works it out from `list`.
- `requests: { create(user, { title, description, group_id, pi_user_id }), mine(user), cancel(user, id) }`, optional. A request is `{ id, title, description, group_id, group_label, pi_user_id, pi_label, status, decision_note, project_id, created_at, decided_at }`. The owner module keeps the requests and the approval list.
- `items(user, projectId, { moduleId })`, optional; returns `Item[]` or `null` (not readable). An `Item` is `{ id, module_id, item_type, item_id, title, status, created_by, created_by_label, created_at, updated_at, link }`.
- `assignment: { options(approver, targetUserId), apply(approver, targetUserId, { create, grants }) }`, optional. `options` returns `{ projects: [{ id, number, title, owner_label, target_access: 'none'|'read'|'write'|'owner' }] }`. `apply` takes `create: { title, description } | null` and `grants: [{ project_id, access: 'read'|'write' }]`, and returns `{ created: Project | null, granted: n }`.
- The provider may call `coreApi.projects.*` from inside its own functions (for example `mayCreate` inside `status`): core then answers without calling that same provider function again, so they cannot loop.
- `user` is `{ id, username, email, group_id, roles: [names] }`.

Only one module may register: a second one's `register()` throws and that module is skipped. A skipped module's provider is removed. Core passes on only `id`, `number`, `title`, `owner_label`, `access` (`'read'`, `'write'`, `'owner'` or `'admin'`), `can_write`, `can_manage`, `archived`, `is_template`, `is_personal`, `item_count`, `item_counts` and `updated_at`. `can_write`, `can_manage`, `archived` and `is_template` must be `true` or `1`. Entries without an `id`, with `access` `'none'` or with `can_read` false are dropped, and a `get()` that answers another id counts as `null`.

**Backend, every module: `coreApi.projects`.** This is the membership check to use (for example by the `ai` module). No manifest `requires` is needed for these. In a request pass `req.user`; pass only a user the module is really acting for.
- `available()` returns a boolean.
- `access(userOrUserId, projectId)` returns `{ ok, project_id, access: 'none' | 'read' | 'write' | 'owner' | 'admin', can_read, can_write, can_manage, project | null, error }`. It never throws; with no provider, an unknown user or a provider failure it returns `ok: false` with everything false.
- `get(userOrUserId, id)` returns a `Project` or `null`.
- `list(userOrUserId, options)` returns `Project[]`.
- `get` and `list` return `null` / `[]` on any failure.
- `status(userOrUserId)` (v0.1.227) returns the same object as `GET /api/projects/status`, or `null`.
- `hasWritableProject(userOrUserId)` returns true only when it is known they have one (use it as the server-side gate).
- `mayCreate(userOrUserId)` returns a boolean.
- `status`, `hasWritableProject` and `mayCreate` never throw.

**Frontend: `coreApi.registerProjectsProvider(provider)`.** Now only the **fallback**, used when the server has no provider. The provider is:
- `list({ scope: 'mine' | 'shared' | 'all', search, includeArchived })` returning `Project[]`
- `get(id)`, which must resolve to a flat `Project` or `null`
- `create({ title, description })`, optional, which must resolve to the new flat `Project`; without it the "+ New project" button is hidden

**`<coreApi.ui.ProjectPicker mode="single"|"multi" rememberAs="module.page.what" value onChange(idOrIds, projectOrProjects) requireWrite includeArchived />`.** One look in every module. It uses core's `/api/projects` when a server provider is available (the create button then follows `can_create`).
- a search box; the tabs "My projects", "Shared with me" and "All" ("All" only for administrators and developers);
- the most recently used first (remembered per user across modules); the chosen projects as chips; "+ New project"; rows that show the number, title, owner and a read/write badge;
- with `requireWrite`, read-only projects are greyed out with the reason;
- `rememberAs` is a page-state key: the selection, the tab and the search survive leave, return and reload. A remembered selection is dropped, quietly and reported through `onChange` (`null` or `[]`), only when the project is gone or unreadable (`null`, `404`, `403`), archived or no longer writable; a failed request keeps it. On the first render with a remembered selection, `onChange` is called once with `(id, null)` or `(ids, null)`;
- with no provider it shows "Projects are not available here (the module that provides them is not installed)".

ProjectPicker is for dialogs; the layer at the top of a module page is `ProjectTabs`. Any `value` other than `undefined`, `null` included, makes ProjectPicker controlled. To restore a remembered selection, omit `value`: the remembered selection is then reported once through `onChange`. With both `value` and `rememberAs`, `value` decides what is selected (the module keeps it), while the picker's tab and search are still remembered.

**`<coreApi.ui.ShareDialog title levels=[{ value, label }] loadGrants() onGrant({ type, id, level }) onRevoke({ type, id }) onClose />`.** Generic: the owner module supplies what a grant is. `loadGrants()` returns `[{ type: 'user' | 'group', id, label, level }]`. Candidates come from `GET /directory` (`docs/MFF-Core_api.md`).

### People, group and job position pickers: `UserPicker`, `GroupPicker`, `JobPositionPicker`

Core v0.1.213. Use these instead of writing your own drop-down; they follow the sorting and label rules in "UI rule for modules" under `listUsers()`.

**`<coreApi.ui.UserPicker mode="single"|"multi" value onChange includeNoLogin showUsername placeholder label disabled rememberAs />`**
- `value` is a user id (`mode="single"`) or an array of ids (`mode="multi"`). `onChange(idOrIds, userOrUsers)` is called with the id(s) and the user object(s); clearing a single picker gives `onChange(null, null)`.
- A `user` is `{ id, username, first_name, last_name, account_type, inactive, label }`.
- Searchable. The label is "First Last (username)"; a no-login contact gets " - no login" and a stored person who has since been disabled gets " (inactive)". Sorted by first name, then last name.
- By default it offers active accounts that can log in. `includeNoLogin` also offers active no-login contacts. Inactive accounts and pending registrations are never offered for a new choice. A stored `value` is looked up by id and still shown even if the person has been disabled since.
- `rememberAs` is a page-state key (see "`usePageState`"); it is used only when no `value` is passed.
- `showUsername` (default `true`, core v0.1.215). `showUsername={false}` shows "First Last" instead of "First Last (username)" in the list rows, the chosen chip and the chip's Remove label. The " - no login" and " (inactive)" tags stay, the search still matches the username, and a user with no name still shows the username.

**`<coreApi.ui.GroupPicker value onChange />`** — `value` is a group id; `onChange(id|null, { id, label })`. Non-archived groups only. A plain select, no free text.

**`<coreApi.ui.JobPositionPicker value onChange />`** — `value` is a job position id; `onChange(id|null, { id, name })`. A plain select over core's job positions.

For both selects, a stored id that is no longer offered shows "(not available: id)".

**Pick or type (`allowFreeText`), core v0.1.214.** `UserPicker` (single mode), `GroupPicker` and `JobPositionPicker` also take `allowFreeText`, `text` and `onTextChange(text)`, for a person, group or position that is not in the app. Typed text has no id and core never validates it; the module stores the id (when set) plus the text.
- `UserPicker`: typing in the search box adds a last row `Use "<text>" (not in the app)`. Choosing it calls `onChange(null, null)` and `onTextChange(text)`, and shows a chip "<text> (not in the app)". Choosing a person calls `onChange(id, user)` and `onTextChange('')`. `text` is the typed name (controlled); with `rememberAs` and no `text` prop it is remembered under `<rememberAs>.text`. Multi mode ignores `allowFreeText`.
- `GroupPicker` and `JobPositionPicker`: a last option "Other (type a name)" shows a text box (placeholder from the `textPlaceholder` prop). Picking a core value clears the text (`onTextChange('')`); choosing Other after a core value calls `onChange(null, null)`; a given `text` with no id opens on Other.

The pickers and `ShareDialog` have no row cap (core v0.1.216): `UserPicker` and `ShareDialog` send no `limit`, so every matching user and group is offered, A to Z.

The pickers read `GET /directory`, `GET /directory/groups` and `GET /directory/job-positions` (`docs/MFF-Core_api.md`, "Directory").

### Tag and supplier pickers: `ui.TagPicker`, `ui.SupplierPicker` (core v0.1.307)

```
coreApi.ui.TagPicker      ({ value: [tagIds], onChange(ids, tags), label = 'Tags', canAdd = true, disabled })
coreApi.ui.SupplierPicker ({ value: id | null, onChange(id, supplier), label = 'Supplier', allowInactive = false, disabled, required })
```

The supplier given to `onChange` is `{ id, name, short_name, is_active, tags }` (no contacts). Test with `!!coreApi.ui.SupplierPicker`. A deleted tag simply shows nothing; a deleted supplier shows "A deleted supplier". The shared tags are not the supplier tags.

### Picking a server folder: `ui.ServerFolderPicker` (core v0.1.244)
A dialog showing the sub-folders under `/home`: breadcrumbs, up and down, the two sort buttons, "Choose this folder".
`{adding && <coreApi.ui.ServerFolderPicker endpoint="/mx/server-folders" rememberAs="mx.rawdata.addFolder" onChoose={async (path) => { await coreApi.apiPost('/mx/folders', { path }); setAdding(false); }} onCancel={() => setAdding(false)} />}`
- `endpoint`: a GET route of the module made with `coreApi.serverFolders` (`route()`, or its own route answering like `list()`).
- `onChoose(path)` may return a promise; a rejection is shown in the dialog, which stays open. The module closes the dialog itself. The backend must check the path again (`check`).
- `rememberAs` (at most 100 characters): the last folder opened and the sort are kept per user. A remembered folder that is gone falls back to `/home` without an error. Whether the dialog is open is the module's own page state.
- Optional `title`, `chooseLabel`.

### `usePageState`: page state persistence

```js
const [tab, setTab, resetTab] = coreApi.usePageState('mymodule.jobs.tab', 'list', ['list', 'new']);
coreApi.clearPageState('mymodule.jobs.draft');
```
`coreApi.usePageState(key, defaultValue, validate?)` returns `[value, setValue(next | fn), reset]`. It keeps the value per user on the server, so it survives leaving the page, a reload and a logout. `validate` is an array of allowed values, a function `(value) => boolean`, or `{ validate }`; a saved value that fails it silently falls back to the default. `coreApi.clearPageState(key)` forgets a key.

**Keys:** named `moduleId.page.what[:id]`, using the characters `A-Za-z0-9 _ . : -`, at most 120. A value is JSON, at most 64 KB. At most 1000 keys per user. Never store secrets.

**Rule:** every page and tab of a module persists the selected tab or sub-tab; the selected year, project, target, job or item; filters, search, sort and columns; open and collapsed sections; and unsaved drafts (call `reset()` after saving a draft). A module must use `coreApi.usePageState` for this and test leave, return and reload. The HTTP routes behind it are in `docs/MFF-Core_api.md` (`/page-state`).

### Theme and layout: `coreApi.theme`, `focus`, `viewer`, `icon` (core v0.1.275)

Modules take colours and sizes from core and **never write hex colours** of their own. Detect with `coreApi.theme` (exists) and `coreApi.focusMode === true`. An older core has neither and ignores the new registration fields.

**`coreApi.theme`**
- `color`: strings that are CSS variables, for example `'var(--brand)'`. The keys: `brand`, `brandLight`, `brandDark`, `chrome`, `onChrome`, `accent`, `onAccent`, `info`, `danger`, `ink`, `inkMuted`, `surface`, `surfaceAlt`, `surfaceHover`, `line`, `statusOk`, `statusWarn`, `statusDanger`.
- `sizes`: `{ header: 32, tabRow: 30, menu: 172, menuFolded: 48, menuRow: 26, pagePadding: 8, focusLine: 3 }` (pixels).
- `setMode('light' | 'dark')` and `getMode()`.
- The palette is in core's `styles/theme.css`: `--brand` #2b71a9, `--brand-light` #3884c2, `--chrome` #05365f (dark mode #0a2238), `--accent` #e9ab40, `--info` #00769b, `--ink` #231f20. `--danger` #c4261b is for errors and delete **only**. The status colours are separate from these.

**New optional fields** of `registerDashboardTab` and `registerMenuPage`:
- `hostsParts` (default `false`, core v0.1.283): of a parent module's pages, the one that shows its parts. See `MFF-Core_module-parts.md`.
- `icon`: one short text for the menu entry. Default: the first letter of the label.
- `focus: true`: the page can go into Focus mode.
- `viewer: true`: no padding around the page, and Focus mode is on for it.

**One module page (core v0.1.312; enforced as described here from v0.1.313).** Modules need no change.
- A menu page is the same page as the module's Dashboard tab when they have the same label (case-insensitive, a leading emoji ignored), else the same key, else when the module registers exactly one tab and one menu page (not with `underModule`, not guarded by a different `pageKey`). They are **one** page: one menu entry and the same content both ways, child sub-tabs included. The tab's page is shown, whatever component the menu page was given (the menu page's only when it alone has `hostsParts`), under the tab's name. `focus` or `viewer` set on either counts for both.
- Every menu page is drawn under the Dashboard tab row at its own path, with the module's tab selected; a menu page with no matching tab has a tab of its own only while it is open. It receives the `userData` prop. Its `?query` is its own (core consumes `?tab=` only on `/dashboard`).
- `fullscreen` does not leave the shell: it means `viewer: true` (no padding, Focus mode).
- A parent whose `hostsParts` menu page matches a tab hosts its parts on the tab.

How the layout looks to a user (header, one row of tabs, menu, Focus mode) is in `MFF-Core_module-ui-guide.md`, "Theme and layout (core v0.1.275)".

### Automatic reload after an update: `useHoldReload`, `holdReload`, `onBeforeReload` (core v0.1.266)

Open MFF pages reload themselves after an update (when and how: "Open pages reload themselves" in `MFF-Core_module-install-finalize.md`). Feature test: `typeof coreApi.holdReload === 'function'`.
- `coreApi.useHoldReload(active, reason)`: a React hook. While `active` is true, the page does not reload by itself.
- `coreApi.holdReload(reason)` → `release()`: the same without a hook.
- `reason` is shown to the person.
- `coreApi.onBeforeReload(async () => {})` → `unsubscribe`: runs before an automatic reload. If it throws or takes more than 15 s, the reload is put off. "Reload now" runs it too, but reloads even if it fails.

**A module must hold while a reload would lose work that page state does not keep:**
- chosen files not yet sent;
- uploads or saves sent with the module's own `fetch` or `XMLHttpRequest`;
- a live session, terminal or remote desktop;
- an embedded application with unsaved work;
- forms that are not in page state.

Core already waits for requests that change something, and for blob downloads, when they are made with core's API client.

### Dates: `coreApi.dates`, `ui.DateInput`, `ui.DateTimeInput` (core v0.1.247)

**Rule (the user's order, 30/11/2026):** every date shown anywhere (tables, forms, tooltips, exports, e-mails, messages) is day month year. Modules use these; no own date helpers, no `toLocale*()` or `Intl` date formats, no `<input type="date">` or `"datetime-local"`. ISO is for storage and APIs only. A module that must run on an older core checks that `coreApi.dates` and `coreApi.ui.DateInput` exist.

`coreApi.dates` (same functions in the web app and on the server):
- `formatDate(value, empty = '')` -> `30/11/2026`
- `formatDateTime(value, empty)` -> `30/11/2026 14:05` (a value with no time stays a date)
- `formatDateShort(value, empty)` -> `30 Nov 2026`; `formatDateTimeShort` -> `30 Nov 2026 14:05`
- `toIsoDate(value)` / `toIsoDateTime(value)` -> `2026-11-30` / `2026-11-30T14:05` (ISO) in local time, storage and APIs only (use instead of `toISOString()`, which gives the UTC day)
- `parseDisplayDate(text)` -> ISO `2026-11-30` (the storage and API value) or null; `parseDisplayDateTime(text)` -> ISO `2026-11-30T14:05` or null. Day first, with `/` `.` `-` or "30 Nov 2026", four-digit year; the first refuses a time, the second requires one
- `MONTHS_SHORT`

Values read: `Date`, milliseconds, ISO text (a storage and API format), day-first text. ISO with a zone is a moment, shown in the formatter's local time (on the server: the server's time zone). ISO without a zone and day-first text are shown as written. Anything else gives `empty`; the raw value is never shown. A time stored in UTC must therefore reach the formatter with its `Z`.

`coreApi.ui.DateInput` and `ui.DateTimeInput` (web app): show and accept `dd/mm/yyyy` (and 24 h `hh:mm`) on every computer, with a Monday-first calendar. `value` is what the browser's boxes use (ISO `2026-11-30`, `2026-11-30T14:05`), so stored values and APIs do not change.

The `onChange` contract (as of v0.1.248):

- `onChange(value, { text, problem })` receives the value, not an event. The value is `""` while the box is empty, half typed, wrong, or outside `min`/`max`. `onChange` is called when the value changes AND on every change of the text while the value is `""` (including the calendar's Clear). Last call: `""` with `text.trim() === ""` is an emptied box; `""` with text is a wrong or half-typed date (`problem` says why) and **must not be saved as empty** (keep `bad = value === "" && text.trim() !== ""` and refuse to save while `bad`).
- Core v0.1.247 did not call `onChange` again while the value stayed `""`, so this guard needs v0.1.248. `coreApi.ui.dateInputReportsText === true` (from v0.1.250) says the date boxes follow "The `onChange` contract". A module that must not save a wrong date as empty uses core's boxes only when it is `true` (v0.1.248 and v0.1.249 behave the same but have no flag).
- While the page passes the same `value`, the box keeps the typed text; a different `value` replaces it. To empty a box whose value is already `""`, give it a new `key`. The typed text is not remembered across leaving the page.
- When `min` or `max` changes and typed text becomes allowed, `onChange` gives the value. A value the page already holds is never turned into `""` by a changed limit: the box shows the error and no call is made, so the page and server check limits on save.
- The box blocks a native HTML form submit while wrong; a Save button that does not submit the form is not blocked.
- `style` and `className` apply to the text box only, not the calendar button or the wrapper; a wrong date's red border replaces a border given in `style`.

Props: `value`, `onChange`, `min`, `max` (a `max` without a time includes that whole day), `id`, `name` (a form gets the ISO value), `title`, `disabled`, `readOnly`, `required`, `autoFocus`, `placeholder`, `className`, `style`, `onBlur`, `aria-label`, `aria-labelledby`, `aria-describedby`, `data-testid`. No `label` prop. A wrong date is said under the box when it loses focus, and an HTML form containing it does not submit.

### Sortable tables

Core v0.1.223. Frontend only; it adds to `coreApi` and changes nothing else.

**Rule (the user's request; it applies to every table in core and in every module):** each column header with data has **two** buttons, ascending and descending. Sorting is natural. The chosen column and direction persist per user.

In `coreApi`:

| Name | What it is |
|---|---|
| `useSortedRows(rows, columns, { rememberAs, defaultSort })` | A React hook returning `{ rows, sort, columns, toggle(column, direction) }`. Call it at the top level of the component, before any early return. |
| `ui.SortHeader` | `<SortHeader table={table} column="name" label="Name">Name</SortHeader>` renders the `<th>`. |
| `sortRows(rows, columns, { column, direction })` | Returns a **new** array; the input is unchanged. With no sort or an unknown column, the order is as given. |
| `naturalCompare(a, b, { direction, type })` | For `Array.prototype.sort`. `direction` is `'asc'` or `'desc'`; `type` is `'auto'`, `'text'`, `'number'` or `'date'`. |

`SortHeader` props:
- `table`: the result of `useSortedRows`.
- `column`: a key in `columns`.
- `label`: the name read by screen readers. It is needed when the content is not plain text; otherwise the column key is used.
- Every other prop (`style`, `className`, `colSpan`, ...) goes to the `<th>`.

It sets `aria-sort`, and the buttons are labelled "Sort by <name>, ascending" and "Sort by <name>, descending". A column with no definition (for example Actions) renders as a plain `<th>`.

Example:

```js
const { useSortedRows } = coreApi;
const { SortHeader } = coreApi.ui;

const table = useSortedRows(items, {
  name: (i) => i.name,
  version: { value: (i) => i.version, type: 'text' },
  size: { value: (i) => i.bytes, type: 'number' },
  added: { value: (i) => i.created_at, type: 'date' },
}, { rememberAs: 'mymodule.items' });

// header: <SortHeader table={table} column="name">Name</SortHeader>
// body:   table.rows.map(...)
```

**Column definitions.** A column is one of:
- a function `(row) => value`;
- `{ value, type }`;
- `{}` or `true`, meaning `row[columnName]`.

Give **raw** values (a timestamp, a byte count), not the formatted cell text. Use type `'text'` for versions and codes: as text `'1.10'` comes after `'1.9'`, but as a number it comes before.

**Sorting rules:**
- Numbers sort by value. This covers decimals, negatives, thousands commas (`1,200`), a leading `£`, `€` or `$`, and a trailing `%`. Exponent form such as `1e3` counts as a number only with type `'number'`, so a code like `2E10` stays text.
- Text ignores case and accents, and numbers inside text count by value (`item2` before `item10`).
- Dates sort by date. The sort values accepted are `Date` objects, ISO text with or without a time zone (a storage and API format, not for display), and day-first `dd/MM/yyyy` or `30 Nov 2026`, with or without a time. With type `'date'`, a number is a timestamp.
- Empty values come **last** in both directions: `null`, `undefined`, `''`, only spaces, `NaN`, an invalid `Date` and an empty list.
- Equal rows keep the order they came in.
- In a mixed column, ascending order is numbers, then dates, then text.
- A list value sorts by its items joined with `', '`. Booleans sort as 0 and 1.

**Persistence.** The sort is saved per user through page state under `<rememberAs>.sort`, as `{ column, direction }`. `rememberAs` must be unique per table (`moduleId.page.table`). Without `rememberAs`, sorting works but is not saved, which is not acceptable under the persistence rule (see "`usePageState`: page state persistence").
- `defaultSort` is `{ column, direction }`, or `null` for the order the rows come in.
- Clicking the active button again returns to the default.
- If a saved column no longer exists or is hidden, the table falls back to the default without an error. The saved choice is kept for when the column returns.

**Notes:**
- For a tree, sort all rows once, then pick each parent's children from `table.rows`, so that siblings are sorted among themselves.
- These tools sort in the browser. A table paged by the server must be sorted by the server over the whole set (core has no such table).
- `naturalCompare` and `sortRows` can be used for lists that are not `<table>`s.

## Database credentials also go through `getModuleConfig()` now

`moduleDatabaseProvisioner.js` writes a module's DB credentials into `App_backend/.env` too, namespaced exactly like any other module config key (`MODULE_<ID>_DB_HOST`/`_USER`/`_PASSWORD`/`_NAME`) — no module-local `.env` anywhere, no special case in `getModuleConfig()` itself, since it already returns everything under a module's own namespace. A module's `backend/config/database.js` gets them the same way it gets any other config value:

```js
const { DB_HOST, DB_USER, DB_PASSWORD, DB_NAME } = coreApi.getModuleConfig();
```

## Dashboard tab order (`position` and `MODULE_<ID>_DASHBOARD_POSITION` are ignored)

Dashboard tabs, and the left-sidebar entries after the fixed "Dashboard" entry, are listed alphabetically by their displayed label (case-insensitive; a leading emoji is ignored). The `position` a module passes to `registerDashboardTab()` and the admin override `MODULE_<ID>_DASHBOARD_POSITION` in `App_backend/.env` are still accepted, but ignored: neither changes the order. A module does not need to set either, and does not need to do anything else to be ordered.

## Charts: the shared drill-down pie

A module never copies a pie chart, it receives one from core.

Frontend:

```jsx
const { DrillDownPie, fetchSlices } = coreApi;

<DrillDownPie
  title="Spend by supplier"
  loadData={() => fetchSlices(coreApi.api, '/finance/stats/by-supplier', { year })}
  reloadKey={year}
  drillDown
/>
```

**Slice shape:** `{ key, name, value, color?, children?, meta? }`. `value` must be > 0; zero and negative slices are dropped.

**Props:**
- `title`.
- `data` (a static array) **or** `loadData(path)` → slices. `path` is the list of slices drilled into so far; one function serves every level.
- `reloadKey` — change it to reload.
- `drillDown` — `true`, or `(slice, path) => bool`. A click goes into the slice's `children`, or calls `loadData([...path, slice])`.
- Linked mode: `onSelect(slice|null)` and an optional `selectedKey`. A click selects a slice, a second click clears it, and Reset clears it. This is used to let one pie filter another pie or a table.
- `onSliceClick(slice, path)`, `onReset()`, `rootLabel`, `colors`, `theme`, `height`, `outerRadius`, `innerRadius` (makes it a donut), `valueFormatter(v)`, `emptyText`, `loadingText`, `showLegend`, `showLabels`, and `testId` (default `'drilldown-pie'`).

**States:** loading, error (shows the message from the failed request), and empty. There is a tooltip on hover/focus, keyboard support (Enter/Space), and a breadcrumb while drilled in.

**Theming:** the CSS variables `--mff-chart-text`, `--mff-chart-muted`, `--mff-chart-border`, `--mff-chart-bg`, `--mff-chart-tooltip-bg`, `--mff-chart-tooltip-text` and `--mff-chart-error`, or the `theme` prop.

Also available: `coreApi.normalizeSlices(responseBodyOrArray)`.

**Library choice:** plain SVG, no chart library — no new dependency or vulnerability surface, identical in the browser and in jsdom tests, small bundle.

**Backend data shape:** GET endpoints return `{ success: true, data: [ { key, name, value, meta? } ] }`. Build it with:

```js
coreApi.chartResponse(rows, {
  key: 'supplier_id', name: 'supplier_name', value: 'total',
  unknownName: 'Unknown', meta: [...], sort: true
})
```

or use `coreApi.toChartSlices(rows, map)` for the bare array. Numbers and BigInt are normalised, missing names become `unknownName`, zero values are dropped, and the biggest slice comes first.

## Why nothing here is duplicated

`listRoles`/`getAllRoles` are two different functions (backend vs. frontend) but both ultimately resolve to the exact same query (`SELECT role FROM setup_roles`) via `App_backend/src/core/services/rolesService.js` — the backend one calls it directly, the frontend one calls the one HTTP endpoint that also calls it. There is exactly one place this query is written, `GET /files/available-roles` and `coreApi.listRoles()` both use it — this was true before this feature existed for `/files/available-roles`, and stays true now.
